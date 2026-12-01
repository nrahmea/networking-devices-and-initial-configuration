# Networking Devices and Initial Configuration

This repository documents my learning journey through **Cisco Networking Academy's Networking Devices and Initial Configuration** course.

The course covers networking devices, network design, addressing, Ethernet switching, network-layer concepts, Cisco IOS, configuration, and troubleshooting.

I created these notes to consolidate what I learned, document important networking concepts, and build a foundation for further studies in networking, IT infrastructure, system administration, and cloud computing.

---

## Course Overview

The course consists of 12 modules:

| Module | Topic | Status |
|---|---|---|
| 1 | Network Design | Completed |
| 2 | Cloud and Virtualization | Completed |
| 3 | Number Systems | Completed |
| 4 | Ethernet Switching | Completed |
| 5 | Network Layer | Not Started |
| 6 | IPv4 Address Structure | Not Started |
| 7 | Address Resolution | Not Started |
| 8 | IP Addressing Services | Not Started |
| 9 | Transport Layer | Not Started |
| 10 | The Cisco IOS Command Line | Not Started |
| 11 | Build a Small Cisco Network | Not Started |
| 12 | ICMP | Not Started |

---

## Modules

### 1. Network Design

**Documentation:** [module-01-network-design.md](./modules/module-01-network-design.md)

This module introduced reliable network design, the four characteristics of reliable networks, physical and logical addressing, and hierarchical network design.

#### Topics Covered

- Network architecture
- Fault tolerance
- Redundancy
- Packet switching
- Scalability
- Quality of Service (QoS)
- Network congestion
- Network infrastructure security
- Information security
- Confidentiality, Integrity, and Availability (CIA)
- Physical MAC addresses
- Logical IP addresses
- Network and host portions of IP addresses
- Ethernet broadcasts
- Hierarchical network design
- Access layer
- Distribution layer
- Core layer
- Wired and wireless Network Interface Cards (NICs)

#### Important Concepts

| Concept | Description |
|---|---|
| Fault Tolerance | Limits the impact of failures and enables recovery. |
| Redundancy | Provides multiple paths to a destination. |
| Packet Switching | Divides messages into packets that can be forwarded through a shared network. |
| Scalability | Allows a network to expand without degrading service for existing users. |
| QoS | Prioritizes traffic to help manage congestion and support time-sensitive communications. |
| MAC Address | Physical address identifying a host. |
| IP Address | Logical address assigned based on network location. |
| Access Layer | Connects end-user devices to the network. |
| Distribution Layer | Connects separate networks and controls traffic between layers. |
| Core Layer | High-speed backbone that transports data between end networks. |

#### Course Activities

- View Wireless and Wired NIC Information
- Identify and work with PC NICs
- Identify and use System Tray network icons
- Network design reflection

---

### 2. Cloud and Virtualization

**Documentation:** [module-02-cloud-and-virtualization.md](./modules/module-02-cloud-and-virtualization.md)

This module covered cloud services, cloud deployment models, dedicated servers, virtualization, server consolidation, virtualization advantages, and hypervisors.

#### Topics Covered

- Cloud computing and data centers
- SaaS (Software as a Service)
- PaaS (Platform as a Service)
- IaaS (Infrastructure as a Service)
- Public, private, hybrid, and community clouds
- Dedicated servers
- Single points of failure
- Server sprawl
- Server consolidation
- Virtual machines (VMs)
- Hypervisors
- Type 1 (bare-metal) and Type 2 (hosted) hypervisors
- Benefits of virtualization
- Linux installation in a virtual machine

#### Important Concepts

| Concept | Description |
|---|---|
| Cloud Computing | Using services and resources provided by a cloud provider. |
| SaaS | Software as a Service. |
| PaaS | Platform as a Service. |
| IaaS | Infrastructure as a Service. |
| Public Cloud | Cloud services made available to the general population. |
| Private Cloud | Cloud services intended for a specific organization or entity. |
| Hybrid Cloud | Two or more separate clouds connected through a single architecture. |
| Community Cloud | Cloud services designed for the needs of a specific community. |
| Virtualization | Creating a virtual rather than physical version of a resource, such as a computer. |
| Server Consolidation | Hosting workloads on fewer physical servers using virtualization. |
| Hypervisor | A program, firmware, or hardware layer that creates VMs and abstracts physical hardware. |
| Type 1 Hypervisor | A bare-metal hypervisor installed directly on hardware. |
| Type 2 Hypervisor | A hosted hypervisor installed on top of an existing operating system. |

#### Course Lab

- Install Linux in a Virtual Machine and Explore the GUI
  - Install Linux in a VM using desktop virtualization software.
  - Explore the Linux graphical user interface.

---

### 3. Number Systems

