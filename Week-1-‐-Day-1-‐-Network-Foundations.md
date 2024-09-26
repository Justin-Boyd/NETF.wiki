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
