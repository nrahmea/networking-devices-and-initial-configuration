# Module 4: Ethernet Switching

## Module Objective
Explain how Ethernet operates in a switched network.

## 4.0 Introduction
Ethernet is the technology used by almost all wired local area networks (LANs). Ethernet defines how data is formatted and transmitted over wired networks and includes technologies operating at OSI Layer 1 (Physical) and Layer 2 (Data Link).

## 4.1 Ethernet

### Standards
Networking standards establish common rules so equipment from different manufacturers can interoperate. Standards facilitate design, simplify development, promote competition, provide consistent interconnections, facilitate training, and provide more vendor choices.

Ethernet became the de facto standard for wired LANs. Ethernet standards are maintained by the IEEE, particularly IEEE 802.3.

### Layers and media
- **Layer 1 – Physical:** physical technologies, media, signaling, and transmission characteristics.
- **Layer 2 – Data Link:** frame formatting, MAC addressing, and media access functions.

Ethernet can use twisted-pair copper, fiber-optic cable, and coaxial cable.

### Ethernet speeds
| Speed | Equivalent |
|---|---|
| 10 Mbps | 10 megabits per second |
| 100 Mbps | 100 Mbps (Fast Ethernet) |
| 1,000 Mbps | 1 Gbps (Gigabit Ethernet) |
| 10,000 Mbps | 10 Gbps |
| 40,000 Mbps | 40 Gbps |
| 100,000 Mbps | 100 Gbps |

**100BASE-T:** 100 = 100 Mbps; BASE = baseband transmission; T = twisted-pair cabling.

### Evolution examples
| Technology | Description |
|---|---|
| 10BASE5 | 10 Mbps over thick coaxial cable |
| 10BASE2 | 10 Mbps over thin coaxial cable |
| 10BASE-T | 10 Mbps over twisted pair |
| 10BASE-F | 10 Mbps over fiber |
| 100BASE-XX | Fast Ethernet, 100 Mbps over different media |
| 1000BASE-X | Gigabit Ethernet over fiber |
| 1000BASE-T | Gigabit Ethernet over twisted pair |
| 10GBASE-XX | 10 Gigabit Ethernet over different fiber standards |
| 10GBASE-T | 10 Gigabit Ethernet over twisted pair |
| 2.5GBASE-T / 5GBASE-T | 2.5 and 5 Gigabit Ethernet over twisted pair |

### Legacy and modern media access
Legacy Ethernet using bus topologies or hubs used a shared, half-duplex medium and **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)**. Devices listened before transmitting, detected collisions, and used a back-off process before retransmitting.

Modern switched Ethernet typically uses **full-duplex**. Full-duplex links allow simultaneous transmission and reception and do not require CSMA/CD.

### Lab: Determine a host MAC address
On Windows, `ipconfig /all` displays network adapter information including its **Physical Address** (MAC address), adapter description, IPv4 address, subnet mask, DHCP information, and default gateway.

A computer can have multiple MAC addresses because it can have multiple interfaces (for example, wired Ethernet and Wi-Fi). The command lists enabled adapter information. Connectivity status or IP information may change when a cable is disconnected, but the NIC's MAC address normally remains the same.

## 4.2 Ethernet Frames

Ethernet encapsulates higher-layer data into a Layer 2 frame. The frame delivers data from Ethernet NIC to Ethernet NIC on the local network.

### Data Link sublayers
| Sublayer | Standard | Role |
|---|---|---|
| **LLC (Logical Link Control)** | IEEE 802.2 | Communicates between upper-layer networking software and lower-layer hardware; identifies the Layer 3 protocol so multiple Layer 3 protocols can use the same interface and medium. |
| **MAC (Media Access Control)** | Technology-specific, such as IEEE 802.3 Ethernet | Hardware-related functions including frame encapsulation, Layer 2 addressing, and media access control. |

### MAC sublayer responsibilities
- Ethernet frame structure
- Source and destination MAC addressing
- Error detection using the Frame Check Sequence (FCS)
- Media access functions

