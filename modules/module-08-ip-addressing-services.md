# Module 8: IP Addressing Services

**Course:** Cisco Networking Academy – Networking Devices and Initial Configuration  
**Module:** 8 – IP Addressing Services  
**Module objective:** Explain how DNS and DHCP services operate.

---

## 1. Introduction

Devices use numeric IP addresses to send and receive data. However, people usually find names easier to remember than numbers.

Two services make network addressing easier:

- **DNS (Domain Name System):** Translates a domain name, such as \`www.cisco.com\`, into an IP address.
- **DHCP (Dynamic Host Configuration Protocol):** Automatically provides devices with IP addressing information.

Think of them this way:

| Service | Main job |
|---|---|
| DNS | Finds the IP address that belongs to a name |
| DHCP | Gives a device its network settings |

## 2. DNS — Domain Name System

### 2.1 Why DNS is needed

People find names easier to remember than IP addresses.

For example, it is easier to remember:

\`\`\`
www.cisco.com
\`\`\`

than an address such as:

\`\`\`
198.133.219.25
\`\`\`

DNS is an automated service that matches a resource name with its numeric network address.

When a user enters a website name in a browser:

1. The user enters the website's name.
2. The computer uses DNS to find the IP address for that name.
3. The computer can then use the IP address to contact the destination.

If a website changes its IP address, the domain name can remain the same. The DNS information is updated to point the name to the new address.

**Important:** DNS resolves names to IP addresses. It does not automatically assign IP addresses to devices. That is DHCP's job.

### 2.2 Fully Qualified Domain Names (FQDNs)

A **Fully Qualified Domain Name (FQDN)** is a complete domain name used to identify a resource on the internet.

Examples from the course include:

- \`www.cisco.com\`
- \`ftp.cisco.com\`
- \`mail.cisco.com\`

A name is easier for a person to remember, while computers use IP addresses to send and receive network traffic.

### 2.3 DNS resource records

DNS servers store **resource records**. A record contains information used to resolve names.

The course focuses on these record types:

| Record | Purpose |
|---|---|
| **A** | Maps a name to an end device's IPv4 address |
| **AAAA** | Maps a name to an end device's IPv6 address |
| **NS** | Identifies an authoritative name server |
| **MX** | Identifies a mail exchange server for a domain |

Memory tip:

- **A** = IPv4 address
- **AAAA** = IPv6 address
- **NS** = Name server
- **MX** = Mail exchange

### 2.4 DNS message format

DNS uses a common message format for queries, responses, error messages, and transfers of resource record information.

The message has four sections:

| Section | What it contains |
|---|---|
| **Question** | The question sent to the name server |
| **Answer** | Resource records that answer the question |
| **Authority** | Resource records pointing to an authority |
| **Additional** | Extra resource records with additional information |

### 2.5 DNS caching

DNS servers can temporarily store a result after they find it. This helps when the same name is requested again.

Windows computers also keep previously resolved DNS names in memory.

Use this command to display the Windows DNS cache:

\`\`\`cmd
ipconfig /displaydns
\`\`\`

This shows cached DNS entries. It is different from the ARP cache:

- DNS cache: name-to-IP information.
- ARP cache: IPv4-address-to-MAC-address information.

### 2.6 DNS hierarchy

DNS uses a hierarchy. The naming structure is divided into smaller areas called **zones**.

Each DNS server is responsible for a specific part of the overall DNS structure. If a server receives a request for a name outside its own zone, it can contact or forward the request to another DNS server that is responsible for the correct zone.

This division makes DNS scalable because the entire name database does not need to be held by one server.

The hierarchy includes:

1. **Root level domain**
2. **Top-Level Domain (TLD)**
3. **Second-Level Domain**
4. **Host or service names**, such as \`www\`, \`ftp\`, and \`mail\`

Examples of top-level domains in the course:

| TLD | Example meaning |
|---|---|
| \`.com\` | Business or industry |
| \`.org\` | Non-profit organization |
| \`.au\` | Australia |
| \`.co\` | Colombia |

Example names under \`cisco.com\` include:

- \`www.cisco.com\`
- \`ftp.cisco.com\`
- \`mail.cisco.com\`

## 3. The nslookup Command

### 3.1 What does nslookup do?

\`nslookup\` is a command-line utility that lets you query DNS name servers manually.

It can be used to:

- Find the IP address associated with a host or domain name.
- Find a name associated with an IP address, when DNS information is available.
- See which default DNS server is being used.
- Troubleshoot name-resolution problems.
- Check information about mail servers.

### 3.2 Start nslookup

On Windows, open Command Prompt and enter:

\`\`\`cmd
nslookup
\`\`\`

The command displays the default DNS server configured for the computer. The prompt changes to \`>\`, where you can enter a name to look up.

Example from the Cisco course material:

\`\`\`text
C:\\Users> nslookup
Default Server:  dns-sj.cisco.com
Address:         171.70.168.183

> www.cisco.com
\`\`\`

The actual server and returned addresses can be different on your network.

To leave the interactive nslookup prompt, enter:

\`\`\`text
exit
\`\`\`

### 3.3 Look up a website

At the \`nslookup\` prompt, enter a domain name:

\`\`\`text
> www.cisco.com
\`\`\`

The result can include:

- The DNS server that answered.
- The resolved name.
- One or more IPv4 or IPv6 addresses.
- Aliases associated with the name.

The Cisco lab explains that returned addresses can vary depending on location because a website may use geographically distributed mirror servers.

### 3.4 Look up an IP address

You can also enter an IP address at the \`nslookup\` prompt.

When reverse DNS information is available, nslookup can return a name associated with that IP address.

### 3.5 Look up mail servers with MX

To query mail exchange records, enter:

\`\`\`text
> set type=mx
> cisco.com
\`\`\`

The result lists the mail exchange servers for the domain and their **MX preference** values.

The course example shows:

| Mail server | MX preference |
|---|---:|
| rcdn-mx-01.cisco.com | 20 |
| aer-mx-01.cisco.com | 30 |
| alln-mx-01.cisco.com | 10 |

**The server with the lowest MX preference value is contacted first.** In this example, \`alln-mx-01.cisco.com\` has the lowest value.

More than one mail server provides redundancy. If one server is unreachable, another can be tried.

## 4. Lab — Observe DNS Resolution

The supplied lab has three objectives:

1. Observe a URL being converted into an IP address.
2. Use \`nslookup\` to look up a website.
3. Use \`nslookup\` to look up mail servers.

### 4.1 Observe a website name being resolved

Open Windows Command Prompt and enter:

\`\`\`cmd
ping www.icann.org
\`\`\`

The output shows the IP address that DNS returned for the name. The lab notes that you can see the name resolution even if a firewall or the destination server prevents the ping from succeeding.

To request an IPv4 result, use:

\`\`\`cmd
ping -4 www.icann.org
\`\`\`

The lab's example results are:

- IPv4: \`192.0.32.7\`
- IPv6: \`2620:0:2d0:200::7\`

These are example results from the supplied course material. Actual DNS answers may change.

### 4.2 Why can a website name return different IP addresses?

The lab explains that Cisco uses geographically distributed mirror servers. The same website content can be hosted on different servers, and a user may be directed to a nearby server.

Therefore, the IP address you receive for \`www.cisco.com\` may differ from the course example.

### 4.3 Use nslookup to investigate a website

At Command Prompt:

\`\`\`cmd
nslookup
\`\`\`

Then query a website:

\`\`\`text
> www.cisco.com
\`\`\`

Record the returned IPv4 and IPv6 addresses.

The lab also demonstrates that entering an IP address into a browser does not always display the website. Some web servers or firewall rules may prevent access by IP address, and a browser may report a security or certificate warning.

### 4.4 Find the DNS server configured on the PC

The lab uses:

\`\`\`cmd
ipconfig /all
\`\`\`

Look for the **DNS Servers** field in the active network adapter's information.

The default DNS server shown by \`nslookup\` is also useful when troubleshooting name resolution.

### 4.5 Find a mail server

At the nslookup prompt:

\`\`\`text
> set type=mx
> cisco.com
\`\`\`

Compare the MX preference values. The mail server with the lowest preference value is contacted first.

## 5. DHCP — Dynamic Host Configuration Protocol

### 5.1 What does DHCP do?

**DHCP automatically assigns IPv4 network settings to devices.**

These settings can include:

- IPv4 address
- Subnet mask
- Default gateway
- DNS server address
- Other IPv4 networking parameters

Without DHCP, an administrator would have to enter IP configuration manually on each device. This is called **static addressing**.

### 5.2 Dynamic addressing and static addressing

| Dynamic addressing (DHCP) | Static addressing |
|---|---|
| Network settings are assigned automatically | An administrator enters the settings manually |
| Address is leased for a period of time | Address is manually configured |
| Useful for general-purpose client devices | Often used for network devices and services |

The course notes that many networks use both methods:

- DHCP is commonly used for end-user devices.
- Static addressing is commonly used for gateway routers, switches, servers, and printers.

### 5.3 DHCP address pools and leases

A DHCP server has a configured range of addresses called an **address pool**.

When a device requests an address:

1. The DHCP server selects an available address from its pool.
2. It offers the address to the client.
3. The address is assigned to the client as a **lease**.

A **lease period** is the amount of time for which the address is allocated.

When the lease expires, or when the DHCP server receives a \`DHCPRELEASE\` message, the address is returned to the pool so it can be reused.

DHCP helps devices reconnect when users move between locations or connect new devices to a network.

### 5.4 Where can a DHCP server be located?

The course gives these examples:

- In medium-to-large networks, a DHCP server is often a dedicated PC-based server on the local network.
- In home networks, the DHCP server is usually built into the local router.
- An ISP can also provide DHCP service to its customers.

### 5.5 DHCPv4 operation: DORA

When a DHCP-configured IPv4 device starts up or joins a network, it needs to find a DHCP server and obtain its settings.

The process is known as **DORA**:

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">DORA</title>
  <list connector="solid" marker="number" gap={3}>
    <list-item>
      **Discover — DHCPDISCOVER**

      The client broadcasts a message to find available DHCP servers.
    </list-item>
    <list-item>
      **Offer — DHCPOFFER**

      A DHCP server offers a lease. The offer contains the proposed IPv4 address, subnet mask, DNS server, default gateway, and lease duration.
    </list-item>
    <list-item>
      **Request — DHCPREQUEST**

      The client identifies the server and lease offer it has chosen and requests that configuration.
    </list-item>
    <list-item>
      **Acknowledgment — DHCPACK**

      The server confirms that the lease is finalised.
    </list-item>
  </list>
</box>

Memory tip:

**D**iscover → **O**ffer → **R**equest → **A**cknowledgment

### 5.6 What if there are multiple DHCP servers?

A client can receive several \`DHCPOFFER\` messages if more than one DHCP server is available on the local network.

The client chooses an offer and sends a \`DHCPREQUEST\` message that identifies the selected server and offer.

A client may also request an address that it had previously received.

### 5.7 DHCPACK and DHCPNAK

There are two possible server responses to the client's request described in the course:

- **DHCPACK:** The server confirms that the requested or offered IPv4 address is available and the lease is finalised.
- **DHCPNAK:** The offer is no longer valid. The client must start the selection process again with a new \`DHCPDISCOVER\`.

The DHCP server ensures that the same IPv4 address is not assigned to two different network devices at the same time.

### 5.8 Renewing a DHCP lease

A client does not have to wait until the lease expires before requesting an extension.

The client must renew the lease before expiration by sending another \`DHCPREQUEST\` message.

If the lease expires or the server receives \`DHCPRELEASE\`, the address can be returned to the DHCP pool for reuse.

### 5.9 DHCPv6

DHCPv6 provides similar services for IPv6 clients.

One important difference from DHCPv4 in this course:

**DHCPv6 does not provide the default gateway address.** The client obtains that information dynamically from the router's **Router Advertisement** message.

The DHCPv6 messages listed in the course are:

- SOLICIT
- ADVERTISE
- INFORMATION REQUEST
- REPLY

## 6. DNS and DHCP: Do Not Mix Them Up

| Question | Correct service |
|---|---|
| Which service translates \`www.cisco.com\` into an IP address? | DNS |
| Which service automatically assigns an IP address to a PC? | DHCP |
| Which service maps a domain name to IPv4 or IPv6 information? | DNS |
| Which service can provide the subnet mask and default gateway to a client? | DHCP |
| Which command manually queries a DNS server? | \`nslookup\` |
| Which command displays the Windows DNS cache? | \`ipconfig /displaydns\` |

A quick way to remember:

- **DNS = name to IP address.**
- **DHCP = gives the device its network settings.**

## 7. Module Summary

### DNS

- DNS translates resource names into numeric network addresses.
- An FQDN is a complete domain name, such as \`www.cisco.com\`.
- DNS servers store resource records.
- A records contain IPv4 address information.
- AAAA records contain IPv6 address information.
- NS records identify authoritative name servers.
- MX records identify mail exchange servers.
- DNS messages contain Question, Answer, Authority, and Additional sections.
- DNS is organised into a hierarchy and divided into zones.
- \`nslookup\` can query DNS servers and help troubleshoot name resolution.
- The Windows command \`ipconfig /displaydns\` displays cached DNS entries.
- The lowest MX preference value is contacted first.

### DHCP

- DHCP automatically assigns IPv4 settings.
- A DHCP server selects addresses from a configured pool.
- The assigned address is leased for a period of time.
- The DORA order is DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, DHCPACK.
- DHCPDISCOVER is broadcast by a client looking for available DHCP servers.
- A DHCPOFFER includes the proposed address, subnet mask, DNS server, default gateway, and lease duration.
- DHCPREQUEST identifies the selected server and offer.
- DHCPACK finalises the lease.
- DHCPNAK means the offer is no longer valid and the process must restart.
- A client renews its lease before expiration using DHCPREQUEST.
- DHCPv6 does not supply the default gateway; the router's Router Advertisement provides it.

---

## 8. Quick Revision Checklist

- [ ] Explain the purpose of DNS.
- [ ] Explain what an FQDN is.
- [ ] Identify A, AAAA, NS, and MX records.
- [ ] Name the four sections of a DNS message.
- [ ] Explain the root, TLD, and second-level parts of the DNS hierarchy.
- [ ] Explain what DNS zones are.
- [ ] Use \`nslookup\` to query a domain name.
- [ ] Explain how \`nslookup\` helps troubleshoot DNS.
- [ ] Use \`set type=mx\` to look up mail servers.
- [ ] Explain why the lowest MX preference is contacted first.
- [ ] Explain the purpose of DHCP.
- [ ] Distinguish dynamic addressing from static addressing.
- [ ] Explain DHCP pools and lease periods.
- [ ] Remember the DORA message order.
- [ ] Explain the difference between DHCPACK and DHCPNAK.
- [ ] Explain why a DHCP client renews its lease.
- [ ] Explain the difference between DHCPv4 and DHCPv6 regarding the default gateway.

---

## Source Material

These notes are based on the supplied Cisco Networking Academy Module 8 material:

- 8.0 Introduction.
- 8.1 DNS Services.
- 8.2 DHCP Services.
- 8.3 IP Addressing Services Summary.
- Lab — Observe DNS Resolution.

The examples and command workflows are based on the supplied course extracts. DNS answers and server addresses shown in the lab are examples and may vary by location or over time.
