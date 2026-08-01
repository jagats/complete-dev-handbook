# Section 12: Load Balancers
## How Modern Applications Scale Beyond a Single Server

> **"One server can build a product. Multiple servers build a business."**

---

# Production Story

It's **10:30 AM** on the day of your company's biggest product launch.

Everything has been tested.

The application is running on a powerful AWS EC2 instance.

The marketing team starts the campaign.

Within minutes:

- 350,000 users open the website.
- CPU usage reaches 100%.
- Memory usage reaches 95%.
- Response time jumps from 120 ms to 8 seconds.
- Users begin refreshing repeatedly.
- Some requests fail completely.

The CEO asks:

> "The server is very powerful. Why can't it handle the traffic?"

The answer is simple.

**No matter how powerful a server is, every server has a limit.**

Eventually,

- CPU becomes saturated.
- RAM becomes exhausted.
- Network bandwidth becomes full.
- Disk I/O becomes slow.

Buying a larger server helps only for a while.

At some point,

you need **multiple servers**.

But then another question appears.

If you have ten servers...

How does the browser know which server to connect to?

That's the job of a **Load Balancer**.

---

# Introduction

Our production architecture currently looks like this.

```mermaid
flowchart LR

A[Users]

--> B[Cloudflare]

--> C[Nginx]

--> D[Node.js]

--> E[Database]
```

Everything is running on one machine.

It works.

Until traffic increases.

One server becomes the bottleneck.

The obvious solution seems to be:

> Buy a bigger server.

This approach is called **Vertical Scaling**.

But it has limitations.

Modern systems usually prefer:

> **Horizontal Scaling**

Let's understand both approaches.

---

# Vertical Scaling

Vertical Scaling means:

Increase the resources of a single machine.

Example:

Before

```
2 CPU

4 GB RAM
```

After

```
32 CPU

128 GB RAM
```

Same server.

More power.

---

## Advantages

- Very simple.
- No application changes.
- Easy to implement.

---

## Problems

Eventually,

the largest server available is still limited.

Example:

```
Maximum EC2 Size

↓

Reached
```

Now what?

You cannot scale further.

This is the biggest limitation of Vertical Scaling.

---

# Horizontal Scaling

Instead of buying one huge server,

buy multiple smaller servers.

Example

```mermaid
flowchart LR

A[Users]

--> B[Load Balancer]

B --> C[Server 1]

B --> D[Server 2]

B --> E[Server 3]

B --> F[Server 4]
```

Now requests are distributed.

Instead of one server processing:

```
40,000 Requests
```

each server processes roughly:

```
10,000 Requests
```

Much more manageable.

---

# Why We Need a Load Balancer

Imagine four servers.

```
Server 1

Server 2

Server 3

Server 4
```

Question:

How does the browser know which server should receive the next request?

Should users manually choose?

Obviously not.

Instead,

everyone connects to one address.

```mermaid
flowchart LR

Users

--> Load Balancer

Load Balancer

--> Server 1

Load Balancer

--> Server 2

Load Balancer

--> Server 3

Load Balancer

--> Server 4
```

The Load Balancer makes the decision automatically.

---

# What is a Load Balancer?

A Load Balancer is a server that sits in front of multiple application servers.

Its responsibility is to:

- Receive incoming requests.
- Choose a healthy server.
- Forward the request.
- Return the response.

Clients never know which server handled their request.

---

# Real World Analogy

Imagine entering a supermarket.

There are eight billing counters.

You don't choose randomly.

An employee guides customers to the shortest queue.

```
Customers

↓

Queue Manager

↓

Cash Counter
```

The Queue Manager is the Load Balancer.

---

# Request Flow

```mermaid
sequenceDiagram

participant User

participant LoadBalancer

participant Server

User->>LoadBalancer: HTTPS Request

LoadBalancer->>Server: Forward Request

Server-->>LoadBalancer: Response

LoadBalancer-->>User: Response
```

Notice again.

The user never communicates directly with the server.

---

# Load Balancing Algorithms

A Load Balancer follows rules to decide where each request goes.

These rules are called **Load Balancing Algorithms**.

---

# 1. Round Robin

The simplest algorithm.

Requests are distributed one by one.

Example

```
Request 1

↓

Server 1

Request 2

↓

Server 2

Request 3

↓

Server 3

Request 4

↓

Server 1
```

Diagram

```mermaid
flowchart TD

LB[Load Balancer]

LB --> S1[Server 1]

LB --> S2[Server 2]

LB --> S3[Server 3]

LB --> S1
```

Advantages

- Very simple.
- Fair distribution.

Disadvantages

- Doesn't consider server load.

---

# 2. Least Connections

Instead of rotating equally,

the Load Balancer checks:

> Which server currently has the fewest active connections?

Example

```
Server 1

25 Users

Server 2

6 Users

↓

Choose Server 2
```

Better for applications where requests take different amounts of time.

---

# 3. Weighted Round Robin

Suppose one server is stronger.

```
Server 1

32 CPU

Weight 4
```

```
Server 2

8 CPU

Weight 1
```

The stronger server receives more requests.

Example

```
S1

S1

S1

S1

S2
```

Useful when servers have different capacities.

---

# 4. IP Hash

Some applications need the same user to consistently reach the same server.

Example

```
Jagat

↓

Server 2
```

Every request from Jagat goes to Server 2.

Useful for session-based applications.

---

# Health Checks

Suppose Server 3 crashes.

Without health checks,

the Load Balancer continues sending traffic there.

Result:

```
500 Errors
```

Instead,

the Load Balancer continuously checks every server.