### Ethernet II frame fields
| Field | Size | Purpose |
|---|---:|---|
| Preamble | 7 bytes | Synchronizes receiving devices |
| Start Frame Delimiter (SFD) | 1 byte | Marks the start of the frame |
| Destination MAC | 6 bytes | Intended recipient; unicast, multicast, or broadcast |
| Source MAC | 6 bytes | Sending NIC/interface |
| Type / Length | 2 bytes | Identifies the upper-layer protocol in Ethernet II |
| Data | 46–1500 bytes | Encapsulated upper-layer PDU; padding may be added |
| FCS | 4 bytes | Error detection using CRC |

The Preamble and SFD are the first 8 bytes used for synchronization.

### Common EtherType values
| Value | Protocol |
|---|---|
| `0x0800` | IPv4 |
| `0x0806` | ARP |
| `0x86DD` | IPv6 |

The Type field may also be called EtherType, Type, or Length.

### Frame size
- Minimum: **64 bytes**
- Expected maximum: **1518 bytes**
- Size measurement includes destination MAC through FCS; it excludes Preamble/SFD.
- Data field: 46–1500 bytes.
- Padding is added when necessary to reach the minimum size.
- Frames below the minimum are runt frames/collision fragments and are discarded.
- Frames carrying more than 1500 bytes of data may be called jumbo or baby giant frames; support depends on equipment/configuration.
- VLAN tagging and other requirements can increase frame size.

### FCS and error detection
The sender calculates a **Cyclic Redundancy Check (CRC)** and places it in the FCS field. The receiver calculates its own CRC and compares the values. A mismatch indicates possible corruption, so the frame is dropped.

### Wireshark lab: Examine Ethernet II frames
Wireshark can inspect frame fields and capture traffic. A ping to a local gateway may produce an ARP request/reply followed by ICMP requests and replies.

Recognize:
- Destination and source MAC addresses
- EtherType
- Encapsulated protocol/data
- FCS (often not displayed)
- Preamble/SFD (typically not displayed)

Example ARP request:
- Destination MAC: broadcast `ff:ff:ff:ff:ff:ff`
- Source MAC: sender's MAC
- EtherType: `0x0806` (ARP)
- Data: ARP message

An ARP request is broadcast on the local LAN. The device configured with the requested IPv4 address responds with an ARP reply containing its MAC address.

## 4.3 Ethernet MAC Address

### Format
An Ethernet MAC address is a **48-bit (6-byte)** binary address, usually written as **12 hexadecimal digits**, such as `D4-BE-D9-13-63-00`.

One hexadecimal digit represents four binary bits, so 48 bits can be represented by 12 hex digits.

### MAC address components
| Part | Size | Meaning |
|---|---:|---|
| OUI (Organizationally Unique Identifier) | First 3 bytes / 24 bits | Manufacturer/vendor identifier registered with IEEE |
| Interface identifier | Last 3 bytes / 24 bits | Identifies the interface within that manufacturer's block |

The lab demonstrates identifying a manufacturer by looking up the first three bytes (OUI).

### MAC address types

**Unicast**
- One-to-one delivery to a specific interface.
- A unicast MAC identifies an interface.
- Source MAC addresses are unicast.

**Broadcast**
- MAC: `FF-FF-FF-FF-FF-FF` (48 binary ones).
- Intended for all devices in the local broadcast domain.
- Switches flood broadcast frames except on the incoming port.
- Layer 2 broadcasts are not normally forwarded by routers.
- ARP requests are carried in Ethernet broadcast frames.

**Multicast**
- Intended for a group of devices belonging to a multicast group.
- IPv4 multicast Ethernet MACs begin with `01-00-5E`.
- IPv6 multicast Ethernet MACs begin with `33-33`.
- Reserved multicast addresses also support protocols such as STP and LLDP.
- Switches normally flood multicast frames except the incoming port, unless multicast snooping is configured.
- Routers do not forward multicast unless configured for multicast routing.
- IPv4 multicast range: `224.0.0.0`–`239.255.255.255`; IPv6 multicast begins with `ff00::/8`.
- Multicast addresses are destinations; the source is unicast.

### Address resolution
- IPv4: **ARP** discovers the MAC address associated with an IPv4 address.
- IPv6: **Neighbor Discovery (ND)** performs address-resolution functions.

### Lab: Determine the MAC address of a host
Run `ipconfig /all` on Windows and locate the adapter's **Physical Address**. A computer may have multiple MAC addresses if it has multiple network interfaces. The lab also demonstrates OUI/vendor lookup.

