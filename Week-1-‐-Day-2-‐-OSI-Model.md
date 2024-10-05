# OSI Model Overview

## Network Models

Why Using Network Models?

The idea behind creating a networking model was to set a standard for the development and usage of network components. Standards allow devices to communicate without requiring continuous configuration in different device platforms. The client-server model is where the client (a device that makes a request) sends a request to a server (a device that handles the request), which processes it and sends back the needed data or services.

## Open System Interconnection

OSI Model

OSI defines a networking framework for the implementation of protocols in layers. OSI conceptually divides computer network architecture into a logical seven-layer progression. Lower layers deal with electrical signals, chunks of binary data, and routing data across networks. Higher levels cover network requests and responses, data representation, and network protocols from a user's viewpoint. The OSI model's development started in the 1970's but was finally published by the International Organization for Standardization (ISO) in its first form in 1984.

The OSI model is divided into seven layers: Application, Presentation, Session, Transport, Network, Data Link, Physical. When network traffic is generated, it is assembled (encapsulated) from the top layer to the bottom layer. When network traffic is received, it goes through the model in the reverse direction: From bottom to top (decapsulated).

![OSI Model](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/OSI%20Model.png)

## Upper Layers

* Layer 7: Application - Users interact directly with applications that operate at Layer 7. Examples of Layer 7 applications include web browsers, such as Google Chrome, Firefox, and Safari, and other applications, such as SSH and FTP.
* Layer 6: Presentation - The presentation layer prepares or translates data from application format to network format and vice versa. An example of the presentation layer operation is the encryption and decryption process.
* Layer 5: Session - The session layer is responsible for creating a session between two devices. It is also responsible for session checkpoints and recovery.

## Transport Layer

* Layer 4: Transport - The transport layer handles the coordination of data transfers between end systems and hosts, including how much data to send, at what rate, destination, etc. Data in this layer is organized into segments. The transport layer determines if the connection should be instantiated, how to verify data integrity, how to recover from a connection error, and if retransmission is necessary. The protocols in this layer provide flow control, multiplexing, and reliability.

## Network Layer

* Layer 3: Network - The network layer organizes data into packets called IP datagrams that contain logical source and destination addresses. Routers operate in this layer. The network layers job is to allow hosts to send packets across multiple paths to other networks and deliver them to their destinations via routers operating on this layer. Diagnostic tools such as ping and tracert operate in this layer.

## Lower Layers

* Layer 2: Data Link - The data link layer provides node-to-node data transfer (between two directly connected nodes) and can provide the means to detect errors that may occur in the physical layer. Switches operate in this layer. Data in this layer is organized into frames. The data link layer includes two sub-layers: MAC (Media Access Control) and LLC (Logical Link Control).
* Layer 1: Physical - The physical layer defines the details of how data is physically sent through the network. This layer determines how bits are electrically or optically transferred by hardware devices that interface directly with a network medium, such as coaxial cable, optical fiber, or twisted-pair copper wire. Hubs operate in this layer.

## Consider the Real World Scenario

* At which layer of the OSI model do the Luminary Logistics' routers operate at ensuring that data is transmitted to the correct destination? 
* Which layer of the OSI model is responsible for operations such as data encryption or decryption to ensure that the data transferred on the Luminary Logistics network is secure?

## Memorize the Layers

* APSTNDP: All People Seem To Need Data Processing
* PDNTSPA: Please Do Not Throw Sausage Pizza Away
* PDNTSPA: Please Do Not Touch Steve's Pet Alligator

## Summary

* The OSI Model was developed by ISO to conceptually divide computer network architecture into a logical seven-layer progression: Application, Presentation, Session, Transport, Network, Data Link, Physical.
* Each of the seven layers has its own responsiblities and associated protocols. The Physical layer deals with the physical medium, the data link layer manages data framing and error detection, the network layer handles routing and IP addresses, the transport layer provides reliable communication, the session layer manages connections, the presentation layer handles data translation and encryption, and the application layer provides communication services to applications.

# Devices per Layer

## Upper Layer Devices

Various devices function within the upper layers of the OSI model such as servers, firewalls, proxies, and encryption devices. The Application layer provides networking services to applications on the network device. This layer handles the interface between the applications on the device and the various application protocols, such as DNS, DHCP, HTTP, and HTTPS. Servers, for example, depend on these protocols to service end user requests. Devices such as proxies function at the Presentation layer and handle activities such as data translation, encryption, and decryption. Proxies also function at the session layer as they establish, manage, and terminate communication sessions between applications and provide connectivity between different types of networks. Devices can function at more than one layer of the OSI model.

