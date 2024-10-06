# IPv4

An Internet Protocol (IP) is a numerical label assigned to devices connected to a network. It is used for host identification and communication. The IP address space is managed by IANA (Internet Assigned Numbers Authority) and divided into five regional internet registries (RIRs), each responsible for their designated territories. Each RIR is responsible for address assignment to users and service providers.

## IPv4 Addresses

1Pv4 addresses consist of 32 bits and are divided into four octets, each containing 8 bits. This addressing method provides 4,294,967,296 (2A32) 1Pv4 addresses in total. An IP address represented in binary will appear as follows: 192.168.1.1 = 11000000.10101000.00000001.00000001

![IPv4](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/IPv4.png)

## IPv4 Structure

An 1Pv4 address consists of two parts: network and host, defined by the subnet mask. 
* Network: Represents the network part of the IP address. 
* Host: Represents the specific device on the network segment.

![IP Breakdown](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/IP%20Breakdown.png)

## Subnet Mask

A subnet mask is a 32-bit address, same as an IP address. It is used to identify the network and host parts of an IP address. Like an 1Pv4 address, a subnet mask consists of four octets separated by dots (.). For example: 255.255.255.0. Two similar IP addresses can belong to completely different networks, depending on the subnet mask. A subnet mask can also be expressed as a "prefix". This is a number that identifies the network portion of an IP address and is shown as a number after a slash, like "/24". The number indicates how many bits are used for the network.

## Network Classes

Subnetting is a logical way of grouping IP addresses in a network. It helps determine the network scope (from IP to IP). There are five classes to divide the 1Pv4 address space (A, B, C, D, and E). However, only A, B, and C are used for network hosts. This is also known as "classful addressing".

![Network Classes](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Network%20Classes.png)

## Classful Addressing

A classful network is an addressing architecture that began in 1981. It was used until the introduction of classless inter-domain routing in 1993. It divides IPv4 address space into five classes, based on the four leading address bits.

![Classful Addressing](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Classful%20Table.png)

## Communication Types

* Unicast - The most basic form of IP communication is one-on-one, where a packet is sent directly from one device on the network to another device on the network. A single source communicates with a single destination.
* Multicast - Multicast is when a single source communicates with multiple destinations. A packet is sent from one device on the network to a group comprised of one or more devices, using Class D addresses.
* Broadcast - Broadcast is when a packet is sent from one device on the network to all other devices on the network, using a generic broadcast address (255.255.255.255 or FF:FF:FF:FF:FF:FF).

## Link-Local

Link-local addresses, also known as APIPA addresses, are valid only for communication within the network broadcast domain. The entire 169.254.0.0/16 address range is reserved for link-local. If the DHCP is not available or an IP is not statically configured, the OS will randomly generate a link-local address. Link-local addresses are not guaranteed to be unique outside their network segment, which is the reason why routers do not forward their packets.

## Loopback Address

Loopback addresses represent the same interface in a computer. In 1Pv4, an entire network (127.0.0.0/8) is reserved for loopback addresses. Almost all leading operating systems use the name "localhost" to represent the 1Pv4 loopback address 127.0.0.1. The 1Pv6 address reserved for loopback is 
0000:0000:0000:0000:00 00:0000:0000:0001 /128

## Public vs Private

IP addresses are typically divided into two groups: private and public.

Private - Private IPs are non-unique addresses that can belong to one of three IP address ranges. They are used to create networks that do not communicate over the internet. The same private IPs can be found in multiple separate networks and are free to use.
* 10.0.0.0 - 10.255.255.255
* 172.16.0.0 - 172.31.255.255
* 192.168.0.0 - 192.168.255.255
Public - Public addresses are used for communication over the internet. These IP addresses must be unique, require a fee, and be purchased from service providers. A router will typically have both a private and public IP. For example, the address 8.8.8.8 is a public address used by Google.

## Limitations of IPv4 Protocol

