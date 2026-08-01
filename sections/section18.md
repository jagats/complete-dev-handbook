# Section 18: Nginx Configuration
## Connecting Your Domain to Your Node.js Application

> **"Your Node.js application listens on Port 3000. The Internet listens on Ports 80 and 443. Nginx is the bridge between them."**

---

# Production Story

Congratulations.

Your application is finally running.

```bash
pm2 list
```

Output:

```text
backend

status: online
```

Everything looks good.

You open your browser.

```
http://18.183.21.15:3000
```

The application works.

Your Team Lead walks over.

> "Great."

Then he asks,

> "Can you open it using our domain?"

```
https://api.company.com
```

You pause.

Your application is running on:

```
Port 3000
```

The browser is trying to connect on:

```
Port 443 (HTTPS)
```

How do those two connect?

How can multiple applications run on the same server?

How can one server host:

```
api.company.com

admin.company.com

company.com
```

all at once?

This is exactly why every production Node.js server uses **Nginx**.

---

# Where We Are

Our deployment pipeline now looks like this.

```mermaid
flowchart LR

Developer

--> Git

--> Linux

--> PM2

--> Node.js
```

The application is alive.

But users still connect directly to:

```
http://SERVER_IP:3000
```

That is **not** production.

Production users should never know your application's internal port.

Instead they should access:

```
https://example.com
```

---

# The Problem

Imagine your application.

```text
Express Server

↓

Port 3000
```

Can users simply visit

```
example.com:3000
```

Technically yes.

Professionally?

Never.

Reasons:

- Port exposed
- No HTTPS
- Difficult to manage
- Multiple apps impossible
- Poor security
- Poor scalability

We need something between users and Node.js.

---

# Final Production Architecture

```mermaid
flowchart LR

Browser

--> Nginx

--> PM2

--> Node.js

--> PostgreSQL
```

Notice something important.

Users never communicate with Node.js directly.

---

# Installing Nginx

Ubuntu

```bash
sudo apt update

sudo apt install nginx
```

Verify installation.

```bash
nginx -v
```

Example

```
nginx version: nginx/1.24
```

---

# Starting Nginx

```bash
sudo systemctl start nginx
```

Enable automatic startup.

```bash
sudo systemctl enable nginx
```

Check status.

```bash
sudo systemctl status nginx
```

---

# Understanding systemctl

Linux services are managed using:

```bash
systemctl
```

Common commands:

Start

```bash
sudo systemctl start nginx
```

Stop

```bash
sudo systemctl stop nginx
```

Restart

```bash
sudo systemctl restart nginx
```

Reload configuration

```bash
sudo systemctl reload nginx
```

Check status

```bash
sudo systemctl status nginx
```

---

# Default Nginx Website

After installation,

visit your server IP.

```
http://SERVER_IP
```

You should see

```
Welcome to nginx!
```

This confirms:

- Nginx is installed.
- Port 80 is open.
- Requests reach Nginx successfully.

---

# Understanding the Nginx Directory

Configuration files are stored in:

```
/etc/nginx
```

Common structure:

```text
/etc/nginx

├── nginx.conf

├── sites-available

├── sites-enabled

├── snippets

└── mime.types
```

---

# nginx.conf

Main configuration file.

Usually,

you don't modify it often.

It loads the rest of the configuration.

---

# sites-available

Contains configurations for every website.

Example

```text
company.com

api.company.com

admin.company.com
```

Think of it as a collection of available websites.

---

# sites-enabled

Only configurations inside this directory become active.

Most Linux distributions create symbolic links from:

```
sites-available

↓

sites-enabled
```

---

# Why Two Folders?

Suppose you have five websites.

```
Website A

Website B

Website C

Website D

Website E
```

You only want to enable:

```
A

B

C
```

Keep all configurations inside:

```
sites-available
```

Enable only required ones by linking them.

Very flexible.

---

# Creating Our First Configuration

Create a file.

```bash
sudo nano /etc/nginx/sites-available/backend
```

