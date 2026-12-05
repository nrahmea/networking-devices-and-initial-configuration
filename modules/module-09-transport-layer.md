# Module 9: Transport Layer

**Course:** Cisco Networking Academy – Networking Devices and Initial Configuration  
**Module:** 9 – Transport Layer  
**Module objective:** Explain how the transport layer enables communication between applications on different devices.

---

## 1. Introduction

Applications create data that must travel between devices. The **transport layer** is responsible for communication between the applications running on those devices.

The transport layer sits between the application layer and the lower layers that move data across the network.

It provides two main protocols:

- **TCP (Transmission Control Protocol)**
- **UDP (User Datagram Protocol)**

The two protocols have different purposes. TCP focuses on reliable, ordered delivery. UDP focuses on low-overhead delivery without the same reliability and flow-control features.

## 2. Responsibilities of the Transport Layer

The transport layer has several important jobs.

### 2.1 Tracking individual conversations

A **conversation** is the data exchange between a source application and a destination application.

A device may have many applications communicating over the network at the same time. The transport layer keeps track of these conversations separately.

For example, one computer might be using a web browser, email, instant messaging, and a video call at the same time.

### 2.2 Segmenting and reassembling data

Networks have limits on how much data can be included in one packet. The transport layer divides application data into smaller, manageable pieces.

Depending on the protocol, these pieces are called:

- **TCP segments**
- **UDP datagrams** (the course may also refer to them as segments)

At the destination, the transport layer processes the pieces and passes the data to the correct application.

### 2.3 Adding header information

The transport layer adds a header to each piece of data. The header contains fields that help the devices manage the communication.

For example, TCP and UDP headers both contain source and destination port numbers.

### 2.4 Identifying applications

A device can run many network applications at once. Port numbers help the transport layer identify which application should receive incoming data.

### 2.5 Conversation multiplexing

**Multiplexing** means that data from multiple conversations can share the network.

For example, a computer can send web traffic, email traffic, and DNS requests over the same network. The transport layer keeps track of each conversation so that the data reaches the correct application.

## 3. TCP and UDP Overview

IP handles packet structure, addressing, and routing. IP does not itself guarantee that application data arrives or that a connection is established.

TCP and UDP provide transport-layer services for applications.

### 3.1 TCP — Transmission Control Protocol

TCP is a **reliable, connection-oriented** transport protocol.

Before sending application data, TCP establishes a connection between the source and destination. It then tracks the data being sent and acknowledged.

TCP provides these services:

- Establishes a session.
- Acknowledges received data.
- Retransmits data that has not been acknowledged.
- Uses sequence numbers to put data in the correct order.
- Uses flow control to help prevent the receiver from becoming overloaded.

TCP divides application data into **segments**.

An analogy from the course is a tracked delivery: packages are numbered, their delivery is acknowledged, and missing packages can be sent again.

### 3.2 UDP — User Datagram Protocol

UDP is a **connectionless, stateless, best-effort** transport protocol.

It does not establish a connection before sending data. It does not provide TCP-style acknowledgments, retransmission, or flow control.

UDP has less overhead and can be processed quickly. It divides application data into **datagrams**.

An analogy from the course is sending an ordinary, untracked letter: the sender does not receive confirmation that it arrived.

### 3.3 TCP compared with UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Session tracking | Stateful | Stateless |
| Acknowledgments | Yes | No TCP-style acknowledgments |
| Retransmission | Retransmits unacknowledged data | Does not retransmit lost datagrams |
| Ordering | Uses sequence numbers to restore order | Processes data in the order received |
| Flow control | Yes | No |
| Overhead | Higher | Lower |
| Delivery | Reliable | Best effort |

### 3.4 Choosing the right protocol

The application determines which transport protocol is suitable.

**UDP is useful when speed and low delay matter more than receiving every piece of data.**

Examples include:

- Voice over IP (VoIP)
- Live video and multimedia
- Simple request-and-reply applications such as DNS and DHCP
- Applications such as SNMP and TFTP that handle some reliability functions themselves

