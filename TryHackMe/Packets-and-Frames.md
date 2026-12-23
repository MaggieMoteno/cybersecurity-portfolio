
**Room:** Packets & Frames

**Topics:** Encapsulation, TCP/IP, TCP Handshake, UDP, Network Ports

---

## 📦 1. Understanding Packets and Frames

I learned that large messages can be broken into smaller pieces to travel across a network.

Although packets and frames work together, they operate at different layers of the OSI model.

### 📦 Packets

Packets operate at **Layer 3 (Network Layer)**.

They contain information such as:

- Source IP address
- Destination IP address
- IP header
- Payload

### ✉️ Frames

Frames operate at **Layer 2 (Data Link Layer)**.

They encapsulate packets and contain additional information such as MAC addresses.

### 💡 A Simple Example

Think of sending a letter through the post.

- 📄 The letter represents the packet.
- ✉️ The envelope represents the frame.
- 📬 The delivery process represents network communication.

This helped me understand how packets and frames work together.

### 🔄 Encapsulation and Decapsulation

**Encapsulation** is the process of adding information to data as it moves through networking layers.

**Decapsulation** is the reverse process, where the added information is removed as data reaches its destination.

### 🧠 What I Learned

When an image is downloaded from a website, it is transferred in smaller pieces rather than one large message.

These pieces are reconstructed by the receiving system.

---

## 🧾 2. Understanding Packet Headers

Packets contain important information known as headers.

These headers help devices understand how data should travel across a network.

| Header | Description |
|--------|-------------|
| Source IP | Identifies where the packet originated |
| Destination IP | Identifies where the packet is going |
| Time to Live (TTL) | Limits how long a packet can travel |
| Checksum | Helps detect errors |
| Payload | Contains the information being transmitted |

### 🔐 Cybersecurity Connection

Packet headers are important in cybersecurity because they provide information about network communication.

As an aspiring SOC Analyst, understanding these details can help me investigate suspicious network traffic.

---

## 🏗️ 3. Understanding the TCP/IP Model

I learned that the TCP/IP model consists of four layers.

### 🌍 The Four TCP/IP Layers

1. **Application Layer**
   - Provides network services to applications.

2. **Transport Layer**
   - Handles communication between applications.
   - Uses protocols such as TCP and UDP.

3. **Internet Layer**
   - Handles IP addressing and routing.

4. **Network Interface Layer**
   - Handles communication over the local network.

### 💡 Key Takeaway

Just like the OSI model, the TCP/IP model uses encapsulation to prepare data for transmission.

---

## 🤝 4. Understanding TCP

TCP stands for **Transmission Control Protocol**.

I learned that TCP is a connection-oriented protocol.

This means a connection must be established between two devices before application data can be transmitted.

TCP focuses on reliable and ordered delivery of data.

### ✅ Advantages of TCP

- Provides reliable data delivery.
- Uses acknowledgements to confirm received data.
- Supports retransmission of missing data.
- Maintains the correct order of transmitted data.
- Uses flow control to prevent overwhelming the receiver.

### ⚠️ Disadvantages of TCP

- Requires connection establishment.
- Has more overhead than UDP.
- Lost packets can cause delays.
- Requires additional processing for reliability.

---

## 🧩 5. Understanding TCP Headers

TCP uses several important header fields.

| TCP Header Field | Purpose |
|------------------|---------|
| Source Port | Identifies the sending application |
| Destination Port | Identifies the receiving application |
| Sequence Number | Tracks the position of bytes in the data stream |
| Acknowledgement Number | Indicates the next byte expected |
| Checksum | Helps detect corrupted TCP segments |
| Flags | Controls connection behaviour |
| Data | Carries application information |

### 🧠 What I Learned

Sequence numbers and acknowledgement numbers are important because they help TCP manage the order and reliability of transmitted data.

---

## 🤝 6. The TCP Three-Way Handshake

One of the most interesting things I learned was the TCP three-way handshake!

The three-way handshake establishes a connection between two devices before normal application data transfer begins.

### 🔄 The Three Steps

**Step 1: SYN**

The client sends a SYN packet to request a connection.

**Step 2: SYN-ACK**

The server responds with a SYN-ACK packet.

This acknowledges the client's request and begins synchronisation.

**Step 3: ACK**

The client sends an ACK packet to acknowledge the server's response.

The connection is now established.

### 💻 Handshake Order

```text
Client                  Server

  |-------- SYN -------->|
  |                      |
  |<------ SYN-ACK ------|
  |                      |
  |-------- ACK -------->|
  |                      |
  |    Connection        |
  |    Established       |
```

### 💡 What I Learned

The TCP handshake allows devices to establish communication and agree on initial sequence numbers.

I also learned that sequence numbers help track transmitted data and maintain the correct order.

---

## 👋 7. Closing a TCP Connection

I learned that TCP connections should be properly closed when communication is finished.

This helps release resources used by the connection.

### Important TCP Flags

| Flag | Purpose |
|------|---------|
| SYN | Initiates a connection |
| SYN-ACK | Acknowledges and responds to a connection request |
| ACK | Acknowledges received segments |
| FIN | Initiates an orderly shutdown |
| RST | Abruptly resets a connection |

