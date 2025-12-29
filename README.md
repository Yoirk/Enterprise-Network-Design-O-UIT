# Enterprise Network Design Project: O-UIT Company

## Project Overview
This project involves designing and deploying a comprehensive network infrastructure for **Outsource O-UIT**, comprising a Headquarters (HQ) in Thu Duc and a Branch Office in District 3. The system ensures high-speed, secure, and reliable connectivity for various departments and a dedicated Data Center zone.

- **Role:** Technical Team Lead & Network Designer
- **Tools:** Cisco Packet Tracer v8.2
- **Scale:** 2 Sites, 150+ Users, Dedicated Data Center Zone

![Network Topology](assets/topology.png)
*(Logical Network Topology)*

## Key Features
Based on real-world requirements, the system integrates the following technologies:

1. **High Availability (HA)**
   - Implemented **HSRP** (Hot Standby Router Protocol) to provide gateway redundancy at both HQ and Branch.
   - Ensures 99.9% uptime even in the event of a Router or Core Switch failure.

2. **Secure Site-to-Site VPN**
   - Established a **GRE VPN Tunnel** between HQ and Branch.
   - Enables branch employees to securely access internal applications hosted in the Data Center.

3. **Network Segmentation & Security**
   - Configured **VLANs** to isolate traffic between departments (Dev, Tester, HR, Management, etc.).
   - Applied **Extended ACLs** to restrict unauthorized access to the Data Center (Only Dev/Tester/IT authorized).
   - Enforced **Port Security** on Access Switches to prevent rogue devices.

4. **Dynamic Routing**
   - Deployed **OSPF** (Open Shortest Path First) Single Area for automatic route advertisement and fast network convergence.

## IP Allocation Plan
Below is the IP planning for core devices in the system:

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **ISP** | Se0/1/0 | 203.0.113.1 | 255.255.255.252 | - |
| | Se0/2/0 | 203.0.113.9 | 255.255.255.252 | - |
| **HQ-R1** | G0/0/1 | 192.168.2.1 | 255.255.255.252 | - |
| | Tunnel0 | 172.16.12.1 | 255.255.255.252 | - |
| **HQ-R2** | G0/0/1 | 192.168.2.9 | 255.255.255.252 | - |
| | Tunnel0 | 172.16.15.1 | 255.255.255.252 | - |
| **BR-R1** | G0/0/0 | 192.168.1.1 | 255.255.255.252 | - |
| | Tunnel0 | 172.16.12.2 | 255.255.255.252 | - |
| **HQ-MLS1** | VLAN 10 (Tester) | 192.168.10.1 | 255.255.255.224 | - |
| | VLAN 20 (Dev) | 192.168.20.1 | 255.255.255.224 | - |
| | VLAN 50 (IT) | 192.168.50.1 | 255.255.255.224 | - |
| | VLAN 90 (Wifi) | 192.168.90.1 | 255.255.255.0 | - |
| **Data Center** | Fa0 | 192.168.250.3 | 255.255.255.248 | 192.168.250.6 |
| **Web Server** | Fa0 | 200.1.1.254 | 255.255.255.0 | 200.1.1.1 |

*(See the full documentation for the complete list)*

## Tech Stack

| Category | Details |
| :--- | :--- |
| **Core Devices** | Cisco ISR 4331, Catalyst 9200 (L3), Catalyst 2960 (L2) |
| **Routing** | OSPF Single Area, Static Route |
| **Switching** | VLAN, Trunking (802.1Q), EtherChannel, STP |
| **Services** | DHCP, NAT/PAT, SSH, Web Server |
| **Security** | ACLs (Standard/Extended), VPN (GRE) |

## Installation & Execution
1. Install **Cisco Packet Tracer v8.2** (or newer).
2. Download the `.pkt` file from the `simulation/` directory.
3. Open the file in Packet Tracer.
   - Wait for the network to converge (Link lights turn green).
   - Use "Simulation" mode or "Realtime" mode to verify connectivity.
   - **Test Case:** Try pinging from **PC-Dev (VLAN 20)** to **Data Center Server**.

## Detailed Documentation
For detailed requirements analysis and design specifications, please refer to:
- [Full Project Report (PDF)](docs/Report_Full.pdf)