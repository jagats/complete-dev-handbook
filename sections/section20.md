# Section 20: DNS & Domain Mapping
## How Your Domain Finds Your Server

> **"Your server has an IP address. Humans remember names. DNS is the system that translates one into the other."**

---

# Production Story

You've completed almost everything.

Your Node.js application is running.

PM2 is managing the process.

Nginx is configured.

HTTPS is enabled.

Now your manager sends one final message.

> "The domain has been purchased."

```
mycompany.com
```

He asks you:

> "Can you point this domain to our AWS server?"

You open the browser.

```
https://mycompany.com
```

Result:

```
This site can't be reached.
```

But your server is running.

```
http://18.117.92.54
```

works perfectly.

So why doesn't the domain work?

Because buying a domain doesn't automatically tell the Internet where your server is.

Someone has to create that mapping.

That "someone" is DNS.

---

# Introduction

Right now your architecture looks like this.

```mermaid
flowchart LR

User

--> Internet

--> Server IP

--> Nginx

--> PM2

--> Node
```

People cannot remember:

```
18.117.92.54
```

Instead they remember:

```
google.com

amazon.com

github.com

openai.com
```

How does the browser convert a name into an IP address?

The answer is:

**DNS**

---

# What is DNS?

DNS stands for

> **Domain Name System**

It is often called

> **The Phone Book of the Internet**

Example

```
google.com

↓

142.250.xxx.xxx
```

```
github.com

↓

140.82.xxx.xxx
```

DNS translates

```
Domain Name

↓

IP Address
```

---

# Real World Analogy

Imagine you want to call someone.

You don't remember their phone number.

Instead,

you search their name in your phone.

```
Jagat

↓

+91 XXXXX XXXXX
```

Your phone performs the lookup.

DNS works exactly the same way.

```
example.com

↓

18.117.92.54
```

---

# Why DNS Exists

Computers communicate using IP addresses.

Humans communicate using names.

Without DNS,

every website would look like this.

```
https://172.217.167.46
```

Nobody wants that.

---

# What Happens When You Open a Website?

You type

```
https://example.com
```

The browser asks:

> "What is the IP address of example.com?"

DNS provides the answer.

Then the browser connects to that IP.

---

# Complete DNS Resolution Flow

```mermaid
sequenceDiagram

participant User

participant Browser

participant DNS Resolver

participant Root DNS

participant TLD Server

participant Authoritative DNS

participant Server

User->>Browser: example.com

Browser->>DNS Resolver: IP?

DNS Resolver->>Root DNS: Where is .com?

Root DNS-->>DNS Resolver: Ask .com

DNS Resolver->>TLD Server: Where is example.com?

TLD Server-->>DNS Resolver: Ask Authoritative DNS

DNS Resolver->>Authoritative DNS: IP?

Authoritative DNS-->>DNS Resolver: 18.117.92.54

DNS Resolver-->>Browser: 18.117.92.54

Browser->>Server: HTTPS Request
```

This entire process usually completes in milliseconds.

---

# Important DNS Components

There are four major players.

```
Browser
```

↓

```
Recursive Resolver
```

↓

```
Root Server
```

↓

```
Authoritative Name Server
```

Let's understand each.

---

# Recursive Resolver

Usually provided by

- ISP
- Google DNS
- Cloudflare DNS

Examples

```
8.8.8.8

1.1.1.1
```

Its job is simple.

Find the IP.

Return it to the browser.

---

# Root DNS Servers

There are only a small number of logical root server clusters worldwide.

They do not know every website.

Instead they answer:

> "Ask the .com server."

---

# TLD Server

TLD means

Top Level Domain.

Examples

```
.com

.org

.net

.in
```

The TLD server replies

> "The authoritative server for this domain is here."

---

# Authoritative Name Server

This server contains the actual DNS records.

Example

```
example.com

↓

18.117.92.54
```

This is where you edit your DNS configuration.

---

# Domain vs Hosting

Many beginners confuse these.

Domain

```
example.com
```

Hosting

```
AWS Server
```

Buying a domain does **not** include hosting.

Hosting a server does **not** include a domain.

They are separate services.

---

# Domain Registrar

A registrar sells domain names.

Examples

- GoDaddy
- Namecheap
- Google Domains (legacy)
- Porkbun

They manage ownership of the domain.

---

# DNS Provider

DNS can be managed by

- Cloudflare
- AWS Route 53
- GoDaddy
- Namecheap

Sometimes the registrar and DNS provider are the same.

Sometimes they are different.

---

# Domain Mapping

Domain Mapping simply means

```
example.com

↓

18.117.92.54
```

Once this mapping exists,

users no longer need to remember the server IP.

---

# DNS Records

DNS stores different kinds of information.

The most common record types are:

- A
- AAAA
- CNAME
- MX
- TXT
- NS
- CAA

Let's understand each one.

---

# A Record

Maps

```
Domain

↓

IPv4 Address
```

Example

```
example.com

↓

18.117.92.54
```

Configuration

```
Type: A

Host: @

Value: 18.117.92.54
```

This is the most common record for web applications.

---

# AAAA Record

Same as an A Record,

but for IPv6.

```
example.com

↓

2404:6800:....
```

---

# CNAME Record

Alias.

Example

```
www.example.com

↓

example.com
```

