# Router Overview

A router is a device designed to receive, forward, and analyze packets transmitted to and from other devices on a network and other networks. Routers enable inter-network communication and can provide services such ACL and NAT, which are required in any networking scheme. A router is a Layer 3 device that communicates using IP addresses.

## Default Gateway

The default gateway is a network device that can route traffic to and from other networks. A router typically fulfills this role. You can think of a default gateway as similar to the door of a room. If a desired object is in another room, the object can only be reached by exiting through the door. If the destination is on the same network, there is no need to pass through the router.

It's important to understand the role of the default gateway in a network. The default gateway, often implemented using a router, enables communication between different networks by directing network traffic to the appropriate destinations. If the destination is within the same network, devices can communicate directly without involving the default gateway. But if the destination is in another network, traffic needs to be routed through the default gateway to reach it.

## Default Gateway Configuration

Default gateway configuration options are typically located together with other adapter configuration options. By default, the gateway should be received from the DHCP. However, if manual IPs were configured, the gateway should also be configured manually. In cases where manual IP configurations are used, such as assigning static IP addresses, the default gateway address needs to be manually configured by entering the specific IP address of the gateway device. This ensures that the device knows where to send network traffic destined for other networks. Proper default gateway configuration is crucial for enabling network connectivity and ensuring that data is routed correctly between networks.

To configure the default gateway address on a device, you can access the "Network & Internet Settings" and "Change Adapter Options" menus on Windows operating systems.

![Default Gateway Config](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Default%20Gateway%20Config.png)

## Router Interfaces

Understanding the different types of router interfaces is important for ensuring proper connectivity between devices or networks. Fast ethernet interfaces are suitable for local area networks, while Gigabit Ethernet interfaces are commonly used in enterprise networks. Serial interfaces are utilized for long-distance communications, while logical ports provide software-based interfaces for testing and troubleshooting. When selecting an interface type, consider factors such as required speed, distance, and network topology to ensure efficient data transmission.

* Fast Ethernet Interface - Fast Ethernet was first made public in 1995. Ethernet operates at a speed of 100 Mbps and uses the media standard 100BaseT.
* Gigabit Ethernet Interface - Gigabit Ethernet was introduced in 1999. It supports a faster speed of 1,000 Mbps and uses the media standard 1000BaseT, but can also support 100 Mbps.
* Serial Interfaces - Used for long-distance transmissions. If two serial ports need to communicate with each other, they must be synchronized with the same clock frequency and allocate the necessary bandwidth.

## Other Router Interfaces

Other common interfaces found on a router include the following: 
* Console Port - The console port is a physical interface used for out-of-band router management. It is typically an RJ-45 or DB-9 serial port that allows direct access to the router's command-line interface (CLI). The console port is often used for initial configuration, troubleshooting, and recovery purposes.
* Auxiliary Port (AUX) - The auxiliary port, also known as the AUX port, serves as a secondary console port on a router. It can be used as a backup console interface or for other purposes, such as remote management or dial-up connectivity. The AUX port provides additional flexibility in managing the router and can be configured to support various communication protocols.

These additional interfaces provide alternative methods for accessing and managing the router. The console port offers a direct and reliable connection for local management, while the auxiliary port serves as a backup or secondary interface with additional functionality. The availability and configuration of these interfaces can vary depending on the specific router model and its intended use.

## Interface Configuration

Interface configuration on a router involves setting up IP addresses and enabling the desired interfaces. To configure a specific interface, the command "interface [type] [id]" is used to select the interface. Once selected, the IP address and subnet mask can be assigned to the interface using the "ip address [ ip] [ subnet mask]" command. Finally, the interface is enabled using the "no shutdown" command. The "no shutdown" command reactivates a previously administratively disabled network interface, enabling it to pass data traffic again. To verify the interface settings on the router, the "show ip interface brief" command can be used.

```
interface [type] [id]
```
The interface [type] [id] command selects the desired interface. To use an interface, it must be set up with ip address [ip] [subnet mask] and enabled using the no shutdown command.
```
show ip interface brief
```
Use the show ip interface brief to verify the interface settings on the router.

![Interface Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Interface%20Configuration.png)

## Consider the Real World Scenario

* How did the router failure at Southwest Airlines affect the routing of data packets within their network?
* Which ports could a network administrator use to troubleshoot the router failure if the router was not accessible over the network?

