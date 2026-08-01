# Section 4: Ports - Finding the Right Application Inside a Computer

---

# Introduction

In the previous section, we learned that every device on the Internet has an IP address.

An IP address helps data reach the correct **computer**.

But here's a new question.

Imagine a server with the following applications running:

- A Node.js Backend
- A React Application
- A PostgreSQL Database
- Redis
- Nginx
- SSH

They are all running on the **same server**.

So when a request reaches the server's IP address...

**How does the operating system know which application should receive the request?**

The answer is:

> **Ports**

If an IP Address identifies **the computer**, then a **Port identifies the application running inside that computer.**

---

# Real-World Analogy

Imagine a large apartment building.

The building's address is:

```text
221B Baker Street
London
```

This is similar to an **IP Address**.

But inside that building there are many apartments.

```text
Apartment 101
Apartment 102
Apartment 103
Apartment 104
```

If someone sends a package only to:

```text
221B Baker Street
```

The delivery person won't know which apartment should receive it.

They also need the apartment number.

Similarly,

```text
IP Address

↓

Computer
```

and

```text
Port

↓

Application
```

Both are required.

---

# What is a Port?

A **Port** is a logical communication endpoint used by applications running on a computer.

It tells the operating system:

> "Deliver this request to this specific application."

Think of it as the application's room number.

---

# IP Address vs Port

Suppose you have a server:

```text
IP Address

13.232.125.18
```

Running these services:

```text
Node.js API

Port 3000

----------------------

React App

Port 5173

----------------------

PostgreSQL

Port 5432

----------------------

Redis

Port 6379

----------------------

SSH

Port 22
```

Every application listens on a different port.

---

# Complete Address

Whenever a browser connects to a server, it actually connects to:

```text
IP Address

+

Port
```

Example:

```text
13.232.125.18:3000
```

This means:

```text
Computer

↓

13.232.125.18

Application

↓

Port 3000
```

Without the port, the operating system wouldn't know where to send the request.

---

# Example

Suppose your Express server contains:

```javascript
app.listen(3000);
```

What does this actually mean?

It means:

> "Start listening for incoming requests on Port 3000."

Your browser then connects to:

```text
http://localhost:3000
```

or

```text
http://13.232.125.18:3000
```

Notice something important.

You are **not** connecting directly to Express.

You are connecting to:

```text
Server

↓

Port 3000

↓

Express Application
```

---

# Why Do We Need Ports?

Imagine there were no ports.

A server could only run **one** application.

That would mean:

- No database
- No web server
- No backend
- No SSH

Clearly, that's impossible.

Ports allow multiple applications to run simultaneously on the same computer.

---

# How Many Ports Exist?

Ports range from:

```text
0

to

65535
```

That gives us:

```text
65,536 Ports
```

Not all ports are used.

Applications only listen on the ports they need.

---

# Port Categories

Ports are divided into three categories.

## 1. Well-Known Ports

```text
0 - 1023
```

Reserved for standard Internet services.

Examples:

| Port | Service |
|-------|----------|
| 20 | FTP Data |
| 21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |

---

## 2. Registered Ports

```text
1024 - 49151
```

Used by software applications.

Examples:

```text
3306

MySQL

5432

PostgreSQL

6379

Redis

8080

Alternative HTTP
```

---

## 3. Dynamic / Private Ports

```text
49152 - 65535
```

Usually assigned temporarily by the operating system.

These are commonly used for outgoing client connections.

---

# Common Ports Every Developer Should Know

| Port | Service |
|-------|----------|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3000 | Node.js / Next.js (Development) |
| 5173 | Vite Development Server |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 27017 | MongoDB |
| 8080 | Alternative HTTP |
| 9200 | Elasticsearch |

You don't need to memorize all of them immediately, but you'll encounter these frequently in development and deployment.

---

# What Happens When You Open localhost:3000?

Suppose you type:

```text
http://localhost:3000
```

Here's what happens:

```text
Browser

↓

localhost

↓

127.0.0.1

↓

Port 3000

↓

Node.js

↓

Express

↓

Response

↓

Browser
```

