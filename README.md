# Cyber-Security-Notes
# Networking Fundamentals – Beginner Cheat Sheet

## About This Repository

Welcome! This repository contains my personal study notes from learning networking fundamentals as part of my cybersecurity journey.

I'm documenting networking concepts in simple language to make them easier to understand, remember, and apply.

My goal is to build a strong foundation for a future career in cybersecurity, starting with SOC analysis and eventually moving toward threat hunting.

These notes are written for beginners and are based on my hands-on learning and practice.

---

# 1. Unicast, Multicast, and Broadcast

These are three different ways devices send information across a network.

### Unicast – One to One

- One device sends information to one specific device.
- Example: Your computer sends a message to a particular server.

**Remember:** One sender → One receiver.

### Multicast – One to a Selected Group

- One device sends information to multiple selected devices.
- Only devices that belong to the intended group receive the traffic.

**Remember:** One sender → Selected group.

### Broadcast – One to Everyone

- One device sends information to all devices in its local broadcast domain.
- Devices in that broadcast domain can receive the message.

**Remember:** One sender → Everyone in the broadcast domain.

### Quick Comparison

| Transmission | Meaning |
|---|---|
| Unicast | One to one |
| Multicast | One to selected group |
| Broadcast | One to everyone in the local broadcast domain |

---

# 2. Broadcast Domain

A broadcast domain is a section of a network where broadcast messages can reach devices.

### Simple Explanation

Imagine a classroom.

If someone shouts a message and everyone in that classroom can hear it, that classroom represents a broadcast domain.

### Important Things to Remember

- Routers separate broadcast domains.
- Each router interface connected to a separate network creates a boundary between broadcast domains.
- VLANs can separate broadcast domains on switches.
- Without VLAN configuration, devices connected to the same switch can generally belong to the same broadcast domain.

**Remember:** A router separates broadcast domains.

---

# 3. Collision Domain

A collision domain is an area of a network where devices share the same communication path and collisions can occur.

A collision happens when two devices transmit at the same time on a shared, half-duplex Ethernet medium.

### Hub

- A hub sends incoming traffic out through all its other ports.
- All connected devices share the same collision domain.

**Remember:** One hub = One shared collision domain.

### Switch

- A switch sends traffic toward the appropriate destination port.
- Each switch port creates its own collision domain in traditional Ethernet networking.

**Remember:** Each switch port = Separate collision domain.

### Quick Comparison

| Device | Collision Domain |
|---|---|
| Hub | All connected ports share one |
| Switch | Each port has its own |
| Router | Each interface separates broadcast domains |

Note: Collision domains are a traditional Ethernet concept. Modern full-duplex switched Ethernet does not normally experience Ethernet collisions.

---

# 4. IP Address

An IP address is a logical address assigned to a network interface.

It helps devices identify each other and communicate across networks.

### Example

`192.168.1.10`

An IPv4 address contains:

- 4 sections called octets.
- Each octet contains 8 bits.
- 32 bits total.

### Remember

- IP address = Logical address.
- Routers use IP addresses to move packets between networks.
- IP addresses can change depending on network configuration.

**Simple analogy:** An IP address is like a mailing address. It helps information find the correct destination.

---

# 5. MAC Address

A MAC address identifies a network interface at the Data Link layer.

### Example

`02-60-8C-7A-12-3D`

A MAC address is normally written as:

- 6 pairs of hexadecimal characters.
- 48 bits total.

### Remember

- MAC address = Network interface identifier.
- Used for communication on a local network.
- Ethernet switches use MAC addresses to forward frames.
- MAC addresses can be changed or randomized in some situations.

**Simple analogy:** IP is like a mailing address, while a MAC address is like the identifier of the network interface receiving the local delivery.

### IP vs. MAC

| IP Address | MAC Address |
|---|---|
| Logical address | Interface identifier |
| Layer 3 | Layer 2 |
| Used for routing | Used for local network delivery |
| Example: 192.168.1.10 | Example: 02-60-8C-7A-12-3D |

---

# 6. Subnet Mask

A subnet mask helps a computer determine which part of an IP address identifies the network and which part identifies the device.

### Example

IP Address: `192.168.3.100`

Subnet Mask: `255.255.255.0`

Network Address: `192.168.3.0`

### Why Do We Need a Subnet Mask?

Computers need to know whether another device is:

1. On the same local network.
2. On a different network.

