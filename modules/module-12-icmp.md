# Module 12 – ICMP

> **Course:** Networking Devices and Initial Configuration  
> **Module objective:** Use various tools to test network connectivity.  
> **Main topics:** ICMP messages, `ping`, `traceroute` / `tracert`, and troubleshooting IPv4 and IPv6 connectivity.

## Contents

- [12.0 Introduction](#120-introduction)
- [12.1 ICMP Messages](#121-icmp-messages)
- [12.2 Ping and Traceroute Testing](#122-ping-and-traceroute-testing)
- [12.3 Packet Tracer Labs](#123-packet-tracer-labs)
  - [Lab 1 – Verify IPv4 and IPv6 Addressing](#lab-1--verify-ipv4-and-ipv6-addressing)
  - [Lab 2 – Use Ping and Traceroute to Test Network Connectivity](#lab-2--use-ping-and-traceroute-to-test-network-connectivity)
  - [Lab 3 – Use ICMP to Test and Correct Network Connectivity](#lab-3--use-icmp-to-test-and-correct-network-connectivity)
- [12.4 Quick Command Reference](#124-quick-command-reference)
- [12.5 Revision Checklist](#125-revision-checklist)

---

## 12.0 Introduction

A network can be configured correctly on paper but still have connectivity problems. Administrators need tools to check whether devices can communicate and to locate where a connection is failing.

This module introduces **ICMP**, the messages it provides, and two important troubleshooting tools:

- `ping` tests whether a destination can be reached.
- `traceroute` (called `tracert` on Windows and in the Packet Tracer PC command prompt) shows the path packets take through routers.

The module also applies these tools to both IPv4 and IPv6 networks.

## 12.1 ICMP Messages

### What is ICMP?

**ICMP (Internet Control Message Protocol)** provides error and informational messages when IP devices communicate.

IP is a **best-effort protocol**. It does not guarantee that every packet will reach its destination. ICMP provides feedback about certain problems that occur while IP packets are being processed.

ICMP does **not** make IP reliable. Its purpose is to report information about network conditions and errors.

There are two versions:

| Protocol | Used with | Purpose |
|---|---|---|
| ICMPv4 | IPv4 | Provides informational and error messages for IPv4. |
| ICMPv6 | IPv6 | Provides similar messages, plus additional IPv6 functionality. |

ICMP messages are not always permitted through a network. Security policies or firewalls can block them, so a failed ping does not automatically prove that the destination is offline.

### 1. Host Reachability – Echo Request and Echo Reply

An ICMP Echo Message is used to test whether a host can be reached.

1. The source sends an **Echo Request** to the destination.
2. If the destination is available and can reply, it sends an **Echo Reply**.
3. The `ping` utility uses these messages to test connectivity.

<pre>
PC-A  ---- ICMP Echo Request ---->  PC-B
PC-A  <--- ICMP Echo Reply -------  PC-B
</pre>

Example:

```text
ping 192.168.30.1
```

A successful reply indicates that the destination responded to the request.

### 2. Destination or Service Unreachable

If a host or gateway receives a packet that it cannot deliver, it can send an **ICMP Destination Unreachable** message to the source.

The message contains a code that gives more information about why delivery failed.

**Some ICMPv4 codes**

| Code | Meaning |
|---:|---|
| 0 | Net unreachable |
| 1 | Host unreachable |
| 2 | Protocol unreachable |
| 3 | Port unreachable |

**Some ICMPv6 codes**

| Code | Meaning |
|---:|---|
| 0 | No route to destination |
| 1 | Communication with the destination is administratively prohibited (for example, by a firewall) |
| 2 | Beyond scope of the source address |
| 3 | Address unreachable |
| 4 | Port unreachable |

The ICMPv6 codes are similar to, but not exactly the same as, the ICMPv4 codes.

### 3. Time Exceeded

Routers reduce the packet's hop counter as it is forwarded:

- IPv4 uses the **Time to Live (TTL)** field.
- IPv6 uses the **Hop Limit** field.

When a router reduces the IPv4 TTL to zero, it discards the packet and sends an ICMPv4 **Time Exceeded** message back to the source.

For IPv6, the router does the equivalent when the Hop Limit expires. It sends an ICMPv6 Time Exceeded message.

Traceroute deliberately uses this behaviour to discover routers along a path.

### 4. Additional ICMPv6 Messages – Neighbor Discovery

ICMPv6 includes the **Neighbor Discovery Protocol (ND or NDP)**. It provides messages used between IPv6 routers and hosts, and between IPv6 devices.

| Message | Name | Main purpose in the course material |
|---|---|---|
| RS | Router Solicitation | A host requests router information. |
| RA | Router Advertisement | A router advertises IPv6 network information to hosts. |
| NS | Neighbor Solicitation | Used for IPv6 neighbor discovery, address resolution, and duplicate address detection. |
| NA | Neighbor Advertisement | Used to respond to neighbor solicitations and provide neighbor information. |

**Router Advertisement (RA)**

- IPv6-enabled routers send RA messages periodically (the course describes an interval of 200 seconds).
- An RA can provide a prefix, prefix length, DNS address, and domain name.
- A host using **SLAAC (Stateless Address Autoconfiguration)** can use the RA information to configure its IPv6 address.
- The host uses the **link-local address of the router that sent the RA** as its default gateway.
- The course example shows the router sending an RA to `FF02::1`, the all-nodes multicast address.

ICMPv6 Neighbor Discovery also includes a **Redirect** message, which has a similar function to the redirect message in ICMPv4.

## 12.2 Ping and Traceroute Testing

### 1. `ping` – Test Connectivity

`ping` is an IPv4 and IPv6 testing utility. It sends ICMP Echo Requests and waits for Echo Replies.

For every reply, ping displays information including the time taken for the request to reach the destination and for the reply to return. This is the **round-trip time (RTT)**.

After sending its requests, ping provides a summary that includes:

- The success rate.
- The average round-trip time.

If no reply arrives before the timeout, ping reports that no response was received. Possible explanations include a connectivity problem or a security rule that blocks ICMP.

**Important:** The first ping can time out because the device may need to perform address resolution (ARP for IPv4 or Neighbor Discovery for IPv6) before it can send the Echo Request. Try the test again before assuming the network is broken.

### 2. Three Useful Ping Tests

#### A. Ping the loopback address

Loopback tests the local host's IP configuration at the network layer. It does not send traffic to another device.

| IP version | Loopback address |
|---|---|
| IPv4 | `127.0.0.1` |
| IPv6 | `::1` |

Examples:

```text
ping 127.0.0.1
ping ::1
```

A reply indicates that IP is properly installed and working on the local host.

A loopback reply does **not** prove that:

- The host's IP address is correct.
- The subnet mask or prefix is correct.
- The default gateway is correct.
- The physical network connection is working.

An error indicates that TCP/IP is not operational on the host.

#### B. Ping the default gateway

Ping the IP address of the router interface configured as the host's default gateway.

A successful reply indicates that the host can communicate on the local network with the router interface acting as its gateway.

If the gateway does not reply:

- Check whether the host has the correct default gateway configured.
- Check the router interface and local connection.
- Test another known working host on the same local network.
- Remember that security settings may block ping even when the interface is working.

#### C. Ping a remote host

Ping an operational host on another network.

A successful remote ping verifies a larger part of the network, including:

- Local network communication.
- The default gateway.
- The routers in the path.
- The remote host's ability to respond.

A failed remote ping may indicate a routing or connectivity problem, but ICMP filtering can also prevent a reply.

### 3. `traceroute` / `tracert` – Test the Path

Ping tells you whether a destination responds, but it does not show the routers between the source and destination.

**Traceroute** displays the hops that respond along the path. On Windows and in the Packet Tracer PC command prompt, the command is `tracert`.

Example:

```text
tracert 10.10.1.20
```

Traceroute provides:

- The routers (hops) reached along the path.
- The round-trip time for each hop.
- An indication when a hop does not reply.

An asterisk (`*`) indicates a lost or unanswered probe. This does not always mean the router is broken; the router may be configured not to answer traceroute probes.

High response times or packet loss at a particular hop can indicate that the router or its connections are under stress.

### 4. How Traceroute Uses TTL and Hop Limit

Traceroute discovers the path by sending probes with progressively increasing TTL or Hop Limit values.

1. The first probe uses a TTL of `1`.
2. The first router reduces it to zero, discards the packet, and sends an ICMP Time Exceeded message. Traceroute learns the first hop.
3. The next probe uses TTL `2`, allowing it to reach the second router before expiring.
4. The value increases (`3`, `4`, and so on) until the destination is reached or a predefined maximum is reached.
5. When the destination is reached, it responds with an ICMP Echo Reply or, depending on the traceroute method, an ICMP Port Unreachable message rather than another Time Exceeded message.

IPv4 uses TTL. IPv6 uses Hop Limit.

## 12.3 Packet Tracer Labs

The supplied Module 12 files contain three Packet Tracer activities. The notes below record each activity's purpose, workflow, and the addressing or findings included in the extracted lab material. They do not assume any additional personal lab results that were not present in the extracts.

### Lab 1 – Verify IPv4 and IPv6 Addressing

**Objectives**

1. Complete the addressing table for the end devices.
2. Test IPv4 and IPv6 connectivity with ping.
3. Discover the path using traceroute.

**Scenario**

The activity uses a dual-stack network. Dual-stack allows IPv4 and IPv6 to operate on the same network.

#### Step 1 – Verify the addressing information

On each PC, open the Command Prompt and collect the addressing information:

```text
ipconfig /all
ipv6config /all
```

Use the output to record the IP address, subnet mask or prefix, and default gateway.

**End-device addressing from the lab's completed answer table**

| Device | IPv4 address | Subnet mask | IPv4 default gateway | IPv6 address | IPv6 default gateway |
|---|---|---|---|---|---|
| PC1 | `10.10.1.100` | `255.255.255.224` | `10.10.1.97` | `2001:db8:1:1::a/64` | `fe80::1` |
| PC2 | `10.10.1.20` | `255.255.255.240` | `10.10.1.17` | `2001:db8:1:4::a/64` | `fe80::3` |

#### Step 2 – Test IPv4 connectivity

From PC1, ping PC2's IPv4 address. Then repeat in the opposite direction.

```text
PC1> ping 10.10.1.20
PC2> ping 10.10.1.100
```

The extracted lab answer indicates that both tests should succeed.

#### Step 3 – Test IPv6 connectivity

From PC1, ping PC2's IPv6 address. Then repeat from PC2 to PC1.

```text
PC1> ping 2001:db8:1:4::a
PC2> ping 2001:db8:1:1::a
```

The extracted lab answer indicates that both tests should succeed.

#### Step 4 – Trace the IPv4 path

From PC1, trace the route to PC2:

```text
PC> tracert 10.10.1.20
```

The addresses recorded in the lab answer are:

| Hop | Address | Associated interface |
|---:|---|---|
| 1 | `10.10.1.97` | R1 – G0/0 |
| 2 | `10.10.1.5` | R2 – S0/0/0 |
| 3 | `10.10.1.10` | R3 – S0/0/1 |
| 4 | `10.10.1.20` | PC2 – NIC |

From PC2, trace back to PC1:

```text
PC> tracert 10.10.1.100
```

| Hop | Address | Associated interface |
|---:|---|---|
| 1 | `10.10.1.17` | R3 – G0/0 |
| 2 | `10.10.1.9` | R2 – S0/0/1 |
| 3 | `10.10.1.6` | R1 – S0/0/1 |
| 4 | `10.10.1.100` | PC1 – NIC |

#### Step 5 – Trace the IPv6 path

From PC1 to PC2:

```text
PC> tracert 2001:db8:1:4::a
```

| Hop | Address | Associated interface |
|---:|---|---|
| 1 | `2001:db8:1:1::1` | R1 – G0/0 |
| 2 | `2001:db8:1:2::1` | R2 – S0/0/0 |
| 3 | `2001:db8:1:3::2` | R3 – S0/0/1 |
| 4 | `2001:db8:1:4::a` | PC2 – NIC |

From PC2 to PC1:

```text
PC> tracert 2001:db8:1:1::a
```

| Hop | Address | Associated interface |
|---:|---|---|
| 1 | `2001:db8:1:4::1` | R3 – G0/0 |
| 2 | `2001:db8:1:3::1` | R2 – S0/0/1 |
| 3 | `2001:db8:1:2::2` | R1 – S0/0/1 |
| 4 | `2001:db8:1:1::a` | PC1 – NIC |

**What this lab demonstrates:** ping verifies end-to-end communication, while traceroute shows the router interfaces along the path. The path is not necessarily the same in both directions.

### Lab 2 – Use Ping and Traceroute to Test Network Connectivity

**Objectives**

- Test and restore IPv4 connectivity.
- Test and restore IPv6 connectivity.
- Use address information, ping, traceroute, and router show commands to isolate problems.

This activity begins with connectivity issues. The goal is to identify the failing configuration, correct it, and verify that connectivity is restored.

#### Part 1 – Test and restore IPv4 connectivity

1. On PC1 and PC3, run `ipconfig /all` and record their IPv4 address, subnet mask, and default gateway.
2. Ping between PC1 and PC3. The initial ping is expected to fail.
3. From PC1, trace the route to PC3. The last successful IPv4 address shown in the lab answer is `10.10.1.97`.
4. From PC3, trace the route to PC1. The last successful address shown is `10.10.1.17`.
5. Stop a long-running trace with `Ctrl+C`.
6. On R1 and R3, inspect the interfaces and connected routes:

```cisco
show ip interface brief
show ip route
```

7. On R2, inspect its interface addresses:

```cisco
show ip interface brief
```

**Finding recorded in the lab:** R2's `Serial 0/0/0` interface is configured with the wrong IPv4 address.

**Correction recorded in the lab:** Configure the correct address `10.10.1.5` on R2's `Serial 0/0/0` interface, using the subnet mask from the addressing table (`255.255.255.252`).

Example interface configuration:

```cisco
enable
configure terminal
interface serial 0/0/0
ip address 10.10.1.5 255.255.255.252
no shutdown
end
```

Only apply the example when the interface and addressing table in the activity match. Then repeat the ping tests from PC1 to PC3 and PC3 to PC1.

#### Part 2 – Test and restore IPv6 connectivity

1. On PC2 and PC4, run `ipv6config /all` and record their IPv6 addresses, prefixes, and default gateways.
2. Test connectivity between PC2 and PC4. The initial ping is expected to fail.
3. Trace the route from each PC to the other and compare the last responding hop.
4. On R3, inspect the IPv6 interfaces:

```cisco
show ipv6 interface brief
```

**Finding recorded in the lab:** PC4 is configured with the wrong default gateway.

**Correction recorded in the lab:** Set PC4's IPv6 default gateway to R3's link-local address:

```text
FE80::3
```

After changing the gateway, ping between PC2 and PC4 again in both directions to verify connectivity.

**Troubleshooting lesson:** If a trace reaches the router at the edge of the destination network but cannot reach the end device, check the destination host's addressing and default gateway. A wrong default gateway can prevent return traffic from getting back to the source.

### Lab 3 – Use ICMP to Test and Correct Network Connectivity

**Objectives**

- Use ICMP to locate connectivity issues.
- Configure network devices to correct connectivity issues.

**Scenario**

Users report that some network resources cannot be reached. The task is to determine which hosts are reachable, trace the path to an unreachable host, locate the specific configuration errors, and restore connectivity. All hosts should be able to communicate with one another and with the Corporate Server.

**Workflow**

1. Wait until all topology link lights are green.
2. Choose a host and use `ping` to test which other hosts it can reach.
3. When a host is unreachable, use `tracert` / trace to identify the last responding hop and narrow down where the issue may be.
4. Inspect the relevant device configurations and identify the specific error.
5. Correct the configuration.
6. Repeat the ping tests to verify that connectivity has been restored.

**Addressing information included in the lab**

| Device | Interface | Address | Mask / Prefix | Default gateway |
|---|---|---|---|---|
| RTR-1 | G0/0/0 | `192.168.1.1` | `255.255.255.0` | N/A |
| RTR-1 | G0/0/0 | `2001:db8:4::1` | `/64` | N/A |
| RTR-1 | S0/1/0 | `10.10.2.2` | `255.255.255.252` | N/A |
| RTR-1 | S0/1/0 | `2001:db8:2::2` | `/126` | N/A |
| RTR-1 | S0/1/1 | `10.10.3.1` | `255.255.255.252` | N/A |
| RTR-1 | S0/1/1 | `2001:db8:3::1` | `/126` | N/A |
| RTR-2 | G0/0/0 | `10.10.1.1` | `255.255.255.0` | N/A |
| RTR-2 | G0/0/1 | `2001:db8:1::1` | `/64` | N/A |
| RTR-2 | S0/1/0 | `10.10.2.1` | `255.255.255.252` | N/A |
| RTR-2 | S0/1/0 | `2001:db8:2::1` | `/126` | N/A |
| RTR-3 | G0/0/0 | `10.10.5.1` | `255.255.255.0` | N/A |
| RTR-3 | G0/0/1 | `2001:db8:5::1` | `/64` | N/A |
| RTR-3 | S0/1/0 | `10.10.3.2` | `255.255.255.252` | N/A |
| RTR-3 | S0/1/0 | `2001:db8:3::2` | `/126` | N/A |
| PC-1 | NIC | `10.10.1.10` | `255.255.255.0` | `10.10.1.1` |
| Laptop A | NIC | `10.10.1.20` | `255.255.255.0` | `10.10.1.1` |
| PC-2 | NIC | `2001:db8:1::10` | `/64` | `fe80::1` |
| PC-3 | NIC | `2001:db8:1::20` | `/64` | `fe80::1` |
| PC-4 | NIC | `10.10.5.10` | `255.255.255.0` | `10.10.5.1` |
| Server 1 | NIC | `10.10.5.20` | `255.255.255.0` | `10.10.5.1` |
| Laptop B | NIC | `2001:db8:5::10` | `/64` | `fe80::1` |
| Laptop C | NIC | `2001:db8:5::20` | `/64` | `fe80::1` |
| Corporate Server | NIC | `203.0.113.100` | `255.255.255.0` | `203.0.113.1` |
| Corporate Server | NIC | `2001:db8:acad::100` | `/64` | `fe80::1` |

The supplied extract gives the objective and troubleshooting workflow, but it does not include a completed list of the specific configuration mistakes and fixes for this activity. Record the actual faults you discover in Packet Tracer rather than assuming or inventing them.

## 12.4 Quick Command Reference

| Command | Where / purpose |
|---|---|
| `ping 127.0.0.1` | Test the local IPv4 loopback. |
| `ping ::1` | Test the local IPv6 loopback. |
| `ping <IPv4-address>` | Test reachability of an IPv4 destination. |
| `ping <IPv6-address>` | Test reachability of an IPv6 destination. |
| `tracert <destination>` | Show the path from a Packet Tracer PC / Windows host. |
| `ipconfig /all` | Display IPv4 configuration on the PC. |
| `ipv6config /all` | Display IPv6 configuration in Packet Tracer PC. |
| `show ip interface brief` | Check IPv4 interface addresses and status on a Cisco router. |
| `show ipv6 interface brief` | Check IPv6 interface addresses and status on a Cisco router. |
| `show ip route` | Display the IPv4 routing table. |
| `Ctrl+C` | Stop a long-running trace in the PC command prompt. |

## 12.5 Revision Checklist

- [ ] Explain what ICMP does and why it is used.
- [ ] Distinguish ICMPv4 from ICMPv6.
- [ ] Explain Echo Request and Echo Reply.
- [ ] Recognize Destination Unreachable and understand that its code explains the reason.
- [ ] Explain how TTL and Hop Limit work with Time Exceeded messages.
- [ ] Name the four ICMPv6 Neighbor Discovery messages: RS, RA, NS, and NA.
- [ ] Explain how an RA supports SLAAC and provides a router's link-local address as the default gateway.
- [ ] Use ping to test loopback, the default gateway, and a remote host.
- [ ] Explain why the first ping can time out and why a failed ping may be caused by security filtering.
- [ ] Explain the difference between ping and traceroute.
- [ ] Explain how traceroute uses increasing TTL / Hop Limit values to discover hops.
- [ ] Use `ipconfig /all`, `ipv6config /all`, `show ip interface brief`, `show ipv6 interface brief`, and `show ip route` during troubleshooting.
- [ ] Follow a methodical troubleshooting process: test, trace, inspect, correct, and test again.

## Key Takeaways

- **ICMP reports information and errors; it does not make IP reliable.**
- **Ping tests reachability.** It uses Echo Request and Echo Reply messages.
- **Traceroute shows the path.** It uses TTL / Hop Limit expiry and ICMP Time Exceeded messages to discover hops.
- **A failed ping is not always proof of a broken network.** ICMP may be filtered, or the first ping may time out during address resolution.
- **Test both IPv4 and IPv6.** A device can have one working while the other has a configuration problem.
- **Verify after every fix.** Repeat the tests to confirm that connectivity is restored.

---

## Source Files

These notes were prepared from the supplied Cisco Networking Academy Module 12 extracts and Packet Tracer activity text files:

- 12.0 Introduction
- 12.1 ICMP Messages
- 12.2 Ping and Traceroute Testing
- 12.3 ICMP Summary
- Packet Tracer – Verify IPv4 and IPv6 Addressing
- Packet Tracer – Use Ping and Traceroute to Test Network Connectivity
- Packet Tracer – Use ICMP to Test and Correct Network Connectivity