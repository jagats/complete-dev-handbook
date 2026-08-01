# Section 9: HTTPS & SSL/TLS - Securing Communication on the Internet

> **"HTTP allows communication between the browser and the server. HTTPS makes that communication secure."**

---

# Introduction

So far, we have built a strong understanding of how a request reaches a server.

We learned:

```text
Internet
        ↓
IP Address
        ↓
Port
        ↓
TCP
        ↓
HTTP
        ↓
DNS
        ↓
Domain Name
```

Everything works perfectly.

But there is one major problem.

## Imagine this scenario

You're logging into your banking application.

```
Username: jagat

Password: myPassword@123
```

You click **Login**.

Your browser sends this request:

```http
POST /login

{
    "email":"jagat@example.com",
    "password":"myPassword@123"
}
```

Now imagine someone sitting in the middle of the network.

```
Your Laptop
      │
      │
 Hacker 😈
      │
      │
Server
```

If the communication is **HTTP**, the hacker can read everything.

Your username.

Your password.

Your JWT token.

Your credit card details.

Everything.

This attack is called **Packet Sniffing**.

This is exactly why HTTPS exists.

---

# What is HTTPS?

HTTPS stands for

> **HyperText Transfer Protocol Secure**

It is simply:

```text
HTTP

+

SSL/TLS Encryption
```

Think of it like this.

```
HTTP

↓

Communication
```

```
HTTPS

↓

Secure Communication
```

The request and response remain exactly the same.

The only difference is that the data is encrypted.

---

# HTTP vs HTTPS

| HTTP | HTTPS |
|-------|--------|
| Not Secure | Secure |
| Plain Text | Encrypted |
| Port 80 | Port 443 |
| No SSL Certificate | Requires SSL Certificate |
| Vulnerable to Packet Sniffing | Safe from Packet Sniffing |
| Browser shows "Not Secure" | Browser shows 🔒 |

---

# Real World Analogy

Imagine sending a letter.

## HTTP

You send the letter without an envelope.

Anyone handling the letter can read it.

```
Letter

↓

Postman

↓

Anyone

↓

Receiver
```

---

## HTTPS

Now imagine putting that letter inside a locked box.

Only the receiver has the key.

```
Locked Box

↓

Postman

↓

Cannot Read

↓

Receiver Opens It
```

That locked box is encryption.

---

# Why HTTP is Dangerous

Suppose you login using HTTP.

```http
POST /login

{
    "email":"jagat@example.com",
    "password":"123456"
}
```

Since HTTP sends everything as plain text,

anyone intercepting the request can immediately read it.

```text
Hacker sees:

Email

Password

JWT

Cookies

Credit Card

Personal Data
```

Nothing is protected.

---

# HTTPS Solves This Problem

When HTTPS is enabled,

your browser encrypts the request before sending it.

Instead of this:

```json
{
    "email":"jagat@example.com",
    "password":"123456"
}
```

The network sees something like:

```text
A8JK29DKA92JDK...

93JKD9KDKA9DK...

QWJEJQ992KKA...
```

Only the server knows how to decrypt it.

Even if someone intercepts the request,

they cannot understand it.

---

# What is SSL?

SSL stands for

> **Secure Sockets Layer**

It was the original technology used to secure HTTP.

Today,

SSL has been replaced by **TLS (Transport Layer Security).**

However,

people still commonly say:

- SSL Certificate
- SSL Setup
- Install SSL

even though modern websites actually use TLS.

So,

```
SSL

↓

Old Name
```

```
TLS

↓

Modern Technology
```

Throughout this handbook,

we'll use the common term **SSL** because that's what you'll hear in the industry.

---

# What is Encryption?

Encryption means

> Converting readable information into unreadable information.

Example

Original Text

```
Hello Jagat
```

Encrypted

```
9AJDK293JDKD92KDJD
```

Without the correct key,

this encrypted data is meaningless.

---

# Decryption

The server receives the encrypted data.

Using its secret key,

it converts it back into the original message.

```
Encrypted

↓

Server

↓

Decrypt

↓

Original Data
```

---

# Complete HTTPS Request Flow

```mermaid
flowchart LR

A[Browser]

--> B[Encrypt Request]

--> C[Internet]

--> D[Server]

--> E[Decrypt Request]

--> F[Application]

--> G[Generate Response]

--> H[Encrypt Response]

--> I[Internet]

--> J[Browser Decrypts]

--> K[Display Website]
```

Notice that **only the browser and server can understand the actual data.**

Everything traveling through the Internet is encrypted.

---

# Does HTTPS Change HTTP?

No.

The HTTP request remains exactly the same.

Example

```http
GET /users

POST /login

DELETE /users/5
```

Nothing changes.

HTTPS simply encrypts the communication.

---