**Documentation:** [module-03-number-systems.md](./modules/module-03-number-systems.md)

This module covered binary, decimal, and hexadecimal number systems and their use in networking, including IPv4 and IPv6 address representations.

#### Topics Covered

- Binary and decimal numbering systems
- Bits and bytes
- IPv4 addresses and 32-bit structure
- Four 8-bit IPv4 octets
- Binary positional values (128 through 1)
- Binary-to-decimal conversion
- Decimal-to-binary conversion
- Dotted-decimal IPv4 notation
- Hexadecimal (base 16)
- Hexadecimal digits 0–9 and A–F
- Hexadecimal-to-binary conversion
- Decimal-to-hexadecimal and hexadecimal-to-decimal conversion
- IPv6 128-bit addresses
- IPv6 hextets
- Hexadecimal representation of Ethernet MAC addresses

#### Important Concepts

| Concept | Description |
|---|---|
| Binary | Base-2 numbering system using 0 and 1. |
| Bit | A single binary digit. |
| Octet | An 8-bit section of an IPv4 address. |
| IPv4 | A 32-bit address commonly written as four decimal octets. |
| Hexadecimal | Base-16 numbering system using 0–9 and A–F. |
| Hextet | An IPv6 segment of 16 bits, represented by four hexadecimal digits. |
| IPv6 | A 128-bit address represented using 32 hexadecimal digits. |

---

### 4. Ethernet Switching

**Documentation:** [module-04-ethernet-switching.md](./modules/module-04-ethernet-switching.md)

This module explains Ethernet operation in switched networks, including Ethernet standards, frame structure, MAC addressing, and how switches learn and forward frames.

#### Topics Covered

- Ethernet and IEEE 802.3 standards
- Ethernet operation at OSI Layers 1 and 2
- Ethernet speeds and media types
- CSMA/CD and full-duplex switched Ethernet
- LLC and MAC Data Link sublayers
- Ethernet II frame fields and sizes
- EtherType values
- FCS and CRC error detection
- MAC address format and OUI
- Unicast, broadcast, and multicast MAC addresses
- ARP and IPv6 Neighbor Discovery
- MAC address learning and forwarding
- MAC address / CAM tables
- Known unicast forwarding and unknown unicast flooding
- Default gateway MAC addressing for remote networks
- Wireshark frame analysis labs

#### Important Concepts

| Concept | Description |
|---|---|
| Ethernet | Common wired LAN technology operating at Layers 1 and 2. |
| LLC | Identifies upper-layer protocols and connects upper-layer software with lower-layer hardware. |
| MAC | Handles Layer 2 addressing, encapsulation, and media access functions. |
| MAC Address | 48-bit address represented using 12 hexadecimal digits. |
| OUI | First three bytes of a MAC address identifying the registered vendor. |
| FCS / CRC | Error-detection mechanism used to identify corrupted frames. |
| MAC Address Table | Maps learned MAC addresses to switch ports. |
| Known Unicast | A frame forwarded to the port associated with its destination MAC. |
| Unknown Unicast | A frame flooded out all ports except the incoming port. |
| Default Gateway | Router whose MAC address is used as the local Ethernet destination for traffic to remote networks. |

---

## Skills Developed

### Network Design

- Understanding network architecture
- Understanding fault tolerance and redundancy
- Understanding scalable network design
- Understanding packet switching
- Understanding QoS and congestion
- Understanding network security requirements

### Number Systems and Addressing

- Converting binary, decimal, and hexadecimal values
- Understanding IPv4 octets and dotted-decimal notation
- Understanding IPv6 hexadecimal notation and hextets

### Network Addressing

- Distinguishing MAC and IP addresses
- Understanding physical and logical addressing
- Understanding network and host portions of IP addresses

### Hierarchical Networking

- Understanding the Access layer
- Understanding the Distribution layer
- Understanding the Core layer
- Understanding how hierarchical design supports network growth

---

## Repository Structure

```text
networking-devices-and-initial-configuration/
│
├── README.md
│
└── modules/
    ├── module-01-network-design.md
    └── module-02-cloud-and-virtualization.md
```

---

## Course Progress

**Course:** Cisco Networking Academy – Networking Devices and Initial Configuration

**Status:** In Progress

I completed Modules 1, 2, 3, and 4 and documented the topics covered in individual Markdown files.

This course is helping me develop foundational knowledge in:

- Networking
- Network design
- Network addressing
- Ethernet switching
- Cisco IOS
- Network configuration
- Network troubleshooting
- IT infrastructure

---

## Next Steps

I will continue documenting each module as I complete it, adding notes, important concepts, course activities, and updates to this README.

My goal is to build practical networking knowledge and a portfolio that demonstrates my progress toward an IT apprenticeship and a future career in IT infrastructure and cloud technologies.
