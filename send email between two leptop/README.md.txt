# Cisco Packet Tracer: Small Office Email Network

## Table of Contents

1. [Project Overview](#project-overview)
2. [Required Devices](#required-devices)
3. [Network Topology](#network-topology)
4. [Network Addressing](#network-addressing)
5. [Email Server Settings](#email-server-settings)
6. [Email User Accounts](#email-user-accounts)
7. [Admin Laptop Configuration](#admin-laptop-configuration)
8. [User Laptop Configuration](#user-laptop-configuration)
9. [Connectivity Testing](#connectivity-testing)
10. [Email Testing](#email-testing)
11. [Troubleshooting](#troubleshooting)
12. [Project Outcome](#project-outcome)
13. [Skills Learned](#skills-learned)
14. [Project Files](#project-files)
15. [Project Details](#project-details)

## Project Overview

This project demonstrates a small Local Area Network (LAN) created in Cisco Packet Tracer. It includes one switch, two laptops, and one email server.

Both laptops connect through the switch and communicate using the centralized email server:

- **SMTP** sends email.
- **POP3** receives email.

## Required Devices

| Device | Quantity |
|---|---:|
| Cisco switch | 1 |
| Laptop | 2 |
| Server | 1 |
| Ethernet cable | 3 |

## Network Topology

![Network topology](network-topology.webp)

The network has the following basic structure:

```text
Admin Laptop ─────┐
                  ├─── Switch ─── Email Server
User Laptop  ─────┘
```

## Network Addressing

### IP Address Table

| Device | IP Address | Subnet Mask |
|---|---|---|
| Email server | `192.168.10.10` | `255.255.255.0` |
| Admin laptop | `192.168.10.11` | `255.255.255.0` |
| User laptop | `192.168.10.12` | `255.255.255.0` |
| Switch | Not required | — |

### Network Information

| Setting | Value |
|---|---|
| Network address | `192.168.10.0/24` |
| Default gateway | Not configured; this is an isolated LAN |
| DNS server | `192.168.10.10` |

## Email Server Settings

Open the Email Server and configure the following settings under **Services → Email**:

| Setting | Value |
|---|---|
| Domain | `mynetwork.com` |
| SMTP | Enabled |
| POP3 | Enabled |
| DNS server | `192.168.10.10` |

## Email User Accounts

Create the following accounts on the email server:

| User | Email Address | Username |
|---|---|---|
| Admin | `admin@mynetwork.com` | `admin` |
| User | `user@mynetwork.com` | `user` |

Assign a password to each account and verify that both accounts are saved correctly before testing email communication.

## Admin Laptop Configuration

Open the Admin laptop and configure these email settings:

| Setting | Value |
|---|---|
| Email address | `admin@mynetwork.com` |
| Incoming mail server | `192.168.10.10` |
| Outgoing mail server | `192.168.10.10` |
| Username | `admin` |

Enter the password assigned to the Admin account.

## User Laptop Configuration

Open the User laptop and configure these email settings:

| Setting | Value |
|---|---|
| Email address | `user@mynetwork.com` |
| Incoming mail server | `192.168.10.10` |
| Outgoing mail server | `192.168.10.10` |
| Username | `user` |

Enter the password assigned to the User account.

## Connectivity Testing

Open the Command Prompt on a laptop and run:

```text
ping 192.168.10.10
ping 192.168.10.11
ping 192.168.10.12
```

Confirm that replies are received from the email server and both laptops.

## Email Testing

### Send an Email

1. Open the email application on the Admin laptop.
2. Compose an email addressed to `user@mynetwork.com`.
3. Send the email.
4. Open the User laptop inbox.
5. Verify that the email was received.

### Test in the Reverse Direction

1. Open the email application on the User laptop.
2. Compose an email addressed to `admin@mynetwork.com`.
3. Send the email.
4. Open the Admin laptop inbox.
5. Verify that the reply was received.

## Troubleshooting

### SMTP/POP3 Authentication Failure

#### Problem

The email server rejected an SMTP or POP3 login.

#### Cause

One or more email accounts were not saved correctly on the server. The server could not authenticate a user whose account was missing.

#### Solution

1. Open the Email Server.
2. Go to **Services → Email**.
3. Review the configured user accounts.
4. Add or recreate any missing account.
5. Verify the username and password.
6. Save the account.
7. Repeat the connectivity and email tests.

Email communication works successfully after both accounts are saved correctly.

## Project Outcome

The project successfully demonstrated:

- LAN construction in Cisco Packet Tracer
- Static IP address configuration
- Switch-based device connectivity
- SMTP and POP3 email service configuration
- Email account creation
- Email communication in both directions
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

| Detail | Value |
|---|---|
| Tool | Cisco Packet Tracer |
| Project type | Computer networking / LAN / Email server |
| Author | Musabbirhossain1 |
