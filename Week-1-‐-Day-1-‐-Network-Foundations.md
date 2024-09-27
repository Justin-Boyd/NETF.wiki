# Opener

Objectives:
* Identify and describe the key characteristics of different network types, including LANs, WANs, SANs, and MANs.
* Describe the devices that comprise a network, including end devices, media, and intermediary devices.
* Explain broadcast and collision domains.
* Describe the two types of duplex models.
* Describe the different types of ethernet cables.
* Explain straight through and crossover ethernet cable configurations.
* Define network topology.
* Explain physical and logical addresses.
* Define and differentiate between various network protocols, including DNS, DHCP, HTTP, and HTTPS, and provide examples of their usage in computer networking.
* Describe network commands and how each command is used.
* Identify and describe the advantages and disadvantages of wireless networks.
* Explain the basic principles of wireless network security, including the risks and vulnerabilities associated with wireless networks, and identify common security measures used to protect wireless networks

An Intricate Web of Interconnected Devices

Anytime you check your emails, scroll through your social media feeds, or stream your favorite TV shows, you are interacting with a network. Whether you're at home or on the go, networks are everywhere. Imagine a world without networks - where would we be without the ability to connect with each other, share information, or access the internet's myriad resources? To answer these questions, you must begin to explore network foundations.

# Network Types and Devices

 * Identify and describe the key characteristics of different network types, including LANs, WANs, SANs and MANs
 * Describe the devices that comprise a network, including end devices, media and intermediary devices.
 * Explain broadcast and collision domains.
 * Describe the two types of Duplex Models.

## Why is Networking Necessary?

Communication in the Modern World
 * People communicate with others around the world as easily as they do with someone next to them.
 * Global communication has greatly improved social experiences over the past few decades.

Networking Facilitates Communication
 * Networking refers to communication over a network between two or more devices.
 * Networks allow people to connect for generic or specific purposes and to share information.

## Common Types of Networks

* Local Area Network (LAN) - Defines a small geographical are in which multiple computers and other devices are connected. LANs can be set up in homes and small businesses and can be managed individually or centrally. LANs can be designed to use one of two communication methods: wired or wireless.
* Wide Area Network (WAN) - Spread across a vast geographical area and connects between multiple LANs. WANs are usually managed by several service providers.
* Metropolitan Area Network (MAN) - Larger than a LAN but smaller than a WAN. In most cases, it is managed by a city municipality and enables connection with broader networks.
* Storage Area Network (SAN) - Dedicated network that supports file servers and provides efficient transfer of unusually large data sizes at extremely high rates. It is often not regarded as a type of network as it is more similar to infrastructure.

## Consider the Real World Scenario

Apply what you have learned to the real world scenario.
* What type of network does the Saltwater Family Medicine Clinic currently use?
* Will this network be sustainable after the expansion?
* What type of network would you recommend the clinic use when they expand their operations?

## Network Structure

Communication among devices can be as simple as connecting a cable between two computers. On the other hand, it can be as complex as a large assembly of multiple networks spread around the world and regulated by a variety of sophisticated devices and protocols. The history of computer networks began in the 1960s with a network called ARPANET.

## Common Types of Devices

* End Devices - Devices that connect to a network for communication purposes, such as computers, phones, etc.
* Media - Refers to the method or material used to transfer data, such as metallic wire, glass or plastic fiber, wireless radio frequencies, etc.
* Intermediary Devices - Devices that transfer messages over the network and facilitate communication between end devices.

## Consider the Real World Scenario

* Which devices are currently connected to the Saltwater Family Medicine Clinic's network?
* What types of devices will need to be added or removed from the clinic's current network to allow it to support the expansion?
* Does accreditation as a medical provider and the need to maintain patient privacy force the need for any specific devices?

## End Devices

In today's world, most people communicate with each other through networks. End devices are source or destination devices in a networked system. Computers, laptops, and phones are end devices that allow us to communicate over a network. End devices must have the ability to connect to a network via a network interface card (NIC) to be able to send and receive information. All end devices have unique addresses that identify them on a network.