## Transport Layer Devices

Transport layer devices provide reliable end-to-end communication between applications. They use transport protocols, such as TCP and UDP, to establish and manage communication sessions, ensure data integrity, and provide flow control. Firewalls and Load Balancers will function at this layer and handle traffic based on transport protocols and port numbers.

## Network Layer Devices

Devices, such as routers will function at the Network layer. Routers are devices that route packets between different networks. They use logical IP addresses to identify devices on different networks and make routing decisions based on these addresses.

## Data Link Layer Devices

Switches function at the Data link layer. These network devices provide error-free data transmission between adjacent network nodes. They use MAC (Media Access Control) addresses to identify devices on the local network and make forwarding decisions based on these addresses. Network Interface Cards (NICs) also function at this layer.

## Physical Layer Devices

Physical layer devices transmit data in the form of electrical signals over copper cables, light waves over fiber optic cables, or radio waves over the wireless network. Network Interface Cards (NICs) will function at this layer. These devices are responsible for sending and receiving data over the network media.

## Device at Each Layer

* Application - Web Servers, Email Servers, Firewalls, Proxies
* Presentation - Firewalls, Proxies
* Session - Firewalls, Proxies
* Transport - Firewalls, Load Balancers
* Network - Routers, Layer-3 Switches
* Data Link - Switches, Network Interface Cards
* Physical - Network Interface Cards, Cables

## Consider the Real World Scenario

* Which upper layer devices would you recommend to ensure the appropriate security controls are in place between the parent company and the newly acquired subsidiary?
* Which network layer devices would you recommend for Luminary Logistics to ensure that the data packets are routed correctly between the parent company and the subsidiary?

## Summary

* The devices used at each layer of the OSI model work together to facilitate network communication by providing connectivity, organizing data into frames or packets, routing data across networks, ensuring reliable communication, and enabling communication between end-user applications or processes.
* The layered approach of the OSI model helps users understand and troubleshoot network communication issues by providing a modular framework, layer-specific protocols and devices, promoting interoperability, allowing hierarchical troubleshooting, and providing a common language for communication among network professionals.

# Network Protocols per Layer

* Application - DNS, DHCP, SSH, HTTP\S, FTP, SNMP, SMTP, POP3
* Presentation - Encryption, Encoding, SSL, ASCII, EBCDIC, TIFF, GIF, PICT, JPEG, MPEG, MIDI
* Session - NFS, NetBios names, RPC, SQL
* Transport - TCP, UDP, RTP, SCTP
* Network - IPv4, IPv6, ICMPv4, ICMPv6, IPX
* Data Link - Ethernet, PPP, FOOi, ATM, IEEE 802.5/ 802.2, HDLC, Frame Relay
* Physical - Ethernet (IEEE802.3), Wi-Fi (IEEE 802.11 ), FOOi, B8ZS, V.35, V.24, RJ45

## HTTP Network Protocol

HTTP is an unsecure protocol used to transfer information over the web. Because HTTP traffic is not encrypted, it can be sniffed on the network. For example, if credit card information is entered in an HTTP website, it can be captured in simple text format. HTTP operates in layer 7 (application layer).

## HTTPS Network Protocol

HTTPS is the encrypted version of HTTP. It is used for secure communication and is widely used on the internet. Communication is encrypted using TLS (Transport Layer Security) or SSL (Secure Socket Layer). HTTPS operates in layer 7 (application layer).

## DNS Network Protocol

DNS translates domain names to IIP addresses according to predefined databases. The DNS protocol is used for address resolution in a network. For example, when a URL is entered in a browser, the DNS protocol translates the domain that was entered to an IP address. DNS operates in layer 7 (application layer).

## FTP Network Protocol

File Transfer Protocol is used to transfer files over the network. For example, the FTP service can be used to transfer files to another device over the network. FTP operates in layer 7 (application layer).

## DHCP Network Protocol

The DHCP service is responsible for assigning an IP address to each device on a network configured to use DHCP, such as PCs, Routers, Firewalls, Servers, etc. For example, a PC configured with DHCP will automatically be assigned an IP address upon startup. DHCP operates in layer 7 (application layer).

## SMTP Network Protocol

Simple Mail Transfer Protocol is the standard protocol for mail transfer over the internet. For example, when an email is sent over the network, the SMTP manages the operation. SMTP operates in layer 7 (application layer).

## SSH Network Protocol

