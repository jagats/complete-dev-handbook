# Section 30: Storage & File Uploads
## Where User-Uploaded Files Actually Live in Production

> **"Your server is not a filing cabinet."**

> **Suggested reading position:** after Section 22 (PostgreSQL in Production), before Section 23 (Docker Fundamentals).

---

# Production Story

Your application lets users upload profile pictures.

In development, this was simple:

```javascript
app.post("/upload", (req, res) => {
  const file = req.files.avatar;
  file.mv(`./uploads/${file.name}`);
  res.send("Uploaded!");
});
```

Files land in a local `uploads/` folder. It works perfectly on your laptop.

You deploy to production. Everything works — for a while.

Then you redeploy the application.

```bash
git pull
npm install
pm2 restart app
```

Every user's uploaded avatar is gone.

Why? Because your deployment process rebuilt the application directory, and the `uploads/` folder was never meant to be permanent storage — it was just a folder on a single server's disk.

Worse: if you're running two servers behind a load balancer (Section 12), a file uploaded to Server A is invisible to Server B. Half your users see broken images depending on which server handles their request.

This is why production systems almost never store uploaded files on the application server itself.

---

# Introduction

There are two fundamentally different ways to store files:

```text
Local Storage           Object Storage
─────────────           ──────────────
Lives on the server     Lives in a separate service
Tied to one machine     Accessible from any server
Lost on redeploy/crash  Durable and replicated
Doesn't scale            Scales independently
```

In production, file uploads are almost always sent to **object storage** — a dedicated service built specifically to store and serve files at scale.

---

# Real-World Analogy

Local storage is like keeping important documents in your office desk drawer. Convenient, but if the office floods, burns down, or you move desks, everything is gone — and no one else can access it.

Object storage is like a professional archive facility: climate-controlled, replicated across locations, accessible by anyone with the right key, and completely independent of which office you happen to be sitting in.

---

# What is Object Storage?

Object storage systems store files as discrete "objects," each with:

- A unique key (like a path)
- The file data itself
- Metadata (content type, size, upload date)

Unlike a traditional filesystem, there's no real folder hierarchy — just keys that *look* like paths.

```text
bucket: my-app-uploads
key:    avatars/user-1042/profile.jpg
```

The most widely used implementation is **Amazon S3** (Simple Storage Service). Similar services exist across providers: Google Cloud Storage, Azure Blob Storage, Cloudflare R2, and DigitalOcean Spaces.

---

# Local Storage vs Object Storage

| | Local Storage | Object Storage (S3) |
|---|---|---|
| Survives redeploy | ❌ No | ✅ Yes |
| Accessible from multiple servers | ❌ No | ✅ Yes |
| Built-in redundancy | ❌ No | ✅ Yes (replicated) |
| Scales with traffic | ❌ Limited by disk | ✅ Virtually unlimited |
| CDN integration | Manual | ✅ Native (Section 13) |

Local storage is acceptable only for temporary files that are processed and discarded within the same request — never for anything a user expects to persist.

---

# Upload Strategy: Proxy Through Your Server

The simplest approach: the file goes to your Node.js server first, which then forwards it to S3.

```mermaid
flowchart LR
Browser -->|File| Node["Node.js Server"]
Node -->|Upload| S3[(S3 Bucket)]
S3 --> Node
Node -->|URL| Browser
```

```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "us-east-1" });

app.post("/upload", async (req, res) => {
  const file = req.files.avatar;

  await s3.send(new PutObjectCommand({
    Bucket: "my-app-uploads",
    Key: `avatars/${req.user.id}/${file.name}`,
    Body: file.data,
    ContentType: file.mimetype,
  }));

  res.send({ url: `https://cdn.myapp.com/avatars/${req.user.id}/${file.name}` });
});
```

**Downside:** every file passes through your server's memory and bandwidth. A large video upload ties up a Node.js process for the entire duration of the transfer.

---

# Upload Strategy: Signed URLs (Direct Upload)

A better approach for larger files: the browser uploads *directly* to S3, bypassing your server entirely for the file transfer itself.

```mermaid
flowchart LR
Browser -->|1. Request upload permission| Node["Node.js Server"]
Node -->|2. Generate signed URL| Browser
Browser -->|3. Upload file directly| S3[(S3 Bucket)]
```

Your server never touches the file bytes — it only issues a temporary, cryptographically signed permission slip.

```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