Notice that the browser sends the request to **both** an IP address (`127.0.0.1`) and a port (`3000`).

---

# What if No Application is Listening?

Suppose you open:

```text
http://localhost:4000
```

But nothing is running on Port 4000.

The operating system checks:

```text
Is any application listening on Port 4000?

↓

No
```

The browser then displays an error such as:

```text
ERR_CONNECTION_REFUSED
```

This is one of the most common errors developers encounter.

---

# Can Two Applications Use the Same Port?

No.

Only one application can listen on a specific port at a time.

Example:

```text
Express

Port 3000
```

Now you try to start another Express server:

```text
Port 3000
```

Result:

```text
Port already in use.
```

The operating system prevents this conflict.

---

# Development vs Production Ports

During development:

```text
React

5173

Node

3000

Database

5432
```

You access these ports directly.

In production, users usually don't see these port numbers.

Instead, they visit:

```text
https://mywebsite.com
```

Behind the scenes:

```text
Browser

↓

Port 443

↓

Nginx

↓

Port 3000

↓

Node.js
```

Nginx acts as a reverse proxy, forwarding requests to the appropriate application.

We'll explore this in detail in later chapters.

---

# How to See Open Ports

## Windows

```bash
netstat -ano
```

---

## macOS

```bash
lsof -i -P
```

---

## Linux

```bash
ss -tuln
```

or

```bash
netstat -tuln
```

These commands show which ports are currently in use and which applications are listening on them.

---

# Why Do Firewalls Care About Ports?

A firewall can allow or block traffic based on port numbers.

For example:

```text
Allow

22

SSH

Allow

80

HTTP

Allow

443

HTTPS

Block

3306

MySQL
```

Blocking database ports from the public Internet is a common security practice.

---

# Senior Developer Notes

One of the first questions you'll ask when troubleshooting a production issue is:

> **"Is the application actually listening on the expected port?"**

Common checks include:

- Is Node running?
- Is it listening on Port 3000?
- Is Nginx forwarding requests correctly?
- Is the firewall allowing traffic?
- Is another application already using the port?

Many deployment problems are ultimately port configuration issues.

---

# Common Mistakes

### Mistake 1

Thinking an IP address alone is enough.

Incorrect:

```text
13.232.125.18
```

Correct:

```text
13.232.125.18:3000
```

---

### Mistake 2

Trying to run two applications on the same port.

Example:

```text
React

3000

Express

3000
```

Result:

```text
Address already in use
```

---

### Mistake 3

Opening a port that is blocked by the firewall.

Even if your application is running correctly, users won't be able to connect if the firewall blocks the port.

---

# Interview Questions

1. What is a port?
2. Why do we need ports?
3. What is the difference between an IP address and a port?
4. Why can't two applications use the same port?
5. What happens if no application is listening on a requested port?
6. What are the default ports for HTTP and HTTPS?
7. What is Port 22 used for?
8. Why do databases usually run on different ports?

---

# Practice Exercise

1. Start a simple Express server:

```javascript
app.listen(3000);
```

2. Open:

```text
http://localhost:3000
```

3. Stop the server.

4. Refresh the browser and observe the error.

5. Change the port to:

```javascript
app.listen(4000);
```

6. Visit:

```text
http://localhost:4000
```

Notice how only the port changes, while the application remains the same.

---

# Summary

In this section, we learned:

- An IP Address identifies a computer.
- A Port identifies an application running on that computer.
- Every network request is sent to an IP address **and** a port.
- Multiple applications can run on the same server because they use different ports.
- Only one application can listen on a specific port at a time.
- Firewalls often allow or block traffic based on port numbers.
- Production servers commonly use Nginx to receive requests on Ports 80 and 443 before forwarding them to backend applications.

Together, the combination of:

```text
IP Address + Port
```

uniquely identifies where a request should be delivered.

In the next section, we'll build on this knowledge and answer another fundamental question:

> **How does data actually travel from one computer to another, and what rules ensure it arrives correctly?**

To answer that, we'll explore **TCP and UDP**, the transport protocols that power Internet communication.