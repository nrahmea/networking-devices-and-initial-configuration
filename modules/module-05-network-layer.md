# Module 5: Network Layer

**Course:** Cisco Networking Academy – Networking Devices and Initial Configuration  
**Module:** 5 – Network Layer  
**Module objective:** Explain how routers use network layer protocols and services to enable end-to-end connectivity.

---

## 1. Introduction to the Network Layer

The **network layer (OSI Layer 3)** provides services that allow end devices to exchange data across different networks.

The principal network layer communication protocols are:

- **IPv4 (Internet Protocol version 4)**
- **IPv6 (Internet Protocol version 6)**

Other protocols associated with the network layer include:

- **OSPF (Open Shortest Path First):** A routing protocol used to exchange routing information.
- **ICMP (Internet Control Message Protocol):** A messaging protocol used for network-related information and error messages.

The network layer is responsible for carrying packets from one host to another, even when the hosts are on different networks.

### 1.1 Four basic network layer operations

Network layer protocols perform four basic operations:

| Operation | Description |
|---|---|
| Addressing end devices | End devices need IP addresses so they can be identified on a network. |
| Encapsulation | The network layer takes a transport-layer PDU or other data and adds an IP header containing source and destination IP addressing information. This creates an IP packet. |
| Routing | Routers examine network-layer addressing and select paths to forward packets toward their destinations. |
| De-encapsulation | The destination host examines the IP header. When the destination IP address matches its own address, the IP header is removed and the remaining Layer 4 PDU is passed to the transport layer. |

A packet may pass through multiple routers before reaching its destination. Each router it crosses is called a **hop**.

### 1.2 IP encapsulation

IP encapsulates a transport-layer segment (or other data) by adding an IP header.

A simplified encapsulation flow is:

1. The transport layer creates a PDU, such as a TCP segment.
2. The network layer adds an IPv4 or IPv6 header.
3. The result is an IP packet.
4. The packet is carried in a data-link frame for transmission over the local link.

The IP header contains the information needed to deliver the packet toward its destination, especially the source and destination IP addresses.

The network layer can carry data for many types of communication without needing to know the details of the application data inside each packet. This separation allows protocols at different layers to develop and scale independently.

### 1.3 Routing and packet forwarding

Routers and Layer 3 switches examine the IP header as packets travel across a network.

A router uses the destination IP address to make a forwarding decision and direct the packet toward its destination. A packet can cross many routers, or hops, before it arrives.

The IP addressing information generally remains the same from the source host to the destination host. An exception is when an IPv4 NAT device changes addressing information.

During normal network-layer forwarding, the encapsulated data portion of the packet remains unchanged.

---

## 2. Characteristics of IP

IP was designed as a low-overhead protocol. Its main purpose is to deliver packets from a source to a destination across interconnected networks. IP itself does not track or manage the flow of packets. Other protocols at other layers, primarily TCP at Layer 4 when used, provide functions such as reliable delivery.

The three basic characteristics of IP are:

1. Connectionless
2. Best effort
3. Media independent

### 2.1 Connectionless

IP is **connectionless** because it does not establish a dedicated end-to-end connection with the destination before sending packets.

There is no initial exchange of control information required by IP to establish an end-to-end connection. The sender can send packets without first confirming that the destination is ready or even available.

An analogy is sending a letter: the sender can place it in the mail without first establishing a session with the recipient.

This approach reduces protocol overhead because IP does not need additional header fields to maintain an established connection.

### 2.2 Best effort

IP provides **best-effort delivery**. This means IP does not guarantee that every packet will arrive successfully.

A packet may:
- Be lost while travelling through the network.
- Arrive corrupted.
- Arrive out of sequence.
- Fail to reach the destination at all.

IP does not provide its own packet retransmission mechanism to recover from these situations. The sender is not automatically informed by IP whether the destination received or successfully processed a packet.

Other protocols or upper-layer services must handle reliability when it is required. In the TCP/IP protocol suite, **TCP at the transport layer** provides reliability mechanisms.

The best-effort approach helps keep IP efficient and reduces overhead.

### 2.3 Media independent

IP operates independently of the physical media used to carry data at lower layers of the protocol stack.

IP packets can be carried as:

- Electrical signals over copper cable.
- Optical signals over fiber-optic cable.
- Radio signals over wireless connections.

