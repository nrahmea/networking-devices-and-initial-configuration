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

## 7. Subnetting Calculations

This section expands the IPv4 address structure material with practical subnetting calculations. It explains how to work out subnet masks, subnet counts, address ranges, and usable host counts.

### 7.1 The three numbers to keep separate

When subnetting, there are three different questions:

1. **How many subnets?** This depends on how many host bits are borrowed for the network.
2. **How many addresses per subnet?** This depends on how many host bits remain.
3. **How many usable host addresses?** For ordinary IPv4 subnets, subtract the network and broadcast addresses from the total.

An IPv4 address always contains **32 bits**.

\`\`\`
32 bits = network bits + host bits
\`\`\`

The prefix tells you how many bits belong to the network. For example, \`/27\` means 27 network bits and 5 host bits.

### 7.2 Convert a prefix length into a subnet mask

A subnet mask has one \`1\` bit for every network bit, followed by \`0\` bits for the host portion.

Useful decimal values for one octet are:

| Binary | Decimal |
|---|---:|
| 00000000 | 0 |
| 10000000 | 128 |
| 11000000 | 192 |
| 11100000 | 224 |
| 11110000 | 240 |
| 11111000 | 248 |
| 11111100 | 252 |
| 11111110 | 254 |
| 11111111 | 255 |

For example, \`/27\` has 27 network bits:

- First octet: 8 network bits = 255
- Second octet: 8 network bits = 255
- Third octet: 8 network bits = 255
- Fourth octet: 3 network bits = \`11100000\` = 224

Therefore:

**\`/27 = 255.255.255.224\`**

For \`/23\`:

- First octet: 8 network bits = 255
- Second octet: 8 network bits = 255
- Third octet: 7 network bits = \`11111110\` = 254
- Fourth octet: 0 network bits = 0

Therefore:

**\`/23 = 255.255.254.0\`**

### 7.3 Calculate how many host bits remain

Subtract the prefix length from 32:

\`\`\`
Host bits = 32 - prefix length
\`\`\`

Examples:

| Prefix | Network bits | Host bits |
|---|---:|---:|
| /23 | 23 | 9 |
| /24 | 24 | 8 |
| /25 | 25 | 7 |
| /26 | 26 | 6 |
| /27 | 27 | 5 |
| /28 | 28 | 4 |

### 7.4 Calculate total and usable host addresses

Each host bit can be either 0 or 1. The number of possible combinations is:

\`\`\`
Total addresses = 2^(number of host bits)
Usable host addresses = total addresses - 2
\`\`\`

The two reserved addresses are:

- **Network address:** identifies the subnet itself.
- **Broadcast address:** targets all hosts on that subnet.

For example, a \`/27\` leaves 5 host bits:

\`\`\`
2^5 = 32 total addresses
32 - 2 = 30 usable host addresses
\`\`\`

| Prefix | Host bits | Total addresses | Usable host addresses |
|---|---:|---:|---:|
| /23 | 9 | 512 | 510 |
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /27 | 5 | 32 | 30 |
| /28 | 4 | 16 | 14 |

For ordinary subnetting exercises, subtract 2 for the network and broadcast addresses. Special cases such as \`/31\` point-to-point links are outside the scope of these introductory examples.

### 7.5 Borrow bits to create a required number of subnets

When a network is divided into smaller subnets, some bits that were previously available for hosts are borrowed to identify the new subnets.

The number of subnets created by borrowing bits is:

\`\`\`
Number of subnets = 2^(number of borrowed bits)
\`\`\`

Examples:

| Bits borrowed | Number of subnets |
|---:|---:|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |

**Worked example: Divide \`192.168.100.0/24\` into 16 subnets**

1. The original \`/24\` leaves 8 host bits.
2. To create 16 subnets, borrow 4 bits because \`2^4 = 16\`.
3. The new prefix is \`/24 + 4 = /28\`.
4. The number of host bits left is \`8 - 4 = 4\`.
5. Four host bits give \`2^4 = 16\` total addresses per subnet.
6. Subtract the network and broadcast addresses: \`16 - 2 = 14\` usable host addresses per subnet.

**Answer: 16 subnets, with 14 usable host addresses in each subnet.**

The new subnet mask is \`255.255.255.240\` (\`/28\`).

### 7.6 Calculate the subnet increment (block size)

The **subnet increment**, also called the **block size**, tells you where each subnet begins in the octet where subnetting occurs.

Use:

\`\`\`
Block size = 256 - the subnet mask value in the interesting octet
\`\`\`

The interesting octet is the octet containing the partial network mask (an octet that is neither 255 nor 0).

Examples:

| Prefix | Subnet mask | Interesting octet | Block size |
|---|---|---|---:|
| /23 | 255.255.254.0 | Third octet: 254 | 256 - 254 = 2 |
| /25 | 255.255.255.128 | Fourth octet: 128 | 256 - 128 = 128 |
| /26 | 255.255.255.192 | Fourth octet: 192 | 256 - 192 = 64 |
| /27 | 255.255.255.224 | Fourth octet: 224 | 256 - 224 = 32 |
| /28 | 255.255.255.240 | Fourth octet: 240 | 256 - 240 = 16 |

The block size is not always in the fourth octet. For \`/23\`, the interesting octet is the **third** octet, so the third-octet subnet boundaries increase by 2.

### 7.7 Worked example: Find the subnet for a /27 address

Given:

- Host IP address: \`192.168.44.161\`
- Prefix: \`/27\`
- Subnet mask: \`255.255.255.224\`

**Step 1: Find the block size.**

The interesting octet is the fourth octet:

\`\`\`
256 - 224 = 32
\`\`\`

**Step 2: List the subnet boundaries.**

Starting at 0 and adding 32 gives:

\`\`\`
0, 32, 64, 96, 128, 160, 192, 224
\`\`\`

**Step 3: Find the range containing 161.**

The number 161 is between 160 and 191. Therefore, this subnet starts at 160.

**Step 4: Identify the network and broadcast addresses.**

- Network address: \`192.168.44.160\`
- Broadcast address: \`192.168.44.191\`
- First usable host: \`192.168.44.161\`
- Last usable host: \`192.168.44.190\`

There are 32 total addresses and 30 usable host addresses in this subnet.

### 7.8 Worked example: Find the subnet for a /23 address

Given:

- Host IP address: \`172.16.98.250\`
- Prefix: \`/23\`
- Subnet mask: \`255.255.254.0\`

**Step 1: Find the block size in the third octet.**

\`\`\`
256 - 254 = 2
\`\`\`

**Step 2: Understand the third-octet boundaries.**

The boundaries increase by 2:

\`\`\`
... 94, 96, 98, 100, 102, 104 ...
\`\`\`

The third octet is 98, which is exactly a subnet boundary.

**Step 3: A /23 subnet covers two third-octet values.**

The subnet starting at 98 includes both 98 and 99:

- Network address: \`172.16.98.0\`
- Broadcast address: \`172.16.99.255\`
- First usable host: \`172.16.98.1\`
- Last usable host: \`172.16.99.254\`

The next subnet begins at \`172.16.100.0\`.

### 7.9 Find whether two IP addresses are in the same subnet

Two hosts are on the same subnet when their **network addresses are identical**, using the same subnet mask.

A reliable method is to calculate the network address of each IP address and compare the results.

**Example using /23:**

| Host IP address | Network address |
|---|---|
| \`172.16.98.250/23\` | \`172.16.98.0/23\` |
| \`172.16.99.200/23\` | \`172.16.98.0/23\` |
| \`172.16.100.10/23\` | \`172.16.100.0/23\` |

The first two hosts are on the same subnet. The third host is on a different subnet.

**Example using /27:**

| Host IP address | Network address |
|---|---|
| \`192.168.44.150/27\` | \`192.168.44.128/27\` |
| \`192.168.44.161/27\` | \`192.168.44.160/27\` |

These two hosts are on different subnets.

### 7.10 How subnet increments relate to logical ANDing

There are two useful ways to find a network address:

- **Logical ANDing:** Convert the IP address and subnet mask to binary, then AND the bits.
- **Block-size method:** Find the block size, locate the subnet boundary containing the IP address, and set all host bits to 0 for the network address.

Both methods find the same network address. The block-size method can be quicker for many introductory subnetting questions, while ANDing shows how the network address is produced bit by bit.

### 7.11 Quick reference

| What you need to find | Calculation |
|---|---|
| Host bits | \`32 - prefix length\` |
| Total addresses per subnet | \`2^(host bits)\` |
| Usable host addresses | \`2^(host bits) - 2\` |
| Number of subnets | \`2^(borrowed bits)\` |
| New prefix after subnetting | \`original prefix + borrowed bits\` |
| Block size | \`256 - interesting mask octet\` |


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