### 🤝 Alice and Bob Example

The TryHackMe lab used Alice and Bob to demonstrate TCP communication.

I learned that:

1. A device can send a FIN packet to begin closing a connection.
2. The receiving device acknowledges the FIN.
3. The other device can also send a FIN.
4. A final acknowledgement completes the orderly closure.

### 🔐 Cybersecurity Connection

Understanding TCP flags is important because unusual connection patterns can sometimes indicate suspicious network activity.

---

## ⚡ 8. Understanding UDP

UDP stands for **User Datagram Protocol**.

Unlike TCP, UDP is connectionless.

This means UDP does not require a three-way handshake before transmitting data.

### ✅ Advantages of UDP

- Has less overhead than TCP.
- Can support low-latency communication.
- Does not require connection establishment.
- Allows applications to control how they handle lost data.

### ⚠️ Disadvantages of UDP

- Does not guarantee delivery.
- Does not guarantee packet ordering.
- Does not automatically retransmit lost packets.
- Applications must implement additional reliability mechanisms when needed.

### 🎥 Where UDP Is Useful

UDP can be useful for:

- Real-time video communication.
- Voice chat.
- Applications requiring low latency.
- Services that can tolerate some packet loss.

---

## 🔎 9. TCP vs UDP

I learned that TCP and UDP are both transport protocols, but they behave differently.

| TCP 🤝 | UDP ⚡ |
|--------|--------|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Uses acknowledgements | No built-in acknowledgements |
| Maintains data order | Does not guarantee data order |
| More protocol overhead | Less protocol overhead |
| Common in file transfers | Common in real-time communication |

### 💡 My Biggest Takeaway

TCP is useful when reliable, ordered delivery is important.

UDP is useful when low latency and reduced overhead are priorities.

Both protocols play important roles in networking.

---

## 🚪 10. Understanding Network Ports

Another important topic I learned was network ports.

A port is a numerical identifier used to direct network communication to a particular application or service.

Port numbers range from:

```text
0 - 65535
```

### 🚢 The Harbour Analogy

I learned that network ports can be compared to ports at a harbour.

Just as ships must arrive at the appropriate docking location, network data must reach the correct service port.

### 💻 Common Network Ports

| Protocol | Port | Purpose |
|----------|------|---------|
| FTP | 21 | File transfer |
| SSH | 22 | Secure remote command-line access |
| HTTP | 80 | Web communication |
| HTTPS | 443 | Encrypted web communication |
| SMB | 445 | File and printer sharing |
| RDP | 3389 | Remote desktop access |

### 🧠 What I Learned

Different applications use different ports.

However, services do not always have to use their default port numbers.

For example, a web server can be configured to use port 8080 instead of port 80.

---

## 🧪 11. Practical Lab Activities

During this room, I explored practical exercises designed to demonstrate network communication.

### 🤝 TCP Handshake Activity

The lab introduced an activity involving Alice and Bob.

The objective was to arrange TCP messages in the correct order.

The activity helped reinforce my understanding of:

- SYN
- SYN-ACK
- ACK
- FIN
- TCP connection establishment
- TCP connection closure

### 🌐 Network Port Challenge

Another practical challenge involved connecting to a specific IP address and port.

**IP Address:**

```text
8.8.8.8
```

**Port Number:**

```text
1234
```

The objective was to establish a connection through the interactive lab and retrieve a flag.

This activity demonstrated how an IP address and port number work together to identify a destination service.

---

## 🌸 13. My Personal Reflection

Today's TryHackMe lab helped me understand how data is transmitted between devices.

Before this lab, I had learned about the OSI model, IP addresses, and networking fundamentals.

This room helped me connect those concepts to the actual process of sending information across a network.

One of my favourite topics was the TCP three-way handshake.

I found it interesting to learn how two devices establish communication using SYN, SYN-ACK, and ACK messages.

I also enjoyed learning about TCP and UDP because I now understand why different applications may use different transport protocols.

Another important lesson was understanding ports and how devices use them to communicate with specific services.

### 💡 My Biggest Takeaway

Network communication involves much more than simply sending information from one computer to another.

Devices depend on addressing, encapsulation, protocols, and ports to communicate correctly.

Understanding these concepts is helping me build a stronger foundation for my future career in cybersecurity.

---

## 🎯 14. Key Skills and Concepts Learned

✅ Packets and Frames

✅ OSI Model Layers 2 and 3

✅ Encapsulation and Decapsulation

✅ Packet Headers

✅ TCP/IP Model

✅ Transmission Control Protocol (TCP)

✅ TCP Sequence and Acknowledgement Numbers

✅ TCP Three-Way Handshake

✅ TCP Connection Closure

✅ TCP Flags

✅ User Datagram Protocol (UDP)

✅ TCP vs UDP

✅ Network Ports

✅ Common Networking Protocols

✅ Network Communication Fundamentals



---

**Made with 💗 by Rahma | Aspiring SOC Analyst 🔐**