For a live voice or video call, waiting for missing data to be retransmitted could create an unacceptable delay. A small amount of data loss may be less noticeable than a long pause.

**TCP is useful when all data must arrive and be processed in the correct order.**

Examples include:

- Web browsing (HTTP/HTTPS)
- File transfers (FTP)
- Email (SMTP/IMAP)
- Secure Shell (SSH)
- Database communications

Missing data in an email, file, or database exchange could make the information incomplete or unreadable.

The course notes that some applications can use TCP or UDP depending on their design and requirements. For example, video conferencing commonly uses UDP but may also use TCP.

## 4. TCP Overview

### 4.1 TCP features

TCP provides four important services:

1. **Session establishment:** Sets up a connection before application data is exchanged.
2. **Reliable delivery:** Uses acknowledgments and retransmission to help ensure that data arrives.
3. **Same-order delivery:** Uses sequence numbers so segments can be reassembled in the correct order.
4. **Flow control:** Regulates how much data the sender transmits based on what the receiver can process.

TCP is a **stateful** protocol. It tracks what has been sent and what has been acknowledged. The session begins when the connection is established and ends when the session is terminated.

### 4.2 TCP header

A TCP segment has a base header size of **20 bytes (160 bits)**. The header may include additional options.

The course identifies ten TCP header fields:

| TCP header field | Purpose |
|---|---|
| Source Port | 16-bit field identifying the source application |
| Destination Port | 16-bit field identifying the destination application |
| Sequence Number | 32-bit field used for data reassembly |
| Acknowledgment Number | 32-bit field indicating that data has been received and identifying the next byte expected |
| Header Length | 4-bit field, also called data offset, indicating the TCP header length |
| Reserved | 6 bits reserved for future use |
| Control Bits | 6 flags that indicate the purpose or function of the segment |
| Window Size | 16-bit field indicating how many bytes the receiver can accept at one time |
| Checksum | 16-bit field used for error checking of the header and data |
| Urgent | 16-bit urgent pointer field used to indicate urgent data |

### 4.3 Applications that use TCP

The course lists these examples:

| Application | Transport protocol |
|---|---|
| FTP | TCP |
| HTTP | TCP |
| SMTP | TCP |
| SSH | TCP |

TCP handles segmentation, reliability, flow control, and reordering so that the application does not need to manage those transport tasks itself.

## 5. UDP Overview

### 5.1 UDP features

UDP is a lightweight protocol. It provides data segmentation and delivery to the correct application, but does not provide TCP's reliability and flow-control services.

The course describes these UDP characteristics:

- Data is processed in the order it is received.
- Lost segments or datagrams are not retransmitted by UDP.
- There is no session establishment.
- The sender is not informed about the receiver's resource availability.
- If an application needs reliability, the application must provide it.

### 5.2 UDP header

The UDP header is much smaller than the TCP header. It contains **four fields** and uses **8 bytes (64 bits)**.

| UDP header field | Purpose |
|---|---|
| Source Port | 16-bit field identifying the source application |
| Destination Port | 16-bit field identifying the destination application |
| Length | 16-bit field indicating the length of the UDP datagram |
| Checksum | 16-bit field used for error checking of the datagram header and data |

### 5.3 Applications that use UDP

The course groups UDP applications into three categories:

| Application type | Examples | Why UDP can be suitable |
|---|---|---|
| Live video and multimedia | VoIP, live video, video conferencing | Low delay is important; some data loss may be tolerated |
| Simple request and reply | DNS, DHCP | The request is small and can be sent again if needed |
| Applications that handle reliability themselves | SNMP, TFTP | The application can handle the required reliability functions |

The course notes that DNS and SNMP can also use TCP in some situations. For example, DNS may use TCP when a query or response is larger than 512 bytes, as described in the supplied material.

## 6. Port Numbers

TCP and UDP both use **port numbers** to identify applications and manage multiple conversations.

### 6.1 Source and destination ports