Instead of pointing to an IP,

it points to another hostname.

Configuration

```
Type: CNAME

Host: www

Value: example.com
```

---

# MX Record

Mail Exchange.

Used for email.

Example

```
example.com

↓

Google Workspace
```

Without MX records,

email will not work.

---

# TXT Record

Stores arbitrary text.

Often used for:

- Domain verification
- SPF
- DKIM
- DMARC
- Google Search Console
- SSL validation

---

# NS Record

Defines which Name Servers manage the domain.

Example

```
Cloudflare

↓

ns1.cloudflare.com

ns2.cloudflare.com
```

Changing NS records changes your DNS provider.

---

# CAA Record

Specifies which Certificate Authorities are allowed to issue SSL certificates.

Example

```
Let's Encrypt

DigiCert
```

Improves security.

---

# Common DNS Layout

```mermaid
flowchart TD

example.com

--> A

--> Server IP

www.example.com

--> CNAME

--> example.com

Mail

--> MX

--> Google Workspace
```

---

# What is TTL?

TTL stands for

> **Time To Live**

Example

```
300 Seconds
```

Meaning

Resolvers cache the DNS record for five minutes.

After that,

they request it again.

---

# DNS Propagation

Suppose you change

```
Old IP

↓

New IP
```

Does the entire world update instantly?

No.

Resolvers still have cached records.

This delay is called

> **DNS Propagation**

It can take anywhere from a few minutes to several hours depending on caching and TTL.

---

# Real Production Example

Suppose your AWS server has

```
18.117.92.54
```

DNS

```
A Record

↓

18.117.92.54
```

Browser

```
api.company.com

↓

18.117.92.54

↓

Nginx

↓

PM2

↓

Node
```

Everything is now connected.

---

# Checking DNS

View DNS records

```bash
dig example.com
```

Lookup

```bash
nslookup example.com
```

Simple connectivity

```bash
ping example.com
```

Remember:

`ping` checks network reachability, while `dig` and `nslookup` inspect DNS records.

---

# Common Production Mistakes

## Wrong IP

The A record points to an old server.

Result:

Website opens on the wrong machine or not at all.

---

## Forgetting www

Only

```
example.com
```

works.

```
www.example.com
```

fails.

Add a CNAME or another A record.

---

## DNS Cache

You updated DNS.

Your colleague sees the new website.

You still see the old one.

Reason:

Cached DNS records.

---

## Wrong Nameservers

The DNS records were updated,

but the domain is still using different Name Servers.

Always verify the active NS records.

---

# How Senior Engineers Debug DNS

Checklist

1.

```bash
dig example.com
```

Does it return the expected IP?

---

2.

```bash
nslookup example.com
```

Does another resolver return the same result?

---

3.

Verify the A Record.

---

4.

Verify the Name Servers.

---

5.

Wait for propagation if records were recently changed.

---

6.

Confirm the server responds directly by IP.

---

# Common Misconceptions

## "Buying a Domain Deploys My Website"

No.

A domain is only a name.

You still need:

- Hosting
- DNS
- Nginx
- SSL
- Application

---

## "DNS Changes Are Instant"

No.

Resolvers cache DNS records according to TTL.

Propagation takes time.

---

## "WWW Is Automatic"

No.

`example.com` and `www.example.com` are separate hostnames.

Configure both if needed.

---

# Interview Questions

1. What is DNS?
2. What is an A Record?
3. Difference between A and CNAME?
4. What is an MX Record?
5. What is TTL?
6. What is DNS Propagation?
7. Difference between a Domain Registrar and a DNS Provider?
8. What is an Authoritative Name Server?
9. Why are NS Records important?
10. How would you debug a DNS issue?

---

# Hands-on Lab

1. Purchase or use a test domain.

2. Create:

- A Record
- CNAME Record

3. Point the A Record to your AWS server.

4. Configure:

```
www

↓

example.com
```

using a CNAME.

5. Verify using:

```bash
dig example.com

nslookup example.com
```

6. Access your application.

```
https://example.com
```

7. Observe DNS propagation after changing the IP.

---

# Summary

In this section, we learned:

- DNS translates domain names into IP addresses.
- Browsers perform DNS resolution before connecting to a server.
- Domains, hosting, and DNS are separate services.
- A Records map domains to IPv4 addresses.
- CNAME records create aliases.
- MX records route email.
- TXT records are used for verification and security.
- NS records define the DNS provider.
- TTL controls DNS caching.
- DNS propagation explains why changes are not immediate.

Our complete production request flow now looks like this:

```mermaid
flowchart LR

User

--> DNS

--> Server_IP

--> HTTPS

--> Nginx

--> PM2

--> Node.js

--> PostgreSQL
```

At this point, your infrastructure is fully connected.

- The domain resolves correctly.
- HTTPS is enabled.
- Nginx receives requests.
- PM2 keeps the application alive.
- Node.js processes business logic.

But one problem still exists.

Every deployment still requires manually connecting to the server:

```bash
ssh production

git pull

npm install

npm run build

pm2 restart backend
```

This works, but it doesn't scale.

How do professional teams deploy safely, consistently, and with minimal manual effort?

In the next section, we'll build a complete **Git-based deployment workflow**, learning how production servers pull code, install dependencies, build applications, restart services, and handle rollbacks in a controlled manner.