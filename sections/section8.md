# Section 8: Domain Names - Your Website's Identity on the Internet

---

# Introduction

Now that we understand DNS, let's answer another important question.

We know:

```text
google.com

↓

DNS

↓

IP Address

↓

Google Server
```

But...

Where did **google.com** come from?

Who created it?

Who owns it?

Can anyone use it?

Can two companies own the same domain?

How does a newly purchased domain become connected to your server?

These are the questions we'll answer in this section.

---

# What is a Domain Name?

A **Domain Name** is a human-readable name that uniquely identifies a website on the Internet.

Examples:

```text
google.com

github.com

amazon.com

microsoft.com

openai.com
```

Instead of remembering:

```text
142.250.xxx.xxx

104.18.xxx.xxx

13.232.xxx.xxx
```

humans remember:

```text
google.com
```

A domain exists purely for human convenience.

Computers still communicate using IP addresses.

---

# Real-World Analogy

Imagine opening Google Maps.

You search for:

```text
Taj Mahal
```

You don't search for:

```text
Latitude:
27.1751

Longitude:
78.0421
```

Both identify the same place.

One is easy for humans.

The other is easy for computers.

Similarly,

```text
Domain Name

↓

Human Friendly
```

```text
IP Address

↓

Computer Friendly
```

---

# Is a Domain a Website?

No.

This is one of the biggest misconceptions.

A domain is **not** a website.

Think of these separately.

```text
Domain

↓

Name
```

```text
Server

↓

Computer
```

```text
Application

↓

Website
```

Together they create a functioning website.

Example:

```text
mycompany.com

↓

AWS Server

↓

Node.js

↓

Website
```

---

# Is a Domain the Same as DNS?

Again,

No.

Many beginners confuse these terms.

A **Domain** is the name.

Example:

```text
example.com
```

DNS is the system that translates:

```text
example.com

↓

13.232.xxx.xxx
```

Without DNS,

The domain has no meaning.

Without the domain,

Humans must remember IP addresses.

They work together.

---

# Anatomy of a Domain Name

Consider:

```text
www.blog.example.com
```

Let's break it apart.

```text
www

↓

Subdomain
```

```text
blog

↓

Subdomain
```

```text
example

↓

Second-Level Domain
```

```text
.com

↓

Top-Level Domain (TLD)
```

Complete structure:

```text
www.blog.example.com

│

├────────────── TLD (.com)

├────────────── Second-Level Domain (example)

├────────────── Subdomain (blog)

└────────────── Subdomain (www)
```

---

# Top-Level Domain (TLD)

The ending of a domain is called a **Top-Level Domain**.

Examples:

```text
.com

.org

.net

.edu

.gov

.ai

.dev

.io

.in
```

Different TLDs often have different purposes, although many are now used broadly.

---

# Second-Level Domain

This is the unique name you purchase.

Example:

```text
google.com

^^^^^^

google
```

or

```text
amazon.com

^^^^^^

amazon
```

No two organizations can own the exact same domain under the same TLD.

Only one owner can register:

```text
google.com
```

---

# Subdomain

Subdomains help organize services.

Example:

```text
mail.google.com

docs.google.com

maps.google.com

drive.google.com
```

All belong to:

```text
google.com
```

The owner decides how many subdomains to create.

---

# Who Owns Domain Names?

You don't permanently own a domain.

You **register** it for a period of time.

Usually:

```text
1 Year

2 Years

5 Years

10 Years
```

As long as you renew it,

You keep the rights to use it.

If you stop renewing,

Someone else can eventually register it.

---

# Domain Registrars

A company authorized to sell domain names is called a **Domain Registrar**.

Popular registrars include:

- GoDaddy
- Namecheap
- Cloudflare Registrar
- Squarespace Domains

When you purchase:

```text
myawesomeapp.com
```

You're buying the registration rights from a registrar.

---

# Domain Registry vs Registrar

These terms are often confused.

## Registry

Maintains all domains under a TLD.

Example:

For:

```text
.com
```

The registry maintains every registered `.com` domain.

---

## Registrar

The company you buy the domain from.

Example:

```text
You

↓

Namecheap

↓

Registry

↓

Domain Reserved
```

Think of the registrar as the retailer and the registry as the central authority.

---

# What Happens When You Buy a Domain?

Let's say you purchase:

```text
myapp.com
```

Initially,

Nothing happens.

The domain exists.

