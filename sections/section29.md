# Section 29: Caching
## Making Your Application Feel Instant

> **"The fastest request is the one your server never has to handle."**

> **Suggested reading position:** after Section 18 (Nginx Configuration), before Section 21 (Git-Based Deployment). Caching builds directly on the Nginx and CDN concepts from Sections 11 and 13.

---

# Production Story

Your application launches.

Traffic is light. Everything is fast.

Then a link to your product page gets shared on social media.

Within minutes, thousands of users hit the same endpoint:

```
GET /api/products/145
```

Every single request:

- Opens a database connection
- Runs the same SQL query
- Serializes the same JSON
- Sends the same response

Your PostgreSQL server, which was comfortable at 50 requests per second, is now receiving 2,000 requests per second — for data that hasn't changed in hours.

CPU spikes. Query latency climbs. Eventually, the database starts rejecting connections.

Your Node.js application is fine. Nginx is fine. The database is the bottleneck — because it's doing the same work, over and over, for the same answer.

This is the exact problem caching exists to solve.

---

# Introduction

Caching means storing the *result* of expensive work so it can be reused instead of recomputed.

```text
Without Caching:
Request → Database Query → Response   (every single time)

With Caching:
Request → Cache Lookup → Response     (fast, most of the time)
                │
                └── Cache Miss → Database Query → Store in Cache → Response
```

Caching doesn't just apply to databases. It applies at every layer of a production system:

- The browser caches static assets
- Nginx can cache upstream responses
- Your application can cache computed results in Redis
- A CDN caches content at edge locations (covered in Section 13)

This section focuses on the layers not yet covered: browser caching, server-side caching with Redis, and HTTP cache headers.

---

# Real-World Analogy

Imagine a librarian who, every time someone asks "What year was this book published?", walks to the archive room, searches records, and returns with the answer.

If a hundred people ask about the same book in one afternoon, the librarian makes the same trip a hundred times.

A smart librarian writes the answer on a sticky note at the front desk the first time. Every subsequent question is answered in seconds — until the record changes and the note needs updating.

That sticky note is a cache.

---

# Where Caching Happens

```mermaid
flowchart LR
Browser["Browser Cache"] --> CDN["CDN Cache"]
CDN --> Nginx["Nginx / Reverse Proxy Cache"]
Nginx --> App["Application Cache (Redis)"]
App --> DB["Database"]
```

Each layer exists to stop a request from reaching the next, slower layer.

---

# Browser Caching

When a browser downloads a file — a CSS bundle, an image, a JS file — the server can tell it how long to keep a local copy.

```http
Cache-Control: max-age=31536000, immutable
```

This tells the browser: "Don't even ask me again for one year — just use your local copy."

## Common Cache-Control Directives

```http
Cache-Control: no-store
```
Never cache this response at all. Used for sensitive or constantly-changing data.

```http
Cache-Control: no-cache
```
Cache it, but revalidate with the server before using it.

```http
Cache-Control: private, max-age=0
```
Only the user's browser may cache this — not a shared proxy.

```http
Cache-Control: public, max-age=86400
```
Anyone (browser, proxy, CDN) may cache this for 24 hours.

## Cache Busting

If a cached file is kept for a year, how do you update it?

You don't overwrite the file — you change its name.

```
app.a1b2c3.js
app.d4e5f6.js
```

The filename includes a content hash. When the file changes, the hash changes, the URL changes, and the browser is forced to fetch the new version. Build tools like Vite and Webpack do this automatically.

---

# HTTP Validation Caching

Sometimes you don't want to cache blindly for a fixed time — you want to ask "has this changed?" before reusing the old copy.

```http
ETag: "33a64df551"
```

The server returns an ETag (a fingerprint of the content) the first time. On the next request, the browser sends it back:

```http
If-None-Match: "33a64df551"
```

If nothing changed, the server responds with:

```http
304 Not Modified
```

No body is sent. The browser reuses its cached copy. This saves bandwidth even when you can't set a long `max-age`.

---

# Server-Side Caching with Redis

Browser caching helps individual users. It does nothing for your database when a thousand *different* users hit the same endpoint.

That's what an in-memory cache like **Redis** solves.

```mermaid
flowchart LR
Request --> Node["Node.js App"]
Node -->|1. Check cache| Redis[(Redis)]
Redis -->|Cache Hit| Node
Node -->|Cache Miss| DB[(PostgreSQL)]
DB --> Node
Node -->|2. Store result| Redis
Node --> Response
```

