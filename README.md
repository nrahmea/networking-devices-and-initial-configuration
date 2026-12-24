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
| 5 | Network Layer | Completed |
| 6 | IPv4 Address Structure | Completed |
| 7 | Address Resolution | Completed |
| 8 | IP Addressing Services | Completed |
| 9 | Transport Layer | Completed |
| 10 | The Cisco IOS Command Line | Completed |
| 11 | Build a Small Cisco Network | Completed |
| 12 | ICMP | Completed |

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

### 5. Network Layer

**Documentation:** [module-05-network-layer.md](./modules/module-05-network-layer.md)

This module explains how the network layer (OSI Layer 3) enables end-to-end communication across networks. It covers the four network-layer operations, the characteristics of IP, IPv4 packet header fields, and the IPv6 packet header.

#### Topics Covered

- Network layer and OSI Layer 3
- IPv4 and IPv6 as principal network-layer communication protocols
- OSPF and ICMP as examples of other network-layer protocols
- Addressing end devices, encapsulation, routing and de-encapsulation
- IP encapsulation and packet forwarding
- Connectionless, best-effort and media-independent characteristics of IP
- Maximum Transmission Unit (MTU)
- IPv4 header structure and important fields
- Differentiated Services (DS), DSCP and ECN
- Time to Live (TTL) and ICMP Time Exceeded messages
- IPv4 Protocol field values for ICMP, TCP and UDP
- IPv4 Header Checksum
- IPv4 fragmentation fields: Identification, Flags and Fragment Offset
- IPv4 limitations: address depletion, limited end-to-end connectivity and NAT-related complexity
- IPv6 128-bit addressing and address-space expansion
- IPv6 fixed 40-byte base header
- IPv6 Traffic Class, Flow Label, Payload Length, Next Header and Hop Limit
- IPv6 extension headers and fragmentation behavior
- Wireshark packet-header observation activities

#### Important Concepts

| Concept | Description |
|---|---|
| Network Layer | OSI Layer 3; enables communication between hosts across networks. |
| Encapsulation | Adds an IP header to transport-layer data to create an IP packet. |
| Routing | Directs packets toward destination networks and hosts. |
| De-encapsulation | Removes the IP header at the destination network layer. |
| Connectionless | IP does not establish a dedicated end-to-end connection before sending packets. |
| Best Effort | IP does not guarantee delivery or retransmit lost packets. |
| Media Independent | IP can be carried over copper, fiber-optic and wireless media. |
| MTU | Maximum size of the PDU that a medium can transport. |
| TTL | IPv4 field decreased by each router; the packet is discarded when it reaches zero. |
| Protocol | IPv4 field identifying the next-level protocol, such as ICMP (1), TCP (6) or UDP (17). |
| IPv4 Header Checksum | Detects corruption in the IPv4 header. |
| IPv6 | Uses 128-bit addresses and a fixed 40-byte base header. |
| Hop Limit | IPv6 field corresponding to IPv4 TTL. |
| Extension Headers | Optional IPv6 headers placed between the base header and payload. |

---

### 6. IPv4 Address Structure

**Documentation:** [module-06-ipv4-address-structure.md](./modules/module-06-ipv4-address-structure.md)

This module explains how an IPv4 address is divided into network and host portions and how a subnet mask identifies that division. It also covers prefix-length notation and the logical AND operation used to determine a host's network address.

#### Topics Covered

- 32-bit hierarchical IPv4 addresses
- Network and host portions
- Identifying devices in the same network
- Purpose and binary structure of a subnet mask
- Consecutive network bits (1s) and host bits (0s)
- Prefix length and slash notation
- Common subnet masks and prefix lengths (/8, /16, /24, /25–/30)
- Logical AND and its truth table
- Determining a network address from an IPv4 address and subnet mask
- Network, host and broadcast address concepts referenced in the course activity

#### Important Concepts

| Concept | Description |
|---|---|
| Network Portion | Bits that identify the network; these must match for devices in the same network. |
| Host Portion | Bits that identify a specific host within the network. |
| Subnet Mask | Identifies the network and host portions of an IPv4 address. |
| Prefix Length | Number of 1 bits in a subnet mask, written in slash notation. |
| Logical AND | Bitwise operation between an IPv4 address and its subnet mask to determine the network address. |
| Network Address | The result of ANDing the host's IPv4 address with its subnet mask. |
| Default Gateway | Used by a host to reach remote networks. |
| DNS Server | Translates domain names into IP addresses. |

---

### 7. Address Resolution

**Documentation:** [module-07-address-resolution.md](./modules/module-07-address-resolution.md)

This module explains how devices use ARP to discover the MAC address associated with an IPv4 address on the local network, and how address resolution works when communicating with remote networks.

#### Topics Covered

- Purpose of ARP and the ARP cache
- ARP requests, replies, and Ethernet broadcast behavior
- Resolving a local destination versus sending traffic to a default gateway
- Dynamic and static ARP entries
- Viewing and clearing ARP cache entries
- ARP spoofing / poisoning and its security implications
- IPv6 Neighbor Discovery as the address-resolution process for IPv6
- Packet Tracer ARP table and Wireshark ARP traffic activities

---

### 8. IP Addressing Services

**Documentation:** [module-08-ip-addressing-services.md](./modules/module-08-ip-addressing-services.md)

This module covers two services that make network addressing easier: DNS translates names into IP addresses, while DHCP automatically provides network configuration to clients.