Both TCP and UDP headers contain:

- **Source port:** Identifies the application that started the communication on the local device.
- **Destination port:** Identifies the application or service being requested on the remote device.

When a client starts a connection, its operating system usually selects a temporary source port. The destination port identifies the server service.

Example: a client requests a web page.

| Endpoint | IP address | Port |
|---|---|---:|
| Client | 10.1.1.10 | 49152 (example temporary port) |
| Web server | 10.1.1.254 | 80 (HTTP) |

The source port can be different for each conversation. This allows multiple applications or browser connections to communicate at the same time.

A server can offer multiple services simultaneously, using different ports. For example, it can offer web service on port 80 and FTP control service on port 21.

### 6.2 Sockets and socket pairs

A **socket** is the combination of an IP address and a port number.

Examples:

- Client socket: **192.168.1.5:1099**
- Web server socket: **192.168.1.7:80**

Together, they form a **socket pair**:

**192.168.1.5:1099, 192.168.1.7:80**

A socket pair identifies the two endpoints of a communication. It helps distinguish one conversation from another.

The source port also acts as a return address for the application. When a response arrives, the transport layer uses the port information to pass it to the correct application.

### 6.3 Port number groups

Port numbers are 16 bits long, giving a range from **0 through 65535**.

The Internet Assigned Numbers Authority (IANA) divides the range into three groups:

| Port group | Range | Description |
|---|---:|---|
| Well-known ports | 0–1023 | Reserved for common services and applications |
| Registered ports | 1024–49151 | Assigned by IANA for specific processes or applications |
| Private / Dynamic ports | 49152–65535 | Also called ephemeral ports; commonly assigned dynamically to client applications |

Some client operating systems may use registered ports instead of dynamic ports when assigning source ports.

### 6.4 Common port numbers

The following are common ports listed in the course material.

| Port | Protocol | Application / service |
|---:|---|---|
| 20 | TCP | FTP data |
| 21 | TCP | FTP control |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | UDP, TCP | DNS |
| 67 | UDP | DHCP server |
| 68 | UDP | DHCP client |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 161 | UDP | SNMP |
| 443 | TCP | HTTPS |

**Memory tip:** HTTP is port 80, HTTPS is port 443, DNS is port 53, and FTP control is port 21.

### 6.5 The netstat command

The **netstat** command is used to view network connections on a host.

It can display:

- The protocol in use.
- The local IP address and port.
- The foreign (remote) IP address and port.
- The connection state.

Example:

~~~cmd
netstat
~~~

By default, netstat attempts to resolve IP addresses to domain names and port numbers to well-known application names.

Use the **-n** option to show IP addresses and port numbers numerically:

~~~cmd
netstat -n
~~~

The course notes that unexplained TCP connections may be a security concern. Netstat can help you inspect active connections.

## 7. TCP Communication Process

### 7.1 TCP server processes

Each server application is configured to use a port number. The port can be assigned automatically or configured by an administrator.

A server application that is active and accepting connections on a port is considered to have that port **open**.

A server can have many ports open at the same time, one for each active server application.

Within the same transport protocol, two services on the same host cannot use the same port number at the same time. For example, a web server and an FTP service cannot both use TCP port 80 on that host.

### 7.2 TCP connection establishment: the three-way handshake

Before sending application data, TCP establishes a connection using a process called the **three-way handshake**.

1. **SYN — Client to server:** The client requests a connection and sends a segment with the SYN flag set.
2. **SYN + ACK — Server to client:** The server acknowledges the client's request and sends its own SYN.
3. **ACK — Client to server:** The client acknowledges the server. The connection is established.

The three-way handshake:

- Checks that the destination device is available to communicate.
- Checks that the destination has an active service accepting requests on the requested port.
- Informs the destination that the client wants to establish a session.

### 7.3 TCP session termination

TCP is **full duplex**. This means each connection contains two one-way communication sessions.

To close both directions, TCP uses a FIN and ACK exchange for each direction. The complete termination process therefore uses four exchanges:

1. One host sends **FIN** to indicate it has no more data to send.
2. The other host replies with **ACK**.
3. The other host sends its own **FIN** when it has finished sending.
4. The first host replies with **ACK**.

Either host can begin the termination process.

### 7.4 TCP control flags

The TCP header has a 6-bit Control Bits field. Each flag can be on or off.

| Flag | Meaning in the course |
|---|---|
| URG | Urgent pointer field is significant |
| ACK | Acknowledgment flag; used during connection establishment and termination |
| PSH | Push function |
| RST | Resets the connection after an error or timeout |
| SYN | Synchronises sequence numbers during connection establishment |
| FIN | Indicates that the sender has no more data to send; used during termination |

## 8. TCP Reliability and Flow Control

### 8.1 Sequence numbers and ordered delivery

TCP segments can take different routes through a network. They may arrive out of order.

TCP uses **sequence numbers** to put the data back into the original order.

- The sequence number identifies the first data byte in a TCP segment.
- During session setup, an Initial Sequence Number (ISN) is selected.
- As data is sent, the sequence number increases by the number of bytes transmitted.
- The receiver can use the numbers to identify missing data and reorder segments.

The ISN is not normally 1; it is effectively a random starting number. The course uses 1 in its examples to make the explanation easier.

The receiving TCP process places segment data in a receiving buffer. It reorders segments and passes the data to the application in the correct order.

### 8.2 Acknowledgment numbers

TCP uses sequence numbers and acknowledgment numbers together.

The **ACK number** tells the sender the next byte that the receiver expects.

This allows the sender to know which data has arrived and which data may be missing.

### 8.3 Data loss and retransmission

Data can be lost while travelling through a network. TCP handles this by retransmitting data that has not been acknowledged.

TCP uses timers to determine how long to wait for an acknowledgment.

Example from the course:

- Host A sends segments 1 through 10.
- Segments 3 and 4 are lost.
- Host B acknowledges that it next expects segment 3.
- Without selective acknowledgment, Host A may resend segments 3 through 10, including some segments that Host B already received.

This can create duplicate data and unnecessary traffic.

### 8.4 Selective Acknowledgment (SACK)

The course describes **Selective Acknowledgment (SACK)** as an optional TCP feature negotiated during the three-way handshake.

If both hosts support SACK, the receiver can identify data that it received even when some earlier data is missing.

Using the example above:

- Host B acknowledges that it next expects segment 3.
- It also reports that segments 5 through 10 arrived.
- Host A only needs to retransmit the missing segments 3 and 4.

This can reduce unnecessary retransmission.

### 8.5 Flow control and window size

**Flow control** helps prevent a sender from overwhelming the receiver.

The TCP header contains a 16-bit **window size** field. It tells the sender how many bytes the receiver can accept and process at one time before further acknowledgment is needed.

The initial window size is agreed during the three-way handshake. The receiver can adjust the advertised window depending on available buffer space.

Example from the course:

- The receiver advertises a window size of 10,000 bytes.
- The sender can send up to that amount before it must wait for acknowledgment.
- As the receiver processes the data, it sends acknowledgments.
- The sender can then continue sending more data.

The acknowledgment number identifies the next byte expected.

### 8.6 Sliding windows

As acknowledgments arrive, the sender's allowed sending range moves forward. This is called the **sliding window**.

The sender does not need to wait for the entire original window to be filled before it can continue. As the receiver acknowledges and processes data, the sender can keep transmitting within the updated window.

If the receiver has less buffer space available, it can advertise a smaller window. The sender must then reduce the amount of unacknowledged data it sends.

### 8.7 Maximum Segment Size (MSS)

The **Maximum Segment Size (MSS)** is the largest amount of application data, in bytes, that a device can receive in one TCP segment.

- MSS is carried in the TCP options field.
- MSS does **not** include the TCP header.
- It is typically exchanged during the three-way handshake.

The course gives a common Ethernet example:

