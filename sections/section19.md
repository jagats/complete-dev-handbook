# Section 19: SSL/TLS & HTTPS
## Securing Communication Between Users and Your Server

> **"Without HTTPS, anyone between your user and your server can potentially read or modify the data being exchanged."**

---

# Production Story

Your deployment is complete.

The application is running.

Nginx is configured.

The domain points to your server.

You proudly open the website.

```
http://api.company.com
```

The application loads perfectly.

A few minutes later, your QA engineer reports an issue.

> "Chrome says the website is Not Secure."

You check the browser.

Next to your domain, you see:

```
⚠ Not Secure
```

You try logging in.

The username and password work.

But then your Team Lead asks an important question.

> "If someone is sitting in the same coffee shop using the same Wi-Fi, can they see the user's password?"

You pause.

The answer is:

**Yes.**

Without encryption, anyone intercepting the traffic can potentially read it.

That is why every production website today uses **HTTPS**.

---

# Introduction

Our architecture currently looks like this.

```mermaid
flowchart LR

Users

--> DNS

--> Nginx

--> PM2

--> Node.js

--> PostgreSQL
```

Everything works.

But communication happens over:

```
HTTP
```

HTTP sends data as plain text.

Passwords.

JWT Tokens.

Cookies.

Personal information.

Everything travels without encryption.

We need:

```
HTTPS
```

---

# HTTP vs HTTPS

HTTP

```
Browser

↓

Plain Text

↓

Server
```

HTTPS

```
Browser

↓

Encrypted Data

↓

Server
```

The application doesn't change.

Only the transport layer becomes secure.

---

# Real World Analogy

Imagine sending a postcard.

```
Hello

My Password is 123456
```

Anyone handling the postcard can read it.

HTTP works similarly.

Now imagine placing that message inside a locked envelope.

Only the intended recipient can open it.

That is HTTPS.

---

# What is SSL?

SSL stands for:

> **Secure Sockets Layer**

Today,

the actual protocol used is:

> **TLS (Transport Layer Security)**

However,

people still commonly say:

- SSL Certificate
- SSL Installation
- SSL Renewal

Even though modern websites actually use TLS.

---

# What is TLS?

TLS encrypts communication between:

```
Browser

↓

Server
```

Its goals are:

- Encryption
- Authentication
- Data Integrity

Together,

these ensure secure communication.

---

# Three Problems HTTPS Solves

## 1. Confidentiality

Without HTTPS

```
Password

↓

Visible
```

With HTTPS

```
Password

↓

Encrypted
```

---

## 2. Authentication

How does the browser know it's really talking to:

```
google.com
```

and not an attacker?

SSL Certificates prove the server's identity.

---

## 3. Integrity

Suppose someone intercepts the response.

Original

```
₹500
```

Attacker changes it to

```
₹5000
```

TLS detects tampering.

The browser rejects the response.

---

# How HTTPS Works

At a high level.

```mermaid
sequenceDiagram

participant Browser

participant Server

Browser->>Server: HTTPS Request

Server-->>Browser: SSL Certificate

Browser->>Browser: Verify Certificate

Browser->>Server: Create Secure Session

Server-->>Browser: Encrypted Responses
```

After the secure session is established,

all communication is encrypted.

---

# What is an SSL Certificate?

Think of it as a digital identity card.

It contains:

- Domain Name
- Public Key
- Expiration Date
- Certificate Authority
- Digital Signature

Browsers trust certificates signed by trusted Certificate Authorities.

---

# Certificate Authority (CA)

A Certificate Authority verifies ownership of a domain and issues certificates.

Popular CAs include:

- Let's Encrypt
- DigiCert
- GlobalSign
- Sectigo

Browsers trust these authorities.

---

# Why Browsers Trust SSL Certificates

```mermaid
flowchart LR

Website

--> Certificate

Certificate

--> Certificate Authority

Certificate Authority

--> Browser Trust Store

Browser Trust Store

--> Browser
```

If the certificate is signed by a trusted CA,

the browser displays the padlock icon.

---

# Self-Signed Certificates

Anyone can generate a certificate.

Example.

```bash
openssl req -x509
```

However,

the browser doesn't trust it.

Result.

```
Your connection is not private.
```

Useful for:

- Local development
- Internal testing

Not suitable for public production websites.

---

# Let's Encrypt

Before 2015,

SSL certificates were often expensive.

Today,

Let's Encrypt provides free trusted certificates.

Benefits:

- Free
- Trusted by browsers
- Automated renewal
- Widely supported

This has made HTTPS the standard across the web.

---

# What is Certbot?

Certbot is a tool that automates:

- Certificate generation
- Installation
- Renewal

Instead of manually configuring certificates,

we use:

```bash
certbot
```

---

# Installing Certbot (Ubuntu)

```bash
sudo apt update

sudo apt install certbot python3-certbot-nginx
```

---

# Requesting a Certificate

Example.

```bash
sudo certbot --nginx
```

Certbot asks:

- Which domain?
- Email address?
- Redirect HTTP to HTTPS?

Choose:

```
Yes
```

Certbot automatically updates your Nginx configuration.

---

# Before Certbot

```mermaid
flowchart LR

Browser

--> HTTP

--> Nginx

--> Node.js
```

---

# After Certbot

```mermaid
flowchart LR

Browser

--> HTTPS

--> Nginx

--> PM2

--> Node.js
```