If the destination is on another network, the computer normally sends the traffic to its default gateway.

### Common Subnet Masks

| Prefix | Subnet Mask |
|---|---|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |
| /28 | 255.255.255.240 |
| /29 | 255.255.255.248 |
| /30 | 255.255.255.252 |

### What Does /24 Mean?

`/24` means that the first 24 bits of the subnet mask are set to 1.

Binary:

`11111111.11111111.11111111.00000000`

Decimal:

`255.255.255.0`

**Remember:** The number after the slash tells you how many network bits are set to 1.

---

# 7. Binary Basics

Computers work with binary numbers.

Binary uses only two numbers:

- 0 = Off
- 1 = On

Each IPv4 octet contains 8 binary positions.

### Binary Place Values

| Position | Value |
|---|---:|
| 1 | 128 |
| 2 | 64 |
| 3 | 32 |
| 4 | 16 |
| 5 | 8 |
| 6 | 4 |
| 7 | 2 |
| 8 | 1 |

### Example: Convert 10 to Binary

We need to make 10 using the place values.

8 + 2 = 10

Therefore:

`00001010`

### Example: Convert 192 to Binary

128 + 64 = 192

Therefore:

`11000000`

### Another Example: Convert 100 to Binary

64 + 32 + 4 = 100

Therefore:

`01100100`

**Remember:** Add the place values wherever there is a 1.

---

# 8. Bitwise AND Operation

The AND operation helps us calculate a network address using an IP address and subnet mask.

### AND Rules

| First Bit | Second Bit | Result |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Remember:** AND only produces 1 when BOTH bits are 1.

### Example

IP Address:

`192.168.3.100`

Subnet Mask:

`255.255.255.0`

Binary IP:

`11000000.10101000.00000011.01100100`

Binary Mask:

`11111111.11111111.11111111.00000000`

Result:

`11000000.10101000.00000011.00000000`

Network Address:

`192.168.3.0`

### Why Does This Matter?

The computer uses this calculation to determine the network portion of an IP address.

---

# 9. Basic Windows Networking Commands

These commands are useful when investigating network information on a Windows system.

### ipconfig

Displays basic IP configuration.

```cmd
ipconfig
```

Useful for finding:
- IPv4 address
- Subnet mask
- Default gateway

### ipconfig /all

Displays detailed network adapter information.

```cmd
ipconfig /all
```

Useful for finding:
- Adapter name and description
- Physical address (MAC address)
- IPv4 address
- Subnet mask
- Default gateway
- DHCP information
- DNS servers

### getmac

Displays MAC addresses.

```cmd
getmac
```

More detailed version:

```cmd
getmac /v /fo list
```

### hostname

Displays the computer's name.

```cmd
hostname
```

**Important:** Hostname is NOT the MAC address or the vendor.

### Finding a Specific Network Adapter

When using `ipconfig /all`:

1. Find the adapter name.
2. Look under its section.
3. Find the IPv4 Address if asked for the IP.
4. Find the Subnet Mask if asked for the subnet mask.
5. Find the Physical Address if asked for the MAC address.

### Understanding the Fields

| Field | What It Means |
|---|---|
| Host Name | Computer's name |
| IPv4 Address | Device's IP address |
| Subnet Mask | Identifies the network portion |
| Physical Address | MAC address |
| Default Gateway | Router used to reach other networks |
| DNS Servers | Servers that resolve domain names into IP addresses |

---

# 10. MAC Address Vendor Lookup

A MAC address can sometimes help identify the organization assigned the address range.

### What Is an OUI?

OUI stands for Organizationally Unique Identifier.

It is traditionally the first 3 bytes (first 6 hexadecimal characters) of a MAC address.

Example:

`02-60-8C-7A-12-3D`

The first three pairs are:

`02-60-8C`

These can be checked against a MAC vendor database.

### Important Note

Some MAC addresses are locally administered or randomized. These may not identify the actual hardware manufacturer.

Do not assume every MAC address will produce a reliable vendor result.

---

# 11. Quick Networking Reference

| Term | Simple Meaning |
|---|---|
| IP Address | Logical network address |
| MAC Address | Network interface identifier |
| Subnet Mask | Separates network and device portions |
| Router | Connects different networks |
| Switch | Connects devices on a local network |
| Hub | Sends traffic to all other ports |
| Broadcast | One device sends to everyone in its broadcast domain |
| Unicast | One device sends to one destination |
| Multicast | One device sends to a selected group |
| Broadcast Domain | Area where broadcast messages can reach |
| Collision Domain | Shared communication area where collisions can occur |
| VLAN | Separates a physical network into logical networks |
| OUI | First 3 bytes of a traditional MAC address |