# Why Browsers Show the Lock Icon

When visiting:

```
https://google.com
```

You'll see

```
🔒
```

That lock means

- HTTPS is enabled
- SSL Certificate is valid
- Communication is encrypted

It does **NOT** mean

- Website is trustworthy
- Website is virus-free
- Website cannot be hacked

It only guarantees encrypted communication.

---

# What is an SSL Certificate?

An SSL Certificate is a digital identity card for a website.

Imagine entering a corporate office.

Before entering,

the security guard checks your ID card.

Similarly,

before trusting a website,

the browser asks

> "Can you prove you really are google.com?"

The server responds with its SSL Certificate.

If valid,

the browser continues.

Otherwise,

you see

```
Your connection is not private.
```

---

# SSL Handshake (High Level)

Before sending any encrypted data,

the browser and server perform a handshake.

```mermaid
sequenceDiagram

participant Browser

participant Server

Browser->>Server: Hello

Server-->>Browser: SSL Certificate

Browser->>Browser: Verify Certificate

Browser->>Server: Generate Secret Key

Server-->>Browser: Secret Key Accepted

Note over Browser,Server: Secure Connection Established
```

Only after this handshake

does encrypted communication begin.

---

# Why Can't the Hacker Read the Data?

Imagine this network.

```mermaid
flowchart LR

A[Browser]

--> B[Router]

--> C[ISP]

--> D[Internet]

--> E[Router]

--> F[Server]
```

Every device forwards the encrypted packets.

None of them know what's inside.

Only

```
Browser

and

Server
```

can decrypt the information.

---

# Why HTTPS Uses Port 443

Remember Ports?

HTTP

```
80
```

HTTPS

```
443
```

When your browser sees

```
https://
```

it automatically communicates over Port **443**.

---

# Why Every Website Uses HTTPS Today

Modern browsers consider HTTP insecure.

Consequences include

- Browser warnings
- SEO penalties
- Blocked browser features
- User distrust

Google also ranks HTTPS websites more favorably.

Today,

HTTPS is considered mandatory.

---

# Common Misconceptions

## HTTPS Makes My Website Hack-Proof

False.

HTTPS only encrypts communication.

Your application can still have

- SQL Injection
- XSS
- CSRF
- Authentication bugs
- Authorization issues

HTTPS doesn't solve application-level vulnerabilities.

---

## HTTPS Makes My Website Faster

Not exactly.

HTTPS itself introduces a small handshake.

However,

modern optimizations like

- HTTP/2
- HTTP/3
- TLS Session Resumption

often make HTTPS websites just as fast, or even faster, in real-world scenarios.

---

## SSL and HTTPS are the Same

Not exactly.

HTTPS is the protocol.

SSL/TLS is the security technology that powers it.

Relationship

```
HTTPS

↓

Uses

↓

TLS (SSL)
```

---

# Senior Developer Notes

One of the most common production mistakes is deploying a website without HTTPS.

Modern production deployments should always include

- HTTPS
- Automatic HTTP → HTTPS Redirect
- Strong TLS Configuration
- Secure Cookies
- HSTS

We'll configure all of these later when we deploy using **Nginx**.

---

# Interview Questions

1. What is HTTPS?

2. Difference between HTTP and HTTPS?

3. What is SSL?

4. What is TLS?

5. What is Encryption?

6. Why do we need HTTPS?

7. Why does HTTPS use Port 443?

8. What is an SSL Certificate?

9. Does HTTPS make a website secure?

10. What is the SSL Handshake?

---

# Practice Exercise

Visit the following websites.

```
https://google.com

https://github.com

https://amazon.com
```

Click the lock icon in your browser.

Observe

- Certificate
- Issued To
- Issued By
- Expiration Date

Notice that every major website has a valid SSL certificate.

---

# Summary

In this section, we learned

- HTTP sends data in plain text.
- HTTPS encrypts communication.
- SSL/TLS provides encryption.
- Browsers verify SSL Certificates before trusting a website.
- HTTPS uses Port 443.
- Encryption protects data while it travels across the Internet.
- HTTPS secures communication, but not the application itself.

At this point, our journey looks like this.

```mermaid
flowchart LR

A[User Types Domain]

--> B[DNS Resolves Domain]

--> C[IP Address]

--> D[Port 443]

--> E[TCP Connection]

--> F[TLS Handshake]

--> G[Encrypted HTTP Request]

--> H[Server]

--> I[Encrypted Response]

--> J[Browser Renders Website]
```

We've finally reached the server securely.

But here's another interesting question.

> **How does the browser know whether the SSL Certificate is genuine or fake?**

In the next section, we'll explore **Certificate Authorities (CA), SSL Certificates, the Chain of Trust, and how browsers verify a website's identity before establishing a secure connection.**