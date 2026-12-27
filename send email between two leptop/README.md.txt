# Cisco Packet Tracer: Small Office Email Network

## Project Overview

This project demonstrates a small Local Area Network (LAN) built in Cisco Packet Tracer. The network includes:

- One switch
- Two laptops
- One email server

Both laptops connect to the switch and communicate through the centralized email server. SMTP is used for sending email, while POP3 is used for receiving email.

## Network Topology

![Network topology](network-topology.webp)

### Devices

| Device | Quantity |
|---|---:|
| Cisco switch | 1 |
| Laptop | 2 |
| Server | 1 |
| Ethernet cable | 3 |

## IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| Email server | `192.168.10.10` | `255.255.255.0` |
| Admin laptop | `192.168.10.11` | `255.255.255.0` |
| User laptop | `192.168.10.12` | `255.255.255.0` |
| Switch | Not required | — |

### Network Information

- Network address: `192.168.10.0/24`
- Default gateway: Not configured because this is an isolated LAN
- DNS server: `192.168.10.10`

## Email Server Configuration

Configure the server with the following settings:

- **Domain:** `mynetwork.com`
- **SMTP:** Enabled
- **POP3:** Enabled
- **DNS:** `192.168.10.10`

### Email Accounts

| User | Email Address | Username |
|---|---|---|
| Admin | `admin@mynetwork.com` | `admin` |
| User | `user@mynetwork.com` | `user` |

Create each account under **Services → Email** on the server and assign a username and password.

## Laptop Configuration

Use the server IP address, `192.168.10.10`, as both the incoming and outgoing mail server on each laptop.

### Admin Laptop

| Setting | Value |
|---|---|
| Email address | `admin@mynetwork.com` |
| Incoming mail server | `192.168.10.10` |
| Outgoing mail server | `192.168.10.10` |
| Username | `admin` |

### User Laptop

| Setting | Value |
|---|---|
| Email address | `user@mynetwork.com` |
| Incoming mail server | `192.168.10.10` |
| Outgoing mail server | `192.168.10.10` |
| Username | `user` |

## Testing the Network

### 1. Test Connectivity

Open the Command Prompt on a laptop and run:

```text
ping 192.168.10.10
ping 192.168.10.11
ping 192.168.10.12
```

Confirm that replies are received from the server and the other laptop.

### 2. Test Email Communication

1. On the Admin laptop, open the email application.
2. Compose an email addressed to `user@mynetwork.com`.
3. Send the email.
4. On the User laptop, open the inbox and verify that the email was received.
5. Repeat the test in the opposite direction.

## Troubleshooting

### Authentication Failure

**Problem:** The email server rejected an SMTP or POP3 login.

**Cause:** The server accounts were not saved correctly. One account was missing from the email server, so the user could not be authenticated.

**Solution:**

1. Open the Email Server.
2. Go to **Services → Email**.
3. Review the list of configured accounts.
4. Add any missing account.
5. Verify the username and password.
6. Repeat the email send-and-receive test.

After both accounts were added and saved correctly, authentication and email communication worked successfully.

## Project Outcome

The project successfully demonstrated:

- LAN construction in Cisco Packet Tracer
- Static IP address configuration
- Switch-based device connectivity
- SMTP and POP3 email service configuration
- Email account creation
- Two-way email communication
- Troubleshooting of an authentication error

## Skills Learned

- Computer networking fundamentals
- LAN configuration
- IP addressing and subnetting
- Cisco Packet Tracer
- Switch connectivity
- Email server configuration
- SMTP and POP3
- Network troubleshooting
- Authentication error resolution

## Project Files

| File | Description |
|---|---|
| `topology.pkt` | Cisco Packet Tracer project file |
| `network-topology.webp` | Network topology image |
| `README.md.txt` | Project documentation |

## Project Details

- **Tool:** Cisco Packet Tracer
- **Project type:** Computer networking, LAN, and email server
- **Author:** Musabbirhossain1
