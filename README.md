# Firewall & Intrusion Detection Systems

**Fairleigh Dickinson University | CSCI 3345 – Firewall & IDS | Fall 2026**

## Overview

This repository documents three hands-on cybersecurity group projects focused on firewall configuration and administration, host and network intrusion detection, and network traffic analysis.

Throughout the semester, we designed and developed a network infrastructure using physical Cisco networking equipment and virtual machines to simulate a realistic enterprise environment. Each project built upon the previous one, expanding the infrastructure to incorporate additional security mechanisms, monitoring tools, and controlled cyberattack simulations.

## Project 1 – Firewall Configuration and Administration

### Objective

Design and configure a segmented network infrastructure using Cisco networking equipment and firewall security policies to protect network resources.

### Implementation

- Configured a Cisco Catalyst 2950 switch, Cisco 2611XM router, and Cisco ASA 5510 firewall.
- Implemented VLAN 10 for users and VLAN 99 for network administration.
- Configured 802.1Q trunking and router-on-a-stick for inter-VLAN routing.
- Established an inside network and a demilitarized zone (DMZ).
- Configured firewall access control lists (ACLs), security levels, and static routes.
- Incorporated an email server within the DMZ.
- Performed network connectivity testing and troubleshooting.
- Backed up networking device configurations using FTP.

### Network Infrastructure

![Project 1 Network Infrastructure](Project1.png)

## Project 2 – Host and Network Intrusion Detection Systems

### Objective

Expand the existing network infrastructure to incorporate host-based and network-based intrusion detection systems for identifying suspicious network activity and potential security threats.

### Implementation

- Expanded the existing infrastructure with a centralized Ubuntu security monitoring virtual machine.
- Configured switch port mirroring (SPAN) to monitor network traffic.
- Incorporated Snort as the Network Intrusion Detection System (NIDS).
- Designed host-based monitoring using OSSEC agents and OSSEC Manager.
- Incorporated Elasticsearch and Kibana into the security monitoring architecture for log analysis and visualization.
- Established remote administration and packet capture capabilities through SSH.
- Introduced a Kali Linux machine for controlled security testing.

### Network Infrastructure

![Project 2 and 3 Network Infrastructure](Project2%263.png)

### Security Monitoring Architecture

| Technology | Purpose |
|---|---|
| Snort | Network intrusion detection |
| OSSEC | Host-based intrusion detection |
| Elasticsearch | Security log indexing and searching |
| Kibana | Security event visualization |
| Wireshark | Network packet analysis |

## Project 3 – Network Traffic Analysis

### Objective

Analyze network traffic within the established infrastructure to identify suspicious activity, examine attack behavior, and understand how network monitoring can support cybersecurity investigations.

### Implementation

- Utilized the infrastructure developed in Projects 1 and 2.
- Conducted controlled security testing using Kali Linux.
- Captured network traffic through the dedicated SPAN monitoring interface.
- Utilized Wireshark and TCPdump for packet capture and analysis.
- Examined SMB traffic over TCP port 445 during brute-force testing.
- Analyzed packet headers, communication between hosts, and authentication-related network activity.
- Investigated potential indicators of malicious activity within captured network traffic.

## Network Addressing

| Network | Subnet | Purpose |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | User network |
| VLAN 99 | 192.168.0.0/24 | Management network |
| Inside Network | 10.1.1.0/29 | Router-to-firewall connection |
| DMZ | 10.1.2.0/29 | Email server network |

## Hardware and Software

### Hardware

- Cisco Catalyst 2950 Switch
- Cisco 2611XM Router
- Cisco ASA 5510 Firewall
- Physical workstations and administration laptop

### Software and Tools

- VMware Workstation Pro
- Ubuntu Linux
- Kali Linux
- Microsoft Windows
- Snort
- OSSEC
- Elasticsearch
- Kibana
- Wireshark
- TCPdump
- SSH, FTP, and TFTP

## Additional Technical Accomplishments

During the development of the network infrastructure, we encountered several hardware, software, and network configuration challenges.

One significant challenge involved recovering a Cisco ASA 5510 firewall that was unable to boot its operating system. The recovery process involved troubleshooting ROMMON, modifying boot configuration settings, establishing a TFTP server on macOS, and successfully loading a Cisco ASA software image.

## Skills Demonstrated

- Network design and administration
- VLAN segmentation and inter-VLAN routing
- Firewall configuration and administration
- Access control lists and security policies
- Host and network intrusion detection
- Network traffic analysis
- Security monitoring and log analysis
- Virtualization
- Network troubleshooting
- Cisco ASA ROMMON and TFTP recovery
- Technical documentation

## Disclaimer

All security testing was conducted within a controlled academic laboratory environment for educational purposes.