app.post("/upload-url", async (req, res) => {
  const key = `avatars/${req.user.id}/${req.body.filename}`;

  const command = new PutObjectCommand({
    Bucket: "my-app-uploads",
    Key: key,
    ContentType: req.body.contentType,
  });

  const signedUrl = await getSignedUrl(s3, command, { expiresIn: 300 });

  res.send({ signedUrl, key });
});
```

The browser then uploads directly:

```javascript
await fetch(signedUrl, {
  method: "PUT",
  body: file,
  headers: { "Content-Type": file.type },
});
```

This scales far better — your server's bandwidth is never the bottleneck, and it can handle thousands of concurrent uploads while doing almost no work itself.

---

# Serving Files Back

Once files are in S3, they're typically served through a CDN (Section 13) rather than directly from S3:

```text
User Browser → CDN Edge Server → S3 (origin, only on cache miss)
```

This gives you fast global delivery without S3 handling every single read request.

For private files (documents, invoices, anything not meant to be publicly accessible), signed **download** URLs work the same way as signed upload URLs — a temporary, expiring link generated by your server.

```javascript
const downloadUrl = await getSignedUrl(s3, new GetObjectCommand({
  Bucket: "my-app-uploads",
  Key: "invoices/user-1042/invoice-882.pdf",
}), { expiresIn: 60 });
```

---

# Common Mistakes

## Storing Uploads Locally "Just for Now"

The most common path to a production incident. "Just for now" survives until the first redeploy wipes user data.

## Making the Entire Bucket Public

```json
{ "Effect": "Allow", "Principal": "*", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::my-app-uploads/*" }
```

This exposes every file — including ones meant to be private — to anyone with the URL. Public access should be scoped to specific prefixes (like `avatars/`), not the whole bucket.

## Not Validating File Type or Size Before Upload

Accepting any file of any size from any user is both a storage-cost problem and a security risk (executable files disguised as images, for example). Validate MIME type and enforce size limits both client-side and server-side.

## Forgetting Signed URLs Expire

A signed URL generated with `expiresIn: 60` is useless after 60 seconds. This is intentional — it limits the window an attacker could exploit if a URL leaks — but it means large uploads may need multipart strategies rather than a single signed PUT.

---

# Key Takeaways

- Never treat your application server's local disk as permanent file storage.
- Object storage (S3 and equivalents) is durable, replicated, and accessible from every server behind your load balancer.
- Proxying uploads through your server is simple but doesn't scale well for large files.
- Signed URLs let browsers upload directly to storage, keeping your server's bandwidth free.
- Serve files through a CDN, not directly from the storage bucket, for performance at scale.

---

# Interview Questions

1. Why is storing uploaded files on the application server a production risk?
2. What is object storage, and how does it differ from a traditional filesystem?
3. What is a signed URL, and what problem does it solve?
4. Why would you serve files through a CDN instead of directly from S3?
5. What security risk comes from making an entire S3 bucket public?

---

# Summary

In this section, we learned:

- Local file storage doesn't survive redeploys and isn't shared across multiple servers.
- Object storage (S3 and equivalents) is the production standard for file uploads.
- Direct-to-storage uploads via signed URLs scale better than proxying files through your server.
- Files should be served through a CDN and access-controlled with signed URLs where privacy matters.

Our architecture continues to grow:

```mermaid
flowchart LR
Browser --> CDN --> Nginx --> Node["Node.js App"]
Node --> S3[(Object Storage)]
Node --> Redis[(Redis Cache)]
Node --> DB[(PostgreSQL)]
```

We've now handled fast reads (caching) and durable file storage. But one question remains uncomfortable to think about:

> **What happens if your production database is corrupted, deleted, or the entire server disappears tomorrow?**

In the next section, we'll cover **Backup & Disaster Recovery**.