Paste:

```nginx
server {

    listen 80;

    server_name example.com www.example.com;

    location / {

        proxy_pass http://localhost:3000;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;

        proxy_set_header Connection "upgrade";

        proxy_set_header Host $host;

        proxy_cache_bypass $http_upgrade;

    }

}
```

This is your first Reverse Proxy.

---

# Understanding the Configuration

Let's understand every line.

---

## server

```nginx
server { }
```

Represents one website.

One domain.

One configuration.

---

## listen

```nginx
listen 80;
```

Accept HTTP traffic on Port 80.

Later,

HTTPS will use:

```nginx
listen 443 ssl;
```

---

## server_name

```nginx
server_name example.com;
```

When someone requests:

```
example.com
```

this configuration becomes active.

---

## location

```nginx
location /
```

Meaning:

Handle every request beginning with:

```
/
```

Examples:

```
/

/login

/products

/api
```

---

## proxy_pass

The most important directive.

```nginx
proxy_pass http://localhost:3000;
```

Meaning:

Forward every request to:

```
Node.js

↓

localhost

↓

Port 3000
```

---

# Complete Request Flow

```mermaid
sequenceDiagram

participant User

participant Browser

participant Nginx

participant PM2

participant Node

User->>Browser: example.com

Browser->>Nginx: Port 80

Nginx->>PM2: localhost:3000

PM2->>Node: Request

Node-->>PM2: Response

PM2-->>Nginx: Response

Nginx-->>Browser: Response
```

---

# Enable the Website

Create a symbolic link.

```bash
sudo ln -s \
/etc/nginx/sites-available/backend \
/etc/nginx/sites-enabled/
```

Now Nginx loads the configuration.

---

# Test Configuration

Never restart immediately.

Always test first.

```bash
sudo nginx -t
```

Expected output.

```text
syntax is ok

test is successful
```

If errors exist,

fix them before restarting.

---

# Reload Nginx

Apply configuration.

```bash
sudo systemctl reload nginx
```

Reload is preferred.

It updates configuration without stopping the server.

---

# Restart vs Reload

Restart

```bash
systemctl restart nginx
```

Stops.

Starts again.

Brief interruption possible.

---

Reload

```bash
systemctl reload nginx
```

Loads new configuration.

Existing connections remain active.

Production teams generally prefer **reload** after configuration changes.

---

# Serving Multiple Applications

Imagine one server.

Applications:

```
Backend API

↓

3000
```

```
Admin Panel

↓

3001
```

```
CMS

↓

3002
```

Nginx routes them.

```mermaid
flowchart LR

User

--> Nginx

Nginx

--> API:3000

Nginx

--> Admin:3001

Nginx

--> CMS:3002
```

---

# Example

```nginx
server {

    listen 80;

    server_name api.company.com;

    location / {

        proxy_pass http://localhost:3000;

    }

}
```

Second application.

```nginx
server {

    listen 80;

    server_name admin.company.com;

    location / {

        proxy_pass http://localhost:3001;

    }

}
```

Simple.

Scalable.

---

# Serving Static Files

Nginx can serve images directly.

```nginx
location /images {

    root /var/www/assets;

}
```

Requests never reach Node.js.

Performance improves significantly.

---

# Where Are Nginx Logs?

Access Log

```
/var/log/nginx/access.log
```

Error Log

```
/var/log/nginx/error.log
```

View live logs.

```bash
tail -f /var/log/nginx/error.log
```

---

# Common Error: 502 Bad Gateway

One of the most common production errors.

Architecture.

```mermaid
flowchart LR

Browser

--> Nginx

--> X[Node Down]
```

Nginx works.

Node doesn't.

Result.

```
502 Bad Gateway
```

---

# Debugging 502

Checklist.

Is PM2 running?

```bash
pm2 list
```

Can Node respond?

```bash
curl localhost:3000
```

Is proxy_pass correct?

```
localhost:3000
```

Check Nginx logs.