## Knowledge Check

Which Cisco command is used to configure a loopback interface?

A. Configuring Loopback Interface

B. Router Interfaces

C. Interface Configuration

D. Interface Loopback

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

What is the purpose of the router console port?

A. To connect the router to other networking devices.

B. To provide an interface for remote management.

C. To connect to the router's auxiliary port.

D. To provide a physical console connection for configuration and troubleshooting.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

The default gateway is the router's IP address that your computer sends data to when the destination is outside your local network.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* A router is a device that receives, forwards, and analyzes data packets on a network and between networks, enabling inter-network communication and providing other services.
* The default gateway, typically fulfilled by a router, directs traffic between networks, while devices on the same network communicate directly.
* Router interfaces include Fast Ethernet (100 Mbps), Gigabit Ethernet (1,000 Mbps), and serial interfaces for long-distance transmissions.
* Additional interfaces like Console Port (CLI access) and Auxiliary Port (backup console) offer alternative management methods.
* Interface configuration involves setting up IP addresses, enabling interfaces with the "no shutdown" command, and verifying settings using "show ip interface brief."
* Loopback interface is used for testing, management, and OSPF identification, and each interface must have a unique IP address.

# The Routing Process

The routing process involves selecting a path for the delivery of packets across different networks, from source to destination, through Layer 3 devices. Routers can route packets to directly connected networks without requiring configuration. However, if the networks are not connected, the route needs to be learned. Routing decisions are made based on a routing table.
1. Examination - In the first step, the router decides whether to process a packet or ignore it. Routers will ignore packets with errors or packets they don't know how to process.
2. Decapsulation - The router examines the Layer 2 address to decide if the packet was intended for itself (the default gateway) and verifies the integrity of the frame using the FCS (Layer 2 trailer).
3. Decision Making - The router decides where to forward the packet based on its destination IP address and the routing table.
4. Encapsulation - The router re-encapsulates the packet with new Layer 2 headers for the next hop, according to the decision made in step 3 .
5. Forwarding - After a decision is made, the router forwards the packet to the interface from which the packet must exit.

## Routing Choices

* Same LAN - If the destination IP is on the same LAN as the source device, there is no need for routing. The frame will reach the destination via the switch.
* Known Route - If the destination IP is on a different LAN, but the network device has a static or dynamic route to the destination IP, it will forward the packet to the next hop, based on the route.
* No Route - If there is no static or dynamic route in the network device's routing table, it will forward the packet to its default "gateway of last resort."
* No Gateway - If there is no "gateway of last resort" and the destination packet is not listed, the router will discard the packet.

## Associated Codes

The associated codes in a routing table for directly connected devices indicate the status and type of network connectivity. These codes provide information about the routes that are directly connected to the router. Here are some common codes and their meanings: 
* C (Connected) - Indicates that the router is directly connected to the network. This means that the router has a physical link to it.
* S (Static) - Indicates that the route was manually configured as a static route. Static routes are manually defined by the network administrator and do not change unless modified.
* L (Local) - Represents the address assigned to a router's interface, typically used for internal communication within the router.
* D (EIGRP) - Indicates a route learned through the Enhanced Interior Gateway Routing Protocol (EIGRP). 
* O (OSPF) - Indicates a route learned through the Open Shortest Path First (OSPF) protocol.
* B (BGP) - Indicates a route learned through the Border Gateway Protocol (BGP) protocol.

## Routing Table

The "showw ip route" command displays the routing table on a network device, showing all the available paths (routes) to different destinations in the network.

![Routing Table](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Routing%20Table.png)

## What Is Software Sniffing?

Software sniffing is the practice of intercepting and capturing network traffic for analysis. It involves using specialized software tools, such as packet sniffers, to capture data packets transmitted over a network. These tools allow network administrators or security professionals to monitor and analyze the content of network packets, including protocols, source and destination IP addresses, and payload data.

## Monitoring Software Sniffing

The concept of software sniffing revolves around the ability to passively monitor network traffic and gain insights into the behavior and characteristics of the network. It can be used for various purposes, including:
* Network troubleshooting
* Performance optimization
* Network security analysis

