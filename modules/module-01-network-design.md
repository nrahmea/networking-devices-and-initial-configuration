# Module 1: Network Design

## Overview

This module introduced the characteristics of reliable networks and the components of a hierarchical network design. It covered network architecture, reliability, scalability, Quality of Service (QoS), security, physical and logical addressing, and the Access, Distribution, and Core layers.

---

## 1. Reliable Networks

Network architecture refers to the technologies that support network infrastructure, together with the programmed services and rules (protocols) that move data across the network.

Network architects must address four characteristics to meet user expectations:

| Characteristic | Description |
|---|---|
| Fault Tolerance | Limits the number of devices affected by a failure and allows quick recovery. |
| Scalability | Allows a network to expand to support new users and applications without degrading service for existing users. |
| Quality of Service (QoS) | Manages congestion and prioritizes time-sensitive traffic. |
| Security | Protects network infrastructure and information. |

### Fault Tolerance and Redundancy

A fault-tolerant network uses multiple paths between the source and destination of a message. If one path fails, traffic can use another path.

**Redundancy** means having multiple paths to a destination.

Packet switching supports redundancy by dividing a message into packets. Each packet contains addressing information, and routers can forward packets based on current network conditions. Packets belonging to one message may travel along different paths to reach the same destination.

### Scalability

A scalable network can add users, applications, and networks without degrading the performance of services used by existing users. Following accepted standards and protocols helps networks scale.

### Quality of Service (QoS)

As data, voice, and video share networks, QoS helps manage congestion and provide reliable delivery.

- Network bandwidth is measured in bits per second (bps).
- Congestion occurs when the demand for bandwidth exceeds its availability.
- QoS prioritizes time-sensitive traffic.
- QoS considers the type of traffic rather than its content.
- For example, VoIP calls need higher priority to support a smooth, uninterrupted experience than web pages in the example provided by the course.

### Network Security

Network administrators must address:

- **Network infrastructure security** — protecting network devices and infrastructure.
- **Information security** — protecting information transmitted in packets and information stored on network-connected devices.

The three primary requirements of network security are:

| Requirement | Meaning |
|---|---|
| Confidentiality | Information is protected from unauthorized access. |
| Integrity | Information remains accurate and is not improperly modified. |
| Availability | Systems and information remain accessible when needed. |

Security measures can include hardware and software security and preventing physical access to network devices.

---

## 2. Physical and Logical Addresses

Both MAC and IP addresses are required for a computer to communicate on a hierarchical network.

| Address | Type | Description |
|---|---|---|
| MAC address | Physical address | Physically assigned to the host's NIC; identifies the individual host and does not indicate its network location. |
| IP address | Logical address | Assigned based on the host's location on the network. |

### IP Address Structure

An IP address contains two parts:

- **Network portion** — identifies the network. Hosts on the same local network share the same network portion.
- **Host portion** — identifies an individual host on that network. The host portion is unique within the local network.

The course compares a MAC address to a person's name and an IP address to a person's address: a name identifies someone, while an address indicates where they are located.

### Why Large Ethernet Networks Are Divided

Large Ethernet networks are inefficient when they contain too many hosts because:

- MAC addresses identify hosts but do not indicate where they are located.
- Ethernet broadcasts are sent to all hosts within a network.
- Broadcast traffic consumes bandwidth and can slow network performance.

Dividing a large network into smaller, manageable pieces using a hierarchical design helps address these problems.

---

## 3. Hierarchical Network Design

A hierarchical network design divides network functions into three layers:

| Layer | Role |
|---|---|
| Access | Connects end-user devices to the network. |
| Distribution | Connects separate networks and controls the flow of information between networks. |
| Core | Provides a high-speed backbone for transporting large amounts of data between end networks. |

### Access Layer

The access layer provides the connection point for end-user devices.

- Connects multiple hosts through network devices.
- Common devices include switches and wireless access points.
- Hosts in a single access layer typically share the same network portion of their IP addresses.
- Traffic destined for a local host remains local.
- Traffic destined for another network is passed to the distribution layer.
- Access switches connect to distribution-layer devices, commonly Layer 3 devices such as routers or Layer 3 switches.

### Distribution Layer

The distribution layer:

- Provides a connection point for separate networks.
- Controls the flow of information between networks.
- Controls the type and amount of traffic moving from the access layer toward the core layer.

### Core Layer

The core layer:

- Acts as a high-speed backbone.
- Uses redundant connections.
- Transports large amounts of data between multiple end networks.
- Focuses on transporting data quickly.

---

## 4. Course Activities

The module included a lab activity:

- **View Wireless and Wired NIC Information**
  - Identify and work with PC Network Interface Cards (NICs).
  - Identify and use System Tray network icons.

The course also included a network design reflection considering how reliable and scalable network principles could be applied to a home, school, or workplace network.

---

## Skills Developed

- Understanding the four characteristics of reliable networks
- Understanding fault tolerance and redundancy
- Understanding packet switching
- Understanding scalability
- Understanding QoS and network congestion
- Understanding confidentiality, integrity, and availability
- Distinguishing physical MAC addresses from logical IP addresses
- Understanding network and host portions of IP addresses
- Understanding why large Ethernet networks are divided
- Understanding the Access, Distribution, and Core layers of hierarchical network design
- Identifying wired and wireless NIC information

---

## Key Takeaways

- Reliable networks must address fault tolerance, scalability, QoS, and security.
- Redundancy provides alternative paths when a link or device fails.
- Packet switching allows packets to be forwarded based on current network conditions.
- QoS prioritizes traffic based on its type and time sensitivity.
- MAC addresses identify hosts, while IP addresses provide logical network location.
- Hierarchical network design divides responsibilities between Access, Distribution, and Core layers.