* Limited Address Space: 1Pv4 offers only 4.3 billion unique addresses, causing depletion.
* Address Exhaustion: Critical shortage of available 1Pv4 addresses hinders expansion.
* Lack of Built-in Security: Vulnerable to network attacks, requiring additional security measures.
* Limited Scalability: Challenging to scale networks to accommodate growth. Limited Support for Quality of Service (QoS): Minimal prioritization of traffic can negatively impact performance, leading to degraded quality of calls, video, and screen sharing.
* Lack of Support for Modern Technologies: Struggles to meet demands of loT and cloud computing.

## Consider the Real World Scenario

* How can using 1Pv4 addresses impact the ability to connect all devices on the network?
* What strategies can be implemented to conserve 1Pv4 addresses and ensure that all devices are able to connect to the network?

## Knowledge Check

While an IP address does have two parts, these parts are the Network ID and the Host ID. An IP address is a part of the OSI model. It operates as part of the Network layer.

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

## Summary

* The structure of an IPv4 (Internet Protocol version 4) address consists of four sets of numbers separated by periods, also known as dots, in a decimal format. Each set of numbers represents an octet, which is 8 bits of data. 
* The format of an 1Pv4 address is typically represented as xxx.xxx.xxx.xxx, where each "xxx" can have a value ranging from Oto 255, resulting in a total of 32 bits or 4 bytes of information.
* The IPv4 protocol has several limitations, including limited address space, address exhaustion, lack of built-in security, limited scalability, limited support for quality of service (QoS), and a lack of support for modern network technologies.

# IPv6

Over the years, the IPv4 address space was depleted, since technical progress meant that many more devices around the world were connected to the internet. An example of an IPv6 address: 2001:0000:3238:0001:0063:0000:0000:FEFB

## Compressing IPv6 Addresses

IPv6 addresses are long and difficult to read. A full address contains all eight blocks with four hexadecimal digits. Some rules exist to omit specific numbers to simplify the addresses. As an example, we will start with the address 2001 :0000:3238:0001 :0063:0000:0000:FEFB.
1. Leading Zeros: The first rule allows us to discard leading zeros in a block, making the address a bit shorter: 2001 :0:3238:1 :63:0000:0000:FEFB.
2. Consecutive Zeros: If two or more blocks contain consecutive zeros, they can be omitted and replaced with double colon signs(::) resulting in: 2001 :0:3238:1 :63::FEFB. Note that omitting is only allowed once in the address.
3. Zero Block: If there is a block that consists of four zeros but without a consecutive zero-filled block, it can be replaced with a single zero, and the final address will be: 2001 :0:3238:1 :63::FEFB.

## IPv6 Address Breakdown

In IPv6 addresses, the prefix represents the network portion of the address. 1Pv6 does not use notation subnet masks like IPv4. The prefix length indicates the network portion. IPv6 Address Example:

2001:0ABC:00BB: | 0000 | 0000:0000:0000:0001 | /64

1. Because the prefix is /64, the first 64 bits in the address represent the network portion.
2. The 16 bits from the 49th to the 64th are for defining subnets.
3. The remaining 64 bits represent the host portion in the 1Pv6 address.
4. The range can be from O to 128, with the most common being /64.

Configuration Example:
```
Router(config-if)#ipv6 address 2001:0ABC:00BB:0000:00 00:0000:0000:0001/64
```
## Configure and Verify IPv6

1. To enable 1Pv6 routing, enter the configuration terminal mode and run the ipv6 unicast-routing command.
2. Configure 1Pv6 on the router interface using the ipv6 address command.
3. Verify the configuration using the show ipv6 interface brief command.

![IPv6 Configuration on a Router](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/IPv6%20Configuration%20on%20a%20Router.png)

## Device Communication Types

* Unicast - Unicast addresses represent specific network interfaces that support 1Pv6. Unicast addresses have three sub-types (described in the following slide).
* Multicast - Addresses used to send 1Pv6 packets from a single host to multiple destinations.
* Anycast - Anycast refers to 1Pv6 unicast addresses that can be assigned to multiple devices. Packets sent to an anycast address are routed to the nearest device that has that address (which is why anycast is also known as "one to the nearest"). This method operates like I Pv4 broadcast.

## IPv6 Unicast Types