By examining the captured packets, administrators can identify potential network issues, detect anomalies or security threats, and gain a deeper understanding of the network's overall performance and traffic patterns. Software sniffing should only be performed on networks that the user has explicit permission to monitor, as it can potentially involve the interception of sensitive information. Proper ethical considerations and legal requirements should be followed when engaging in software sniffing activities.

## Consider the Real World Scenario

* How does the routing process come into play in the network infrastructure of Southwest Airlines, considering the need to deliver packets across different networks during normal operations?
* In the network infrastructure of Southwest Airlines, how might the concept of software sniffing be utilized for network troubleshooting, performance optimization, or network security analysis?

## Knowledge Check

Software sniffing is the practice of intercepting and capturing network traffic for analysis.

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

What is the purpose of routing tables in the routing process?

A. To store MAC addresses of connected devices.

B. To determine the best path for forwarding data packets

C. To filter network traffic based on specific criteria.

D. To encrypt data packets for secure transmission.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

## Summary

* Routing is the process of determining the optimal paths for data packet transmission.
* Routing choices involve selecting the best paths for forwarding data packets in a network.
* Routing choices can impact network performance and efficiency. 
* Understanding routing choices and the routing process is essential for designing and managing efficient and reliable networks.
* Routing tables have associated codes for directly connected devices that indicate the status and type of network connectivity.
* Different routing protocols, such as OSPF, are used to determine the best paths in dynamic routing environments.
* Routing involves both logical decision-making based on routing tables and physical forwarding of data packets. 
* Software sniffing refers to the process of capturing and analyzing network traffic using software tools. 
* The concept of software sniffing is unrelated to routing choices but is focused on capturing and analyzing network traffic.

# Static Routing

## Remote Networks

A router's best routing decision is based on its routing table. But where does the routing table get its information from? Networks connected directly are added to the table immediately, but a remote network must be configured by the user. A remote network is any network not connected locally to the router. The ICMP message "Destination unreachable" is displayed whenever the router cannot find a match for the path in its routing table.

## Remote Network Learning

A remote network can be learned by a router in one of two ways: statically or dynamically.
* Static Method - Using the static routing method, the user enters every network manually in the routing table.
* Dynamic Method - In the dynamic routing method, the router automatically learns the remote network from the routing tables of adjacent routers, by using various protocols.

## Static Method Pros and Cons

Advantages:
* A simple solution for small networks.
* Not advertised over the network, meaning better security.
* No CPU and memory usage for routing purposes.
* Every path a packet takes is known, which improves network traffic management.

Disadvantages:
* Error-prone in large network environments.
* Does not support verification methods.
* Configuration and maintenance are time-consuming.
* Requires complete knowledge of the entire network.

## When to Use Static Routing

Network administrators decide if and when to use Static Routing, based on network requirements.
* Stub Networks - Static routing is a better choice when routing to and from stub networks. Stub networks consist of a single router that sends and receives non-local traffic via a single path.
* Small Networks - Although Static Routing is simple and secure, and saves resources, it does not provide a sufficient level of scalability in larger networks.

## IPv4 Static Routing Types

IPv4 static routing types refer to the different methods of manually configuring and maintaining routing entries in a network device's routing table. Static routing involves explicitly specifying the paths for data packets to follow from the source to the destination without relying on dynamic protocols. 

The following are the most common types of static route implementation.
* Standard Static Route - A manually configured route that forwards traffic to a specific network.
* Default Static Route - Typically used as a gateway of last resort, which is used for any packet that does not have a destination route in the routing table. The destination in such cases is often set to the internet.

## Consider the Real World Scenario

* How could Southwest Airlines have used static routing to prevent or minimize the impact of the router failure on their network infrastructure?
* What are the advantages and disadvantages of using static routing in Southwest Airlines' network setup, considering the scenario of a router failure?
* Explain how Southwest Airlines could have configured static routes to redirect traffic during a router failure and avoid the "Destination unreachable" ICMP message.

## Summary

* Remote networks are networks that are not directly connected to a router.
* Routers learn about remote networks through static or dynamic routing, If a router cannot find a match for a path in its routing table, it displays the ICMP message "Destination unreachable".
* Static routing is when the user manually enters networks into the routing table. It is simple but error-prone and not scalable.

# Dynamic Routing

Dynamic routing protocols have been in use since the late 1980s. The purpose of these protocols is to map networks and update routing tables with the shortest routes in a fully automatic and independent manner. The method is made possible by special algorithms and protocol packets.