The network layer does, however, need to consider the maximum size of the protocol data unit that a particular medium can transport. This is the **Maximum Transmission Unit (MTU)**.

### 2.4 Summary of IP characteristics

| Characteristic | Meaning | Important point |
|---|---|---|
| Connectionless | No dedicated end-to-end connection is established before packets are sent. | IP can send packets without a connection setup. |
| Best effort | IP does not guarantee delivery, order or retransmission. | Other protocols, such as TCP, provide reliability when needed. |
| Media independent | IP can operate over different physical media. | Copper, fiber and wireless can carry IP packets. |

---

## 3. IPv4 Packet

IPv4 is one of the primary network layer communication protocols. An IPv4 packet contains a header with fields that provide information used by Layer 3 processes and routers to forward the packet toward its destination.

The values in the IPv4 header are represented in binary.

### 3.1 IPv4 packet header

The IPv4 header has a **variable length**:

- Minimum header size: **20 bytes (20 octets)**.
- Maximum header size: **60 bytes** when the Options field is used.

The basic header contains 12 fields, not including the Options and Padding fields.

### 3.2 Important IPv4 header fields

| Field | Description |
|---|---|
| Version | A 4-bit field set to binary `0100`, identifying the packet as IPv4. |
| Internet Header Length (IHL) | Indicates the length of the IPv4 header. It is relevant because the header can have a variable length. |
| Differentiated Services (DS) | An 8-bit field, formerly called Type of Service (ToS), used to determine packet priority. |
| Total Length | A header field used in identifying and validating the packet. |
| Identification | Used with Flags and Fragment Offset to keep track of packet fragments. |
| Flags | Used with Identification and Fragment Offset during IPv4 fragmentation. |
| Fragment Offset | Helps identify and reorder fragments belonging to the original packet. |
| Time to Live (TTL) | An 8-bit value that limits the lifetime of a packet as it is forwarded through routers. |
| Protocol | An 8-bit field identifying the next-level protocol carried in the packet. |
| Header Checksum | Detects corruption in the IPv4 header. |
| Source IPv4 Address | A 32-bit address identifying the source host. The course describes this field as always containing a unicast address. |
| Destination IPv4 Address | A 32-bit address identifying the destination. The course lists unicast, multicast or broadcast addresses as possible destination types. |
| Options and Padding | Optional fields that are rarely used and are beyond the scope of this module. |

### 3.3 Differentiated Services (DS)

The **Differentiated Services (DS)** field was formerly known as the Type of Service (ToS) field.

It is 8 bits long and is divided into:

- **DSCP (Differentiated Services Code Point):** The six most significant bits.
- **ECN (Explicit Congestion Notification):** The two least significant bits.

The DS field is used to determine the priority of a packet.

### 3.4 Time to Live (TTL)

The **Time to Live (TTL)** field limits how long an IPv4 packet can continue travelling through a network.

- The source device sets the initial TTL value.
- Each router that processes the packet decreases the TTL by one.
- When the TTL reaches zero, the router discards the packet.
- The router sends an **ICMP Time Exceeded** message to the source IP address.

Because a router changes the TTL, it must also recalculate the IPv4 Header Checksum.

TTL helps prevent packets from circulating indefinitely through a network.

### 3.5 Protocol field

The **Protocol** field identifies the next-level protocol carried in the IPv4 packet. This allows the network layer to pass the payload to the appropriate upper-layer protocol.

Common values include:

| Protocol | IPv4 Protocol field value |
|---|---:|
| ICMP | 1 |
| TCP | 6 |
| UDP | 17 |

### 3.6 Header Checksum

The **Header Checksum** is used to detect corruption in the IPv4 header.

Routers recalculate this checksum when they change a field such as TTL.

### 3.7 Source and destination IPv4 addresses

The two most commonly referenced IPv4 header fields are:

- **Source IPv4 address:** Where the packet is coming from.
- **Destination IPv4 address:** Where the packet is going.

Both fields contain 32-bit addresses.

Typically, these addresses do not change while the packet travels from source to destination. An exception is when an IPv4 NAT device translates the addresses.

### 3.8 IPv4 fragmentation fields

The IPv4 header contains three fields used to keep track of fragments:

- **Identification**
- **Flags**
- **Fragment Offset**

A router may need to fragment an IPv4 packet when forwarding it from one medium to another with a smaller MTU. These fields help identify and keep track of the fragments so they can be reassembled.

