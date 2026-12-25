
# Project 01: Basic Office LAN

## 1. Project Overview
This project demonstrates a basic Local Area
Network using Cisco Packet Tracer.

Two computers communicate through a Cisco
2960 Layer 2 switch.

## 2. Objectives
- Build a basic LAN.
- Configure static IPv4 addresses.
- Understand subnet masks.
- Configure switch access ports.
- Verify connectivity using ping.


## 3. Devices Used
- 2 x PC-PT
- 1 x Cisco 2960 Switch
- 2 x Copper Straight-Through cables

## 4. IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |
| SW1 | 192.168.1.2 | 255.255.255.0 |

Note: The switch management IP is optional.

## 5. Technologies
- IPv4
- Ethernet
- Layer 2 Switching
- Static IP Addressing

## 6. Switch Configuration
See switch-config.txt

## 7. Connectivity Testing
PC0 to PC1:
ping 192.168.1.11

PC1 to PC0:
ping 192.168.1.10

## 8. Results
Record actual ping results and switch
verification output here.

## 9. Lessons Learned
- How switches forward Ethernet frames.
- How static IP addressing works.
- How devices communicate within
  the same subnet.