## Network Interface Card (Media)

An end device requires specific hardware to send and receive information over a network. A network interface card (NIC) allows end devices to interact with other devices over a network. Other names for a NIC include: Network Adapter, LAN Adapter, and Physical Network Interface.

## Intermediary Devices

Intermediary devices interconnect end devices. An intermediary device plays a crucial role in network communication by facilitating the exchange of data between different devices within a network. These devices sit between the source and destination devices and help manage and control the flow of data. Smart intermediary devices know how to differentiate between devices and can send data to specific destinations. Unlike smart devices, simple intermediary devices send information indiscriminately across a network. 

Examples:
* Switches
* Routers
* Firewalls

## Switch

For multiple end devices to communicate with each other, a mechanism needs to be set up to handle the transfers. A switch is a device with physical ports to which end devices can be connected via Ethernet cables to create a network. Switches use media access control (MAC) addresses to pass information from one end device to another.

## Networking Devices

* Hub - A hub is a legacy networking device that functions as a multi-port repeater, rather than a switch. Instead of directing data to specific destinations, a hub technically repeats the signal on all its ports, making it available to all connected devices.
* Layer 2 Switch - This is the most common and basic switch in use. It uses MAC addresses to forward information to specific destinations within the network.
* Layer 3 Switch - A layer 3 switch performs the same operations as a layer 2 switch but can also function as a router if it is configured to do so.

## Consider the Real World Scenario

* What type of networking devices do you think the original Saltwater Family Medicine Clinic has supporting the current network?
* Which type of networking devices will be instituted as a result of the expansion of the network?

## Collision Domain

A collision domain is a group of nodes that can 'hear' each other. Ideally, when one node talks, all the others only listen. When two nodes talk at the same time, a collision occurs. To resolve this issue, a switch should be used. By default, each port on a switch creates a separate collision domain. A switch, which operates in Layer 2 of the OSI model, can create separate conversations between nodes, which, in turn, creates separate collision domains. Although collisions are expected to occur in a half-duplex Ethernet network, if a collision domain becomes too big, traffic problems will arise, due to re-transmissions.

## Broadcast Domain

Broadcast is a type of communication whereby the sender sends a single copy of the data to all devices on the same network segment. Broadcast communication must be used, since protocols such as ARP and DHCP rely on it. A broadcast domain includes devices that receive broadcast packets originating from senders within the same network segment. Routers operate in the network layer and separate both collision domains and broadcast domains.

## Duplex Modes

* Half Duplex - Only one party can send or receive data at a single moment.
 * A walkie-talkie works in half duplex.
* Full Duplex - Both parties can send and receive data at the same time.
 * A phone call is performed in full duplex 
* When two devices are set to different duplex modes, a duplex mismatch occurs. This reduces the quality of the communication.

## Consider the Real World Scenario

* Do you think the Saltwater Family Medicine Clinic network should use a hub or a switch? Why do you think this type of device would work best?
* Which duplex mode is going to enable the clinic network to function best and why?

## Router

While switches allow devices to interact on the same network, routers allow them to communicate with different networks. A router connects networks and allows communication between end devices in different networks. Routers use IP addresses to route information between networks.

## Other Devices

* Access Point - Access points allow end devices to wirelessly connect to a network and manage information transmission. A wireless device user can connect to a wired network via a properly configured access point.
* WLC - A Wireless LAN Controller (WLC) allows the configuration of multiple APs to be managed from a central device. This is useful in large organizations where multiple APs are deployed in different sections of a building.
* Firewall - Firewalls are effective security tools against threats that originate from outside a network. Firewalls implement filters that allow or block the transfer of information in a given direction.
* Home Router - The home router is a single device that combines the features of all the intermediary devices covered in this lesson so far. It acts as an AP, a switch, and a firewall with the most basic configuration.

## Consider the Real World Scenario

* Can you recommend any other devices that the Saltwater Family Medicine Clinic should consider including in their network expansion plan?