But it doesn't point anywhere.

```text
myapp.com

↓

No Website
```

If someone visits it,

They'll usually see an error.

Why?

Because DNS hasn't been configured yet.

---

# Connecting a Domain to Your Server

Suppose you have:

AWS Server

```text
Public IP

13.232.125.18
```

You configure:

```text
A Record

↓

13.232.125.18
```

Now the flow becomes:

```text
User

↓

myapp.com

↓

DNS

↓

13.232.125.18

↓

AWS Server

↓

Node.js

↓

Website
```

Congratulations.

Your website is now accessible using your domain.

---

# Can One Server Host Multiple Domains?

Absolutely.

Example:

```text
Server

↓

Nginx

├── company1.com

├── company2.com

├── company3.com

└── api.company4.com
```

The same server can serve multiple websites.

Nginx decides which application should handle each domain.

We'll cover this later when discussing reverse proxies.

---

# Can One Domain Point to Multiple Servers?

Yes.

Large websites often distribute traffic across multiple servers.

```text
google.com

↓

Load Balancer

↓

Server 1

↓

Server 2

↓

Server 3

↓

Server 4
```

Users don't notice this.

The load balancer distributes requests automatically.

---

# Domain Expiration

Domains must be renewed.

If a domain expires:

```text
Website

↓

Unavailable
```

Eventually,

Another person may purchase it.

Many companies enable **auto-renewal** to prevent accidental expiration.

---

# Premium Domains

Some domain names are considered valuable.

Examples:

```text
cars.com

hotels.com

insurance.com
```

These domains can sell for millions of dollars because they are short, memorable, and highly searchable.

---

# Choosing a Good Domain

A good domain should be:

- Short
- Easy to remember
- Easy to pronounce
- Easy to spell
- Relevant to the brand
- Avoid unnecessary numbers and hyphens

Good:

```text
spotify.com

notion.so

vercel.com
```

Poor:

```text
best-online-shopping-website1234.com
```

---

# Common Misconceptions

## "Buying a Domain Means My Website Is Live"

Incorrect.

Buying a domain only reserves the name.

You still need:

- DNS
- Hosting
- SSL
- Application Deployment

---

## "The Domain Contains My Website"

No.

The domain only points to the server.

The website lives on the server.

---

## "Changing My Server Changes My Domain"

No.

The domain remains the same.

Only the DNS records need to be updated to point to the new server.

---

# Senior Developer Notes

In real-world deployments, changing infrastructure doesn't necessarily require changing your domain.

For example, you might migrate from:

```text
AWS

↓

Azure
```

The public IP changes.

You simply update the DNS A Record.

Users continue visiting:

```text
https://myapp.com
```

without noticing the infrastructure change.

This abstraction is one of the biggest advantages of using domains.

---

# Interview Questions

1. What is a domain name?
2. Why do we need domain names?
3. What is the difference between a domain and DNS?
4. What is a Top-Level Domain (TLD)?
5. What is a subdomain?
6. Can multiple domains point to one server?
7. Can one domain point to multiple servers?
8. What happens if a domain expires?
9. What is the role of a domain registrar?
10. What happens immediately after buying a domain?

---

# Practice Exercise

Visit any popular website and identify:

```text
https://blog.github.com
```

Find:

- Protocol
- Subdomain
- Second-Level Domain
- Top-Level Domain

Now do the same for:

- https://docs.aws.amazon.com
- https://mail.google.com
- https://developer.mozilla.org

Understanding domain structure will make DNS configuration much easier later.

---

# Summary

In this section, we learned:

- A domain is a human-readable name for a website.
- Domains are registered through registrars.
- A domain is different from DNS.
- A domain does not contain a website.
- DNS connects the domain to a server's IP address.
- Domains can have subdomains.
- Multiple domains can point to one server.
- One domain can point to multiple servers.
- Domains must be renewed to remain active.

At this point, we understand the journey from a user's perspective:

```text
User

↓

Types:

myapp.com

↓

DNS

↓

Server IP

↓

HTTP Request

↓

Server

↓

HTTP Response

↓

Website Loads
```

However, there's still one major problem.

When data travels across the Internet, anyone on the network could potentially read or modify it.

So how do websites securely transmit:

- Passwords
- Credit card information
- Banking details
- Authentication tokens
- Personal data

The answer lies in **HTTPS and SSL/TLS**, which we'll explore in the next section.