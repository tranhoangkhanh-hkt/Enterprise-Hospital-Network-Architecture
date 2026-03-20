# Large-Scale Hospital Network Design 🏥💻

![Institution](https://img.shields.io/badge/Institution-HCMUT-blue)
![Course](https://img.shields.io/badge/Course-Computer_Network_(CO3119)-brightgreen)
![Simulation](https://img.shields.io/badge/Simulation-Cisco_Packet_Tracer-orange)

## 📖 Project Overview
In the modern healthcare environment, network infrastructure is the central nervous system of hospital operations. This project focuses on designing, implementing, and verifying a highly available, secure, and scalable campus-area network (CAN) for a 500-bed hospital complex. 

The system is rigorously simulated using **Cisco Packet Tracer** to ensure resilience against hardware failures and cyber threats, strict compliance with healthcare data protection principles, and optimal performance for life-critical medical devices.

## 🎯 Key Objectives
* **Resilient Core Architecture:** Implementation of a High Availability (HA) core layer utilizing Hot Standby Router Protocol (HSRP) to eliminate single points of failure.
* **Granular Network Segmentation:** A comprehensive VLAN architecture separating clinical data, Internet of Medical Things (IoMT) devices, administration, and public Wi-Fi.
* **Defense-in-Depth Security:** Deployment of edge router firewalls (ACLs), secure wireless access, and an isolated infrastructure for surveillance and IoT management.
* **Centralized Management:** Utilization of a Wireless LAN Controller (WLC) and centralized DHCP/DNS services to handle thousands of mobile endpoints efficiently.

## 🏢 Campus Topology
The hierarchical three-tier model (Core, Distribution, Access) spans across four dedicated functional zones:
1.  **Building A (Clinical Tower):** Heart of patient care (ER, ICU, Wards). Prioritizes zero-latency roaming and high reliability.
2.  **Building B (Diagnostics & Outpatient):** Handles high-bandwidth DICOM imaging transfers from MRI/CT scanners.
3.  **Building C (Administration):** Back-office operations, HR, Finance, and IT support.
4.  **Building D (Data Center):** The central hub hosting the Server Farm, WLC, IoT Server, and Edge Internet connectivity.

## 🛠️ Technologies & Protocols Implemented
* **Routing & Switching:** OSPF, Inter-VLAN Routing, HSRP.
* **Layer 2 Technologies:** VLANs, 802.1Q Trunking, Port Standardization.
* **Wireless:** Lightweight Access Points (LAPs), CAPWAP Tunneling, WLC, Dual SSIDs (WPA2-PSK & Open Sandbox).
* **Security:** Extended Access Control Lists (ACLs), NAT/PAT, Stateful Perimeter Filtering, Strict IoT/CCTV Isolation.
* **Services:** Centralized DHCP Pools (Core Switches), Internal DNS, Intranet Web Hosting (DMZ).

## 🗂️ VLAN Architecture
To prevent broadcast storms and restrict lateral movement for security, the network employs the following strict addressing scheme (10.10.0.0/16 base):

| VLAN ID | Name | Subnet | Function & Description |
| :--- | :--- | :--- | :--- |
| **10** | CLINICAL | `10.10.10.0/24` | Doctors, Nurses, and Clinical PCs in Wards/ICU. |
| **20** | DIAGNOSTICS | `10.10.20.0/24` | Laboratory instruments and Imaging systems. |
| **60** | IOMT | `10.10.60.0/24` | Medical sensors, isolated from standard data traffic. |
| **70** | CCTV | `10.10.70.0/24` | IP Surveillance Cameras, managed by the IoT Server. |
| **80** | STAFF-WIFI | `10.10.80.0/24` | Secure Wireless network for hospital staff devices. |
| **90** | GUEST-WIFI | `10.10.90.0/24` | Open, heavily restricted "Sandbox" network for visitors. |
| **100** | SERVERS | `10.10.100.0/24`| Internal Server Farm (EHR, Database, DNS, DHCP). |
| **110** | DMZ | `192.168.200.0/24`| Public-facing services (Hospital Portal). |

## 🧪 Simulation Results & Verification
The Cisco Packet Tracer simulation validates several critical operational scenarios:
* **Core Failover:** Continuous ping tests prove seamless transition to the standby core switch with minimal packet loss during a simulated hardware failure.
* **Guest Sandbox Enforcement:** Guests can reach the public internet but are explicitly denied routing access to any 10.10.x.x internal subnet.
* **IoT Surveillance:** IP cameras register successfully with the central IoT monitor, completely invisible and inaccessible to standard data networks.
* **Perimeter Defense:** External intrusion attempts from the simulated public WAN are dropped by the Edge Router's ingress filtering.

## 👨‍💻 Author
**Tran Hoang Khanh**
* Faculty of Computer Science and Engineering
* Ho Chi Minh City University of Technology (HCMUT - VNU)