```mermaid
flowchart LR

LB[Load Balancer]

--> S1[Healthy]

LB --> S2[Healthy]

LB --> S3[Down]

LB --> S4[Healthy]
```

Traffic is automatically redirected away from failed servers.

---

# Failover

Imagine this architecture.

```mermaid
flowchart LR

Users

--> Load Balancer

Load Balancer

--> Server 1

Load Balancer

--> Server 2
```

Server 2 suddenly crashes.

The Load Balancer immediately sends all traffic to Server 1.

Users may not even notice.

This behavior is called **Failover**.

---

# Sticky Sessions

Suppose users log in.

Session data exists only on Server 1.

The next request reaches Server 3.

Server 3 doesn't know the user.

The user appears logged out.

One solution:

Sticky Sessions.

```mermaid
flowchart LR

Jagat

--> Load Balancer

Load Balancer

--> Server 2

Jagat

--> Load Balancer

Load Balancer

--> Server 2
```

The same user continues reaching the same server.

Modern applications often avoid sticky sessions by storing session data in Redis or using JWTs.

---

# Where Does Nginx Fit?

Remember our previous architecture?

```mermaid
flowchart LR

Users

--> Load Balancer

--> Nginx

--> Node.js
```

Sometimes,

Nginx itself performs load balancing.

Sometimes,

AWS ALB performs it.

Sometimes,

both exist together.

Large companies often use multiple layers.

---

# AWS Example

```mermaid
flowchart LR

Users

--> Route53

--> AWS ALB

--> EC2-1

AWS ALB

--> EC2-2

AWS ALB

--> EC2-3
```

Route53 resolves the domain.

AWS ALB distributes requests.

Each EC2 runs the application.

---

# Azure Example

```mermaid
flowchart LR

Users

--> Azure Front Door

--> Azure Load Balancer

--> Virtual Machine Scale Set
```

Same concept.

Different cloud provider.

---

# Google Cloud Example

```mermaid
flowchart LR

Users

--> Cloud DNS

--> Google Load Balancer

--> Managed Instance Group
```

Again,

the architecture remains fundamentally the same.

---

# How Netflix Uses Load Balancing

Netflix has thousands of servers.

Users never connect directly.

Instead,

traffic passes through multiple load balancers.

```mermaid
flowchart LR

Users

--> Global Load Balancer

--> Regional Load Balancer

--> Service Load Balancer

--> Application Servers
```

Multiple layers improve scalability and resilience.

---

# Common Production Problems

## Uneven Distribution

One server receives:

```
90%

Traffic
```

Others remain idle.

Usually caused by incorrect algorithm selection or sticky sessions.

---

## Missing Health Checks

The Load Balancer keeps forwarding requests to a dead server.

Users receive failures.

---

## Single Point of Failure

Only one Load Balancer exists.

If it crashes,

the entire application becomes unavailable.

Large systems often deploy multiple load balancers.

---

# How Senior Engineers Debug Load Balancer Issues

Typical investigation:

- Are all servers healthy?
- Which algorithm is configured?
- Are health checks succeeding?
- Is one server overloaded?
- Are requests evenly distributed?
- Are sticky sessions enabled?
- Is SSL terminated at the Load Balancer?
- Are backend response times increasing?

Notice that they investigate infrastructure before blaming application code.

---

# Common Misconceptions

## "Load Balancers Make Applications Faster"

Not directly.

They improve scalability and availability.

If the application itself is slow,

adding more servers won't fix inefficient code.

---

## "Every Website Needs a Load Balancer"

No.

Small applications often run perfectly on one server.

Load Balancers become valuable as traffic and availability requirements grow.

---

## "Scaling Means Buying Bigger Servers"

That's Vertical Scaling.

Modern cloud-native applications generally favor Horizontal Scaling because it offers greater flexibility and resilience.

---

# Interview Questions

1. What is a Load Balancer?
2. Why do we need Load Balancers?
3. What is Horizontal Scaling?
4. What is Vertical Scaling?
5. What is Round Robin?
6. What is Least Connections?
7. What are Health Checks?
8. What is Failover?
9. What are Sticky Sessions?
10. How does AWS ALB work?

---

# Practice Exercise

Imagine your Node.js API is running on:

```
Server 1

Server 2

Server 3
```

Draw the request flow for:

- Round Robin
- Least Connections
- IP Hash

Then answer:

- What happens if Server 2 crashes?
- How does the Load Balancer detect it?
- Which algorithm would you choose for a stateless REST API?

---

# Summary

In this section, we learned:

- Every server has resource limits.
- Vertical Scaling increases the size of one server.
- Horizontal Scaling adds more servers.
- Load Balancers distribute requests across multiple servers.
- Health Checks prevent traffic from reaching failed servers.
- Failover improves application availability.
- Sticky Sessions help stateful applications but are less common in modern stateless architectures.
- Large cloud providers all use the same fundamental load-balancing concepts.

Our production architecture now looks like this:

```mermaid
flowchart LR

Users

--> DNS

--> CDN

--> Load Balancer

--> Nginx

--> Node Cluster

--> Database
```

Notice something interesting.

Every user, regardless of where they are in the world, still sends requests all the way to your origin server.

A user in Mumbai and a user in New York both download the same images, CSS, JavaScript, and videos from the same location.

That introduces unnecessary latency.

The next question becomes:

> **Can we move our content closer to users instead of making users travel across the world?**

The answer is **CDNs (Content Delivery Networks)**, one of the most important technologies behind fast modern websites like Netflix, YouTube, Amazon, and Cloudflare.