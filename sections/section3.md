# Section 3: IP Address - The Identity of Every Device on the Internet

---

# Introduction

In the previous section, we learned that the Internet is a massive network of interconnected computers.

But a new question arises.

Imagine there are billions of devices connected to the Internet.

When your browser sends a request, how does it know **which computer** should receive it?

For example:

- How does your laptop know where Google's servers are?
- How does your phone know where WhatsApp servers are?
- How does your browser find ChatGPT?
- How does your API know where your backend server is?

The answer is simple.

Every device connected to the Internet has an address.

That address is called an **IP Address**.

Without IP addresses, the Internet simply cannot function.

---

# Real-World Analogy

Imagine you want to send a parcel to your friend.

The courier company needs an address.

For example:

```text
John Smith

221B Baker Street

London

United Kingdom
```

Without an address, the courier has no idea where to deliver the parcel.

The Internet works exactly the same way.

Instead of house addresses, computers use **IP Addresses**.

---

# What is an IP Address?

An **IP (Internet Protocol) Address** is a unique identifier assigned to a device connected to a network.

Think of it as the digital address of your device.

It tells other devices:

> "This is where I am. Send the data here."

Without an IP address:

- Websites cannot communicate.
- APIs cannot respond.
- Emails cannot be delivered.
- Video calls cannot connect.
- Online games cannot function.

Every request sent over the Internet eventually reaches an IP address.

---

# Example

Suppose your backend server is running on AWS.

It might have an IP address like:

```text
13.232.125.18
```

When your browser sends a request, it actually sends it to this IP address.

You type:

```text
https://mywebsite.com
```

But behind the scenes:

```text
mywebsite.com

↓

13.232.125.18

↓

Server
```

We'll learn later how this conversion happens using DNS.

---

# Why Can't We Just Use Domain Names?

Good question.

Humans prefer names.

Computers prefer numbers.

Which one is easier to remember?

```text
google.com
```

or

```text
142.250.193.78
```

Obviously:

```text
google.com
```

Humans use domain names.

Computers use IP addresses.

DNS acts as the translator between the two.

---

# IPv4 Address

The most common type of IP address is IPv4.

Example:

```text
192.168.1.10
```

Another example:

```text
172.217.160.78
```

An IPv4 address consists of four numbers separated by dots.

```text
192 . 168 . 1 . 10
```

Each section is called an **Octet**.

Each octet can have a value from:

```text
0

to

255
```

Why?

Because each octet contains **8 bits**.

```
2⁸ = 256

0–255
```

---

# Structure of IPv4

```text
192.168.1.10

│    │   │   │

│    │   │   └── Host

│    │   └────── Network

│    └────────── Network

└─────────────── Network
```

For now, don't worry about network bits and host bits.

We'll cover subnetting in later chapters.

---

# IPv6

The Internet has billions of devices.

Eventually, IPv4 addresses started running out.

To solve this problem, IPv6 was introduced.

Example:

```text
2405:201:1005:2045:3f8d:4e2a:bb8c:71d1
```

Compared to IPv4:

```text
192.168.1.10
```

IPv6 provides an almost unlimited number of addresses.

Today, both IPv4 and IPv6 are widely used.

---

# Public IP Address

A **Public IP Address** is visible on the Internet.

Anyone can send requests to it.

Example:

```text
Developer

↓

Internet

↓

13.232.125.18

↓

AWS Server
```

Your production server usually has a public IP.

This allows users around the world to access your application.

---

# Private IP Address

Devices inside your home or office network usually use **Private IP Addresses**.

Examples:

```text
192.168.x.x

10.x.x.x

172.16.x.x
```

Suppose you have:

```text
Laptop

192.168.1.10

Phone

192.168.1.11

TV

192.168.1.12
```

These addresses only work inside your local network.

Someone sitting in another country cannot directly access:

```text
192.168.1.10
```

because it is private.

---

# Example Home Network

```text
                Internet

                    │

            Public IP

            49.36.xx.xx

                    │

             Wi-Fi Router

        ┌────────┼────────┐

        │        │        │

Laptop  Phone    TV

192.168.1.2

192.168.1.3

192.168.1.4
```

Notice something interesting.

Your entire home network shares **one Public IP**.

Inside the network, every device has its own Private IP.

