# Module 3: Number Systems

## Module Objective

**Calculate numbers between decimal, binary, and hexadecimal systems.**

This module explains the binary and hexadecimal number systems and how they are used in networking. Hosts, servers, and network devices use binary addressing, while people commonly work with decimal values. Hexadecimal is also used to represent IPv6 addresses and Ethernet MAC addresses.

---

## 1. Binary Number System

### Binary and Decimal

- **Binary** is a base-2 numbering system that uses only the digits **0** and **1**. Each digit is called a **bit**.
- **Decimal** is a base-10 numbering system that uses the digits **0–9**.
- Hosts, servers, and network devices use binary addressing, specifically binary IPv4 addresses.
- IPv4 addresses are commonly shown to people in dotted-decimal notation for easier reading.

### IPv4 Address Structure

An IPv4 address contains **32 bits**, divided into four sections called **octets**.

- Each octet contains 8 bits (one byte).
- The octets are separated by dots.
- An IPv4 address can be written in binary or dotted-decimal notation.

Example:

| Dotted Decimal | Binary |
|---|---|
| 192.168.10.10 | 11000000.10101000.00001010.00001010 |

The address of the default gateway in the example is:

- Decimal: `192.168.10.1`
- Binary: `11000000.10101000.00001010.00000001`

The course examples also show:
- LAN A network address: `192.168.10.0/24`
- LAN B network address: `192.168.11.0/24`
- WAN address: `209.165.200.225`

### Binary Positional Values

Each bit position in an 8-bit octet has a positional value:

| Bit Position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

To convert binary to decimal, add the positional values corresponding to bits set to `1`.

For example, `00001010` represents 8 + 2 = 10.

### Binary to Decimal

1. Identify each bit that is `1`.
2. Take the positional value for each of those bits.
3. Add the values together.

### Decimal to Binary

The course describes converting an octet by working from the most significant positional value (128) toward 1:

1. Compare the decimal value remaining with the current positional value.
2. If the remaining number is greater than or equal to the positional value, write `1` and subtract that value.
3. Otherwise, write `0`.
4. Continue through the positions 128, 64, 32, 16, 8, 4, 2, and 1.

For example, the course converts the first octet of `192.168.10.11` using this method. It also notes that smaller values can sometimes be converted by recognizing their sums: 10 = 8 + 2, so `10` is `00001010`; and 11 = 8 + 2 + 1, so `11` is `00001011`.

### Dotted-Decimal IPv4

IPv4 addresses are commonly expressed in dotted decimal because binary addresses are difficult for people to manage.

| Binary Octets | Dotted Decimal |
|---|---|
| 11000000.10101000.00001010.00001010 | 192.168.10.10 |
| 11000000.10101000.00001010.00000001 | 192.168.10.1 |
| 11000000.10101000.00001011.00001010 | 192.168.11.10 |
| 11000000.10101000.00001011.00000001 | 192.168.11.1 |

The important skill is being able to convert between binary and dotted-decimal IPv4 addresses.

---

## 2. Hexadecimal Number System

### What Is Hexadecimal?

**Hexadecimal** is a base-16 numbering system. It uses:

- Decimal digits `0–9`
- Letters `A–F` to represent values 10–15

Hexadecimal and binary work well together because **one hexadecimal digit represents four binary bits**.

### Decimal, Binary, and Hexadecimal Values

| Decimal | Binary | Hexadecimal |
|---:|---|---|
| 0 | 0000 | 0 |
| 1 | 0001 | 1 |
| 2 | 0010 | 2 |
| 3 | 0011 | 3 |
| 4 | 0100 | 4 |
| 5 | 0101 | 5 |
| 6 | 0110 | 6 |
| 7 | 0111 | 7 |
| 8 | 1000 | 8 |
| 9 | 1001 | 9 |
| 10 | 1010 | A |
| 11 | 1011 | B |
| 12 | 1100 | C |
| 13 | 1101 | D |
| 14 | 1110 | E |
| 15 | 1111 | F |

Hexadecimal values may be written using uppercase or lowercase letters.

### Hexadecimal in Networking

Hexadecimal is used in networking to represent:
- IPv6 addresses
- Ethernet MAC addresses

### IPv6 Addresses and Hextets

- IPv6 addresses are **128 bits** long.
- Each 4-bit group is represented by one hexadecimal digit.
- An IPv6 address therefore contains 32 hexadecimal digits in total.
- IPv6 addresses are not case-sensitive.
- The preferred written format is eight groups separated by colons: `x:x:x:x:x:x:x:x`.
- Each group contains four hexadecimal digits and represents 16 bits.
- Each 16-bit group is commonly called a **hextet** (an unofficial term used in the course).

A hextet can range from `0000` to `ffff`.

**Four hexadecimal digits = 16 binary bits.**

### Converting Between Hexadecimal and Binary

Because each hexadecimal digit corresponds to exactly four bits, hexadecimal can be converted to binary by translating each digit into its four-bit equivalent.

For example, the course checks the conversion of hexadecimal `CA` to binary. Convert each digit separately using the table above, then combine the two four-bit groups.

### Converting Decimal and Hexadecimal

Hexadecimal is base 16, so decimal-to-hexadecimal conversion uses groups based on 16.

The course exercises practice conversions such as:
- Decimal 202 to hexadecimal
- Decimal 254 to hexadecimal
- Hexadecimal A9 to decimal
- Hexadecimal 7D to decimal

---

## 3. Number Systems Summary

### Binary

- Binary uses only `0` and `1`.
- It is a base-2 system.
- Hosts, servers, and network devices use binary addressing.
- IPv4 addresses are 32 bits, divided into four 8-bit octets.
- IPv4 is commonly displayed in dotted-decimal notation for people.

### Hexadecimal

- Hexadecimal is base 16.
- It uses `0–9` and `A–F`.
- It is used in networking to represent IPv6 addresses and Ethernet MAC addresses.
- Each hexadecimal digit represents four binary bits.
- IPv6 addresses are 128 bits long, with 32 hexadecimal digits in total.
- Each IPv6 hextet contains four hexadecimal digits, representing 16 bits.

---

## 4. Skills Developed

- Understanding binary as a base-2 numbering system
- Understanding decimal as a base-10 numbering system
- Understanding hexadecimal as a base-16 numbering system
- Converting binary values to decimal
- Converting decimal values to binary
- Converting decimal values to hexadecimal
- Converting hexadecimal values to decimal
- Converting hexadecimal values to binary
- Reading IPv4 addresses in binary and dotted-decimal notation
- Understanding IPv4 octets
- Understanding IPv6 hexadecimal notation and hextets

---

## 5. Key Takeaways

- Binary uses two digits: 0 and 1.
- An IPv4 address contains 32 bits divided into four 8-bit octets.
- Dotted-decimal notation makes IPv4 addresses easier for people to read.
- Binary positional values in an octet are 128, 64, 32, 16, 8, 4, 2, and 1.
- Hexadecimal uses 16 values: 0–9 and A–F.
- One hexadecimal digit represents four binary bits.
- IPv6 addresses are 128 bits long and represented using 32 hexadecimal digits.
- An IPv6 hextet is a 16-bit segment containing four hexadecimal digits.
- Hexadecimal is also used to represent Ethernet MAC addresses.