* Global Unicast - IPv6 global unicast addresses are similar to IPv4 public addresses. They are unique and can be routed via the internet. IANA currently assigns only 2000::/3 addresses.
* Link-Local - Addresses that enable communication between devices in the same local link (LAN). Link-local addresses must be unique only within the link. They are not guaranteed to be unique beyond their network segment and begin with FE80::/10.
* Unique-Local - Similar to IPv4 private addresses with minor differences. Unique addresses should not be routable in the global IPv6 and should not be translated to global I Pv6 addresses. They begin with FC00::/8.

## IPv6 Address Example

* Global Unicast - 2001:0ABC:1111:0000:1111:0000:0000:0200 - The address range is from 2000 to 3FFF.
* Global Unicast - 2001:0ABC:OOOO:OOBB:DCBA:0000:0000:0200 - The address range is from 2000 to 3FFF.
* Link-Local - FE80:0000:0000:0000:3211:5412:ECDC:FE11 - The link-local address prefix is FE80::/10.
* Link-Local - FE80:0000:0000:0000:3211:5412:CAD1:FE12 - The link-local address prefix is FE80::/10.
* Multicast - FF02:0000:0000:0000:0000:000F:FF00:120F - Multicast addresses use the prefix ff00::/8.
* Anycast - xxxx.xxxx:xxxx:xxxx:0000:0000:0000:0000 - Similar to broadcast addresses in 1Pv4.

## IPv4 & IPv6 Coexistence

IPv4 and 1Pv6 can coexist using protocols and tools created by IETF, which are known as dual stack, tunneling, and translation.
* Dual Stack - Dual stack means that a device runs both IPv4 and 1Pv6 protocols simultaneously. Using two stacks allows both IP versions to coexist.
* Tunneling - Tunneling is used when 1Pv6 addresses are to be sent over 1Pv4 networks or vice versa. In this method, the I Pv6 packet is encapsulated within an IPv4 packet.
* Translation - Translation allows 1Pv6 to communicate with 1Pv4-enabled devices using techniques similar to those utilized by NAT.

## Consider the Real World Scenario

* NetPulse has tasked you with ensuring that their network is configured for both 1Pv4 and 1Pv6. What is the difference between these two versions of IP addressing and why is it important to support both on the network? 
* NetPulse has a goal to ensure that the network is efficient and secure while also allowing for future expansion and growth. How does the use of 1Pv6 addressing support this goal?

## Summary

* The IPv6 protocol is the next generation IP protocol that addresses the limitations of IPv4 by expanding address space, simplifying addressing and routing, enhancing security, and supporting modern network technologies.
* The structure of IPv6 addresses consists of eight groups of four hexadecimal digits, separated by colons(:) where each group represents a 16-bit value, resulting in a total of 128 bits for the entire IPv6 address.

## MAC Address

A MAC Address is a unique 48-bit hardware number of a computer, which is embedded into a network card (known as a Network Interface Card) during the time of manufacturing. The MAC Address is also known as the Physical Address of a network device or the Hardware Address. The MAC address is static and should not be changed.

## Format

The MAC Address is a 12-digit hexadecimal number (6-Byte binary number), which is mostly represented by Colon-Hexadecimal notation. The first six digits of the MAC Address identify the manufacturer, called OUI (Organizational Unique Identifier). IEEE Registration Authority Committee assigns these MAC prefixes to its registered vendors. The rightmost six digits represent a serial identifier.

## Main Characteristics

* MAC addresses are used in LAN (Local Area Network) environments to identify devices and allow communication between them.
* MAC addresses are burned into the hardware of a Network Interface Card and cannot be changed, except in some rare cases where the manufacturer has provided a specific tool to do so.
* MAC addresses are often used in conjunction with ARP (Address Resolution Protocol) to resolve IP addresses to MAC addresses for communication on a LAN .
* Some operating systems, such as Windows and Linux, allow to visualize the MAC address of the network adapter through a command prompt or through the network settings menu.

## Consider the Real World Scenario