## Summary

* Networking is necessary to allow people to connect and share information between devices over a network.
* There are several types of networks that range in size: The smaller LAN, the city-wide MAN, and the WAN, which covers large geographical areas.
* The common devices that comprise a network include end devices, media, and intermediary devices.
* NICs allow end devices to interact with other devices over a network.
* Intermediary devices are devices such as switches, routers, and firewalls that act as bridges, connecting end devices to each other.
* A switch is a device with physical ports that can be connected to end devices via ethernet cables to create a network.
* A router connects networks and facilitates communication between end devices on different networks.
* Additional network devices include access points, firewalls, WLCs, and home routers.

# Network Media and Cables

## Media

What does media do?

Information cannot be transmitted over a network without a means of transportation. The term media refers to the physical cables or wireless technologies used to pass information from one device to another. Different types of media offer varying speeds and distances of data transfer. Connections between continents were made possible using "submarine cables" that were stretched across thousands of kilometers through the oceans.

## Ethernet Cable

The most common way to connect to a network is via an ethernet cable with an RJ-45 connector. Cables are made of copper and can transmit information in the form of electrical signals. Due to the influence of RFI and EMI, signals deteriorate as distance grows, limiting cable length. 

* RFI (Radio Frequency Interference): Unwanted electromagnetic signals disrupting electronic devices and communication systems.
* EMI (Electromagnetic Interference): Disturbances affecting electronic equipment, arising from various sources like power lines and electronic devices.

## Ethernet Cable Types

* Cable - Maximum Data Rate - Maximum Distance
* Category 3 - 10 Mb/s - 100m
* Category 5 - 100 Mb/s - 100m
* Category 5e - 1 Gb/s - 100m
* Category 6 - 1 Gb/s - 100m
* Category 6a - 10 Gb/s - 100m
* Category 7 - 10 Gb/s - 100m
* Category 7a - 10 Gb/s - 100m
* Category 8 - 40 Gb/s - 30m

## Ethernet UTP & STP

* UTP - Unshielded Twisted-Pair is the most common copper cable in use. It consists of four twisted pairs of colored wires. The act of twisting the wires is done to prevent signal disruption (cross-talk). UTP's affordability has made it the preferred choice for many networks. Its cost-effectiveness, combined with adequate performance, is why UTP is often favored over STP.
* STP - Shielded Twisted-Pair cables are similar to UTP but have additional protection against EMI and RFI interferences, Each twisted pair is wrapped in foil. EMI and RFI are electromagnetic and radio frequency interferences that can affect signals.

## Ethernet Cable Configurations

* Straight-Through - Wires are placed in a straight formation from side A to side B. This form is used for cables that are meant to connect network devices of different types, such as a switch and an endpoint. Each cable is connected straight to the matching pin on the other side.
* Rollover - This is a type of cable used to connect a computer to an intermediary device for the purpose of management and configuration. A rollover cable, is also known as a console cable.
* Crossover - Wires crisscross from side A to side B. This form is used for cables that are meant to connect similar network devices.
> * Pins 1 and 3 are crossed.
> * Pins 2 and 6 are crossed.
> * T568A to T5688

Example:
* Straight-Through cables are for unlike devices.
> * Router -> switch
> * Switch -> computer
* Rollover - connects computer to a switch or router's console port.
* Cross-over cables are for like devices.
> * Switch -> switch
> * Computer -> computer

Some higher end switches are auto-sensing and can adjust so you do not need crossover cables. Some Cisco (not all) are like this. Dell PowerEdge switches do not have this capability.

## Fiber Media

Ethernet cables have a length limit of 1 00m. A different type of cable is used for greater distances. Fiber-optic cables transmit information using light at high speed over long distances. These cables are not sensitive to RFI or EMI but aren't as flexible as ethernet cables and are more expensive.

## Consider the Real World Scenario