## Routing Table

The output on the right is an example of a routing table with network information learned using a dynamic routing protocol called OSPF. The show ip route command output lists which local and remote networks the router "knows."

![Routing Table](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Routing%20Table%202.png)

## Routing Source Codes

* Static - S: Indicates the route was manually created by an administrator to reach a specific network.
* EIGRP - D: Indicates the route was learned dynamically from another router using EIGRP, Enhanced Interior Gateway Routing Protocol (will not be covered during this course).
* OSPF - O: Indicates the route was learned dynamically from another router using OSPF, Open Shortest Path First routing protocol.
* RIP - R: Indicates the route was learned dynamically from another router using RIP, Routing Information Protocol.

## Key Elements

* Fits Any Topology - Once the protocols are activated, the routers begin "talking" to each other and map the network topologies themselves.
* Fast and Independent - Dynamic routing is based on software that can gather a lot of information in a short time and input it to an algorithm that computes the information to find the fastest route to each network.
* Awareness - Each dynamic routing protocol uses timers that detect any change in the topology, such as a connection failure. When a change is detected and involves a network failure, the protocols will search for an alternate path.

## Administrative Distance (AD) Values

AD is a predefined value. The following table lists default AD values for different routing methods.
* Directly Connected - 0
* Static Route - 1
* Internal EIGRP - 90
* OSPF - 110
* RIP - 120

## Metrics

A metric is a measurable value assigned by the routing protocol to different routes based on the usefulness of the route. When there are multiple paths to a remote network in the same protocol, routing metrics are used to determine the overall "length" of a path from source to destination. Routing protocols determine the best path based on the route with the lowest metric value.

## Routing Protocol Metrics

Routing Information Protocol 

The RIP hop count metric will choose the path with the least amount of hops, where hops refer to routers. In this example, Route A is the preferred route.

![Route A](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Prouting%20Protocol.png)

Open Shortest Path First 

The OSPF metric is based on cumulative bandwidth from source to destination. OSPF will choose the path with the highest bandwidth. In this example, Route B is preferred.

![Route B](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Routing%20Protocol%202.png)

## Protocol Types

IGP vs. EGP
* Interior Gateway Protocols are routing protocols used within an autonomous system (AS), such as company routers.
* Exterior Gateway Protocols are used to map routes between autonomous systems and are mainly utilized by ISPs.

Distance Vector vs. Link State 
* The fundamental difference between distance vector and link state routing protocols is how the protocols discover the topology and the way they share routing information with the routers.

BGP (Border Gateway Protocol) is a routing protocol used in large-scale networks to exchange routing information and facilitate communication between different autonomous systems (AS).

![Protocol Types](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Protocol%20Types.png)

## Distance Vector

* Distance Vector - Routing algorithm that calculates the best path for a packet based on the factors of distance and vector.
* Distance - The distance between the router and the destination network, based on the metric of number of hops (routers).
* Vector - The outgoing interface and the direction to the path that leads to the destination network.

## Link State

* Link State - Link state routing protocols include complete network topology maps.
* Network Map - The map is created based on information gathered from all routers on the network.
* Network Changes - Link state routing protocols do not broadcast information regularly. Updates are only sent when a change occurs on the network.

## Passive Interface

Passive interface is a feature used in all routing protocols. Its purpose is to disable routing updates on specific interfaces, which decreases resource usage and increases security. The command syntax is the same in all routing protocols. It is typically placed on interfaces facing the LAN. Passive interfaces should not be configured between routers.

## Why Use Passive Interfaces

* Bandwidth - Dynamic routing updates consume bandwidth because messages are sent in broadcast or multicast, causing switches to broadcast to all ports.
* Resources - Devices in the same LAN must process updates up to Layer 4 (transport layer) and only then discard the update.
* Security - Packet sniffing software can be used to intercept packets that include routing updates and redirect traffic by corrupting the routing table with false metrics.

## Classful & Classless Routing Protocols

* Classful - Classful routing protocols provide routing updates according to classful network addresses (A, B, C). For example, the route for 10.15.30.2/11 and 10.80.0.15/11 will be advertised as 10.0.0.0 even if it is subnetted.
* Classless - Classless routing protocols provide routing updates according to VLSM addresses and do not follow only classful addresses. For example, the route for 10.80.30.2/11 will be advertised as 10.64.0.0/11.