Secure Shell is a secure command line protocol that allows the user to run remote commands on a remote machine. Any data that passes through SSH is encrypted. For example, when a remote connection is made to a device, the connection is made using SSH on port 22. SSH operates in layer 7 (application layer).

## ICMP Network Protocol

Internet Control Message Protoco􀀇 is used by network devices to generate error messages when IP packets are not able to reach their destinations. ICMP operates in layer 3 (network layer).

## Consider the Real World Scenario

* Which protocol would you recommend integrating into Luminary Logistics' network infrastructure to ensure secure and reliable email communication between employees within the company?
* As you are tasked with implementing a secure online payment system for Luminary Logistics' e-commerce website, which protocol would you recommend incorporating into the website's infrastructure-HTTP or HTTPS?

## Summary

* Each layer in the OSI model is associated with different network protocols.
* HTTP is considered unsecure and vulnerable to network sniffing. HTTP S is the encrypted version of HTTP.
* The DNS protocol is used to translate domain names to IP addresses.
* FTP is used for file transfer.
* DHCP assigns an IP address to each device on a network.
* SMTP is the standard protocol for mail transfer over the internet.
* SSH is used for running secure remote commands on a remote machine.
* ICMP generates error messages when IP packets fail to reach their destinations.

# Transport Protocols

* TCP and UDP are protocols that are used to transmit data over the network. 
* TCP and UDP operate in Layer 4 (transport layer).

## TCP

Transmission Control Protocol (TCP) is a connection-oriented protocol that ensures the reliable transmission of data between devices on a network. It verifies the availability of all parties before initiating a connection by performing a three-way handshake. It then marks packets and makes sure they are received in the correct order. TCP is described in detail in RFC 793.

## UDP

User Datagram Protocol (UDP) is a connectionless oriented protocol more focused on speed rather than reliability. UDP sends packets without tracking the data packets, not knowing if the target device is ready to receive them. This type of communication works better when streaming content, such as audio, where some packets may be skipped without affecting the entire stream. UDP is described in detail in RFC 768.

## TCP vs UDP

* TCP
> * Connection-oriented protocol
> * Suitable for applications that require high reliability, where transmission time is less critical
> * Rearranges data packets in the order specified
> * Guarantees that transferred data remains intact If a packet is corrupt upon arrival, it is re-sent
> * Errors are detected via checksum
> * TCP is relatively slow
* UDP
> * A connectionless protocol
> * Suitable for applications that need fast, efficient transmission. Also useful for servers that answer small queries from large numbers of clients
> * Packets may arrive out of order. UDP does not rearrange them
> * There is no guarantee that messages or packets that are sent will reach their destinations
> * UDP does error-checking but simply discards erroneous packets. Error recovery is not attempted
> * UDP is relatively fast

## TCP Flags

TCP uses flags to provide additional useful information or to control the connection.

* SYN - Synchronization: This is the first flag between two hosts andl is used to establish a three-way handshake
* ACK - Acknowledged: Acknowledges successful receipt by the host
* RST - Reset: Terminates a connection if a TCP failure occurs or a conversation is not permitted
* FIN - Finish: Requests connection termination
* PSH - Push: Immediately sends all buffered data
* URG - Urgent: Data with a URG segment is forwarded to the applications layer immediately

## Three-Way Handshake

A three-way handshake is responsible for communication between network devices that use TCP. The handshake is known as "three-way" because it includes three steps:
1. The client sends "SYN."
2. The server responds with "SYN-ACK."
3. The client finalizes with "ACK."

When the process ends successfully, a connection is established between the client and the server, and data can immediately be transferred between them.

![Three-Way Handshake](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Three-Way%20Handshake.png)

## Session Termination

Session termination is the last stage of a TCP connection. This is when communication ends and the session is closed.
1. One of the sides (client) requests to close the connection by sending a FIN flag to the other side (server).
2. The receiver of the FIN flag (server) returns an ACK flag to approve the request. The server then sends a FIN flag to the client.
3. The client approves the FIN request made by the server and responds with an ACK flag. The connection is then closed.

![Termination](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Termination.png)

## Consider the Real World Scenario

* What are some examples of network traffic that may use TCP or UDP in the Luminary Logistics' new network?

## Knowledge Check

True or False 

While the three steps of the three-way handshake are SYN, SYN-ACK, and ACK, the devices use TCP not UDP.

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

## Summary

* TCP is a reliable and connection-oriented protocol suitable for applications that require accurate and complete data transmission.
* UDP is an unreliable and connectionless protocol suitable for applications that prioritize speed and low overhead over guaranteed data delivery.