* Which type of cable should be used to ensure reliable and fast connectivity after the expansion?
* Which type of ethernet cable configuration should be used to provide reliable and secure connectivity between the original clinic rooms and the new rooms?
* How will the cable length and cable quality affect the network performance and speed, and which ethernet cable configuration should be chosen to optimize network performance?

## Summary

* Media refers to the physical cables or wireless technology that provides the means of transportation for information to be transmitted over a network.
* Copper ethernet cables are the most common way to connect to a network and transmit information as electrical signals.
* The two types of copper cables in use are the Unshielded Twisted-Pair (UTP) and the Shielded Twisted-Pair (STP).
* Ethernet cables can be configured as straight-through cables and are used to connect unlike devices or crossover cables that are used to connect like devices.
* Unlike ethernet cables, Fiber media can transmit information using light at a high speed over great distances.

# Network Topologies

A network topology describes the structure of a network. It represents all the connections between all components in a network. Several types of topologies can be used to construct networks. A topology represents the resources of a network, but not locations and distances.

* Point-to-Point - A connection between two computers, networks, or other devices. If the connection fails, the communication is disrupted.
* Star - In a star topology, all end devices are connected to a central intermediate device. This type of topology is easy to set up and maintain. It is also highly scalable.
* Mesh - In a mesh topology, each end device can have multiple connections to other end devices. This configuration is highly resilient due to its allowance of multiple connections, but it is also expensive and very difficult to maintain.
* Hybrid - A hybrid topology is a combination of other topologies. Although a hybrid configuration takes advantage of the strong points of other topologies, it also has to deal with the disadvantages of those topologies.

## Consider the Real World Scenario

* Which type of network topology would be best suited to connect the Saltwater Family Medicine Clinic? Why?
* What considerations should be taken into account when designing a network topology that can support the clinic's video and audio conferencing needs?

# Physical and Logical Addresses

Why do we need a computer address?

When the first networks were created for local computers to communicate with each other and share data, design engineers realized they needed to know how computers would talk to each other and who they could talk to. The idea was for each computer to have a unique name or identification, and the concept of a MAC address was born. A MAC address is the unique identity of a computer within a network, while IP addresses are used to identify machines operating on different networks. Each network card in a device has both a MAC address and an IP address at any given moment.

## Physical Addresses

Media Access Control

A MAC address is a unique hardware identifier attached to each network card. The address is static and should not be changed. It consists of six hexadecimal nodes ranging from 00 to FF. A MAC address includes two parts:
* The first three nodes represent the manufacturer's identifier.
* The last three nodes represent a serial identifier.
> * A MAC address will usually be written like this: 00:0d:83:b1 :c0:8e, or sometimes like this: 000d.83b1 .c08e.

## Internet Protocol

* IPv4 - IPv4 addresses are the most commonly used today. They consist of four octets of numbers between 0-255 that can generate approximately four billion different addresses. Some addresses, such as X.X.X.255, are special, while others, such as 192.168.X.X, are dedicated to specific uses.
* IPv6 - Due to advances in technology, IPv4's four billion addresses were running out, so IPv6 was developed with six hexadecimal octets that can generate approximately 340x10"36 addresses. IPv6 addresses have not yet been fully integrated in modern use cases.

## Network Classes

Subnet masks define which addresses in an octet can be used in an IP address while remaining on the same network. Devices (computers or networks) must be in the same network and subnet to communicate without routing. The first IP address of each subnet is the network address and cannot be used for hosts or devices. The last IP address of each subnet is the broadcast address and cannot be for hosts or devices.

