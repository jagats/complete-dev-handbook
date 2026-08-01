# Section 15: SSH (Secure Shell)
## How Backend Engineers Access Production Servers

> **"A production server may be thousands of kilometers away, but with SSH it feels like you're sitting in front of it."**

---

# Production Story

It's Friday.

5:45 PM.

Your Team Lead messages you.

> "The production API is down."

He sends you the server details.

```text
Host: 18.203.145.21

Username: ubuntu
```

He also sends a file.

```
production.pem
```

He says:

> "SSH into the server, check the logs, restart the application."

You open the terminal.

You type:

```bash
ssh ubuntu@18.203.145.21
```

A few seconds later:

```text
Permission denied (publickey)
```

You try again.

Same error.

The server is online.

The application is running.

But you cannot even enter the server.

Why?

Because production servers don't allow just anyone to log in.

Before a server gives you access,

it must verify your identity.

That's exactly what SSH is designed for.

---

# Introduction

In the previous chapter we learned Linux.

But everything happened on your own computer.

Now imagine your application is deployed on AWS.

```mermaid
flowchart LR

Laptop

--> Internet

--> AWS Server
```

The server is running in another city or even another country.

How do you control it?

Do you install TeamViewer?

Remote Desktop?

AnyDesk?

No.

Backend engineers use:

> **SSH (Secure Shell)**

SSH provides secure command-line access to remote servers.

---

# What is SSH?

SSH stands for:

> **Secure Shell**

It is a secure protocol that allows you to:

- Connect to remote servers
- Execute commands
- Transfer files
- Restart applications
- View logs
- Manage deployments

All communication is encrypted.

---

# Real World Analogy

Imagine a highly secure office building.

You cannot simply walk inside.

First,

security checks your identity.

Only after verification do they unlock the door.

```
Employee

↓

Security Check

↓

Office
```

SSH works exactly the same way.

```
Developer

↓

Authentication

↓

Linux Server
```

---

# Why Was SSH Invented?

Before SSH,

administrators used protocols like:

- Telnet

Telnet sent usernames and passwords as plain text.

Anyone on the network could intercept them.

SSH replaced Telnet by encrypting all communication.

Today,

SSH is the industry standard.

---

# How SSH Works

At a high level,

the process looks like this.

```mermaid
sequenceDiagram

participant Developer

participant Server

Developer->>Server: Connection Request

Server-->>Developer: Identity Challenge

Developer->>Server: Authentication

Server-->>Developer: Access Granted

Note over Developer,Server: Secure Encrypted Session
```

Once authentication succeeds,

you receive a remote Linux shell.

---

# Connecting to a Server

The simplest SSH command is:

```bash
ssh username@server-ip
```

Example:

```bash
ssh ubuntu@18.203.145.21
```

Meaning:

```
Username

↓

ubuntu
```

```
Server

↓

18.203.145.21
```

---

# First Connection

The first time you connect,

SSH asks:

```text
Are you sure you want to continue connecting?
```

Example:

```text
The authenticity of host can't be established.

Are you sure you want to continue connecting (yes/no)?
```

Answer:

```text
yes
```

The server's fingerprint is stored locally.

Future connections skip this step unless the server changes.

---

# Password Authentication

One authentication method is:

Password Login.

```text
Username

↓

Password

↓

Server
```

Although simple,

this is rarely recommended for production.

---

# Why Passwords Are Discouraged

Problems:

- Weak passwords
- Brute-force attacks
- Password sharing
- Password reuse

Modern production servers usually disable password login entirely.

Instead,

they use SSH Keys.

---

# SSH Key Authentication

Instead of passwords,

SSH uses a pair of cryptographic keys.

```mermaid
flowchart LR

A[Private Key]

--> B[Authentication]

C[Public Key]

--> D[Server]
```

The public key lives on the server.

The private key remains on your computer.

The private key should **never** be shared.

---

# Public Key vs Private Key

Think of it like this.

Public Key

```
Can be shared.
```

Private Key

```
Must remain secret.
```

Only someone possessing the private key can authenticate successfully.

---

# Generating SSH Keys

Generate a new key pair:

```bash
ssh-keygen
```

Typical output:

```
~/.ssh/id_rsa

~/.ssh/id_rsa.pub
```

or on modern systems:

```
id_ed25519

id_ed25519.pub
```

---

# Understanding the Files

Private Key

```
id_ed25519
```

Never upload this anywhere.

Never commit it to Git.

Public Key

```
id_ed25519.pub
```

This is copied to the server.

---

# AWS EC2 Example

When launching an EC2 instance,

AWS asks you to create or select a Key Pair.

Example:

```
production.pem
```

AWS installs the corresponding public key on the server.

You download the private key.

Later,

you connect using:

```bash
ssh -i production.pem ubuntu@18.203.145.21
```

---

# File Permissions

SSH refuses to use insecure private keys.

Correct permissions:

```bash
chmod 400 production.pem
```

Without this,

you'll often see:

```text
Permissions are too open.
```

---

# Complete SSH Authentication Flow