The Options and Padding fields are rarely used and are outside the scope of this module.

---

## 4. IPv6 Packet

IPv6 was developed to overcome limitations of IPv4 and better support current and future network requirements.

### 4.1 Limitations of IPv4

The course identifies three major IPv4 issues:

#### IPv4 address depletion

IPv4 uses 32-bit addresses and provides approximately **4.29 billion unique addresses**.

The growing number of IP-enabled devices, always-on connections and internet users has increased demand for addresses.

#### Lack of end-to-end connectivity

Network Address Translation (NAT) allows multiple devices in a private network to share a public IPv4 address.

However, this hides internal host addresses behind the shared public address. This can cause problems for technologies and applications that require end-to-end connectivity.

#### Increased network complexity

NAT was intended as a transition mechanism while networks moved toward IPv6. Its different implementations add network complexity, can introduce latency and can make troubleshooting more difficult.

### 4.2 IPv6 overview

IPv6 uses **128-bit hierarchical addressing**, compared with the 32-bit address structure of IPv4.

The IPv6 address space contains:

`340,282,366,920,938,463,463,374,607,431,768,211,456`

This is approximately **340 undecillion addresses**.

The course highlights these improvements:

- **Increased address space:** 128-bit addresses provide a vastly larger address space than IPv4.
- **Improved packet handling:** The IPv6 base header is simplified and has fewer fields.
- **Eliminates the need for NAT for IPv4-style address conservation:** The large IPv6 address space removes the address-shortage reason for sharing public addresses through NAT.

### 4.3 IPv6 packet header

The IPv6 base header has a **fixed length of 40 bytes**.

A simplified header allows more efficient processing by routers. Some IPv4 fields were retained, some were renamed or moved, and others were removed. IPv6 also introduces the Flow Label field.

### 4.4 IPv6 header fields

| Field | Size | Description |
|---|---:|---|
| Version | 4 bits | Set to binary `0110`, identifying the packet as IPv6. |
| Traffic Class | 8 bits | Equivalent to the IPv4 Differentiated Services field. |
| Flow Label | 20 bits | Suggests that packets with the same flow label receive the same type of handling by routers. |
| Payload Length | 16 bits | Indicates the length of the data portion of the packet. It does not include the fixed 40-byte IPv6 header. |
| Next Header | 8 bits | Equivalent to the IPv4 Protocol field; identifies the type of header or upper-layer protocol that follows. |
| Hop Limit | 8 bits | Replaces the IPv4 TTL field. Each forwarding router decreases it by one. |
| Source IPv6 Address | 128 bits | Identifies the IPv6 address of the sending host. |
| Destination IPv6 Address | 128 bits | Identifies the IPv6 address of the receiving host. |

### 4.5 Hop Limit

The IPv6 **Hop Limit** field replaces the IPv4 TTL field.

- Each router that forwards the packet decreases the Hop Limit by one.
- When it reaches zero, the packet is discarded.
- An **ICMPv6 Time Exceeded** message is sent toward the source host.

### 4.6 No IPv6 header checksum

Unlike IPv4, IPv6 does not include a header checksum.

The course explains that checksum functions are performed at lower and upper layers. A router therefore does not need to recalculate an IPv6 header checksum each time it decreases the Hop Limit.

This simplifies router processing.

### 4.7 IPv6 extension headers

An IPv6 packet may contain **extension headers (EH)**.

Extension headers are optional and are placed between the IPv6 base header and the payload. They provide optional network-layer information and can be used for:

- Fragmentation
- Security
- Mobility support
- Other optional functions

Unlike IPv4, **routers do not fragment routed IPv6 packets**.

### 4.8 IPv4 and IPv6 header comparison

| IPv4 field | IPv6 field or treatment |
|---|---|
| Version | Version (retained) |
| Type of Service / DS | Traffic Class |
| Total Length | Payload Length |
| Time to Live (TTL) | Hop Limit |
| Protocol | Next Header |
| Source Address | Source IPv6 Address (retained concept) |
| Destination Address | Destination IPv6 Address (retained concept) |
| — | Flow Label (new in IPv6) |
| Internet Header Length (IHL) | Not included in the IPv6 base header |
| Identification, Flags, Fragment Offset | Not included in the IPv6 base header; fragmentation uses an extension header |
| Header Checksum | Not included in the IPv6 base header |
| Options and Padding | Optional IPv6 extension headers provide additional functions |

