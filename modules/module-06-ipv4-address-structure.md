# Module 6: IPv4 Address Structure

**Course:** Cisco Networking Academy – Networking Devices and Initial Configuration  
**Module:** 6 – IPv4 Address Structure  
**Module objective:** Calculate an IPv4 subnetting scheme to efficiently segment a network.

---

## 1. Introduction

This module explores IPv4 addressing in more detail, with a focus on understanding how an IPv4 address is divided into a **network portion** and a **host portion**.

The module covers:

- Network and host portions of an IPv4 address.
- The purpose and structure of a subnet mask.
- Prefix length (slash notation).
- Logical ANDing to determine the network address.

Understanding these concepts helps identify which network a host belongs to.

---

## 2. IPv4 Address Structure

An IPv4 address is a **32-bit hierarchical address** consisting of two parts:

1. **Network portion:** Identifies the network.
2. **Host portion:** Identifies a specific host within that network.

An IPv4 address is commonly written in dotted-decimal notation as four octets.

### 2.1 Network portion

The bits in the network portion must be identical for all devices that belong to the same network.

If two hosts have the same bit pattern in the network portion, as determined by their subnet masks, they belong to the same network.

### 2.2 Host portion

The bits in the host portion identify an individual host within a network.

The host portion must be unique for each host on that network.

### 2.3 Example: Identify the network and host portions

Consider the IPv4 address:

**192.168.10.10**

Its binary representation is:

    11000000.10101000.00001010.00001010

With a **/24** prefix, the first 24 bits are the network portion and the final 8 bits are the host portion.

| Portion | Binary | Decimal representation |
|---|---|---|
| Network | 11000000.10101000.00001010 | 192.168.10 |
| Host | 00001010 | 10 |

The network/host boundary depends on the subnet mask or prefix length. It is not automatically placed after the third octet for every IPv4 address.

---

## 3. The Subnet Mask

A host needs an IPv4 address and a subnet mask.

- **IPv4 address:** The unique IPv4 address assigned to the host.
- **Subnet mask:** Identifies which bits of the IPv4 address belong to the network portion and which belong to the host portion.

A default gateway address is needed to reach remote networks. A DNS server address is needed to translate domain names into IP addresses.

### 3.1 How a subnet mask is structured

An IPv4 subnet mask is 32 bits long, just like an IPv4 address.

A valid subnet mask consists of:

- A consecutive sequence of **1** bits for the network portion.
- Followed by a consecutive sequence of **0** bits for the host portion.

Example:

Subnet mask: **255.255.255.0**

Binary:

    11111111.11111111.11111111.00000000

The first 24 bits are network bits, and the final 8 bits are host bits.

### 3.2 Associating an IPv4 address with its subnet mask

The subnet mask is compared with the IPv4 address bit by bit, from left to right.

The subnet mask does **not** contain the network portion or host portion itself. It tells the computer where to find those portions in the IPv4 address.

The process used to determine the network address is called **logical ANDing**.

---

## 4. Prefix Length (Slash Notation)

Writing a full subnet mask in dotted-decimal notation can be cumbersome. An alternative is **prefix length**, also called slash notation.

The prefix length is the number of bits set to **1** in the subnet mask.

It is written as a forward slash followed by the number of network bits.

For example:

- Subnet mask: **255.255.255.0**
- Binary: **11111111.11111111.11111111.00000000**
- Number of 1 bits: **24**
- Prefix length: **/24**

An IPv4 address and prefix length are written together without a space:

**192.168.10.10/24**

### 4.1 Common subnet masks and prefix lengths