The application remains unchanged.

Only communication becomes secure.

---

# Automatic HTTP to HTTPS Redirect

Good production websites never allow:

```
http://
```

Instead,

Nginx redirects.

```
HTTP

↓

301 Redirect

↓

HTTPS
```

Users automatically land on the secure version.

---

# Certificate Renewal

Let's Encrypt certificates expire every:

```
90 Days
```

This sounds scary.

But Certbot automatically renews them.

Test renewal.

```bash
sudo certbot renew --dry-run
```

Production servers usually configure scheduled renewal jobs automatically.

---

# Where Are Certificates Stored?

Common location.

```
/etc/letsencrypt/
```

Contains:

- Certificates
- Private Keys
- Renewal Configuration

Never modify these files manually unless you understand the implications.

---

# HTTPS Request Flow

```mermaid
sequenceDiagram

participant User

participant Browser

participant Nginx

participant Node

User->>Browser: Open https://example.com

Browser->>Nginx: HTTPS Request

Nginx-->>Browser: SSL Certificate

Browser->>Browser: Verify Certificate

Browser->>Nginx: Encrypted Request

Nginx->>Node: Forward Request

Node-->>Nginx: Response

Nginx-->>Browser: Encrypted Response
```

---

# Does Node.js Need SSL?

Usually,

No.

Nginx handles HTTPS.

Communication inside the server often remains:

```
Nginx

↓

HTTP

↓

Node.js
```

This is called:

> **SSL Termination**

Node.js focuses on business logic.

Nginx manages encryption.

---

# Common Browser Errors

## Not Secure

Possible causes:

- No certificate
- HTTP only

---

## NET::ERR_CERT_DATE_INVALID

The certificate has expired.

Renew it.

---

## NET::ERR_CERT_COMMON_NAME_INVALID

The certificate doesn't match the requested domain.

---

## Mixed Content

Example.

Website:

```
https://example.com
```

Image:

```
http://example.com/image.png
```

Browsers block insecure resources on secure pages.

---

# Common Production Mistakes

## Forgetting DNS

Certbot cannot verify a domain that doesn't point to your server.

Always configure DNS first.

---

## Installing SSL Before Nginx

Certbot expects a working web server.

Configure Nginx before requesting certificates.

---

## Forgetting Renewal

Expired certificates make browsers display security warnings.

Monitor renewal jobs.

---

## Using Self-Signed Certificates in Production

Users lose trust immediately.

Always use certificates issued by a trusted CA.

---

# How Senior Engineers Debug SSL Issues

Checklist.

- Does DNS point to the correct server?
- Is Port 443 open?
- Is Nginx running?
- Is the certificate valid?
- Has the certificate expired?
- Does the certificate match the domain?
- Does Certbot renewal succeed?
- Are there Mixed Content warnings?

Always isolate the problem layer by layer.

---

# Common Misconceptions

## "HTTPS Makes My Website Faster"

Encryption itself doesn't.

However,

modern browsers often enable HTTP/2 and other optimizations over HTTPS,

which can improve performance.

---

## "SSL and TLS Are Different Things"

Technically,

modern websites use TLS.

The term "SSL" remains common for historical reasons.

---

## "HTTPS Protects My Database"

No.

HTTPS protects communication between the browser and the server.

Database security is a separate concern.

---

# Interview Questions

1. What is HTTPS?
2. Difference between HTTP and HTTPS?
3. What is TLS?
4. What is an SSL Certificate?
5. What is a Certificate Authority?
6. Why is Let's Encrypt popular?
7. What is Certbot?
8. What is SSL Termination?
9. Why are certificates renewed?
10. What causes Mixed Content warnings?

---

# Hands-on Lab

1. Configure Nginx for your Express application.

2. Point your domain to the server.

3. Install Certbot.

```bash
sudo apt install certbot python3-certbot-nginx
```

4. Generate a certificate.

```bash
sudo certbot --nginx
```

5. Enable automatic HTTP to HTTPS redirection.

6. Verify:

```
https://YOUR_DOMAIN
```

7. Test renewal.

```bash
sudo certbot renew --dry-run
```

8. Open Developer Tools.

Verify that every resource loads over HTTPS without Mixed Content warnings.

---

# Summary

In this section, we learned:

- HTTP sends data in plain text.
- HTTPS encrypts communication using TLS.
- SSL Certificates authenticate servers and establish secure communication.
- Certificate Authorities issue trusted certificates.
- Let's Encrypt provides free SSL certificates.
- Certbot automates certificate installation and renewal.
- Nginx commonly performs SSL Termination before forwarding requests to Node.js.
- HTTPS is a mandatory requirement for modern production applications.

Our deployment architecture is now fully secured:

```mermaid
flowchart LR

Users

--> HTTPS

--> Nginx

--> PM2

--> Node.js

--> PostgreSQL
```

Our application is now:

- Running continuously.
- Protected with HTTPS.
- Accessible through a reverse proxy.
- Ready for production traffic.

But one important question still remains.

How does the browser know that:

```text
api.company.com
```

should connect to **your server**?

How does a domain map to an IP address?

What are **A Records**, **AAAA Records**, **CNAME**, **MX Records**, **TXT Records**, **NS Records**, **TTL**, and **DNS Propagation**?

In the next section, we'll explore **DNS and Domain Mapping**, the technology that connects human-readable domain names to servers across the Internet.