| Component | Size |
|---|---:|
| Ethernet MTU | 1500 bytes |
| IPv4 header | 20 bytes |
| TCP header | 20 bytes |
| Remaining TCP data (MSS) | **1460 bytes** |

Calculation:

**1500 - 20 - 20 = 1460 bytes**

### 8.8 Congestion avoidance

**Congestion** happens when too much traffic overloads network devices such as routers. Packets may be discarded.

If TCP segments are lost, the sender may not receive acknowledgments. TCP can interpret missing or delayed acknowledgments as a sign of congestion.

To help control congestion:

- The sender reduces the amount of data it sends before receiving an acknowledgment.
- This limits the amount of traffic added to an already congested network.
- TCP uses congestion-handling mechanisms, timers, and algorithms.

The course distinguishes this from the receiver's advertised window: in the congestion example, it is the **sender** that reduces the amount of unacknowledged data it sends.

## 9. UDP Communication

### 9.1 Low overhead

UDP does not establish a connection before sending data. It has a small header and does not create connection-management traffic.

This makes UDP useful when an application needs fast delivery and can tolerate some data loss.

### 9.2 UDP datagram reassembly

UDP datagrams may travel along different routes and arrive out of order.

Unlike TCP, UDP does not use sequence numbers to reorder them.

UDP passes the data on in the order it was received. If the correct order matters, the application itself must identify the sequence and decide how to process the data.

Lost UDP datagrams are not retransmitted by UDP.

### 9.3 UDP server processes

UDP server applications use well-known or registered port numbers.

When a UDP datagram arrives at a port assigned to an active application, UDP passes the data to that application.

Examples from the course:

- DNS requests are received on UDP port 53.
- RADIUS requests are received on UDP port 1812.

### 9.4 UDP client processes

A UDP client usually selects a temporary source port dynamically.

The destination port is normally the well-known or registered port assigned to the server application.

The same source and destination port pair is used for the datagrams in the transaction.

When the server sends data back, the source and destination ports are reversed.

Example:

| Direction | Source port | Destination port |
|---|---:|---:|
| DNS request | 49152 (client example) | 53 (DNS server) |
| DNS response | 53 (DNS server) | 49152 (client) |

## 10. Packet Tracer — TCP and UDP Communications

The supplied Packet Tracer activity has two objectives:

1. Generate network traffic in Simulation mode.
2. Examine the functionality of TCP and UDP.

### 10.1 Generate traffic and observe multiplexing

The activity uses different client applications to generate traffic:

- HTTP client: opens a web page from the server.
- FTP client: starts an FTP connection.
- DNS client: uses nslookup to query a name.
- Email client: sends a message to the server.

In Simulation mode, use **Capture/Forward** to observe the PDUs moving through the network.

The activity demonstrates:

- Traffic from different applications can share the same network.
- The different PDU colours represent different protocols.
- Only one PDU can cross a wire in each direction at a time in the simulation.
- Interleaving multiple conversations is called **conversation multiplexing**.

### 10.2 Examine HTTP traffic

The activity filters for HTTP and TCP.

When the HTTP client connects to the server:

- TCP establishes the connection before the HTTP data is sent.
- This is why the HTTP PDU takes longer to appear.
- The communication is considered reliable because it uses TCP.
- The server's HTTP destination port is 80.
- The client's source port is dynamically selected and may vary.

The activity shows TCP flags during the connection and data exchange, including SYN, SYN+ACK, ACK, and PSH+ACK.

### 10.3 Examine FTP traffic

The activity starts an FTP connection to the server.

- FTP uses TCP.
- The FTP control destination port is 21.
- The client's source port is dynamically selected and may vary.
- TCP uses the three-way handshake before FTP application data is exchanged.

The Packet Tracer server responds with the message:

**Welcome to PT Ftp server**

### 10.4 Examine DNS traffic

The activity filters for DNS and UDP.

- DNS traffic in this activity uses UDP.
- The DNS server's destination port is 53.
- The client uses a dynamically selected source port.
- UDP does not have TCP sequence and acknowledgment numbers.
- The response reverses the source and destination ports.