| Subnet mask | 32-bit binary mask | Prefix length |
|---|---|---:|
| 255.0.0.0 | 11111111.00000000.00000000.00000000 | /8 |
| 255.255.0.0 | 11111111.11111111.00000000.00000000 | /16 |
| 255.255.255.0 | 11111111.11111111.11111111.00000000 | /24 |
| 255.255.255.128 | 11111111.11111111.11111111.10000000 | /25 |
| 255.255.255.192 | 11111111.11111111.11111111.11000000 | /26 |
| 255.255.255.224 | 11111111.11111111.11111111.11100000 | /27 |
| 255.255.255.240 | 11111111.11111111.11111111.11110000 | /28 |
| 255.255.255.248 | 11111111.11111111.11111111.11111000 | /29 |
| 255.255.255.252 | 11111111.11111111.11111111.11111100 | /30 |

**How to calculate a prefix length:** Convert the subnet mask into binary and count all the **1** bits.

For example, 255.255.255.224:

- First octet: 8 ones.
- Second octet: 8 ones.
- Third octet: 8 ones.
- Fourth octet: 224 = 11100000, which has 3 ones.

Total: 8 + 8 + 8 + 3 = **27**, so the prefix is **/27**.

---

## 5. Determining the Network Address: Logical AND

A logical AND is a Boolean operation used to determine the network address.

Each bit of the IPv4 address is compared with the corresponding bit of the subnet mask.

### 5.1 AND truth table

Only **1 AND 1** produces **1**. Every other combination produces **0**.

| First bit | Second bit | Result |
|---:|---:|---:|
| 1 | 1 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 0 | 0 | 0 |

In digital logic, 1 represents True and 0 represents False. Both inputs must be True for the AND result to be True.

### 5.2 How to AND an IPv4 address and subnet mask

To determine the network address:

1. Convert the IPv4 address into binary.
2. Convert the subnet mask into binary.
3. Compare the bits in the same positions using the AND truth table.
4. Write the resulting 32 bits.
5. Convert the result back to dotted-decimal notation.

### 5.3 Worked example: 192.168.10.10/24

**Host IPv4 address**

192.168.10.10

Binary:

    11000000.10101000.00001010.00001010

**Subnet mask**

255.255.255.0

Binary:

    11111111.11111111.11111111.00000000

**Perform the AND operation**

    Host address:  11000000.10101000.00001010.00001010
    Subnet mask:   11111111.11111111.11111111.00000000
                   -----------------------------------
    Network:       11000000.10101000.00001010.00000000

Convert the network result back to decimal:

- 11000000 = 192
- 10101000 = 168
- 00001010 = 10
- 00000000 = 0

**Network address: 192.168.10.0/24**

The ANDing process tells the host which network it belongs to.

### 5.4 Worked example: 10.104.251.93

The course activity uses this host address and subnet mask:

- Host address: **10.104.251.93**
- Subnet mask: **255.255.252.0**

Convert each octet to binary:

| Octet | Host address | Subnet mask |
|---:|---|---|
| 1 | 00001010 | 11111111 |
| 2 | 01101000 | 11111111 |
| 3 | 11111011 | 11111100 |
| 4 | 01011101 | 00000000 |

Perform the AND operation:

    Host address:  00001010.01101000.11111011.01011101
    Subnet mask:   11111111.11111111.11111100.00000000
                   -----------------------------------
    Network:       00001010.01101000.11111000.00000000

Convert the result to decimal:

- 00001010 = 10
- 01101000 = 104
- 11111000 = 248
- 00000000 = 0

**Network address: 10.104.248.0**

---

## 6. Important Distinctions

| Term | Meaning |
|---|---|
| IPv4 address | The 32-bit address assigned to a host. |
| Network portion | Bits that identify the network. These bits must match for devices in the same network. |
| Host portion | Bits that identify a specific host within the network. |
| Subnet mask | Identifies the network and host portions of an IPv4 address. |
| Prefix length | The number of 1 bits in a subnet mask, written using slash notation. |
| Network address | The result of logically ANDing a host's IPv4 address with its subnet mask. |
| Default gateway | The gateway address a host uses to reach remote networks. |
| DNS server | A server used to translate domain names into IP addresses. |

