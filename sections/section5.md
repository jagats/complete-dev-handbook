# Section 5: TCP & UDP - How Data Travels Across the Internet

---

# Introduction

So far, we've learned:

- The Internet is a network of computers.
- Every computer has an IP Address.
- Every application listens on a Port.

Now let's ask another important question.

Suppose your browser wants to send this request:

```http
GET /users HTTP/1.1
```

How does this data actually travel from your laptop to the server?

Who ensures:

- The data reaches the correct destination?
- The data isn't corrupted?
- Missing data is retransmitted?
- The packets arrive in the correct order?

The answer lies in two transport protocols:

- TCP (Transmission Control Protocol)
- UDP (User Datagram Protocol)

These protocols define **how data is transported** between two computers.

---

# A Simple Analogy

Imagine you need to send a 500-page book to your friend.

There are two courier companies.

## Courier A

- Confirms your package was picked up.
- Tracks every shipment.
- Confirms every box is delivered.
- Resends lost boxes.
- Delivers boxes in the correct order.

Very reliable.

But slightly slower.

This is TCP.

---

## Courier B

- Picks up the package.
- Ships it immediately.
- Doesn't track it.
- Doesn't confirm delivery.
- Doesn't resend lost packages.

Very fast.

But less reliable.

This is UDP.

---

# Why Do We Need Two Protocols?

Different applications have different priorities.

Sometimes we care about:

- Reliability
- Accuracy
- Correct order

Other times we care about:

- Speed
- Low latency

One protocol cannot efficiently optimize for both.

That's why both TCP and UDP exist.

---

# What is TCP?

TCP stands for:

> **Transmission Control Protocol**

It is a **connection-oriented** protocol.

Before sending data, TCP establishes a connection between the client and the server.

Only after the connection is established does data begin to flow.

TCP guarantees:

- Reliable delivery
- Correct order
- Error detection
- Retransmission of lost packets
- Duplicate packet handling

---

# TCP Communication

Imagine downloading a PDF.

```text
Client

↓

"Can I connect?"

↓

Server

↓

"Yes."

↓

Connection Established

↓

Packet 1

↓

Packet 2

↓

Packet 3

↓

Packet 4

↓

Download Complete

↓

Connection Closed
```

Notice that a connection exists throughout the communication.

---

# TCP Guarantees Delivery

Suppose four packets are sent.

```text
Packet 1 ✔

Packet 2 ✔

Packet 3 ✖

Packet 4 ✔
```

Packet 3 never reaches the server.

TCP detects this.

It automatically requests:

```text
Please resend Packet 3.
```

Only after Packet 3 arrives does communication continue.

This makes TCP extremely reliable.

---

# TCP Preserves Order

Suppose packets arrive like this:

```text
Packet 1

Packet 4

Packet 3

Packet 2
```

The receiving computer does **not** process them immediately.

Instead, TCP rearranges them:

```text
Packet 1

Packet 2

Packet 3

Packet 4
```

Applications receive the data in the correct order.

---

# What is UDP?

UDP stands for:

> **User Datagram Protocol**

Unlike TCP, UDP is **connectionless**.

It simply sends packets.

No handshake.

No acknowledgment.

No retransmission.

No guarantee of delivery.

No guarantee of order.

---

# UDP Communication

```text
Client

↓

Packet

↓

Packet

↓

Packet

↓

Packet

↓

Done
```

Simple.

Fast.

Lightweight.

---

# What Happens If a Packet Is Lost?

Suppose five packets are sent.

```text
1 ✔

2 ✔

3 ✖

4 ✔

5 ✔
```

UDP simply ignores the loss.

It does not resend Packet 3.

The application must decide whether that matters.

---

# TCP vs UDP

| Feature | TCP | UDP |
|----------|-----|-----|
| Connection | Yes | No |
| Reliable | Yes | No |
| Packet Ordering | Yes | No |
| Error Recovery | Yes | No |
| Speed | Slower | Faster |
| Overhead | Higher | Lower |

---

# Real-Life Examples

## TCP

Used when data **must** arrive correctly.

Examples:

- Web Browsing
- REST APIs
- GraphQL APIs
- File Downloads
- Online Banking
- Email
- Database Connections
- Git Clone
- SSH

Losing even one packet could corrupt the data.

---

## UDP

Used when speed matters more than perfection.

Examples:

- Video Calls
- Voice Calls
- Online Gaming
- Live Streaming
- DNS Queries
- IoT Devices

If one frame of a video call is lost, it's better to continue than to pause and resend it.

