# Module 7: Address Resolution

**Course:** Cisco Networking Academy – Networking Devices and Initial Configuration  
**Module:** 7 – Address Resolution  
**Module objective:** Explain how ARP enables communication on a local area network.

---

## 1. Why Address Resolution Is Needed

When a device sends data over an Ethernet network, it needs two kinds of addresses:

- **IPv4 address (Layer 3):** Identifies the device at the network layer.
- **MAC address (Layer 2):** Identifies the Ethernet interface that should receive the frame on the local network.

A device may know the destination's IPv4 address but not its MAC address. **Address Resolution Protocol (ARP)** solves this problem for IPv4 on a local network.

ARP has two basic functions:

1. Resolving IPv4 addresses to MAC addresses.
2. Maintaining a table of IPv4-to-MAC-address mappings.

**Remember:** ARP does not find a domain name's IP address. DNS does that. ARP maps an IPv4 address to a MAC address.

## 2. The ARP Table (ARP Cache)

Each device keeps an ARP table, also called an **ARP cache**, in RAM.

The table stores mappings between IPv4 addresses and MAC addresses. Each row connects one IPv4 address with its corresponding MAC address.

Example:

| IPv4 address | MAC address |
|---|---|
| 192.168.1.1 | 00-37-73-EA-B1-7A |
| 192.168.1.9 | 90-4C-E5-BE-15-63 |

When a device needs to build an Ethernet frame, it checks its ARP table first.

- **Mapping found:** The device uses the matching MAC address.
- **Mapping not found:** The device sends an ARP request to discover the MAC address.

### 2.1 Same network or remote network?

The device does not always look up the destination host's MAC address. It depends on where the destination is located.

**When the destination is on the same local network:**

1. The device checks its ARP table for the destination host's IPv4 address.
2. If the mapping is missing, it sends an ARP request for that host.
3. It uses the host's MAC address in the Ethernet frame.

**When the destination is on another network:**

1. The device recognises that the destination IPv4 address is remote.
2. It checks its ARP table for the IPv4 address of the **default gateway**.
3. If the gateway's MAC address is not cached, it sends an ARP request for the gateway.
4. It sends the Ethernet frame to the router's MAC address.

The original packet still has the remote host's IPv4 address as its destination. The Ethernet frame is addressed to the local router so the router can forward the packet.

**Example from the Cisco activity:**

A device at 172.16.31.2 pings a remote device at 10.10.10.1. The ARP request asks for the MAC address associated with the local gateway, 172.16.31.1, not the remote address 10.10.10.1.

Why? The remote device is not on the local network. The first Ethernet destination is the default gateway.

## 3. ARP Request

An **ARP request** is sent when a device needs the MAC address for an IPv4 address and does not already have that mapping in its ARP table.

The request is sent as an Ethernet broadcast so all devices on the local network can receive and check it.

### 3.1 Important fields in the Ethernet frame

| Field | Value or meaning |
|---|---|
| Destination MAC | FF-FF-FF-FF-FF-FF (broadcast) |
| Source MAC | MAC address of the device sending the request |
| Type | 0x0806 (identifies ARP) |

ARP messages are encapsulated directly in an Ethernet frame. **There is no IPv4 header around an ARP message.**

### 3.2 What happens to the request?

1. The sender broadcasts the ARP request.
2. The switch floods the broadcast out its other ports, except the port where the request arrived.
3. Devices on the local network receive and inspect the request.
4. Each device checks whether the target IPv4 address matches its own.
5. Only the device that owns the target IPv4 address responds.

A router does not forward the ARP broadcast out its other interfaces. ARP requests stay on the local network segment.

## 4. ARP Reply

The device whose IPv4 address matches the request sends an **ARP reply**.

The reply is normally unicast to the device that originally sent the request.

| Field | ARP reply |
|---|---|
| Destination MAC | MAC address of the original requester |
| Source MAC | MAC address of the device sending the reply |
| Type | 0x0806 (identifies ARP) |

After receiving the reply:

1. The original sender learns the target device's MAC address.
2. It adds the IPv4-to-MAC mapping to its ARP table.
3. It can now build and send the Ethernet frame using the discovered MAC address.

If no device responds to the ARP request, the sender cannot build the required Ethernet frame for that next hop, so the packet is dropped.

### 4.1 Request versus reply

| ARP request | ARP reply |
|---|---|
| Broadcast | Unicast to the requester |
| Destination MAC is FF-FF-FF-FF-FF-FF | Destination MAC is the requester's MAC |
| Asks who has a particular IPv4 address | Supplies the matching MAC address |
| Switch floods it to other ports | Switch forwards it toward the requester |

**Easy memory tip:** Request = ask everyone. Reply = answer the requester.

## 5. A Simple ARP Example

Cisco's example shows four hosts connected to the same switch:

| Host | IPv4 address |
|---|---|
| H1 | 192.168.1.5/24 |
| H2 | 192.168.1.6/24 |
| H3 | 192.168.1.8/24 |
| H4 | 192.168.1.7/24 |

H1 wants to send information to H4. H1 knows H4's IPv4 address (192.168.1.7), but does not know H4's MAC address.

1. H1 checks its ARP table.
2. If the mapping is missing, H1 broadcasts an ARP request asking for the MAC address of 192.168.1.7.
3. H2 and H3 receive the request but do not respond because the target IPv4 address is not theirs.
4. H4 recognises its own IPv4 address and replies with its MAC address.
5. H1 stores the mapping in its ARP table and can send the Ethernet frame to H4.

## 6. ARP Cache Entries and Commands

ARP entries do not necessarily stay in the table forever.

### 6.1 Dynamic entries

ARP entries are time-stamped. If an entry is not used for a specified period, the device removes it from the ARP cache. The time depends on the operating system.

The Cisco material gives **15 to 45 seconds** as an example for newer Windows operating systems.

If the entry is removed and the device needs the MAC address again, ARP request and reply take place again.

### 6.2 Static entries

A static ARP mapping can be entered manually.

- Static entries do not expire automatically.
- They must be removed manually.
- The Cisco material notes that static ARP entries are rarely used.

### 6.3 Useful commands

| Device / tool | Command | Purpose |
|---|---|---|
| Windows PC | **arp -a** | Displays the PC's ARP cache |
| Windows PC / Packet Tracer PC | **arp -d** | Clears ARP cache entries for the activity |
| Cisco router | **show ip arp** | Displays the router's ARP table |
| Packet Tracer router activity | **show arp** | Used in the supplied activity to examine the router's ARP entries |
| Cisco switch | **show mac-address-table** | Displays learned MAC addresses and their switch ports |

**Important difference:**

- An **ARP table** maps IPv4 addresses to MAC addresses.
- A **switch MAC address table** maps MAC addresses to switch ports.

They are not the same table. A switch learns MAC addresses from Ethernet frames and records the port on which each source MAC address was received.

## 7. ARP and Remote Communication

Suppose a PC wants to contact an IPv4 address on another network.

The PC cannot send the Ethernet frame directly to the remote host's MAC address. The remote MAC address is not used on the local Ethernet segment.

Instead:

1. The PC identifies that the destination IPv4 address is on a different network.
2. It looks for the default gateway's IPv4-to-MAC mapping in its ARP table.
3. If needed, it sends an ARP request to discover the gateway's MAC address.
4. It creates an Ethernet frame addressed to the gateway's MAC address.
5. The packet inside that frame is still addressed to the remote host's IPv4 address.

This is why the ARP request in the Packet Tracer remote-communication activity targets 172.16.31.1 (the gateway), even though the ping destination is 10.10.10.1.

## 8. ARP Broadcasts and Security

### 8.1 ARP broadcasts and network performance

Every device on the local network receives and processes an ARP request because it is a broadcast.

Usually, ARP broadcasts have little effect on network performance. However, if many devices start up and request network services at the same time, a large number of ARP broadcasts can briefly reduce performance.

After devices have learned the MAC addresses they need, the impact is reduced.

### 8.2 ARP spoofing / ARP poisoning

ARP can create a security risk.

In an **ARP spoofing** or **ARP poisoning** attack, a threat actor sends a false ARP reply claiming that an IPv4 address belongs to the threat actor's MAC address. For example, the false reply might claim to be the default gateway.

If a device accepts the incorrect mapping, it may send traffic to the wrong MAC address.

Enterprise switches can include a protection feature called **Dynamic ARP Inspection (DAI)**. The Cisco course notes that DAI is beyond the scope of this module.

For this course, remember the concept: ARP poisoning causes a device to store an incorrect IPv4-to-MAC mapping.

## 9. ARP and IPv6

ARP is used for IPv4.

IPv6 uses **ICMPv6 Neighbor Discovery (ND)** for a similar purpose. It uses messages called:

- Neighbor Solicitation
- Neighbor Advertisement

Do not describe IPv6 address resolution as ARP. The course treats Neighbor Discovery as the IPv6 equivalent process.

## 10. Practical Activities from Module 7

The uploaded Cisco activities use Packet Tracer and Wireshark to show ARP in action.

### 10.1 Packet Tracer — Examine the ARP Table

The activity has three objectives:

1. Examine an ARP request.
2. Examine a switch MAC address table.
3. Examine the ARP process in remote communications.

**Part 1: Examine an ARP request**

- Clear the PC's ARP table with **arp -d**.
- Use Simulation mode.
- Ping 172.16.31.3 from 172.16.31.2.
- Observe the ARP broadcast and the reply.
- After the reply, check the ARP table with **arp -a**.