```mermaid
sequenceDiagram

participant Laptop

participant Server

Laptop->>Server: Connect

Server-->>Laptop: Send Challenge

Laptop->>Laptop: Sign Challenge Using Private Key

Laptop->>Server: Signed Response

Server->>Server: Verify Using Public Key

Server-->>Laptop: Access Granted
```

Notice something important.

The private key never leaves your computer.

---

# Common SSH Commands

Connect

```bash
ssh ubuntu@18.203.145.21
```

Connect using a key

```bash
ssh -i production.pem ubuntu@18.203.145.21
```

Specify a custom port

```bash
ssh -p 2222 ubuntu@18.203.145.21
```

Exit

```bash
exit
```

---

# Copying Files to a Server

Use `scp`.

Upload a file:

```bash
scp app.js ubuntu@18.203.145.21:/home/ubuntu/
```

Using a key:

```bash
scp -i production.pem app.js ubuntu@18.203.145.21:/home/ubuntu/
```

---

# Copying Entire Directories

```bash
scp -r project ubuntu@18.203.145.21:/var/www/
```

---

# SSH Configuration File

Instead of typing long commands repeatedly,

create:

```text
~/.ssh/config
```

Example:

```text
Host production

HostName 18.203.145.21

User ubuntu

IdentityFile ~/.ssh/production.pem
```

Now connect using:

```bash
ssh production
```

This is common in professional teams.

---

# SSH Agent

If you manage multiple servers,

typing passphrases repeatedly becomes annoying.

SSH Agent securely stores decrypted keys during your session.

Start it:

```bash
eval "$(ssh-agent -s)"
```

Add your key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Now SSH uses the key automatically.

---

# Production Example

Typical deployment workflow:

```mermaid
flowchart LR

Developer

--> SSH

--> Linux Server

--> Git Pull

--> npm install

--> npm run build

--> PM2 Restart

--> Nginx

--> Users
```

SSH is the gateway to every deployment.

---

# Security Best Practices

Never:

- Share private keys.
- Commit `.pem` files to Git.
- Email private keys.
- Store private keys in public cloud storage.

Always:

- Use strong passphrases.
- Restrict file permissions.
- Rotate compromised keys.
- Remove unused public keys from servers.

---

# Common SSH Errors

## Permission denied (publickey)

Usually means:

- Wrong key
- Wrong username
- Public key missing
- Incorrect file permissions

---

## Connection timed out

Possible causes:

- Server offline
- Security Group blocking Port 22
- Firewall issue
- Incorrect IP

---

## Host key verification failed

Usually occurs when the server has changed.

The stored fingerprint no longer matches.

---

# How Senior Engineers Debug SSH Issues

Instead of guessing,

they verify step by step.

Checklist:

- Is the server running?
- Is Port 22 open?
- Is the IP correct?
- Is the username correct?
- Are key permissions correct?
- Does the server contain the public key?
- Is SSH service running?

Systematic troubleshooting saves time.

---

# Common Misconceptions

## "SSH Is Only for Linux"

SSH is available on Windows, macOS, and Linux.

Windows now includes OpenSSH by default.

---

## "SSH Is Just Remote Terminal"

SSH also supports:

- File transfer
- Port forwarding
- Remote command execution
- Git authentication
- Tunneling

---

## "The .pem File Lives on the Server"

No.

The `.pem` file is your private key.

It stays on your local machine.

The server stores only the corresponding public key.

---

# Interview Questions

1. What is SSH?
2. Why is SSH more secure than Telnet?
3. What is the difference between a public key and a private key?
4. Why do production servers disable password login?
5. What does `ssh-keygen` do?
6. What is a `.pem` file?
7. Why is `chmod 400` used for SSH keys?
8. What is the SSH Agent?
9. What is `scp` used for?
10. What causes the `Permission denied (publickey)` error?

---

# Hands-on Lab

1. Create a new SSH key pair.

```bash
ssh-keygen -t ed25519
```

2. View the public key.

```bash
cat ~/.ssh/id_ed25519.pub
```

3. Create an SSH config file.

4. Connect to a local virtual machine or cloud server using SSH.

5. Copy a file using `scp`.

6. Modify a file on the server.

7. Exit the session.

Repeat until you can connect and manage a server without referring to documentation.

---

# Summary

In this section, we learned:

- SSH is the standard protocol for securely accessing remote Linux servers.
- SSH encrypts all communication between your computer and the server.
- Production servers typically use SSH key authentication instead of passwords.
- Public keys are stored on the server, while private keys remain on your local machine.
- Commands like `ssh`, `scp`, `ssh-keygen`, and `ssh-add` are part of a backend engineer's daily toolkit.
- SSH is the foundation for deployments, maintenance, and production troubleshooting.

Our deployment workflow is beginning to take shape:

```mermaid
flowchart LR

Developer

--> SSH

--> Linux Server

--> Git Repository

--> Node.js

--> PM2

--> Nginx

--> Users
```

Now that we can securely access a production server, the next challenge is configuring the application itself.

Our code works locally because it uses values stored in `.env`.

How do we safely manage API keys, database credentials, JWT secrets, and production configuration without exposing sensitive information?

In the next section, we'll explore **Environment Variables**, one of the most important concepts in secure application deployment.