---

# Why Does Netflix Use UDP for Streaming?

Imagine watching a live football match.

If one video frame is lost...

Would you rather:

Option A:

Pause the video for two seconds while waiting for the missing frame.

Or

Option B:

Skip that single frame and continue playing.

Almost everyone prefers Option B.

This is why real-time applications often use UDP.

---

# Why Does Banking Use TCP?

Imagine transferring ₹50,000.

The transaction packet is lost.

Should the application simply ignore it?

Absolutely not.

The system must guarantee delivery.

Banking systems use TCP because reliability is more important than speed.

---

# What Does Your Browser Use?

When you visit:

```text
https://google.com
```

Your browser uses:

```text
HTTP

↓

TCP

↓

IP

↓

Internet
```

HTTP depends on TCP because websites require reliable communication.

Every HTML file...

Every CSS file...

Every JavaScript file...

Every API response...

must arrive correctly.

---

# The Layered View

Think of networking as multiple layers.

```text
Browser

↓

HTTP

↓

TCP

↓

IP

↓

Physical Network

↓

Server
```

Each layer has a specific responsibility.

| Layer | Responsibility |
|--------|----------------|
| HTTP | Defines how web requests and responses look |
| TCP | Ensures reliable transport |
| IP | Finds the destination computer |
| Physical Network | Moves bits across cables, fiber, Wi-Fi, or radio |

We'll build this model throughout the handbook.

---

# TCP Handshake (Preview)

Before TCP sends any data, it performs a process called the **Three-Way Handshake**.

```text
Client

↓

SYN

↓

Server

↓

SYN + ACK

↓

Client

↓

ACK

↓

Connection Established
```

This process ensures both sides are ready to communicate.

We'll explore this in detail later.

---

# Why Developers Should Care

Many production issues involve TCP.

Examples:

- Connection timeout
- Database connection refused
- Socket closed unexpectedly
- TCP reset
- Slow network latency

Understanding TCP helps you troubleshoot these issues instead of guessing.

---

# Common Misconceptions

## "TCP Is Always Better"

No.

TCP is better when reliability matters.

UDP is better when speed matters.

The choice depends on the application.

---

## "UDP Is Broken"

Not at all.

UDP intentionally avoids reliability checks to achieve lower latency.

Many of today's most demanding applications rely on UDP.

---

## "HTTP Sends Data Directly"

Incorrect.

HTTP uses TCP.

TCP uses IP.

IP sends packets across the network.

---

# Senior Developer Notes

When debugging production systems, it's important to identify **where** the problem exists.

For example:

```text
Browser

↓

HTTP

↓

TCP

↓

IP

↓

Server
```

A failed request doesn't always mean your application has a bug.

The issue might be:

- DNS
- TCP timeout
- Firewall
- Packet loss
- Routing problem
- Reverse proxy
- SSL configuration

Strong engineers isolate the failing layer before investigating further.

---

# Interview Questions

1. What is TCP?
2. What is UDP?
3. What is the difference between TCP and UDP?
4. Why is TCP considered reliable?
5. Why doesn't UDP guarantee delivery?
6. Which protocol does HTTP use?
7. Why do video calls commonly use UDP?
8. Why do banking applications use TCP?
9. What is a TCP connection?
10. What is the TCP Three-Way Handshake?

---

# Practice Exercise

Think about the following applications and decide whether they are more likely to use TCP or UDP.

| Application | Your Answer |
|-------------|-------------|
| WhatsApp Text Message | ? |
| WhatsApp Voice Call | ? |
| Downloading a ZIP File | ? |
| Live IPL Streaming | ? |
| Git Clone | ? |
| Google Search | ? |
| Online Multiplayer Game | ? |
| SSH into a Server | ? |

After answering, research the actual protocols used and compare your reasoning.

---

# Summary

In this section, we learned:

- TCP and UDP are transport protocols.
- TCP is reliable, connection-oriented, and guarantees delivery.
- UDP is faster, connectionless, and prioritizes speed over reliability.
- Web browsing, APIs, and databases rely on TCP.
- Real-time communication like gaming and video streaming often uses UDP.
- Networking is built in layers, with each layer solving a specific problem.

At this point, we understand:

- How computers are identified (IP Address)
- How applications are identified (Port)
- How data is transported (TCP/UDP)

The next logical question is:

> **What exactly is inside the data being sent?**

In the next section, we'll explore **HTTP (Hypertext Transfer Protocol)**, the language that browsers and web servers use to communicate.