# Logical Ports

In computer science, a logical port is a number assigned to a "logical" connection which is used to represent a service or protocol on the end device. An IP address can send packets to the destination host but not to the destination service on that end device. Example: a street address can lead to the correct building, but it does not specify the apartment number within that building.

## Logical Port Groups

There are 65,536 logical ports in TCP and 65,536 UDP ports, divided into three main groups, as follows:
* Well-Known Ports (0-1023) - Port numbers in the "well-known" port range are assigned to commonly used and essential protocols. The port numbers are permanent and every network administrator must know them. We use these numbers all the time without realizing it. The range includes protocols such as HTTPS, DNS, DHCP, email protocols, and others.
* Registered Ports (1024-49151) - IANA assigns these ports to IT companies that want to register them for proprietary applications (for example, Microsoft RDP 3389 and Dropbox 7600). 
* Dynamic & Private Ports (49152-65535) - This group covers the remaining logical ports that are available for any application. The port range is known as "client ports" and is usually used for logical client connections.

## Common Protocol Ports

* HTTP - TCP - 80
* HTTPS - TCP - 443
* DNS - UDP - 53
* DHCP - UDP - 67, 68
* SMTP - TCP - 25, 587
* POP3 - TCP - 110
* SSH - TCP - 22
* RDP - TCP - 3389
* SMB - TCP - 445
* FTP - TCP - 20, 21
* TFTP - UDP - 69
* NTP - UDP - 123

## Viewing Open Ports

Ports are used to receive and send data. A web server will open Port 80 in listening mode if it intends to receive HTTP traffic. A client will open a random port for each server it accesses when browsing the web. To inspect open ports, use the command:
```
netstat -ab
```
a stands for all. b stands for the names

![Netstat](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Netstat.png)

## Consider the Real World Scenario

* What are some common protocols and ports that should be allowed through the Luminary Logistics Firewall to ensure communication between the subsidiary and parent company networks?
* As part of your network security plan, you want to view open ports on the Luminary Logistics network. What tool or command can you use to view open ports and associated processes on a Windows server?

## Summary

* Logical ports are virtual communication endpoints that enable network communication between different processes or applications running on a device over a network. 
* The three logical port groups are well-known ports, registered ports, and dynamic or private ports.

# Data Encapsulation

What is Encapsulation?

When a message is sent from source to destination, it must have a specific format or structure. Message formats depend on the type of message and the channel used to deliver it. The opposite process of encapsulation is called decapsulation. This is when the host is on the receiving side.

The same process occurs in OSI and TCP/IP using the same protocols.

## Data Encapsulation Example

To send mail, we place a message in an envelope (encapsulation). The envelope is written in a format the mail service accepts and is sent to the destination. The receiving side opens the envelope and takes out the message (decapsulation). The envelope is similar to a network packet.

## Encapsulation Terminology

* Headers and Trailers - Headers and Trailers are control data added by protocols to the beginning and end of each data unit, in each layer. For example, IP packages the logical source and destination address in an I Pv4 header and adds it to the data unit in the Network Layer.
* Encapsulation - Adding Headers and Trailers to data is called encapsulation. Processing them and removing them is called decapsulation. Depending on the communication type, protocols in each layer add the correct h,eader to the data unit.
* PDU - Protocol Data Unit is a piece of information added to or removed from a layer of the OSI model. PDU consists of protocol-specific control information and user data. Examples are segments, packets, frames and bits.

## Encapsulation Process

As an example, we can focus on the process of sending data. The first step in the process begins with a user. When a user clicks on a link: 
* The application layer creates an HTTP header requesting the webpage from the server. 
* The presentation layer encodes, encrypts, or compresses the data traveling down from the application layer, if necessary. For example, it may convert text to a binary string.
* The session layer determines the direction of the data (one-way or two-way) and whether the connection is secure or not. In addition, a session ID is assigned to the connection. 
* The transport layer adds a header containing the source and destination logical ports and other control information. This layer also divides data from upper layers into smaller pieces called segments. Each segment is a maximum (MSS) of 1460 bytes.
* The network layer adds a header to the segment with the IP source and destination addresses and other control information, such as TTL. During this step, the segment is encapsulated in a packet. Packets are limited to a maximum size (MTU, or Maximum Transmission Unit) of 1500 bytes.
* The data layer adds a header and trailer to the packet. The header contains the physical source and destination addresses. The trailer, also known as FCS, is for frame error checking only. 
* The physical layer accurately transmits the frames along the physical medium. For example, it sends electric pulses over an ethernet cable or via wireless radio waves.