The DNS answer in the activity resolves multiserver.pt.ptu to **192.168.1.254**.

### 10.5 Examine email traffic

The activity filters for POP3, SMTP, and TCP.

- Email traffic in the activity uses TCP.
- SMTP uses TCP port 25.
- POP3 uses TCP port 110.
- The client uses a dynamically selected source port.
- TCP flags such as SYN, SYN+ACK, ACK, and PSH+ACK appear during connection setup and data transfer.

## 11. Module Summary

### Transport layer

- The transport layer provides logical communication between applications on different hosts.
- Its responsibilities include tracking conversations, segmentation and reassembly, adding headers, identifying applications, and conversation multiplexing.
- The two transport protocols are TCP and UDP.

### TCP

- TCP is connection-oriented, stateful, and reliable.
- TCP establishes a session using the three-way handshake.
- TCP acknowledges received data and retransmits unacknowledged data.
- Sequence numbers help reorder data.
- Acknowledgment numbers indicate the next byte expected.
- The window size provides flow control.
- MSS indicates the largest amount of application data in one TCP segment.
- TCP uses congestion-handling mechanisms to reduce traffic when congestion is detected.
- FIN and ACK flags are used to terminate a TCP session.

### UDP

- UDP is connectionless, stateless, and best effort.
- UDP has less overhead than TCP.
- UDP does not provide TCP-style acknowledgments, retransmission, or flow control.
- UDP processes datagrams in the order they arrive.
- If order or reliability is needed, the application must handle it.

### Port numbers

- TCP and UDP both use source and destination port numbers.
- A socket combines an IP address and a port number.
- A socket pair identifies both endpoints of a conversation.
- Well-known ports are 0–1023.
- Registered ports are 1024–49151.
- Private/dynamic ports are 49152–65535.
- netstat displays active connections and their local and remote addresses and ports.

---

## 12. Quick Revision Checklist

- [ ] Explain the role of the transport layer.
- [ ] Identify the five transport-layer responsibilities.
- [ ] Explain conversation multiplexing.
- [ ] Compare TCP and UDP.
- [ ] Identify applications that commonly use TCP and UDP.
- [ ] State the size and fields of the TCP header.
- [ ] State the size and fields of the UDP header.
- [ ] Explain source and destination port numbers.
- [ ] Explain sockets and socket pairs.
- [ ] Recall the three port-number groups and their ranges.
- [ ] Recognise common ports such as 21, 22, 25, 53, 67, 68, 69, 80, 110, 143, 161, and 443.
- [ ] Explain what netstat and netstat -n display.
- [ ] Explain the TCP three-way handshake: SYN, SYN+ACK, ACK.
- [ ] Explain TCP session termination: FIN, ACK, FIN, ACK.
- [ ] Recognise the six TCP flags: URG, ACK, PSH, RST, SYN, FIN.
- [ ] Explain sequence numbers and acknowledgment numbers.
- [ ] Explain retransmission and SACK.
- [ ] Explain flow control and the sliding window.
- [ ] Calculate the course's Ethernet MSS example: 1500 - 20 - 20 = 1460 bytes.
- [ ] Explain how TCP responds to congestion.
- [ ] Explain how UDP handles datagrams that arrive out of order.
- [ ] Identify the transport protocols and ports shown in the Packet Tracer activity.

---

## Source Material

These notes are based on the supplied Cisco Networking Academy Module 9 materials:

- 9.0 Introduction.
- 9.1 Transportation of Data.
- 9.2 TCP Overview.
- 9.3 UDP Overview.
- 9.4 Port Numbers.
- 9.5 TCP Communication Process.
- 9.6 Reliability and Flow Control.
- 9.7 UDP Communication.
- 9.8 Transport Layer Summary.
- Packet Tracer — TCP and UDP Communications.

The Packet Tracer examples use sample ports and addresses. Client-side temporary port numbers can vary between runs.