Classful routing protocols:
* RIPv1: A distance-vector routing protocol that does not support subnet information, limiting its scalability and use in modern networks.
* IGRP: A distance-vector routing protocol limited to Cisco devices only.

Classless routing protocols:
* RIPv2: An enhanced version of RIPv1 that supports subnet information, more scalable for larger networks.
* EIGRP: A hybrid routing protocol, combining characteristics of both distance-vector and link-state protocols.
* OSPF: A link-state routing protocol that uses the Shortest Path First (SPF) algorithm.
* IS-IS: A link-state routing protocol designed to work in large-scale enterprise networks.

## Consider the Real World Scenario

* How could Southwest Airlines have utilized dynamic routing protocols, such as OSPF or RIP, to identify the shortest routes between devices and prevent or minimize the impact of the router failure? 
* Discuss how metrics assigned by dynamic routing protocols can be used to evaluate routes and determine the optimal path for network traffic in Southwest Airlines' network infrastructure.

## Summary

* A dynamic routing method employs algorithms and packets to automatically map networks and determine the best routes between devices. 
* Routing source codes consist of programming code snippets or scripts that define the direction of network traffic from one device to another. Examples include static, EIGRP, OSPF, and RIP. 
* Dynamic routing protocols offer versatility, efficiency, scalability, and reliability. They can adapt to any network topology, operate quickly and independently, handle large networks, and provide alternative paths in case of network failures.
* Distance vector is a routing algorithm that calculates the best path for a packet by considering distance and vector factors.
* Metrics are values assigned by routing protocols to evaluate routes. They measure the length of a path and assist in determining the optimal route based on the lowest metric value. 
* Link state routing protocols include complete network topology maps, providing comprehensive information about the network's structure. 
* Passive interface is a feature found in all routing protocols. Its purpose is to disable routing updates on specific interfaces, thereby reducing resource usage and enhancing security.

# RIPv2

Routing Information Protocol 

RIPv1 was released in 1988 and is one of the oldest routing protocols. It is a distance vector protocol, and its metric method is hop count. The protocol has limitations, such as the maximum allowed hops for a route, which is 15. Due to its limitations, it is often implemented only in small networks that do not require a high level of scalability. Unlike other protocols, RIP operates in layer 7 (OSI) and uses port 520 (UDP). There are three versions of the protocol. RIPv2 is the most widely used but is not the most popular due to its inherent limitations.

## RIP Version Comparison

RIPv1
* Released in 1988
* Classful routing protocol
* Doesn't support VLSM and CIDR
* Hop-count metric
* Doesn't include subnet mask in routing updates
* Routing updates are sent in broadcast (255 .255 .255 .255)
* Doesn't support authentication
* Sends full routing updates

RIPv2
* Released in 1993
* Classless routing protocol
* Supports VLSM and CIDR
* Hop-count metric
* Includes subnet mask in routing updates
* Routing updates are sent in multicast (224.0.0.9)
* Supports authentication
* Sends full routing updates

RIPng
* Released in 1997
* Classless routing protocol
* Support IPv6
* Hop-count metric
* Includes subnet mask in routing updates
* Routing updates are sent in multicast (ff02::9)
* Supports IPv6 inherent IPsec authentication
* Sends full routing updates

## RIP Parameters

* Administrative Distance - RIP's default AD value is 120. The value can be modified, but it is not recommended to do so.
* Metric - RIP determines the shortest route to a network by the number of hops (routers) to the target network. The route with the least amount of hops is added to the routing table. RIP supports routes of up to 15 hops.

## RIP Timers

* Update - By default, the update value is 30 seconds, and messages are broadcast/multicast on a RIP-enabled interface.

Example: Two interconnected neighbor routers send each other updates every 30 seconds, even if there is no change in the topology.
* Invalid - Invalid is also known as an expiration timer. By default, its value is 180 seconds, after which the routing entry indicates that the destination is unreachable.

Example: If a router does not receive an update from its neighbor within 180 seconds, it will set the route's hop count to 16 ( destination is unreachable).
* Flush - The Flush timer has a default value of 240 seconds. When a route becomes invalid (unreachable) due to the expiration of the invalid timer, the router starts the flush timer. If no updates for the route are received during this period, the router removes the route from its routing table. 