---

# 12. My Learning Progress

This repository will grow as I continue studying networking and cybersecurity.

Topics covered so far:

- [x] Unicast, multicast, and broadcast
- [x] Broadcast domains
- [x] Collision domains
- [x] IP addresses
- [x] MAC addresses
- [x] Subnet masks
- [x] Binary conversion
- [x] Bitwise AND
- [x] Basic Windows networking commands
- [x] MAC address vendor lookup

Future topics to add:

- [ ] VLANs
- [ ] TCP and UDP
- [ ] DNS
- [ ] DHCP
- [ ] ARP
- [ ] OSI Model
- [ ] Encapsulation and decapsulation
- [ ] Common network ports and protocols
- [ ] Packet analysis with Wireshark
- [ ] Basic SOC investigations

---

## Final Note

These notes represent my learning journey in cybersecurity.

I believe understanding the fundamentals is important before moving into more advanced security concepts.

I will continue updating this repository as I gain more knowledge and hands-on experience.

**Learn the fundamentals. Practice the concepts. Build the skills.**
---

# Virtual Local Area Network (VLAN)

### What Is a VLAN?

VLAN stands for **Virtual Local Area Network**.

A VLAN allows network administrators to separate devices into different logical networks, even when those devices are connected to the same physical switch.

**Simple Explanation:**

Imagine a company with three departments:

- HR
- Finance
- IT

Instead of putting every computer into one big network, the company can separate them using VLANs.

Each department gets its own logical network.

### Example

| Department | VLAN | Network |
|---|---|---|
| HR | VLAN 10 | 192.168.10.0 |
| Finance | VLAN 20 | 192.168.20.0 |
| IT | VLAN 30 | 192.168.30.0 |

Even if all these computers connect to the same physical switch, VLANs keep their network traffic separated.

### How VLANs Work

- VLANs logically separate devices into different networks.
- You can configure multiple VLANs on one switch.
- VLANs can also work across multiple switches.
- Each VLAN is its own broadcast domain.
- Devices in different VLANs generally need a router or Layer 3 switch to communicate with each other.

**Remember:** One physical switch can contain multiple separate logical networks.

---

### Features and Benefits of VLANs

**1. Network Segmentation**

VLANs divide a large network into smaller logical networks.

Example: HR, Finance, and IT can each have their own VLAN.

**2. Separate Broadcast Domains**

Each VLAN creates a separate broadcast domain.

A broadcast sent in VLAN 10 does not normally reach devices in VLAN 20.

**3. Improved Security**

VLANs help separate departments and limit unnecessary access between groups.

Important: VLANs alone are not a complete security solution. Access controls and proper configuration are also needed.

**4. Better Network Performance**

Separating broadcast traffic can reduce unnecessary network traffic and congestion.

**5. Flexible Network Structure**

Devices can be grouped by department or purpose instead of only by their physical location.

**6. Cost Savings**
---

# Virtual Private Network (VPN)

### What Is a VPN?

VPN stands for **Virtual Private Network**.

A VPN allows someone to securely connect to a network from a different location through the internet.

It makes it possible to access network resources as if you were physically connected to that network.

### Simple Example

Imagine you work for a company but you're staying at home.

Your company has:
- Internal servers
- Shared files
- Company applications
- Private network resources

Instead of physically going to the office, you can use a VPN to connect to the company's network remotely.

Once connected, you can access authorized company resources.

**Remember:** VPN = Secure remote connection to another network.

---

### How Does a VPN Work?

A basic VPN connection involves two important components:

**1. VPN Client**

- The application or software used by the person connecting remotely.
- It runs on the user's computer, phone, or other device.
- It allows the user to connect to a VPN server.

**2. VPN Server**

- Receives VPN connection requests.
- Authenticates the user.
- Establishes the secure VPN connection.

### Steps of a VPN Connection

1. The user opens their VPN client application.
2. The user connects to the VPN server.
3. The VPN server checks the user's authentication.
4. If authorized, the connection is established.
5. Network traffic travels through the encrypted VPN tunnel.

**Remember:** Client → VPN Server → Authentication → Secure Connection.

---

### Important VPN Features

**1. Remote Access**