* How does having a known MAC address help you identify the actual device that it is registered to?
* How does the ARP protocol provide devices a means to locating the MAC address that is associated with a known IP address?

## Summary

* The MAC (Media Access Control) address, or physical address, is a unique identifier assigned to network interface cards (NICs) at the data link layer of the OSI model in computer networking.
* MAC addresses are 48-bit identifiers expressed in hexadecimal notation, with the first three groups representing the OUI, the last three groups representing the NIC-specific value, and additional bits indicating the type of address.

## Address Resolution Protocol

If a device wants to communicate with another device on the same LAN, it must encapsulate the MAC address of the destination device. To get the MAC address, it uses a protocol called ARP, that resolves a logical address (IP) to a physical address (MAC) and saves the results in the host ARP cache. ARP operates in Layers 2 and 3 of the OSI model. Every Layer 3 device uses ARP. Switches make forwarding decisions based on the physical address of the frame.

## The ARP Process

* Scenario: Host A wants to communicate with Host 8. Host A knows Host B's IP address but not its MAC address.
* Step 1: Host A sends an ARP Request to all hosts on the network (Broadcast) except itself (the sender), requesting Host B's MAC address, using Host B's known IP address (Who has 10.0.2.2?). The destination MAC is the Broadcast MAC: FF:FF:FF:FF:FF:FF 
* Step 2: The switch forwards the ARP request to all ports.
* Step 3: Host B recognizes the IP address in the request, so it performs an ARP reply, in which it lists its own MAC address. 
* Step 4: Host A receives the ARP reply and saves Host B's MAC address in the ARP cache, together with Host B's corresponding IP address.

## ARP Table (Cache)

The ARP table or cache is stored in the RAM (memory) of the device. The ARP table contains information such as:
* Destination host IP
* Corresponding MAC of that host
* Entry source MAC learned automatically or manually
In Windows, the command arp -a will display the host ARP table. In other network devices such as a switch, the show mac-address-table command will display the mac addresses known to the device by network port.

![ARP Table](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/ARP%20Table.png)

## Additional ARP Commands

Operating Systems such as Windows, will provide more options to manage the arp table. For example:
* arp -d deletes the host ARP table.
* arp -s adds a static entry to the ARP table that resolves to a specific IP address. Note: Static ARP helps reduce the risk of ARP spoofing attacks.
* arp inet_addr defines a specific IP address.
* arp eth_addr defines a specific MAC address.

![ARP Commands](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/ARP%20Commands.png)

## Consider the Real World Scenario

* How is the ARP protocol used to ensure proper communication between devices on a network? 
* A malicious actor has knowledge about the MAC addresses on your network and spoofs some of the addresses to gain access to your network. How can the use of static entries in the ARP cache mitigate this type of attack?

## Summary

* The ARP protocol is used to resolve an IP address (logical) to a MAC address (physical).
* ARP operates in Layers 2 and 3 of the OSI model, and every Layer 3 device uses ARP.
* The ARP contains three parameters: the destination host IP, the corresponding MAC of the host, and the entry source MAC learned automatically or manually.
* To display the host SRP table, the command used is arp -a.

# Introduction to Wireshark

Wireshark is a free application that enables users to capture and view data while it travels back and forth on the network. It is able to read the contents of each packet and apply different filters. Wireshark is commonly used to troubleshoot network problems and develop and test software.

## Capturing Data

When invoked, Wireshark presents an initial screen with a list of av,ailable network interfaces. Selecting an interface will start the capture of all traffic that passes through Wireshark. Wireshark can also be used to open traffic captured by other tools, such as tcpdump. Captured data can be exported into .pcap or .pcapng files.

## Wireshark: Main View

* Packet List - Packet List is the main view of Wireshark. It lists captured packets in the order of their capture and offers various search and filter options.
* Packet Details - Packet Details is the section in the middle that ,displays the details of a specific packet. The details are divided into fields corresponding to TCP/IP layers, such as the Frame (Physical), Ethernet (Data Link), and IP (Network).
* Packet Bytes - The bottom part of the view corresponds to the actual bytes of the selected packet, in hexadecimal format and ASCII encoding.