The activity demonstrates that the ICMP packet waits while the device discovers the required MAC address.

**Part 2: Examine a switch MAC address table**

- Generate traffic with the ping commands in the activity.
- On the switch, use **show mac-address-table**.
- Compare the learned MAC addresses with the addressing table.

The activity also shows why two MAC addresses can be associated with one switch port: both devices are connected through an access point that uses that port.

**Part 3: Examine ARP for remote communication**

- From 172.16.31.2, ping the remote address 10.10.10.1.
- Check the ARP table.
- The new mapping is for the local gateway, 172.16.31.1.

The ARP request targets the gateway because the remote destination is reached through the router.

### 10.2 Lab — View ARP Traffic in Wireshark

The lab's objectives are to:

- Capture and analyse ARP data.
- View ARP cache entries on a PC.

Basic workflow from the lab:

1. Use **ipconfig /all** to find the PC's active network adapter, IPv4 address, MAC address (Physical Address), and default gateway.
2. Open Wireshark and select the active network interface.
3. Enter **arp** in the display filter.
4. Start the capture.
5. Ping the default gateway and another device on the local network.
6. Stop the capture.
7. Select an ARP request and inspect the Ethernet II source and destination MAC addresses.
8. Inspect the ARP request's target IPv4 address.
9. Find the matching ARP reply and inspect its Ethernet II and ARP details.
10. Use **arp -a** in Command Prompt to view the PC's ARP cache.

What to notice:

- The ARP request is a broadcast.
- Its source MAC address should match the sending PC's interface.
- The ARP reply is not a broadcast; it is sent to the requester's MAC address.
- The reply contains the responding device's MAC address.
- The ARP cache shows known IPv4-to-MAC mappings.

Wireshark shows captured traffic in three sections:

1. The top section lists captured frames.
2. The middle section shows the selected frame separated by protocol layers.
3. The bottom section shows raw frame data in hexadecimal and decimal form.

## 11. Module Summary

- ARP resolves IPv4 addresses to MAC addresses.
- ARP also maintains a table of IPv4-to-MAC mappings.
- The ARP table (cache) is stored temporarily in RAM.
- A device checks its ARP table before sending a frame.
- If the required mapping is missing, the device sends an ARP request.
- An ARP request is sent in an Ethernet broadcast frame with destination MAC FF-FF-FF-FF-FF-FF.
- The Ethernet Type field for ARP is 0x0806.
- A switch floods an ARP broadcast out all ports except the port where it arrived.
- A router does not forward the ARP broadcast out its other interfaces.
- Only the device with the requested IPv4 address sends the ARP reply.
- The ARP reply is unicast to the original requester.
- For a remote destination, the sender resolves the MAC address of its default gateway.
- Dynamic ARP entries expire; static entries must be removed manually.
- **arp -a** displays a Windows PC's ARP cache.
- **show ip arp** displays a Cisco router's ARP table.
- **show mac-address-table** displays a switch's learned MAC-to-port entries.
- ARP spoofing / poisoning can insert an incorrect IP-to-MAC mapping.
- IPv6 uses ICMPv6 Neighbor Discovery instead of ARP.

---

## 12. Quick Revision Checklist

- [ ] Explain why ARP is needed.
- [ ] Explain the two functions of ARP.
- [ ] Explain what information an ARP table stores and where it is stored.
- [ ] Explain when a device sends an ARP request.
- [ ] Recognise the broadcast destination MAC address FF-FF-FF-FF-FF-FF.
- [ ] Recognise the ARP Ethernet Type value 0x0806.
- [ ] Explain why an ARP request is broadcast but an ARP reply is unicast.
- [ ] Explain how a switch handles an ARP broadcast.
- [ ] Explain why a router does not forward an ARP broadcast to another network.
- [ ] Explain why a host resolves the default gateway's MAC address for a remote destination.
- [ ] Distinguish an ARP table from a switch MAC address table.
- [ ] Recognise the commands arp -a, arp -d, show ip arp, and show mac-address-table.
- [ ] Explain dynamic and static ARP entries.
- [ ] Describe ARP spoofing / poisoning at a high level.
- [ ] Recognise ICMPv6 Neighbor Discovery as the IPv6 equivalent process.

---

## Source Material

These notes are based on the supplied Cisco Networking Academy Module 7 materials:

- 7.0 Introduction.
- 7.1 ARP, including ARP overview, functions, requests, replies, remote communication, ARP cache entries, ARP tables, broadcasts, and spoofing.
- 7.2 Address Resolution Summary.
- Packet Tracer — Examine the ARP Table.
- Lab — View ARP Traffic in Wireshark.

The practical activities are summarised for revision. Device addresses and command examples are retained from the supplied course materials where applicable.