#### Topics Covered

- DNS purpose and Fully Qualified Domain Names (FQDNs)
- DNS resource records, including A, AAAA, NS, and MX
- DNS message format, caching, and the DNS hierarchy
- Using `nslookup` to investigate names, addresses, DNS servers, and mail servers
- Observing DNS resolution in a lab
- DHCP pools, dynamic addressing, and leases
- DHCPv4 operation and the DORA sequence (Discover, Offer, Request, Acknowledge)
- DHCPACK, DHCPNAK, and lease renewal
- DHCPv6 and how it differs from DHCPv4

---

### 9. Transport Layer

**Documentation:** [module-09-transport-layer.md](./modules/module-09-transport-layer.md)

This module explains how the transport layer supports communication between applications on different devices. It compares TCP's reliability features with UDP's lower-overhead approach.

#### Topics Covered

- Transport-layer responsibilities, segmentation, and reassembly
- TCP and UDP characteristics and use cases
- Source and destination port numbers
- Sockets, socket pairs, and common application ports
- Using `netstat` to view network connections
- TCP three-way handshake and session termination
- TCP sequence numbers, acknowledgements, retransmission, and SACK
- Flow control, sliding windows, Maximum Segment Size (MSS), and congestion avoidance
- UDP communication and datagram handling
- Packet Tracer activity observing TCP, UDP, HTTP, FTP, DNS, and email traffic

---

### 10. The Cisco IOS Command Line

**Documentation:** [module-10-cisco-ios-command-line.md](./modules/module-10-cisco-ios-command-line.md)

This module introduces the Cisco IOS Command Line Interface (CLI), including how to navigate command modes, understand command syntax, use built-in help, and inspect device information.

#### Topics Covered

- User EXEC, Privileged EXEC, Global Configuration, and Interface Configuration modes
- Moving between IOS modes and recognising command prompts
- Context-sensitive help with `?`, Tab completion, and command abbreviations
- IOS command structure and syntax notation
- CLI editing shortcuts and handling paginated output
- Recognising incomplete, ambiguous, and invalid commands
- Using `show` commands to inspect running configuration, interfaces, ARP, routes, protocols, and IOS version
- Packet Tracer activities for navigating IOS and using show commands

---

### 11. Build a Small Cisco Network

**Documentation:** [module-11-build-a-small-cisco-network.md](./modules/module-11-build-a-small-cisco-network.md)

This module applies IOS configuration skills to a small network. It covers basic switch and router setup, secure management access, SSH, and default gateways.

#### Topics Covered

- Basic switch configuration and management through an SVI
- Initial router settings and interface activation with `no shutdown`
- Running configuration versus startup configuration
- Console and privileged EXEC passwords
- Password encryption and secure device access
- Configuring SSH with a domain name, local user, RSA keys, and VTY lines
- Why SSH is preferred over Telnet
- Default gateways on end hosts and Layer 2 switches
- Packet Tracer labs for basic connectivity, router setup, SSH, and default-gateway troubleshooting

---

### 12. ICMP

**Documentation:** [module-12-icmp.md](./modules/module-12-icmp.md)

This module focuses on testing and troubleshooting network connectivity with ICMP. It explains how ping checks reachability and how traceroute reveals the path packets take through a network.

#### Topics Covered

- ICMPv4 and ICMPv6 informational and error messages
- Echo Request and Echo Reply for host reachability
- Destination Unreachable and Time Exceeded messages
- ICMPv6 Neighbor Discovery messages: RS, RA, NS, and NA
- Using `ping` to test loopback, default gateway, and remote-host connectivity
- Using `traceroute` / `tracert` to identify network hops
- TTL in IPv4 and Hop Limit in IPv6
- Interpreting round-trip time, timeouts, and possible ICMP filtering
- Packet Tracer labs for IPv4/IPv6 addressing verification, ping and traceroute testing, and correcting connectivity problems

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
- Understanding the purpose and binary structure of subnet masks
- Converting subnet masks into prefix-length notation
- Using logical AND to calculate network addresses

### Network Layer

- Understanding Layer 3 network communication
- Explaining IP encapsulation, routing and de-encapsulation
- Distinguishing connectionless, best-effort and media-independent IP behavior
- Identifying important IPv4 packet header fields
- Comparing IPv4 and IPv6 packet headers
- Understanding TTL, Hop Limit, fragmentation and MTU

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
    ├── module-02-cloud-and-virtualization.md
    ├── module-03-number-systems.md
    ├── module-04-ethernet-switching.md
    ├── module-05-network-layer.md
    ├── module-06-ipv4-address-structure.md
    ├── module-07-address-resolution.md
    ├── module-08-ip-addressing-services.md
    ├── module-09-transport-layer.md
    ├── module-10-cisco-ios-command-line.md
    ├── module-11-build-a-small-cisco-network.md
    └── module-12-icmp.md
```

---

## Course Progress

**Course:** Cisco Networking Academy – Networking Devices and Initial Configuration

**Status:** In Progress

I completed **all 12 modules** and documented Modules 1–12 in individual Markdown files. Modules 7–12 are now marked as completed in the course overview above.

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

The learning notes for all 12 course modules are now documented. My next step is to review the material and continue with the remaining course assessment activities, including the checkpoint exam and course final exam.

My goal is to build practical networking knowledge and a portfolio that demonstrates my progress toward an IT apprenticeship and a future career in IT infrastructure and cloud technologies.