## 4.4 The MAC Address Table

### Switch operation
A Layer 2 Ethernet switch uses **MAC addresses** to make forwarding decisions. It does not need to inspect the higher-layer protocol in the data field for its basic Layer 2 forwarding operation.

A **MAC address table**, also called a **CAM (Content Addressable Memory) table**, associates MAC addresses with switch ports.

### Learning MAC addresses
1. A frame arrives on a switch port.
2. The switch examines the **source MAC address**.
3. If the source MAC is unknown, it adds the source MAC and incoming port to the table.
4. If the MAC is already known, the switch refreshes its entry timer.
5. If the same source MAC appears on a different port, the switch updates the entry to the newer port.

Most switches keep dynamically learned entries for about **5 minutes by default**, though details can vary.

### Forwarding and filtering
The switch examines the **destination MAC address** and searches its table.

| Destination | Switch action |
|---|---|
| Known unicast | Forward out the specific port mapped to that MAC |
| Unknown unicast | Flood out all ports except the incoming port |
| Broadcast | Flood out all ports except the incoming port |

When the destination is known, the switch can filter the frame from other ports and forward it only where needed.

### Multiple MAC addresses on one port
A port can have multiple MAC addresses associated with it. This commonly happens when switches are interconnected, because traffic from multiple downstream devices arrives through one port. Each learned source MAC can have its own entry mapped to that port.

### Remote networks and the default gateway
For a destination on a remote IP network, the host sends the Ethernet frame to the **default gateway's MAC address**, not directly to the remote host's MAC.

The IP packet retains:
- Source IP: originating host
- Destination IP: remote host

The local Ethernet frame uses:
- Source MAC: originating host
- Destination MAC: default gateway/router

The router forwards the IP packet toward the remote network.

## 4.5 Ethernet Switching Summary

### Key takeaways
- Ethernet is the common wired LAN technology and operates at OSI Layers 1 and 2.
- IEEE maintains Ethernet standards; Ethernet is defined primarily by IEEE 802.3.
- The Data Link layer has LLC and MAC sublayers.
- LLC identifies the upper-layer protocol and connects upper-layer software with lower-layer hardware.
- MAC handles Layer 2 addressing, frame encapsulation, and media access.
- Ethernet frames contain destination MAC, source MAC, Type/Length, Data, and FCS (plus Preamble/SFD for synchronization).
- MAC addresses are 48 bits and represented in hexadecimal.
- Unicast = one-to-one; broadcast = one-to-all on the local broadcast domain; multicast = one-to-group.
- A switch **learns from source MAC addresses** and **forwards based on destination MAC addresses**.
- Known unicast frames go to the mapped port. Unknown unicast and broadcast frames are flooded except on the incoming port.
- For remote destinations, the local Ethernet destination MAC is the default gateway's MAC.

### Source MAC vs. destination MAC
| Field | Switch uses it to… |
|---|---|
| **Source MAC** | Learn/update which MAC is reachable through the incoming port |
| **Destination MAC** | Decide where to forward, filter, or flood the frame |

### Module checklist
- [ ] Explain Ethernet's Layer 1 and Layer 2 roles.
- [ ] Recognize IEEE 802.3 and common speed/media names.
- [ ] Explain LLC vs. MAC.
- [ ] Identify Ethernet frame fields and sizes.
- [ ] Explain frame minimum/maximum size and padding.
- [ ] Describe CRC/FCS error detection.
- [ ] Explain MAC address structure and hexadecimal representation.
- [ ] Distinguish unicast, broadcast, and multicast.
- [ ] Explain switch MAC learning.
- [ ] Explain known unicast forwarding, unknown unicast flooding, and broadcast flooding.
- [ ] Explain why remote-network frames use the default gateway's MAC.
- [ ] Recognize Ethernet and ARP information in Wireshark.

## Important terms
Ethernet, IEEE 802.3, IEEE 802.2, LLC, MAC, Ethernet frame, Preamble, SFD, EtherType, FCS, CRC, MAC address, OUI, unicast, broadcast, multicast, ARP, Neighbor Discovery (ND), MAC address table/CAM table, unknown unicast, flooding, full-duplex, half-duplex, CSMA/CD, default gateway, Wireshark.