## Consider the Real World Scenario

* How can Wireshark be utilized to identify and resolve communication issues within the network?
* In the given scenario, how can Wireshark assist in detecting unknown or unauthorized devices communicating on the network, thereby mitigating potential security risks?

## ICMP Traffic

The ping command includes a request and a reply. Each ICMP packet is numbered and can be identified to find a corresponding response. ICMP only has four fields since it is a Layer 3 protocol. In Windows, each ICMP echo (ping) packet includes all the basic symbols and numbers on the keyboard.

## DNS Traffic

DNS traffic includes multiple requests and replies. Most of a 'search tree' will not appear in a packet - only the request and response. DNS may try to automatically resolve both A and AAAA records corresponding to the 1Pv4 and 1Pv6 addresses, respectively.

## HTTP Traffic

HTTP is an unsecure protocol used to transfer information over the web. Since HTTP traffic is not encrypted, it can be sniffed on the network.

## Filtering Traffic

A .pcap file can contain thousands of packets, even after just a few seconds of logging. To view the packets efficiently, filters can be applied. Filters can also be applied during capture to prevent the capture of unwanted packets. Filters are logical conditions that are applied using the following characters: &&, II, ==, and !=. Brackets can also be use.

## Wireshark Filters

Wireshark includes many display filters. The following table lists some useful ones.
* icmp - Displays network packets that exclusively use the ICMP.
* ip.addr == 10.0.0.3 - Displays network traffic specifically related to the IP address 10.0.0.3.
* ip.dst != 10.0.0.2 - Filter packets where the destination IP address is not equal to 10.0.0.2.
* ip.src != 10.0.0.3 - Filter all packets where the source IP address is not equal to 10.0.0.3.
* ip.dst == 10.0.0.2 && tcp.port == 80 - Filter network packets specifically targeting the IP address 10.0.0.2 and using the TCP protocol on port 80.
* udp.port == 53 || udp.port == 69 - Filter network traffic to display packets with either UDP port 53 or UDP port 69.
* udp.dstport == 25 - Filter packets in a network capture that have a UDP destination port of 25.

## Following Traffic

After capturing and filtering traffic, stream inspection can be performed. Streams are collections of packets from the same conversation. Left-click a packet to choose the option to follow a stream, which can be TCP, UDP, or HTTP. Unless traffic is encrypted, it should be readable.

## Encrypted Traffic

Encrypted traffic will not be readable and will appear as non-meaningful characters.

## Consider the Real World Scenario

* Explain the steps you would take utilizing tools such as Ping or Wireshark to troubleshoot and resolve issues related to conflicting IP addresses on the network? 
* With an objective of ensuring devices can communicate with DNS servers for name resolution, what steps would you take to analyze DNS requests and responses with Wireshark to ensure that all devices in the network are properly configured for both 1Pv4 and 1Pv6.

## Knowledge Check

Packet bytes refer to the individual units of data transmitted over a network.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

What is the purpose of HTTP traffic?
A. Secure network communications
B. Transferring webpage content
C. Monitoring network traffic
D. Filtering network traffic

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

## Summary

* Wireshark is a powerful network protocol analyzer used to capture and analyze network traffic. It allows users to capture data packets flowing through a network interface and provides detailed information about each packet. 
* The main view of Wireshark displays a packet list, which displays a summary of captured packets, and a packet details pane, which provides in-depth information about selected packets. 
* Wireshark can analyze various types of network traffic, including ICMP (Internet Control Message Protocol) traffic, DNS (Domain Name System) traffic, and HTTP (Hypertext Transfer Protocol) traffic.
* Filtering traffic in Wireshark allows users to focus on specific packets or protocols of interest and to exclude unwanted traffic. Wireshark filters provide a flexible way to define specific conditions for capturing or displaying packets based on different criteria.
* Following traffic in Wireshark enables users to track the flow of packets between different network nodes. Wireshark can also analyze encrypted traffic, although the contents of encrypted packets may not be fully visible. 
* By using Wireshark effectively, network administrators and analysts can gain insights into network behavior, troubleshoot issues, and enhance network security.