![Network Classes](https://github.com/Justin-Boyd/NETF/blob/main/Images/Network%20Classes.png)

## Consider the Real World Scenario

* What network class would be most appropriate for the Saltwater Family Medicine Clinic's network infrastructure given the current number of devices and the anticipated growth of the clinic's operations?

## Summary

* Physical and logical addresses allow computers to communicate with each other and share data by assigning a MAC address and IP address. 
* Subnet masks define which addresses in an octet can be used in an IP address while remaining on the same network because devices must be in the same network and subnet to communicate without routing.

# Network Protocols and Commands

## Communication Protocols

Different devices require protocols to properly communicate with each other. Protocols are predefined sets of rules that describe how something should work or behave. Protocols help maintain order among different technologies. Protocols can be thought of as the 'languages' of data transfer. To communicate properly, two or more devices must first agree to use the same 'language'.

## Network Protocols

* IP - The Internet Protocol is used to establish communication over the network, without delivery verification. 
* DNS - The Domain Name System protocol is used to translate domain names to IP addresses and vice versa. 
* DHCP - The Dynamic Host Configuration Protocol is used to allocate IP addresses to new computers that join the network.
* HTTP - The Hypertext Transfer Protocol is used to transfer text-based data, such as web pages, over the internet. 
* HTTPS - HTTPS is a secure implementation of HTTP. It encrypts transferred data to prevent it from being easily read in plain text or leaked.

## Consider the Real World Scenario

* How can network protocols be used to ensure secure communication between the original Saltwater Family Medicine Clinic and the expanded Clinic, particularly when sensitive patient information is being transmitted?

## PING

* ping - Most common command in administrative networking activity. It is used to check connectivity between computers over the network. It also provides information such as connection speed and reliability.
> * ping x.x.x.x

![Ping](https://github.com/Justin-Boyd/NETF/blob/main/Images/Ping.png)

## IPCONFIG

* ipconfig - displays a computer's IP configuration. It can also request a new IP address if DHCP is configured. 
* ipconfig /all - displays extended information. 
* ipconfig /release - drops an IP address. 
* ipconfig /renew - requests a new IP address.
> * ipconfig

![Ipconfig](https://github.com/Justin-Boyd/NETF/blob/main/Images/Ipconfig.png)

## NSLOOKUP

* Computers use IP addresses to communicate with each other, while humans use names that are easier to remember than numbers. 
* nslookup - sends a query to retrieve the name of a computer by its IP address. It can also do the opposite: It can query an IP address by the domain name.
> * nslookup x.x.x.x

![Nslookup](https://github.com/Justin-Boyd/NETF/blob/main/Images/Nslookup.png)

## TRACERT

* Information in the network passes through multiple stations on the way to its destination. 
* tracert - displays all the stations along the route taken by the information to its destination. It can work with a domain name or an IP address.
> * tracert x.x.x.x

![Tracert](https://github.com/Justin-Boyd/NETF/blob/main/Images/Tracert.png)

## NETSTAT

* Allows users to track active connections, monitor open ports, and gather network statistics. 
* netstat -a: displays all connections and listening ports.
* netstat -b: displays the executable involved in creating each connection or listening port.
* netstat -s: provides statistics for various network protocols.
> * netstat

![Netstat](https://github.com/Justin-Boyd/NETF/blob/main/Images/Netstat.png)

## Consider the Real World Scenario

* Which command will you use to test the connectivity between the original Saltwater Family Medicine Clinic and the new rooms in the clinic?
* Which command will you use to diagnose and troubleshoot connectivity issues, such as IP address conflicts or DNS configuration problems, in the clinic's network?

## Summary

* In order to communicate with one another, different devices are required to agree to use the same protocol, or "language." 
* To communicate over a network, devices use protocols such as IP, DNS, DHCP, HTTP, and HTTPS.
* Network commands such as ping, ipconfig, nslookup, tracert, and netstat are important for configuring, maintaining, and troubleshooting a network. Commands are executed via the command line interface (CLI).

# Wireless Technology

## Wireless Networks

It is possible for computers to communicate with wireless networks. Wireless media options feature better flexibility than wired media due to the absence of cables connected to end devices. Information is transmitted using radio frequencies; however, this poses some security challenges.

## Wireless Network: Challenges

* Coverage Area - The ideal environment for this technology is open space. Some building materials can limit the range that wireless systems cover. 
* Transmission Interference - Many common devices, such as microwave ovens and various wireless communication devices, also transmit radio frequencies. These signals may interfere with signals transmitted in the wireless network, thereby affecting their quality.
* Security - The absence of physical media exposes networks to the public and allows others to discover it and gain access to it without authorization to do so.
* Shared Medium - Refers to technology that operates in half-duplex, meaning that only one device can send and receive information at a time. When more and more users connect to a network, the available bandwidth for each user decreases accordingly.

## Consider the Real World Scenario

* What security measures can be implemented to ensure that the wireless network is secure and protected from unauthorized access, especially since the clinic handles sensitive medical information?
* How can the wireless network be expanded to provide coverage for the expanded clinic and what type of equipment and technology will be required to ensure seamless connectivity with the new rooms?

## Wireless LAN Components

* AP - Access point is the component that allows end devices to connect to a network wirelessly using radio waves. The access point itself is connected to the network via cable.
* Wireless NIC Adapter - For a device to connect to a wireless network it must have a wireless NIC adapter to send and receive the information. Wireless NIC adapters can be implemented by an external device or integrated into the computer.

## Wireless Technologies

* Wi-Fi - Wi-Fi or wireless fidelity is a technology based on IEEE 802.11 standards that allows wireless connection to a network using radio waves. Wi-Fi is used for LAN networks in shared spaces.
* Wi-MAX - Wi-MAX provides wireless connectivity over a broad geographical area. It is used for LAN and MAN implementations.
* Bluetooth - Bluetooth is an implementation of WPAN (Wireless Personal Area Network). It is mainly used to pair devices and allows communication up to 100 meters.

## Consider the Real World Scenario

* Which wireless LAN components should be considered when designing a solution for the expanded Saltwater Family Medical Clinic?

## Wireless Standards

Over the years, network standards were developed and modified to improve speed and bandwidth.

* Generation | Released | Standard | Maximum Speed | Frequency | Backward Compatibility
* Wi-Fi 1 | 1999 | 802.11b  | 11 Mb/s  | 2.4 Ghz     | No
* Wi-Fi 2 | 1999 | 802.11a  | 54 Mb/s  | 5 Ghz       | No
* Wi-Fi 3 | 2003 | 802.11g  | 54 Mb/s  | 2.4 Ghz     | 802.11b
* Wi-Fi 4 | 2009 | 802.11n  | 600 Mb/s | 2.4/5 Ghz   | 802.11a/b/g
* Wi-Fi 5 | 2013 | 802.11ac | 6.9 Gb/s | 5 Ghz       | 802.11a/b/g/n
* Wi-Fi 6 | 2019 | 802.11ax | 9.6 Gb/s | 2.4/5/6 Ghz | 802.11a/b/g/n/ac
* Wi-Fi 7 | 2024 | 802.11be | 40 Gb/s  | 2.4/5/6 Ghz | 802.11a/b/g/n/ac/ax

## Media Comparison

* Copper | 10 Mb/s - 10 Gb/s | Up to 100 meters | Inexpensive | Vulnerable to the effects of EMI and RFI
* Fiber | 10 Mb/s - 100 Gb/s | Up to 100 Km | Expensive | Expensive equipment and implementation
* Wi-Fi | 11 Mb/s - 40 Gb/s | Depends on the transmitter's strength and receiver's sensitivity | Relatively Inexpensive | The signal can be affected by surrounding structures

## Summary

* With wireless networks, information is transmitted from one device to another using radio frequencies, making wireless networks more flexible than wired networks. However, security risks remain.
* As wireless networks do not have physical media, there are risks of the network being accessed by unauthorized parties.
* A common component of wireless networks is an access point (AP). They allow end devices with a wireless NIC adapter to connect to a network.
* There are several different types of wireless technologies. They include Wi-Fi to wirelessly connect to a LAN, Wi-MAX to wirelessly connect to a network over a wide area, and Bluetooth to wirelessly connect devices within 100 meters.
* Wireless networks have improved over the years with the introduction of different IEEE standards.
* There are key differences in the speed, cost, and distance of copper, fiber, and Wi-Fi media.