The main structural differences are:

- IPv4 has a variable-length header; IPv6 has a fixed 40-byte base header.
- IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses.
- IPv4 includes a header checksum; IPv6 does not.
- IPv4 uses TTL; IPv6 uses Hop Limit.
- IPv4 uses the Protocol field; IPv6 uses Next Header.
- IPv6 introduces the Flow Label field and supports optional extension headers.

---

## 5. Wireshark and Packet Header Observation

The course includes video activities showing sample IPv4 and IPv6 packet headers in **Wireshark**.

The purpose of these activities is to recognize packet-header fields in captured network traffic.

When inspecting a packet, pay attention to:

- The IP version.
- Source and destination IP addresses.
- TTL (IPv4) or Hop Limit (IPv6).
- The upper-layer protocol information.
- IPv4 header checksum information.
- IPv6 Traffic Class, Flow Label and Next Header fields.

The extracted course material identifies these as video activities; it does not include their full video transcripts.

---

## 6. Important Concepts to Remember

| Concept | Key point |
|---|---|
| Network Layer | OSI Layer 3; enables communication between hosts across networks. |
| IPv4 and IPv6 | Principal network layer communication protocols. |
| OSPF | Example of a routing protocol. |
| ICMP | Example of a network-layer messaging protocol. |
| Addressing | Identifies end devices using IP addresses. |
| Encapsulation | Adds an IP header to transport-layer data to create a packet. |
| Routing | Directs packets toward networks and destination hosts. |
| De-encapsulation | Removes the IP header at the destination network layer. |
| Hop | A router crossed by a packet on its path. |
| Connectionless | IP does not establish a dedicated end-to-end connection before sending. |
| Best Effort | IP does not guarantee packet delivery or retransmit lost packets. |
| Media Independent | IP can be carried over copper, fiber and wireless media. |
| MTU | Maximum size of the PDU that a medium can transport. |
| IPv4 | 32-bit addressing; header is at least 20 bytes and can be up to 60 bytes. |
| TTL | IPv4 field decreased by each router; packet is discarded at zero. |
| Protocol | IPv4 field identifying the next-level protocol, such as ICMP, TCP or UDP. |
| Header Checksum | Detects corruption in the IPv4 header. |
| IPv4 Fragmentation | Identification, Flags and Fragment Offset track fragments. |
| IPv6 | 128-bit addressing and a simplified 40-byte base header. |
| Traffic Class | IPv6 field corresponding to IPv4 DS. |
| Flow Label | New 20-bit IPv6 field for identifying a flow. |
| Payload Length | Length of IPv6 data, excluding the fixed base header. |
| Next Header | Identifies the next header or upper-layer protocol. |
| Hop Limit | IPv6 field corresponding to IPv4 TTL. |
| Extension Headers | Optional IPv6 headers placed between the base header and payload. |

---

## 7. Module Summary

Module 5 explains how the network layer enables end-to-end communication across networks.

The key ideas are:

1. The network layer is OSI Layer 3 and uses IP addressing to identify source and destination hosts.
2. Network-layer operations are addressing, encapsulation, routing and de-encapsulation.
3. IP is connectionless, best effort and media independent.
4. IPv4 packet headers contain fields used for addressing, packet handling, fragmentation and forwarding.
5. IPv6 was developed to address IPv4 limitations, especially address depletion and the complexity associated with NAT.
6. IPv6 uses 128-bit addresses and a simplified fixed 40-byte base header.
7. Routers decrease TTL in IPv4 packets and Hop Limit in IPv6 packets.

### Reflection

Understanding the network layer helps with troubleshooting because it explains how packets are addressed, encapsulated and forwarded between networks. It also helps distinguish IP-layer delivery from the reliability functions provided by other protocols, such as TCP.

---

## 8. Course Activities Referenced

The extracted course content includes these learning activities:

- Module introduction: why the network layer is important.
- Network layer characteristics and IP encapsulation.
- Connectionless, best-effort and media-independent behavior.
- IPv4 packet header and header fields.
- Video: sample IPv4 headers in Wireshark.
- IPv6 limitations, overview and packet header.
- Video: sample IPv6 headers in Wireshark.
- Network Layer Summary and reflection questions.

*This document consolidates the supplied Cisco Networking Academy Module 5 extracts. Quiz answer options and course navigation text have been omitted in favor of study notes.*