Users can connect to company networks from different locations.

**2. Authentication**

The VPN checks whether the user is allowed to connect.

Examples include:
- Username and password
- Multi-factor authentication (MFA)
- Digital certificates

**3. Encryption**

VPNs can encrypt network traffic while it travels through the VPN connection.

Encryption helps protect information from being read by unauthorized people.

**4. Secure Communication**

A VPN helps protect communication between the remote user and the VPN network endpoint.

---

### VPN vs. VLAN

These two technologies sound similar, but they do different things.

| VLAN | VPN |
|---|---|
| Virtual Local Area Network | Virtual Private Network |
| Separates devices into logical networks | Connects users or networks remotely |
| Provides network segmentation | Provides a secure remote connection |
| Each VLAN is a separate broadcast domain | Creates an encrypted connection when using an encrypted VPN protocol |

**Easy way to remember:**

- VLAN = Separates networks.
- VPN = Securely connects to a network remotely.

---

### Quick Notes – Remember These

- VPN = Virtual Private Network.
- VPN allows remote access to networks.
- A VPN client is used to connect to a VPN server.
- The VPN server authenticates the user.
- Authentication checks whether someone is
---

# Network Protocols

### What Is a Network Protocol?

A network protocol is a set of rules that tells devices how to communicate and exchange information over a network.

**Simple Explanation:**

Think of a network protocol as a common language.

If two people speak different languages, communication can be difficult. Network protocols give computers rules they can follow to communicate with each other.

**Remember:** Protocol = Rules for network communication.

---

### Types of Network Protocols

Network protocols can be separated into three general groups:

1. Communication Protocols
2. Management Protocols
3. Security Protocols

---

## 1. Communication Protocols

These protocols help devices communicate and exchange data.

### ARP – Address Resolution Protocol

- Finds the MAC address associated with an IPv4 address on a local network.
- Helps devices deliver information to the correct network interface.

**Example:** Your computer knows another device's IP address but needs its MAC address to send an Ethernet frame.

**Remember:** ARP = IP address to MAC address.

### IP – Internet Protocol

- Provides logical addressing.
- Helps packets travel between different networks.
- Routers use IP addresses to forward packets.

**Remember:** IP = Addresses and routing between networks.

### TCP – Transmission Control Protocol

- Provides reliable communication.
- Makes sure data arrives in the correct order.
- Detects missing data and retransmits when necessary.

**Example:** Loading a website or downloading a file using TCP.

**Remember:** TCP = Reliable and ordered delivery.

### UDP – User Datagram Protocol

- Sends data without establishing a connection first.
- Does not guarantee delivery or correct order.
- Has less communication overhead than TCP.

**Example:** Online gaming, live streaming, and voice communication can use UDP.

**Remember:** UDP = Faster, connectionless communication without guaranteed delivery.

### TCP vs. UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Maintains data order | No order guarantee |
| More overhead | Less overhead |

### BGP – Border Gateway Protocol

- Used to exchange routing information between different autonomous systems.
- Helps large networks determine how traffic should travel across the internet.

**Simple Explanation:** BGP helps large networks decide which routes to use to reach other networks.

**Remember:** BGP = Routing between large networks.

### DHCP – Dynamic Host Configuration Protocol

- Automatically assigns network configuration to devices.
- Can provide an IP address, subnet mask, default gateway, and DNS server information.

**Example:** When your phone connects to Wi-Fi, DHCP can automatically give it an IP address.

**Remember:** DHCP = Automatically gives devices network settings.

---

## 2. Management Protocols

These protocols help with network monitoring, management, diagnostics, and other network services.

### ICMP – Internet Control Message Protocol

- Used for network diagnostics and error reporting.
- Helps identify communication problems.
- Commonly associated with the `ping` command.

**Example:** You use ping to check whether another device responds over the network.

**Remember:** ICMP = Network diagnostics and error messages.

### SNMP – Simple Network Management Protocol

- Used to monitor and manage network devices.
- Can collect information from routers, switches, servers, and other equipment.

**Example:** A network administrator monitors whether a router is working properly.

**Remember:** SNMP = Monitoring and managing network devices.

### FTP – File Transfer Protocol

- Used to transfer files between computers.
- Traditional FTP does not encrypt credentials or file transfers.

**Example:** Uploading a file to an FTP server.

**Remember:** FTP = File transfer.

### POP3 – Post Office Protocol 3