### Common misunderstandings

- Two hosts having the same subnet mask does **not** automatically mean they are on the same network. Their network portions must match.
- A subnet mask does not identify the default gateway.
- A subnet mask does not specify the maximum packet size. That is a different concept associated with MTU.
- The network/host boundary is determined by the subnet mask, not simply by counting dotted-decimal octets.

---



---

## 7. Subnetting Calculations — Beginner Guide

Subnetting means **splitting a network into smaller networks**.

Do not try to memorise everything at once. Learn these steps in order.

### 7.1 First: What does /27 mean?

An IPv4 address has **32 bits** in total.

The number after the slash tells us how many bits belong to the network.

For example:

- \`/27\` means 27 network bits.
- That leaves \`32 - 27 = 5\` host bits.
- \`/23\` means 23 network bits.
- That leaves \`32 - 23 = 9\` host bits.

The remaining host bits are used for addresses inside the subnet.

### 7.2 What subnet mask belongs to /23 or /27?

You can use this small reference table:

| Prefix | Subnet mask |
|---|---|
| /23 | 255.255.254.0 |
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |
| /28 | 255.255.255.240 |

For now, it is fine to use this table while practising. The important thing is to recognise the prefix and its mask.

### 7.3 How many usable addresses are in a subnet?

There are two special addresses in every ordinary IPv4 subnet:

- The **network address** names the subnet.
- The **broadcast address** is used to reach all devices in that subnet.

Neither is assigned to an ordinary computer. That is why we subtract 2.

For a \`/27\`:

1. There are 5 host bits left.
2. Five bits give 32 total addresses.
3. Remove the network address and broadcast address.
4. There are **30 usable host addresses**.

For a \`/23\`:

1. There are 9 host bits left.
2. Nine bits give 512 total addresses.
3. Remove the two special addresses.
4. There are **510 usable host addresses**.

| Prefix | Host bits | Total addresses | Usable addresses |
|---|---:|---:|---:|
| /23 | 9 | 512 | 510 |
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /27 | 5 | 32 | 30 |
| /28 | 4 | 16 | 14 |

### 7.4 What is the subnet increment?

The **subnet increment** tells you where one subnet starts and the next one starts.

Use this calculation:

\`\`\`
256 - the changing part of the subnet mask
\`\`\`

Examples:

- For \`/27\`, the mask is \`255.255.255.224\`. The increment is \`256 - 224 = 32\`.
- For \`/23\`, the mask is \`255.255.254.0\`. The increment is \`256 - 254 = 2\`.

The changing part is called the **interesting octet**. For \`/27\`, it is the fourth number (224). For \`/23\`, it is the third number (254).

### 7.5 Worked example: /27

We have this computer:

\`\`\`
IP address:  192.168.44.161
Subnet mask: 255.255.255.224
Prefix:      /27
\`\`\`

**Step 1: Find the increment.**

\`\`\`
256 - 224 = 32
\`\`\`

**Step 2: Count up in steps of 32.**

\`\`\`
0, 32, 64, 96, 128, 160, 192, 224
\`\`\`

**Step 3: Find where 161 fits.**

161 is between 160 and 192. So this subnet starts at 160.

That gives us:

| Address type | Address |
|---|---|
| Network address | 192.168.44.160 |
| First usable address | 192.168.44.161 |
| Last usable address | 192.168.44.190 |
| Broadcast address | 192.168.44.191 |

That's all we need to find the subnet for this IP.

### 7.6 Worked example: /23

We have this computer:

\`\`\`
IP address:  172.16.98.250
Subnet mask: 255.255.254.0
Prefix:      /23
\`\`\`

**Step 1: Find the increment.**

Look at the third number in the subnet mask: 254.

\`\`\`
256 - 254 = 2
\`\`\`

**Step 2: Count in steps of 2.**

\`\`\`
... 96, 98, 100, 102, 104 ...
\`\`\`

**Step 3: Find the pair containing 98.**

A \`/23\` subnet covers two third-octet numbers. The subnet starting at 98 includes **98 and 99**.

| Address type | Address |
|---|---|
| Network address | 172.16.98.0 |
| First usable address | 172.16.98.1 |
| Last usable address | 172.16.99.254 |
| Broadcast address | 172.16.99.255 |

The next subnet starts at \`172.16.100.0\`.

### 7.7 How do I know if two computers are on the same subnet?

Find the network address for each computer.

- If the network addresses match, they are on the same subnet.
- If the network addresses are different, they are on different subnets.

Example:

| Computer IP | Network address |
|---|---|
| 172.16.98.250/23 | 172.16.98.0 |
| 172.16.99.200/23 | 172.16.98.0 |
| 172.16.100.10/23 | 172.16.100.0 |

The first two computers are on the same subnet. The third is not.

### 7.8 How do I make 16 subnets from a /24 network?

This is a different type of question. It tells you how many smaller subnets you need.

Example: divide \`192.168.100.0/24\` into 16 subnets.

1. You need 16 subnets.
2. Borrow 4 bits, because 4 borrowed bits create 16 subnets.
3. Add those 4 bits to the original prefix: \`/24 + 4 = /28\`.
4. A \`/28\` leaves 4 host bits.
5. Four host bits give 16 total addresses. Take away the network and broadcast addresses: **14 usable addresses per subnet**.

**Answer: 16 subnets, with 14 usable host addresses in each subnet.**

### 7.9 Remember these four ideas

1. The slash number tells you how many network bits there are.
2. The host bits tell you how many addresses fit in a subnet.
3. The increment tells you where each subnet starts.
4. Every ordinary subnet has one network address and one broadcast address.

You do not need to understand all four ideas at the same time. Practise one, then move to the next.

## 8. Module Summary

An IPv4 address is a 32-bit hierarchical address made up of a network portion and a host portion.

- The network portion must be identical for all devices in the same network.
- The host portion identifies a specific host and must be unique within that network.
- The subnet mask identifies which bits are used for the network portion and which are used for the host portion.
- A subnet mask contains consecutive 1 bits followed by consecutive 0 bits.
- Prefix length is the number of 1 bits in the subnet mask.
- Logical ANDing compares the IPv4 address and subnet mask bit by bit.
- The result of ANDing is the IPv4 network address.

### Quick revision checklist

- [ ] Explain the network portion and host portion of an IPv4 address.
- [ ] Explain the purpose of a subnet mask.
- [ ] Recognize that subnet mask 1 bits identify the network portion and 0 bits identify the host portion.
- [ ] Convert common subnet masks into prefix-length notation.
- [ ] Explain the logical AND truth table.
- [ ] Calculate a network address by ANDing an IPv4 address with its subnet mask.
- [ ] Convert common prefix lengths such as /23 and /27 into dotted-decimal subnet masks.
- [ ] Calculate host bits, total addresses, and usable host addresses.
- [ ] Calculate how many bits must be borrowed to create a required number of subnets.
- [ ] Calculate a subnet increment and use it to identify network and broadcast addresses.
- [ ] Identify whether two hosts belong to the same subnet.
- [ ] Explain why the subnet mask helps a host determine which network it belongs to.

---

## 9. Course Activities Referenced

The supplied Module 6 extracts include:

- Module introduction and learning objective.
- Network and host portions of an IPv4 address.
- The subnet mask and its relationship to an IPv4 address.
- Prefix length and slash notation.
- Logical ANDing to determine a network address.
- Video activity about network, host and broadcast addresses.
- Activity: ANDing to determine the network address.
- IPv4 Address Structure knowledge check and module quiz.

*These notes consolidate the supplied Cisco Networking Academy Module 6 extracts. Quiz answer options and navigation text are omitted; the focus is on the underlying concepts and calculation method.*