```bash
tail -f /var/log/nginx/error.log
```

---

# Common Error: 504 Gateway Timeout

Meaning:

Nginx reached Node.

Node never responded.

Possible causes:

- Infinite loop
- Database hanging
- External API delay
- Heavy processing

---

# Common Error: 404

Possible reasons.

- Wrong location block.
- Wrong server_name.
- Incorrect root path.
- Wrong domain.

---

# Common Production Mistakes

## Forgetting nginx -t

Always validate configuration before reloading.

---

## Wrong proxy_pass Port

Node runs on:

```
3001
```

Configuration points to:

```
3000
```

Result.

```
502
```

---

## Forgetting to Enable the Site

Configuration exists.

Symbolic link missing.

Nginx ignores it.

---

## Using Restart Instead of Reload

Unnecessary downtime during deployments.

---

# Senior Debugging Checklist

When the website doesn't open.

Check in this order.

1.

```bash
pm2 list
```

Application running?

---

2.

```bash
curl localhost:3000
```

Can Node respond?

---

3.

```bash
sudo nginx -t
```

Configuration valid?

---

4.

```bash
systemctl status nginx
```

Running?

---

5.

```bash
tail -f /var/log/nginx/error.log
```

Any errors?

---

6.

Open browser.

```
SERVER_IP
```

Does Nginx respond?

---

Senior engineers isolate one layer at a time.

Never debug everything simultaneously.

---

# Common Misconceptions

## "Nginx Replaces PM2"

No.

PM2 manages Node.js processes.

Nginx manages HTTP traffic.

Both are required.

---

## "Node.js Can Listen on Port 80"

It can.

But production systems usually let Nginx handle public traffic.

---

## "Every Request Reaches Node.js"

Not necessarily.

Static assets can be served directly by Nginx.

---

# Interview Questions

1. Why is Nginx used with Node.js?
2. What is `proxy_pass`?
3. Difference between `restart` and `reload`?
4. What is `server_name`?
5. Why use `nginx -t`?
6. What causes a 502 Bad Gateway?
7. What causes a 504 Gateway Timeout?
8. Difference between `sites-available` and `sites-enabled`?
9. Where are Nginx logs stored?
10. Why should users never connect directly to Port 3000?

---

# Hands-on Lab

Deploy a simple Express application.

Run it using PM2.

```bash
pm2 start server.js --name backend
```

Install Nginx.

Create a reverse proxy configuration.

Point:

```
localhost:3000
```

to

```
SERVER_IP
```

Verify:

```bash
curl localhost:3000
```

```bash
curl SERVER_IP
```

Both should return the same application.

Finally:

- Test configuration.
- Reload Nginx.
- Verify logs.
- Stop Node.
- Observe the `502 Bad Gateway`.
- Restart Node.
- Confirm the site works again.

---

# Summary

In this section, we learned:

- Nginx sits between users and your Node.js application.
- It receives traffic on Ports 80 and 443 and forwards requests to your application.
- Reverse Proxy hides internal application ports and improves security.
- Configuration files are stored under `/etc/nginx`.
- `sites-available` stores configurations, while `sites-enabled` activates them.
- `proxy_pass` connects Nginx to your Node.js application.
- `nginx -t` validates configuration before deployment.
- Logs and systematic debugging are essential for resolving production issues.

Our deployment architecture now resembles a real production environment:

```mermaid
flowchart LR

Users

--> Domain

--> Nginx

--> PM2

--> Node.js

--> PostgreSQL
```

But one major issue remains.

Users are still visiting:

```text
http://example.com
```

Modern browsers warn that the connection is **Not Secure**.

Sensitive information like passwords and tokens could be intercepted.

How do we enable the padlock icon?

How do we make our site available over:

```text
https://example.com
```

How are SSL certificates issued?

Who signs them?

What is Let's Encrypt?

How does certificate renewal work?

In the next section, we'll configure **SSL/TLS with Let's Encrypt and Certbot**, completing one of the final steps required for a secure, production-ready deployment.