---

# Why Do We Need Both?

Imagine a company with 500 employees.

Giving every laptop a public IP would be expensive and unnecessary.

Instead:

```text
Internet

↓

Public IP

↓

Office Router

↓

500 Private IPs
```

This is more secure and more efficient.

---

# Static vs Dynamic IP

There are two kinds of IP assignments.

## Static IP

Never changes.

Example:

```text
13.232.125.18
```

Production servers often use static IPs.

Because DNS records point to these addresses.

Changing them frequently would break your website.

---

## Dynamic IP

Changes periodically.

Your home Internet connection usually receives a dynamic IP from your ISP.

Today:

```text
49.36.210.20
```

Tomorrow:

```text
49.36.212.91
```

This is completely normal.

---

# Can Two Devices Have the Same IP?

Inside the same network?

No.

Every device must have a unique IP.

Otherwise:

```text
Laptop

192.168.1.5

Phone

192.168.1.5
```

The router wouldn't know where to send packets.

This situation is called an **IP Conflict**.

---

# How Does a Browser Use an IP?

Suppose you open:

```text
https://google.com
```

The browser doesn't immediately contact Google.

First, it asks:

```text
"What is Google's IP address?"
```

DNS replies:

```text
142.250.xxx.xxx
```

Now the browser knows exactly where to send the request.

```text
Browser

↓

DNS

↓

Google IP

↓

Google Server

↓

Response
```

Notice that every request eventually reaches an IP address.

---

# Why Developers Should Care

As a developer, you'll frequently work with IP addresses.

Examples include:

SSH into a server:

```bash
ssh ubuntu@13.232.125.18
```

Connect to a database:

```text
Host:

18.205.xx.xx
```

Configure DNS:

```text
A Record

↓

13.232.125.18
```

Allow firewall access:

```text
Allow

203.122.xx.xx
```

Debug production servers:

```text
Ping

Traceroute

SSH
```

Understanding IP addresses is essential for deployment and infrastructure work.

---

# Common Misconceptions

### "A Domain Name and an IP Address are the Same"

No.

A domain name is human-readable.

An IP address is machine-readable.

Example:

```text
google.com

↓

142.250.xxx.xxx
```

---

### "Every Device Has a Public IP"

No.

Most devices have a private IP.

Only routers or Internet-facing servers typically have public IPs.

---

### "Changing My Wi-Fi Changes My Laptop's Private IP"

Not necessarily.

Your router usually assigns private IPs automatically.

Restarting the router or reconnecting may change them, but they often remain the same for some time.

---

# Senior Developer Notes

When a production application becomes unreachable, one of the first things experienced engineers verify is whether the server's IP address is correct and accessible.

Common checks include:

- Can the server be pinged?
- Does the domain point to the correct IP?
- Has the server's public IP changed?
- Is the firewall allowing incoming traffic?
- Is the application listening on the expected port?

Many "website is down" incidents are caused by networking or IP configuration issues rather than application bugs.

---

# Interview Questions

1. What is an IP address?
2. Why does every device need an IP address?
3. What is the difference between IPv4 and IPv6?
4. What is the difference between a public IP and a private IP?
5. What is a static IP?
6. What is a dynamic IP?
7. Can two devices have the same IP address?
8. Why do computers use IP addresses instead of domain names?

---

# Practice Exercise

Open your terminal and try the following commands.

Check your public IP:

```bash
curl ifconfig.me
```

Check your private IP:

**Windows**

```bash
ipconfig
```

**macOS / Linux**

```bash
ifconfig
```

or

```bash
ip addr
```

Observe the difference between your public and private IP addresses.

---

# Summary

In this section, we learned that:

- Every device on the Internet needs a unique address.
- That address is called an IP Address.
- Computers communicate using IP addresses, not domain names.
- Public IPs are accessible from the Internet.
- Private IPs are used within local networks.
- Servers typically use static public IPs.
- Home Internet connections usually receive dynamic public IPs.
- Every website you visit ultimately resolves to an IP address.

IP addresses answer the question:

> **"Where should this data be delivered?"**

In the next section, we'll answer another important question:

> **If an IP identifies a computer, how does the computer know which application should receive the request?**

The answer lies in **Ports**, the doorways through which applications communicate.