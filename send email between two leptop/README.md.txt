# Cisco Packet Tracer – Small Office Network with Email Server

## 📌 Project Overview

This project demonstrates how to create a small Local Area Network (LAN) using Cisco Packet Tracer.

The network consists of one switch, two laptops, and one email server. Both laptops are connected through a switch and communicate with each other using a centralized email server.

The main objective of this project is to configure a basic network and enable email communication between two users using SMTP and POP3 services.

## 🖥️ Network Topology

![Network Topology](network-topology.webp)

### Devices Used

| Device | Quantity |
|---|---:|
| Cisco Switch | 1 |
| Laptop | 2 |
| Server | 1 |
| Ethernet Cables | 3 |

## 🌐 IP Addressing Configuration

The following IP addressing scheme was used for the network:

| Device | IP Address | Subnet Mask |
|---|---|---|
| Email Server | 192.168.10.10 | 255.255.255.0 |
| Admin Laptop | 192.168.10.11 | 255.255.255.0 |
| User Laptop | 192.168.10.12 | 255.255.255.0 |
| Switch | Not Required | - |

**Network Details:**
- Network Address: `192.168.10.0/24`
- Default Gateway: Not configured (isolated LAN)
- DNS Server: `192.168.10.10`

## ⚙️ Email Server Configuration

The server was configured to provide email services to both laptops.

### Email Services

- SMTP: Enabled
- POP3: Enabled
- Domain Name: `mynetwork.com`

### Email User Accounts

Two email accounts were created on the email server:

| User | Email Address |
|---|---|
| Admin | admin@mynetwork.com |
| User | user@mynetwork.com |

Each user was assigned a username and password on the server.

## 💻 Email Client Configuration

Both laptops were configured to communicate with the email server.

### Admin Laptop

- Email Address: `admin@mynetwork.com`
- Incoming Mail Server: `192.168.10.10`
- Outgoing Mail Server: `192.168.10.10`
- Username: `admin`

### User Laptop

- Email Address: `user@mynetwork.com`
- Incoming Mail Server: `192.168.10.10`
- Outgoing Mail Server: `192.168.10.10`
- Username: `user`

## 🧪 Network Testing

The following tests were performed to verify network connectivity and email communication.

1. Used the `ping` command to test connectivity between laptops and the email server.
2. Verified connectivity between both laptops.
3. Configured SMTP and POP3 services on the email server.
4. Sent an email from the Admin laptop to the User laptop.
5. Verified that the User laptop successfully received the email.
6. Tested email communication in the reverse direction.

### Ping Commands

```bash
ping 192.168.10.10
ping 192.168.10.11
ping 192.168.10.12
```

## 🐛 Problem Faced and Solution

### Problem: SMTP/POP3 Authentication Failure

During the configuration process, I encountered an authentication error when trying to send and receive emails between the two laptops.

The error indicated that SMTP or POP3 authentication had failed.

### Cause

While configuring the email server, I created two user accounts but accidentally saved only one user account. The second user account was not successfully added to the email server.

As a result, the email server could not authenticate the user whose account had not been saved.

### Solution

I identified the issue by checking the email server's user account list.

Then I:
1. Opened the Email Server.
2. Navigated to Services → EMAIL.
3. Checked the existing user accounts.
4. Added the missing user account correctly.
5. Verified the username and password.
6. Tested email communication again.

After adding the missing account, the authentication problem was resolved, and email communication worked successfully.

## 🎯 Project Outcome

Successfully created a small LAN using Cisco Packet Tracer.

- Connected two laptops and one email server through a switch.
- Configured static IP addresses.
- Enabled SMTP and POP3 email services.
- Created two email user accounts.
- Successfully established email communication between both laptops.
- Troubleshot and resolved an email authentication issue.

## 📚 Skills Learned

- Basic Computer Networking
- LAN Configuration
- IP Addressing and Subnetting
- Cisco Packet Tracer
- Switch Connectivity
- Email Server Configuration
- SMTP and POP3
- Network Troubleshooting
- Authentication Error Resolution

## 📁 Project Files

- `topology.pkt` – Cisco Packet Tracer project file.
- `network-topology.webp` – Network topology screenshot.
- `README.md` – Project documentation.

---

**Tools Used:** Cisco Packet Tracer

**Project Type:** Computer Networking / LAN / Email Server

**Author:** Musabbirhossain1