![Encapsulation in Layers 4-7](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Encapsulation%20in%20Layers%204-7.png)
![Encapsulation in Layers 1-3](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Encapsulation%20in%20Layers%201-3.png)

## Knowledge Check

1. What is the primary purpose of encapsulation in network communication?
A. Reducing the overall data size for efficient transmission.
B. Adding additional information at each layer that is needed for communication between hosts.
C. Encrypting data to ensure security during transmission.
D. Increasing the speed of data transfer across the network.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

2. Which layer in the encapsulation process creates an HTTP header requesting a webpage from a server?
A. Application layer
B. Presentation layer
C. Session layer
D. Transport layer

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

## Summary

* Network traffic is generated by assembling or encapsulating data from the top layer to the bottom layer. When the traffic is received, it goes through the model in the reverse direction, or is decapsulated, from the bottom layer to the top layer.

# TCP/IP Model

## OSI vs TCP/IP

Today, OSI and TCP/IP are very similar due to the way they evolved over time. OSI is often used as an educational model, while TCP/IP is used as more of a practical model.
* OSI - OSI is a network model in which each functionality of the network is represented by a layer. There are seven layers, and the functionality of each is dependent on the one below it. OSI was developed by the International Organization of Standardization.
* TCP/IP - The 4-layer TCP/IP model began its development in the 1970s by the U.S. Department of Defense (DoD) as part of research for ARPANET. The TCP/IP model was officially adopted by the DoD in 1982. In 1983, ARPANET transitioned to using TCP/IP, marking the official implementation of the protocol suite that underpins the modern internet.

## Transmission Control Protocol / Internet Protocol

This model is a suite of communication protocols used to interconnect network devices on the internet. The model describes how data is exchanged over the internet, including how data should be divided into packets, addressed, transmitted, routed, and received by the destination. TCP/IP was designed to make networks reliable and enable them to automatically recover from the failure of any device on the network. TCP/IP was offically adopted in 1982 by the US Department of Defense.

## TCP/IP Layers

Layers in the TCP/IP model are similar to those in the OSI, except for the top three layers. TCP/IP uses the client-server model of communication in which a user or machine is given access to a service by another computer on the network. Collectively, the TCP/IP suite of protocols is classified as "stateless," which means each client request is considered new and is unrelated to previous requests.

![TCP/IP Layers](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/TCP%20IP%20Layers.png)

## Application Layer

The application layer defines TCP/IP application protocols and how host programs interface with transport layer services to use the network. The application layer includes all higher-level protocols, such as DNS, HTTP, Telnet, SSH, FTP, TFTP, SNMP, SMTP, DHCP, X Windows, RDP, and others. The TCP /IP top layer is equivalent to the combined three top layers of the OSI.

## Transport Layer

The transport layer handles the coordination of data transfers between end systems and hosts, including how much data to send, at what rate, destinations, etc. The transport layer determines if the connection should be instantiated, how to verify data integrity, how to recover from a connection error, and if retransmission is necessary. Data in this layer is organized into segments. The protocols in this layer provide flow control, multiplexing, and reliability. The transport layer in TCP /1 P corresponds to the transport layer in OSI.

## Internet Layer

The internet layer organizes data into packets called IP datagrams that contain logical source and destination addresses. 
Routers operate in this layer. The role of the internet layer is to allow hosts to send packets across multiple paths to any other network and deliver them to their destinations via routers operating on this layer. The internet layer in TCP /1 P corresponds to the network layer in OSI.

## Network Access Layer

The network access layer is the lowest layer of the TCP/IP protocol model. Packets from the internet layer are sent to the network access layer for delivery within the physical network. Data in this layer is organized into frames. Protocols in this layer provide the means foir the system to deliver data to other devices in a directly connected network using physical addresses (MACs). The protocols and standards defined for this layer dictate how data is transmitted on the media (ethernet cable, wireless connection, and others). The access layer of the TCP/IP model corresponds to the data link and physical layers of the OSI.

## Consider the Real World Scenario

* What application layer protocols would be used to enable communication between the parent company and the subsidiary's network?
* Which devices and protocols would be necessary at the network access layer to ensure seamless communication between the devices on the two networks?

## Summary

* The OSI model and the TCP/IP model differ in terms of their respective number of layers. The OSI model has seven layers and the TCP/IP model has four layers.
* The advantages of the OSI model compared to the TCP/IP model are that it is a modular and scalable design, has clear separation of functions, and is widely used for educational and reference purposes.