- Used by email clients to retrieve messages from an email server.
- Often downloads messages to the user's device.

**Example:** An email application retrieves messages from an email server.

**Remember:** POP3 = Retrieves email.

### Telnet – Teletype Network

- Allows remote access to another computer through a command-line interface.
- Traditional Telnet does not encrypt communication.

**Example:** Connecting remotely to a network device using a terminal.

**Remember:** Telnet = Remote command-line access, but insecure without encryption.

---

## 3. Security Protocols

These protocols help protect information during communication.

### SSL – Secure Sockets Layer

- An older protocol designed to secure communication.
- Provides encryption and authentication.
- SSL is outdated and should not be used today.

**Remember:** SSL = Older security protocol.

### TLS – Transport Layer Security

- Modern protocol used to protect network communication.
- Provides encryption and helps protect information from being read by unauthorized people.
- Used by HTTPS websites.

**Example:** When you visit a secure website using HTTPS, TLS helps protect the connection.

**Remember:** TLS = Modern security for network communication.

### SSL vs. TLS

| SSL | TLS |
|---|---|
| Older protocol | Modern replacement |
| Outdated | Currently used |
| Insecure versions | Modern versions provide stronger security |

**Important:** SSL has been replaced by TLS. When learning cybersecurity, focus on TLS.

---

# Common Network Ports to Recognize

Ports help identify which application or service is communicating over a network.

| Protocol | Common Port | Purpose |
|---|---:|---|
| FTP | 20, 21 | File transfer |
| SSH | 22 | Secure remote access |
| Telnet | 23 | Unencrypted remote access |
| SMTP | 25 | Sending email |
| DNS | 53 | Domain name resolution |
| DHCP | 67, 68 | Automatic IP configuration |
| HTTP | 80 | Web traffic |
| POP3 | 110 | Email retrieval |
| NTP | 123 | Time synchronization |
| SNMP | 161, 162 | Network management |
| HTTPS | 443 | Secure web traffic |
| SMB
---

# OSI Reference Model

### What Is the OSI Model?

OSI stands for **Open Systems Interconnection**.

The OSI model is a framework that explains how computers communicate over a network.

It divides network communication into **7 layers**, with each layer having its own responsibility.

**Simple Explanation:**

Think of sending a package through the mail.

Different steps are needed:
- Preparing the package.
- Adding the destination address.
- Transporting it.
- Delivering it.
- Opening it.

The OSI model breaks network communication into similar steps.

**Remember:** OSI = 7 layers that explain network communication.

---

# The 7 OSI Layers

The OSI layers are numbered from Layer 1 to Layer 7.

| Layer | Name | Simple Job |
|---|---|---|
| 7 | Application | Network services used by applications |
| 6 | Presentation | Formats, encrypts, and compresses data |
| 5 | Session | Starts, manages, and ends sessions |
| 4 | Transport | Delivers data between applications |
| 3 | Network | Handles IP addresses and routing |
| 2 | Data Link | Handles MAC addresses and frames |
| 1 | Physical | Sends bits through cables or wireless signals |

**Important:** When sending data, it travels from Layer 7 down to Layer 1.

When receiving data, it travels from Layer 1 up to Layer 7.

---

## Layer 1 – Physical Layer

**Main Job:** Transmits raw bits (0s and 1s) through physical or wireless connections.

### Simple Explanation

This is the actual connection that carries information.

Examples:
- Ethernet cables.
- Fiber optic cables.
- Wireless radio signals.
- Electrical signals.

**Remember:** Physical Layer = Cables, signals, and bits.

---

## Layer 2 – Data Link Layer

**Main Job:** Handles communication between devices on the same local network.

### Simple Explanation

This layer uses MAC addresses to help deliver data
Learn>Lessons>Media Access Control (MAC) Address
Back
All Lessons
Introduction to Network Fundamentals 2 
Basic Concepts 
Virtual Local Area Network (VLAN) 
Virtual Private Network (VPN) 
Network Protocols 
OSI Reference Model 
Media Access Control (MAC) Address 
Address Resolution Protocol (ARP) 
Internet Protocol (IP) 
Internet Control Message Protocol (ICMP) 
Routing 
Network Fundamentals II 
Quiz
Media Access Control (MAC) Address

