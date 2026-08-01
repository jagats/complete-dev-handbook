# Section 14: Linux for Backend Engineers
## The Operating System Behind Almost Every Production Server

> **"If you're deploying backend applications, Linux is not optional. It is the language of servers."**

---

# Production Story

It's your first week as a Backend Developer.

Your Team Lead sends you a message.

> "Jagat, can you deploy today's release to the production server?"

You confidently reply.

> "Sure."

A few minutes later, he sends you this:

```bash
ssh ubuntu@54.183.22.110
```

You connect.

The terminal opens.

```
ubuntu@ip-172-31-10-25:~$
```

No desktop.

No folders.

No mouse.

No VS Code.

Just a blinking cursor.

Your Team Lead says:

> "Navigate to the project."

You freeze.

Where is the project?

How do you open folders?

How do you edit files?

How do you restart the application?

How do you check logs?

How do you know whether the server is healthy?

At that moment you realize something important.

**Knowing Node.js isn't enough.**

To work with production servers, you must understand Linux.

---

# Introduction

Throughout this handbook, we've built a production architecture.

```mermaid
flowchart LR

Users

--> DNS

--> CDN

--> LoadBalancer

--> Nginx

--> Node.js

--> PostgreSQL
```

But where are all these services actually running?

Answer:

A Linux server.

Almost every cloud provider uses Linux.

Examples:

- AWS EC2
- Azure Virtual Machine
- Google Compute Engine
- DigitalOcean Droplets
- Linode
- Oracle Cloud
- Hetzner

Learning Linux means learning the operating system that powers the Internet.

---

# What is Linux?

Linux is an operating system.

Just like:

- Windows
- macOS

Linux manages:

- CPU
- Memory
- Storage
- Processes
- Network
- Users
- Permissions
- Files

Your application doesn't communicate directly with hardware.

It communicates with Linux.

---

# Why Do Companies Use Linux?

Imagine running thousands of servers.

Requirements:

- Stability
- Security
- Performance
- Low resource usage
- Remote management

Linux excels at all of these.

Advantages:

- Open Source
- Lightweight
- Highly Secure
- Extremely Stable
- Excellent Networking
- Powerful Command Line
- Ideal for Automation

This is why companies like:

- Google
- Amazon
- Netflix
- Meta
- Microsoft
- OpenAI

run a significant portion of their infrastructure on Linux.

---

# Linux Distributions

Linux itself is called the **Kernel**.

Different organizations package the kernel with software to create operating systems called **Distributions (Distros).**

Popular distributions:

| Distribution | Common Usage |
|--------------|--------------|
| Ubuntu | Development & Cloud |
| Debian | Stable Servers |
| CentOS Stream | Enterprise |
| Rocky Linux | Enterprise |
| AlmaLinux | Enterprise |
| Amazon Linux | AWS |
| Alpine Linux | Docker Containers |

As a Node.js developer,

you'll most commonly encounter:

- Ubuntu
- Debian
- Amazon Linux

---

# The Linux Filesystem

Unlike Windows,

Linux does not use drives like:

```
C:\

D:\
```

Everything begins from a single root directory.

```mermaid
flowchart TD

Root["/"]

Root --> Home["/home"]

Root --> RootUser["/root"]

Root --> Etc["/etc"]

Root --> Var["/var"]

Root --> Opt["/opt"]

Root --> Usr["/usr"]

Root --> Tmp["/tmp"]

Root --> Bin["/bin"]
```

Every file on the server exists somewhere under `/`.

---

# Important Directories

## /

The root of the filesystem.

Everything starts here.

---

## /home

Home directories for normal users.

Example

```
/home/jagat
```

---

## /root

Home directory of the root (administrator) user.

---

## /etc

Configuration files.

Examples:

```
Nginx

SSH

Cron

Environment Configuration
```

Many production changes happen here.

---

## /var

Variable data.

Contains:

- Logs
- Cache
- Temporary runtime data

Examples:

```
/var/log

/var/www

/var/lib
```

---

## /usr

Installed software.

Contains programs and libraries.

---

## /tmp

Temporary files.

Often cleaned automatically.

---

## /opt

Optional applications.

Many companies install custom software here.

---

# Absolute vs Relative Paths

Suppose you're currently here:

```
/home/jagat
```

Absolute Path

```
/home/jagat/projects/backend
```

Always starts from:

```
/
```

Relative Path

```
projects/backend
```

Starts from your current location.

Senior engineers usually use absolute paths when writing deployment scripts.

---

# Your First Linux Commands

## pwd

Print Working Directory

```bash
pwd
```

Example Output

```bash
/home/jagat
```

Shows your current location.

---

## ls

List Files

```bash
ls
```

Example

```bash
app

Downloads

Documents

Desktop
```

---

## ls -la

Shows hidden files and detailed information.

```bash
ls -la
```

Output includes:

- Permissions
- Owner
- Size
- Modified Date

You'll use this command constantly.

---

## cd

Change Directory

```bash
cd projects
```

Move into:

```
projects
```

---

Go back one directory

```bash
cd ..
```

---

Go to home directory

```bash
cd ~
```

---

Go to root directory

```bash
cd /
```

---

# Creating Files

```bash
touch app.js
```

Creates

```
app.js
```

---

# Creating Directories

```bash
mkdir backend
```

Creates

```
backend/
```

Create nested directories

```bash
mkdir -p project/src/controllers
```

---

# Removing Files

```bash
rm app.js
```

Deletes the file.

---

# Removing Directories

Empty directory

```bash
rmdir demo
```

Directory with contents

```bash
rm -r demo
```

Force delete

```bash
rm -rf demo
```

> **Warning:** `rm -rf` permanently deletes files. There is no Recycle Bin on Linux.

---

# Copy Files

```bash
cp file.txt backup.txt
```

Copy directories

```bash
cp -r project backup
```

---

# Move or Rename Files

Rename

```bash
mv app.js server.js
```

Move

```bash
mv server.js project/
```

---

# Viewing File Contents

Display file

```bash
cat package.json
```

Large file

```bash
less package.json
```

First 10 lines

```bash
head package.json
```

Last 10 lines

```bash
tail package.json
```

Watch live updates

```bash
tail -f app.log
```

This command is extremely useful when monitoring production logs.

---

# Finding Files

```bash
find . -name "*.js"
```

Searches for all JavaScript files.

---

# Searching Inside Files

```bash
grep "JWT_SECRET" .env
```

Searches for specific text.

---

# Understanding Hidden Files

Files beginning with:

```
.
```

are hidden.

Examples:

```
.env

.gitignore

.eslintrc

.prettierrc
```

Display them using:

```bash
ls -la
```

---

# Linux Permissions (Introduction)

Run:

```bash
ls -la
```

Example:

```text
-rwxr-xr--

owner group
```

We'll study permissions in depth later,

but for now understand that Linux controls:

- Who can read
- Who can write
- Who can execute

every file.

---

# Real Production Example

Suppose your Node.js application is deployed here.

```
/var/www/myapp
```

Typical structure:

```text
/var/www/myapp

├── package.json

├── node_modules

├── .env

├── dist

├── logs

└── uploads
```

When SSH'ing into the server,

this is often where you'll navigate first.

---

# How Senior Engineers Navigate Servers

They rarely click around.

Instead they think in terms of paths.

Typical workflow:

```bash
pwd

ls -la

cd /var/www/myapp

ls

cat package.json

tail -f logs/app.log
```

Fast.

Simple.

Efficient.

---

# Common Beginner Mistakes

## Running Commands in the Wrong Directory

Always verify:

```bash
pwd
```

before deleting or modifying files.

---

## Using rm -rf Carelessly

Never run destructive commands unless you're certain of the path.

One incorrect command can remove an entire application.

---

## Forgetting Hidden Files

Many configuration files begin with `.`

Always check:

```bash
ls -la
```

---

## Editing the Wrong Environment File

Many projects contain:

```
.env

.env.local

.env.production
```

Confirm which one is being used before making changes.

---

# Senior Debugging Tips

When someone says:

> "The deployment isn't working."

A senior engineer usually starts with:

```bash
pwd
```

Then:

```bash
ls -la
```

Then:

```bash
cat package.json
```

Then:

```bash
tail -f logs/app.log
```

Instead of guessing,

they gather evidence.

This systematic approach is one of the biggest differences between junior and senior engineers.

---

# Interview Questions

1. What is Linux?
2. Why is Linux commonly used for servers?
3. What is a Linux Distribution?
4. What is the root (`/`) directory?
5. Difference between absolute and relative paths?
6. What does `pwd` do?
7. Difference between `ls` and `ls -la`?
8. What does `tail -f` do?
9. Why are files beginning with `.` hidden?
10. Why is `rm -rf` considered dangerous?

---

# Hands-on Lab

Create the following project structure using only terminal commands.

```text
backend-project

├── src

│   ├── controllers

│   ├── routes

│   └── services

├── logs

├── uploads

├── package.json

└── .env
```

Then practice:

- Navigate between directories.
- Create files.
- Rename files.
- Copy directories.
- Search for files.
- View file contents.
- Delete the project safely.

Repeat until you can perform these tasks without referring to notes.

---

# Summary

In this section, we learned:

- Linux powers most production servers.
- Everything in Linux starts from the root (`/`) directory.
- Important directories include `/home`, `/etc`, `/var`, `/usr`, and `/tmp`.
- Backend engineers should be comfortable navigating entirely from the terminal.
- Commands like `pwd`, `ls`, `cd`, `cat`, `tail`, `find`, and `grep` form the foundation of server administration.
- Safe navigation and file management are essential before deploying applications.

Our next challenge is getting access to a remote Linux server.

Until now, we've worked on our own computer.

How do we securely connect to a server running thousands of kilometers away?

In the next section, we'll learn **SSH (Secure Shell)**, the standard way backend engineers access and manage production servers around the world.