Example: If a route is invalid after 180 seconds, it remains in the routing table for an additional 60 seconds before it is removed and its neighbors are informed of its status. Total: 180+60=240
* Hold-down - By default, 180 seconds. When a router receives a route update indicating a destination is unreachable (hop count of 16), it starts the Hold-down timer for that route. During the Hold-down period, the router ignores route updates with better metrics. 

Example: If a router receives an update that a destination is unreachable, it will start the Hold-down timer for that route. During the 180-second Hold-down period, it will ignore updates with better metrics for the same route.

## Auto-Summary

Auto-summary is a feature that allows automatic summarization of routes to their classful networks. This enables multiple networks to be represented with a single summary address. By default, RIP and EIGRP summarize subnets exceeding the classful boundaries to a major classful network address in the routing updates. This feature is often disabled because most address schemes in networks today do not allow address summaries without comprom1s1ng communication.

## Network Topology

Networks A, 8, and C cannot reach each other because their routers do not 'know' each other yet. Once RIP is enabled on all routers, they will start to share routing information. Next, each router will add remote networks to its table. R 1 will add networks 8 and C, for example. This process is called convergence. Every router can reach any network.

![Network Topology](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Network%20Topology.png)

## RIPv2 Configuration

* router rip enables RIP and enters RIP configuration mode.
* version sets the RIP version.
* network advertises the network and enables RIP updates on the network interface.
* no-summary disables the auto-summary feature.
* passive-interface disables RIP updates on the interface.

![RIPv2 Config](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/RIPv2%20Config.png)

## Verify RIPv2 on R1

The example below shows R1 's routing table after RIP finished updating it. R represents the route learned by the RIP protocol. An important feature is that if the router finds two equal paths to the network, both routes are added to the table, and load balancing is applied. For example, 172.16.0.4/30

![Verify RIPv2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Verify%20RIPv2.png)

## R2 and R3 Verification

The rip flag shows only RIP entries in the router table. Another method is to check the running-config file to view the current configuration.

![Verify RIPv2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Verify%20RIPv2%202.png)

## Show IP Protocols

show ip protocols displays the current protocol settings. This is valid for every dynamic routing configuration, such as OSPF. The output includes:
* Timer information
* Advertised networks
* Passive interfaces
* More

![Show IP Protocols](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Show%20IP%20Protocols.png)

## Routing Table Entry

![Routing Table Entry](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Routing%20Table%20Entry.png)

1. Route source.
2. The destination network address and prefix.
3. The AD and metric of the route.
4. Next hop address through which the packet passes to the target network.
5. The route age (timestamp ).
6. The local outgoing interface that points to the target network.

![Routing Table Entry](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Routing%20Table%20Entry%202.png)

The same command is used for both RIP and OSPF.

## Consider the Real World Scenario

* How could the implementation of a dynamic routing protocol such as RIPv2 minimize the impact of the router failure on Southwest Airlines' network infrastructure.

## Summary

* The Routing Information Protocol (RIP) is a distance vector routing protocol that uses hop count as a metric for route selection.
* RIP utilizes timers to manage updates and routing information, including the update timer, hold-down timer, and flush timer.
* RIPv1 is the oldest version of RIP, released in 1988, it uses a classful routing protocol and lacks support for VLSM and CIDR.
* RIPv2 is a newer version of RIP, released in 1993, it supports classless routing, VLSM, CIDR, and includes subnet masks in routing updates.
* RIPng was developed for IPv6 networks, it was released in 1997, it supports IPv6, includes subnet masks in updates, and uses multicast for routing updates.
* RIPv2 configuration allows to enable RIP, set the version, advertise the network, disable the auto-summary feature, and disable updates on the interface.
* Packets with unknown destinations are redirected to the gateway of last resort, which is a router that generally communicates to the ISP.
* RIP supports auto-summary, a feature that automatically summarizes routes to their classful networks, simplifying the routing process.

# OSPFv2

Open Shortest Path First (OSPF) is a link state routing protocol introduced in 1989 with more advanced features, making it a strong and scalable solution for any size network. OSPF was designed as an alternative to RIP. OSPFv2 was released in 1991 and is still in use today. OSPFv3 was developed for IPv6 in 1997.

## Topology Changes and Timers