What is Network Interface Card?
Network Interface Card is a hardware that ensures establishing and maintaining the network connections and communications in computers. The inbound and outbound network packets in network communications are received/transmitted thanks to Network Interface Cards. There are many types of NIC hardware in various sizes and features. For example, there are NICs that provide Wireless communications. Wi-Fi is a feature that “Wireless NIC” hardware makes available. In short, network communications would not be possible without Network Interface Cards.



What is MAC Address?
The Media Access Control (MAC) address is the physical address required for network communication. IP address and MAC address take part together to provide network communication which cannot be established without either of them available on a device. MAC addresses are placed on NICs during production. Each of the NIC hardware produced has a unique MAC address.


(Image Source : https://www.youtube.com/watch?v=TIiQiw7fpsU)


The MAC address is “6 Byte” (48 bit) long and is expressed as Hexadecimal. The address below is an example of a MAC address:

MAC Address : 2C:54:91:88:C9:E3

The first 3 Byte of the MAC address is obtained from the relevant organizations specific to vendors. The last 3 bytes are determined by the vendor. In this way, each MAC address becomes a unique one.



Vendor Detection through MAC Address
You can determine the vendor that the MAC address belongs to using online services. For example, let's apply it on the following address:

MAC Vendors : https://macvendors.com/ 


This is how the online application looks upon accessing the site:


As you can see on the image above, the vendor information for the requested MAC address displayed successfully.

Another website that can be used for this purpose is “https://macaddress.io”.


This is how the online application looks upon accessing to the site. Let’s enter the MAC address: 


As seen in the image above, the information about the MAC address has been successfully displayed.

It is also possible to find the vendor’s information without using these online services, there are lists for this. For example, in the following page, we can query the first 3 Byte of the MAC address and obtain the vendor information:

MAC Vendors List  :  https://gist.github.com/aallan/b4bb86db86079509e6159810ae9bd3e4


Note: Since the list is long, only the first section is shown in the image above.

Vendor information of some MAC addresses may not be found through online services or lists. Therefore, it is always good to check multiple sources instead of a single one which will increase the likelihood of finding vendor information of the MAC address we are looking for.


Displaying the MAC addresses of Network Interfaces on Windows
We can utilize the “ipconfig /all” command over the command line to be able to display the MAC addresses on Windows. For example, let's see the MAC address by applying the command:


As seen in the image above, the MAC address of the Windows system has been displayed successfully.


Displaying the MAC addresses of Network Interfaces on Linux
We can utilize the “ifconfig” command over the command line to be able to display the MAC addresses on Linux. For example, let's see the MAC address by applying the command:


As seen in the image above, the MAC address of the Linux system has been displayed successfully.


In this part of our training, we have covered what the Network Interface Card (NIC) and MAC addresses are and their structures, as well as the vendor information of MAC addresses and how to find the MAC address on Windows & Linux. We will cover “Address Resolution Protocol (ARP)” in the next part of the training.

Lab Environment
Questions
Progress
100%
Correct

What is the MAC address assigned to the network adapter named "Microsoft KM-TEST Loopback Adapter" on the Windows system above?

Answer Format: XX-XX-XX-XX-XX-XX

Sample Answer: 34-17-eb-13-a2-37


02-60-8c-7a-12-3d
Completed
Correct

What is the vendor of the MAC address assigned to the network adapter named "Microsoft KM-TEST Loopback Adapter" on the Windows system above?

Answer Format: Vendor Name

Sample Answer: Microsoft


3com
Completed
Correct

What is the IP address assigned to the network interface of the network adapter named "Microsoft KM-TEST Loopback Adapter" on the Windows system above?

Answer Format: X.X.X.X

Sample Answer: 192.168.20.2
## 14. Address Resolution Protocol (ARP)

### What Is ARP?

**ARP (Address Resolution Protocol)** is used to find the MAC address that belongs to a known IPv4 address on a local network.

Think of it this way:

- **IP address** = The device's network address.
- **MAC address** = The device's physical network interface address.
- **ARP** = Helps match the IP address to the MAC address.

**Simple example:**

Your computer wants to send information to another computer on the same local network. It knows the other computer's IP address, but it does not know its MAC address.

ARP helps your computer find that MAC address.

### How ARP Works

ARP uses two main messages:

1. **ARP Request:** The computer broadcasts a message asking, "Who has this IP address? Tell me your MAC address."
2. **ARP Reply:** The device that owns that IP address responds with its MAC address.

**Example:**

Imagine Computer A wants to communicate with Computer B.

- Computer A knows Computer B's IP address.
- Computer A does not know Computer B's MAC address.
- Computer A sends an ARP Request to the local network.
- Computer B recognizes its own IP address.
- Computer B sends an ARP Reply containing its MAC address.
- Computer A can now use that MAC address to send the local network traffic.

**Remember:**
- ARP Request = Asking for a MAC address.
- ARP Reply = Providing the MAC address.
- ARP Request is normally broadcast.
- ARP Reply is normally unicast to the requesting device.

### ARP Table

An **ARP Table** stores IP addresses and their corresponding MAC addresses.

Think of it like a contact list:

- IP address = Contact name.
- MAC address = Contact's physical network address.

Your computer checks its ARP table before sending local network traffic. If it already has the MAC address, it may not need to send another ARP Request.

ARP records can be stored in two ways:

| Record Type | Meaning |
|---|---|
| Dynamic | Learned automatically through ARP communication. |
| Static | Manually entered by an administrator. |

Dynamic records usually expire after a certain period. Static records are manually configured and generally remain until removed or changed.

### Viewing the ARP Table

**Windows:**

```cmd
arp -a
```

Displays the ARP table, including IP addresses, physical addresses (MAC addresses), and record types.

**Linux:**

```bash
sudo arp
```

Displays ARP table information on systems that have the `arp` utility installed.

Another commonly used Linux command is:

```bash
ip neigh

### Internet Protocol (IP) – Quick Summary

**Internet Protocol (IP)** helps computers communicate across different networks by using logical IP addresses to route data packets.

An IP packet contains:
- **Header:** Information about the packet, including its source and destination IP addresses.
- **Data:** The actual information being transmitted.

**Important concepts:**
- **IP Address:** Identifies a device's logical network address.
- **TTL (Time to Live):** Limits how many network hops an IPv4 packet can travel before being discarded.
- **Header Checksum:** Checks the IPv4 header for errors.
- **IP Fragmentation:** Divides large IPv4 packets into smaller pieces when necessary.
- **Protocol Field:** Identifies the next protocol, such as TCP, UDP, or ICMP.

**Remember:**
- Source IP = Sender.
- Destination IP = Receiver.
- TTL = Limits packet hops.
- Header Checksum = Checks the IPv4 header.

**Key Takeaway:** IP is responsible for logical addressing and routing packets between networks. It does not guarantee successful delivery; protocols such as TCP provide reliability.
## 16. Internet Control Message Protocol (ICMP)

### What Is ICMP?

**ICMP (Internet Control Message Protocol)** works alongside IP to send network error messages and help test network connectivity.

Think of ICMP as a messenger that tells your computer what is happening when network communication fails or needs to be tested.

Examples of ICMP messages:
- Destination Unreachable
- Time Exceeded
- Echo Request
- Echo Reply

**Remember:** IP helps deliver packets, while ICMP reports network errors and supports connectivity testing.

### Ping

**Ping** is a command used to test whether another device responds over a network.

It works by sending an ICMP Echo Request and waiting for an ICMP Echo Reply.

Example:

```cmd
ping 8.8.8.8
```

To send 4 requests on Windows:

```cmd
ping -n 4 8.8.8.8
```

**Important:** No ping response does not always mean a device is offline. A firewall may block ICMP traffic.

### Traceroute (Tracert)

**Traceroute** shows the route network packets take to reach a destination.

On Windows, the command is:

```cmd
tracert google.com
```

It displays the network hops, usually routers, that packets pass through.

Think of it like tracking a package and seeing the stops it makes before reaching its destination.

### Ping vs. Tracert

| Command | Purpose |
|---|---|
| `ping` | Tests whether a device responds. |
| `tracert` | Shows the route packets take to a destination. |

### Why ICMP Matters to SOC Analysts

ICMP can help analysts investigate:
- Suspicious ping activity.
- Devices repeatedly testing network connectivity.
- Ping sweeps used to discover active devices.
- Network connectivity problems.
- Unusual ICMP traffic.

**Ping Sweep:** An activity where someone sends ping requests to multiple IP addresses to discover which devices respond.

This can be used for legitimate network discovery or malicious reconnaissance.

### ICMP Quick Reference

| Question | Answer |
|---|---|
| What does ICMP stand for? | Internet Control Message Protocol |
| What does ICMP do? | Reports network errors and supports connectivity testing |
| What command tests connectivity? | `ping` |
| What does a Ping Request do? | Asks a device to respond |
| What does a Ping Reply do? | Responds to a Ping Request |
| What Windows command shows the route to a destination? | `tracert` |
| What is a hop? | A step through a network device, usually a router |
| What is a Ping Sweep? | Sending ping requests to multiple IP addresses to discover devices |

### My Learning Progress

- [ ] Understand what ICMP does.
- [ ] Understand Ping Requests and Replies.
- [ ] Learn the Windows `ping` command.
- [ ] Understand the `tracert` command.
- [ ] Understand network hops.
- [ ] Learn why ICMP traffic matters in security monitoring.

**Key Takeaway:** ICMP helps devices report network problems and test connectivity. Ping checks whether a device responds, while tracert helps show the route packets take to reach a destination.
## 17. Network Routing

### What Is Routing?

**Routing** is the process of sending data packets from one network to another and deciding which path they should take.

Think of routing like a GPS:

- Packet = A delivery package.
- Destination IP = Where the package needs to go.
- Router = Helps choose the path.
- Routing Table = A list of available routes.

Routers use routing tables to decide where packets should go.

### What Is a Routing Table?

A **routing table** stores information about possible network paths.

It helps a device or router decide where to send network traffic.

On Windows, use this command to display the IPv4 routing table:

```cmd
route PRINT -4
```

Important routing table information:

| Field | Simple Explanation |
|---|---|
| Network Destination | The network or IP address the route is meant to reach. |
| Netmask | Identifies which part of the destination address represents the network. |
| Gateway | The next device the packet should be sent to. |
| Interface | The local network interface used to send the packet. |
| Metric | A value used to help choose between routes. Lower metrics are generally preferred when comparing otherwise suitable routes. |

### Three Types of Routing

**1. Static Routing**

A network administrator manually adds a route to the routing table.

- Routes are manually configured.
- They generally stay the same until an administrator changes or removes them.
- Useful when a network path is predictable.

**2. Dynamic Routing**

Routers automatically learn and update routes using routing protocols.

- Routes can change when network conditions change.
- Routers share routing information.
- Useful for larger or changing networks.

**3. Default Routing**

A default route is used when no more specific matching route is available.

Think of it as the device's backup direction: if it does not have a more specific route, it sends the packet to the default gateway.

### How IP Routing Works

A simplified routing process:

1. A device receives or prepares an IP packet.
2. It checks the destination IP address.
3. It determines which network the destination belongs to.
4. It checks the routing table for a matching route.
5. If the destination is on the local network, the device uses ARP to find the destination's MAC address.
6. If the destination is on another network, the packet is sent to the next hop, usually a router.
7. If no suitable route exists, the packet may be discarded and an ICMP error message may be returned.

### What Is a Default Gateway?

A **default gateway** is the router or next-hop device that a computer uses to reach networks when it does not have a more specific route.

Example:

Your computer is connected to a local network, but you want to visit a website on the internet.

Your computer sends the traffic to its default gateway, which helps forward it toward the destination.

### Common Routing Protocols

Routing protocols allow routers to exchange information and learn network routes.

| Protocol | Full Name |
|---|---|
| RIP | Routing Information Protocol |
| OSPF | Open Shortest Path First |
| IGRP | Interior Gateway Routing Protocol |
| EIGRP | Enhanced Interior Gateway Routing Protocol |

**Note:** IGRP is an older routing protocol. RIP, OSPF, and EIGRP are examples of routing protocols used in different network environments.

### Routing Quick Reference

| Question | Answer |
|---|---|
| What is routing? | Sending packets between networks and choosing their paths. |
| What device performs routing? | Router |
| What stores route information? | Routing Table |
| What Windows command displays the IPv4 routing table? | `route PRINT -4` |
| What is static routing? | Manually configured routes. |
| What is dynamic routing? | Routes learned and updated using routing protocols. |
| What is default routing? | A route used when no more specific route matches. |
| What is a default gateway? | The next-hop device used to reach other networks. |
| What does a routing protocol do? | Helps routers exchange routing information. |

### Why Routing Matters to SOC Analysts

Understanding routing helps SOC analysts investigate:

- Where network traffic is coming from and going.
- Which gateway or router traffic passes through.
- Unexpected network paths.
- Suspicious communication between different networks.
- Connectivity problems that may affect security monitoring.

**Key Takeaway:** Routing determines where network packets should go. Routers use routing tables to choose paths, while static, dynamic, and default routing provide different ways to manage those paths.