## Basic Example

```javascript
import { createClient } from "redis";

const redis = createClient();
await redis.connect();

async function getProduct(id) {
  const cacheKey = `product:${id}`;

  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);
  }

  const product = await db.query(
    "SELECT * FROM products WHERE id = $1",
    [id]
  );

  await redis.set(cacheKey, JSON.stringify(product), {
    EX: 300, // expire after 5 minutes
  });

  return product;
}
```

The database is only queried once every five minutes per product — no matter how many users request it.

---

# Cache Invalidation

> **"There are only two hard things in Computer Science: cache invalidation and naming things."**

A cache is only useful if it's *correct*. If a product's price changes but the cache still returns the old price for five minutes, that's a real business problem.

Three common strategies:

## 1. Time-Based Expiry (TTL)

```javascript
await redis.set(cacheKey, value, { EX: 300 });
```

Simple, but stale data can persist until expiry.

## 2. Explicit Invalidation on Write

```javascript
async function updateProduct(id, data) {
  await db.query("UPDATE products SET ... WHERE id = $1", [id]);
  await redis.del(`product:${id}`);
}
```

The cache is cleared the moment the underlying data changes. More accurate, but requires discipline — every write path must remember to invalidate.

## 3. Write-Through Cache

The cache is updated at the same time as the database, so it's never stale in the first place.

```javascript
async function updateProduct(id, data) {
  await db.query("UPDATE products SET ... WHERE id = $1", [id]);
  await redis.set(`product:${id}`, JSON.stringify(data), { EX: 300 });
}
```

---

# What Should Be Cached?

**Good candidates:**
- Data that's expensive to compute (aggregations, joins, reports)
- Data that's read far more often than it's written
- Data that doesn't need to be perfectly real-time

**Poor candidates:**
- Data unique to a single request (no reuse benefit)
- Highly sensitive data that shouldn't persist outside the database
- Data that changes on every write and is read immediately after (e.g., a live counter that must be exact)

---

# Common Mistakes

## Caching Without an Expiry

```javascript
await redis.set(cacheKey, value); // no EX — lives forever
```

Without a TTL or explicit invalidation, stale data can sit in the cache indefinitely.

## Caching Errors

```javascript
const data = await fetchFromApi();
await redis.set(key, JSON.stringify(data), { EX: 300 });
```

If `fetchFromApi()` returns an error object during an outage, that error gets cached and served to every user for the next five minutes. Only cache successful results.

## Cache Stampede

When a popular cache key expires, hundreds of simultaneous requests can all miss the cache at once and hammer the database simultaneously — the exact problem caching was meant to prevent. This is mitigated with short-lived locks or staggered expiry times.

---

# Key Takeaways

- Caching stores the result of expensive work so it doesn't need to be repeated.
- It exists at multiple layers: browser, CDN, reverse proxy, and application (Redis).
- `Cache-Control` headers and ETags control browser and proxy caching behavior.
- Redis is the standard tool for application-level caching of database or computed results.
- Cache invalidation — knowing when to clear stale data — is usually harder than caching itself.
- Not everything should be cached; the value depends on read frequency vs. how often the data changes.

---

# Interview Questions

1. What problem does caching solve?
2. What's the difference between browser caching and server-side caching?
3. What does `Cache-Control: no-cache` actually mean (it isn't "don't cache")?
4. How does an ETag reduce bandwidth without a long cache duration?
5. Why is cache invalidation considered a hard problem?
6. What is a cache stampede, and how is it mitigated?
7. When would you *avoid* caching a piece of data?

---

# Summary

In this section, we learned:

- Caching reduces load by reusing previously computed results instead of repeating expensive work.
- Browsers, CDNs, reverse proxies, and applications can all cache independently.
- Redis is the standard production tool for application-level caching.
- The hardest part of caching isn't storing data — it's knowing when to invalidate it.

With caching in place, our architecture now looks like this:

```mermaid
flowchart LR
Browser --> CDN --> Nginx --> Node["Node.js App"]
Node --> Redis[(Redis Cache)]
Node --> DB[(PostgreSQL)]
```

Our application is now fast under load. But there's still a question we haven't answered:

> **Where do user-uploaded files — profile pictures, documents, videos — actually live in production?**

They can't sit on the same server as your application forever. In the next section, we'll cover **Storage & File Uploads**.