* Monitor the Network - OSPFv2 keeps track of changes in the topology, such as when a new network is added or a link fails.
* Hello Intervals - "Hello" packets are sent every 10 seconds to all OSPF-enabled routers.
* Dead Intervals - When a router does not receive a "hello" packet from its neighbor within 40 seconds, it will consider that neighbor "dead" and will start looking for alternative routes.

## OSPF Packets

* LSA - Routers use Link State Advertisement to advertise the routing topology to all other local routers in the same OSPFv2 area. LSAs are sent in multicast.
* LSDB - Link State Database stores received LSA packets after the routers enable OSPFv2 to use the SPF algorithm to calculate the routes.
* DBD - When an adjacency is initialized, OSPFv2 exchanges Database Description packets to describe the content of the topological database.
* LSR - If a router notices that parts of its topological database are outdated, it will send a Link State Request to a neighbor for more updated versions of those components.
* LSU - Link State Update messages are responses to LSR messages. LSUs are sent in unicast.

## SPF Algorithm and Tree

Dijkstra

By calculating all routes to each network in the topology using the Dijkstra algorithm, OSPFv2 creates a map of the network called an SPF tree. The SPF tree is stored in a database on the router called a link state database (LSDB).

## OSPF Metric

* Best Route Determination - OSPF bases its metric calculation on the bandwidth of the links along the path to the destination.
* Cost - All bandwidth information recorded for the route is calculated using the OSPF formula (all considerations are summed), resulting in the cost value.

## Cost Calculation

![Cost Calculation](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Cost%20Calculation.png)

The default reference speed is 100 Mbps and can be adjusted using the auto-cost command.

## Wildcard Masks

Wildcard masks are used in some routing protocols, such as OSPF, as inverted subnet masks. For example, the subnet 255.255.255.0 inverts to a wildcard mask of 0.0.0.255.

## Router ID

* Router ID - When OSPFv2 is enabled on an interface, the router must determine if there is another OSPFv2 neighbor on the link. Router IDs are set manually and are used to uniquely identify each router.
* First Fallback - If no router ID is configured, the highest IP address of any router loopback interface is selected as the router ID.
* Second Fallback - If no loopback interface is configured, the highest IP address among its active interfaces is selected as the OSPFv2 router ID.

![Router ID Config](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Router%20ID%20Config.png)

## OSPFv2 Areas

OSPF uses a concept called areas. A single AS or full topology can be divided into smaller areas. Dividing the topology into areas reduces router resource consumption and protocol response time.
* Single-Area OSPF - For small to medium-sized networks that use a single area, the default OSPFv2 is Area 0. The maximum recommended area is 50 routers.
* Multi-Area OSPF - In larger networks that require more areas, Area 0 is the backbone area, and all routers outside that area are assigned other unique numbers (1, 2, 3, etc.).

![Area Illustration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Area%20Illistration.png)

## Area Advantages and Disadvantages

Advantages
* Smaller database (LSDB) for each area; saves memory.
* Smaller routing table for each area; saves resources.
* Less traffic on the network due to less exchange of routing information among routers.
* Reduced algorithm calculation; only within areas.
* In smaller areas, updates regarding changes in the topology are distributed faster.

Disadvantages
* CPU utilization is high due to the amount of SPF calculations.
* OSPFv2 requires all areas to be connected to the backbone.

## Consider the Real World Scenario

* Discuss the potential advantages of implementing multi-area OSPFv2 and designating Area O as the backbone area, considering the size and complexity of Southwest Airlines' network infrastructure.

## Summary

* OSPF (Open Shortest Path First) is a link-state routing protocol introduced as an alternative to RIP, with advanced features for scalability.
* OSPFv2 monitors network changes using Hello Intervals and Dead Intervals, ensuring timely updates and failover.
* OSPFv2 uses various packet types, such as LSA, LSDB, DBD, LSR, and LSU, to exchange routing information and build an SPF tree using Dijkstra's algorithm.
* The OSPF metric is based on link bandwidth, and the cost calculation determines the best route.
* Wildcard masks are used as inverted subnet masks in OSPFv2 configurations.
* Router IDs uniquely identify routers, and OSPFv2 selects IDs based on manual configuration, loopback interfaces, or active interfaces.
* OSPFv2 divides networks into areas to optimize resource consumption and response time.
* Smaller areas provide advantages like reduced database and routing table sizes, less network traffic, and faster updates, but may increase CPU utilization due to SPF calculations.