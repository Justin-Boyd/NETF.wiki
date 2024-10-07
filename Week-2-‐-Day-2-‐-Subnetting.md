# Number Systems

## Three Different Numbering Systems

Did you know that there are three numbering systems used to represent IP addresses? A numbering system is a set of symbols and rules used to represent numbers in a consistent and organized way. In order for cybersecurity specialists to decipher IP addresses, they must understand the three different numbering systems: decimal, binary and hexadecimal (hex).

## Number Systems

* Decimal - The most common numbering system consists of 10 numbers (0-9) and is called the decimal system. The system is based on the 10 fingers we use to count and is known as the base-10 numeral system.
* Binary - Binary is a numbering system that consists of only two numbers: 0 and 1. This system is used by computers, which communicate by transmitting negative (1) and positive (0) electrical currents. The system is known as the base-2 numeral system.
* Hexadecimal - Hex or hexadecimal is a numbering system that consists of 16 characters and is known as the base-16 numeral system. Hex uses the numbers 0-9, followed by the letters A-F. Hex is widely used as an alternative representation to binary, since it is a more human-oriented system.

## Decimal System Overview

The decimal system is a number system that uses the digits 0-9 to represent numbers in base 10. In the decimal system, each place value is a power of 10. What makes up the decimal number 1,024? The number 1,024 in the decimal system (Base 10) is made up of 1 of thousands, 0 of hundreds, 2 of tens, and 4 of ones. Every numbering system works in the same manner.

![Decimal System](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Decimal%20System%20Overview.png)

## Binary System Overview

The binary system is a number system that uses the digits 0 & 1 to represent numbers in base 2. In the binary system, each place value is a power of 2. What makes up the binary number 1011? The number 1011 in the binary system (Base 2) is made up of 1 of eights, 0 of fours, 1 of twos, and 1 of ones.

![Binary System](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Binary%20System%20Overview.png)

## Hexadecimal System Overview

The hexadecimal system is a number system that uses the digits 0-F to represent numbers in base 16. In the hexadecimal system, each place value is a power of 16. What makes up the hexadecimal number 12A5? The number 12A5 in the hexadecimal system (Base 16) is made up of 1 of four-thousand-ninety-six, 2 of two-hundred-fifty-six, 1 O of sixteens, and 5 of ones.

![Hexadecimal System](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Hexidecimal%20System%20Overview.png)

## Positional Notation

When learning about number systems, a good way to approach them is to consider numbers a result of their positions. Each number's value can be calculated as a result of a function. The function is the same regardless of the base being used, making it easier to perform base transitions. The function is: Number = sum ([digit] * (base] "' [position])

![Positional Conversion](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Positional%20Conversion.png)

## Binary to Decimal

After the positional notation method is used to map a number's value, the positional value of each digit can be found. The next step is conversion, summarizing each of the individual values to get the result. 
* Convert 11001010
![Binary to Decimal](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Binary%20to%20Decimal.png)

## Decimal to Binary

While the aim of conversion to decimal is to solve a formula, the aim of conversion from decimal is to find the missing variable. The operation can be summed up as find the X that will result in the closest number. For example, when converting the number 202 to binary, the first step is to find X, where 2^x is the closest to 202. Continuing this process, the number should be written down and the calculation should be repeated for the remainder.

![Decimal to Binary](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Deciaml%20to%20Binary.png)

## Calculation Tricks

For binary, there are some tricks that can make the calculation easier, instead of having to guess. One trick is to take the desired number and divide it by 2. If there is a remainder, record a 1. If there is no remainder, record a 0. Discard the remainder and continue. The binary representation will appear when the operations are done.

![Calculation Tricks](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Calculation%20Tricks.png)

## Binary and Hexadecimal Numbering Systems in Networking

* Binary
* * Pros
* * * Compact Representation: Uses only two digits (0 and 1 ), making it ideal for computer communication and storage as it directly translates to electrical signals.
* * * Efficient Processing: Simplifies digital logic operations, essential for computer processing.
* * * Error Detection: Facilitates error checking in communication systems due to its clear distinction between O and 1 .
* * Cons
* * * Lengthy Representation: Large binary numbers can become lengthy, making manual reading and understanding difficult for humans.
* * * Prone to Mistakes: Human errors in binary calculations are common due to its binary digit complexity.
* Hexadecimal
* * Pros
* * * Compact Notation: Represents large binary numbers in a shorter format, reducing the complexity and making it more human-friendly.
* * * Easy Conversion: Simplifies the process of converting between binary and hexadecimal, aiding programmers and network administrators.
* * * Memory Addresses: Conveniently used to represent memory addresses in computer systems, streamlining memory management.
* * Cons
* * * Not Suitable for Direct Hardware Representation: Although more human-oriented than binary, hexadecimal still requires translation into binary for direct hardware communication.
* * * Limited Usage for Human Interpretation: While easier than binary, hexadecimal is not as intuitive as the decimal system for everyday human comprehension.

## Knowledge Check

Convert 13 to binary.

<details><summary>Answer</summary>
  <pre>
  001101
  </pre>
</details>

## Binary to Hexadecimal

Because 16 is technically 2^4, conversion from base-2 to base-16 is rather easy. Each hexadecimal digit can be considered a representation of four binary digits. For example, 00101110 is 0010 + 1110, making it 2E in hexadecimal.

![Binary to Hexadecimal](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Binary%20to%20Hexidecimal.png)

Binary to Hex in Three Steps:
1. Divide the binary number into groups of four digits.
2. Convert each group to its equivalent hex value using the base comparison table.
3. Merge the results of each group.

![Binary to Hex](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Binary%20to%20Hex.png)

## Other Bases

Base-X:

There are other bases besides binary, decimal, and hexadecimal. Throughout history, other counting systems, such as base-6, base-8, and base-12 were developed. Old British measurements, such as dozen (12), gross (144), and feet (12 inches) are suspected to have been originated by a base-12 number system. Most of those bases are no longer in use today.

## Consider the Real World Scenario

Make a prediction: How does the use of binary, decimal, and hexadecimal play a role in the representation and configuration of addresses for devices connected to a network?

## Summary

* Decimal is a base-10 system using 10 digits (0-9), binary is a base-2 system using 2 digits (0 and 1 ), and hexadecimal is a base-16 system using 16 digits (0-9 and A-F).
* The choice of numbering system depends on the specific requirements of the networking and communication application.

# Subnetting Overview

## What Does Subnetting Mean?

Subnetting means subdividing a network to manage, design, and implement an effective IP addressing plan. When organizations add hundreds and even thousands of hosts to their network, subdividing the network facilitates faster packet delivery and adds filtration by minimizing local traffic. Subnetting reduces overall network traffic and improves performance.

## Broadcast Domain Issue

Large Broadcast Domains: Large networks containing many hosts pose a problem for broadcast domains because hosts can generate broadcast messages and affect network performance. A large amount of traffic generated by broadcast messages causes network operation to slow down. Each device must accept and process broadcast requests, even if the request is not intended for a particular device. The solution is to reduce the network size and create smaller broadcast domains by subnetting the network.

## Why Subnetting?

Subnetting improves network performance by reducing the overall volume of network traffic. In addition, it enables administrators to implement security policies and control network growth. Subnetting creates more manageable network congestion and simplifies network administration.

## Octet Boundary

An octet boundary is a subnet created by borrowing one or more of the host bits to be used as network bits. By extending the subnet mask with bits from the host portion, you can create additional subnets. The easiest method of network subnetting is to use the octets /8, /16, and /24. Additional 1 bits mean more networks. Additional O bits mean more hosts.

![Octet Boundary](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Octet%20Bounary.png)

## Consider the Real World Scenario

* Knowing what you now know about subnetting, why would a network administrator use subnetting at Agile Shield? 
* What are the benefits of subnetting the network at Agile Shield's new office?

## Knowledge Check

Are the IPs 192.168.2.3/24 and 192.61.123.1/24 in the same subnet?

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

## Summary

* Subnetting is the method of dividing a network, particularly a large network with hundreds or thousands of devices, into smaller subnetworks. This helps with efficient IP address management and faster packet delivery.
* Large networks with many devices can cause issues with broadcast domains as broadcast messages can lead to high network traffic, slowing down network performance.
* To address this issue, subnetting can be used to create smaller broadcast domains by reducing the network size.
* The octet boundary is important in subnetting because it determines how the network address is divided into subnets based on the number of bits used for the network portion and the host portion of the address.

# CIDR Notation

## Wasted Addresses

Since not all networks in an organization are compatible with 1Pv4 address classes (due to the number of hosts), using these classes in some cases may result in a waste of addresses, which are important commodities in any organization. EXAMPLE: an organization with a network of 400 hosts must use class 8, which means they will waste more than 60,000 addresses.

## Classless Inter-Domain Routing

To resolve the issue of wasted addresses, Classless Inter-Domain Routing (CIDR) was defined. CIDR allows an IP address to use any subnet mask, regardless of predefined classes. EXAMPLE: the IP address 10.1.1.1, which according to the class-based system should be in class A, can belong to class B or C, in accordance with the user's preference.

## Consider the Real World Scenario

* What are the benefits of using CIDR for Agile Shield's IP network structure?

## CIDR Addresses

![CIDR Addresses](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/CIDR%20Addresses.png)

## CIDR Subnetting

Take the subnet 10.1.1.0/24 as an example. This /24 subnet provides for 256 IPs comprised of a 1 network address, 254 host addresses, and 1 broadcast address. Creating two smaller subnetworks can be done by "borrowing" a bit from the host portion to the network portion. After subnetting, the two new subnets will be 10.1.1.0/25 and 10.1.1.128/25. Each new subnet will have 128 IPs comprised of 1 network address, 126 host addresses, and 1 broadcast address.

![CIDR Subnetting](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/CIDR%20Subnetting.png)

Determining the new subnet mask after borrowing bits is done by calculating the value of the octet. A prefix of /25 is the same as 255.255.255.128.

![CIDR Subnetting 2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/CIDR%20Subnetting%202.png)

A prefix of /26 is the same as 255.255.255.192. Since the first two bits of the octet are now used for the network portion, the value of that octet is 192 (128 + 64).

![CIDR Subnetting 3](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/CIDR%20Subnetting%203.png)

## Subnetting Classless Networks

This table depicts how subnets are created from borrowing bits from the fourth octet to create smaller subnets. For each borrowed bit in the fourth octet, the number of subnets is doubled, while the number of hosts per subnet is reduced per subnet. 1 = Network address bit (n) 0 = Host address bit (h)

![Subnetting Classless Networks](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Subnetting%20Classless%20Networks.png)

Classless networks also provide you with the flexibility to create larger subnets by borrowing bits to the left of the fourth octet. This table depicts how borrowing bits in the the third octet provides larger subnets when compared to borrowing bits in the fourth octet as in the previous slide. 1 = Network address bit (n) 0 = Host address bit (h)

![Subnetting Classless Networks 2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/Subnetting%20Classless%20Networks%202.png)

## Consider the Real World Scenario

* What would be the impact of creating too many subnets by borrowing too many host bits?
* If Agile Shield wanted to create eight subnetworks, how many host bits would have to be borrowed?

## Knowledge Check

The bits set to "1" in a subnet mask indicate the ___ part of an IP address.

A. host
B. network
C. broadcast
D. default gateway

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

## Sumnmary

* Using 1Pv4 address classes may result in wasted addresses in networks with a large number of hosts which can be an issue for organizations with limited addresses.
* CIDR was developed to address the issue of wasted IP addresses in class-based systems by allowing for any subnet mask to be used, regardless of the predefined class.

# Subnetting Case Studies

A network manager requests to extend the current network to an additional four subnetworks. The given IP address and subnet mask is 172.16.0.0/24.
* How would you add four more networks?
* What are the new network addresses?

A network manager requests to extend the current network by an additional five subnetworks.The given IP address and subnet mask is 192.168.0.0/24.
* How would you add five more networks?
* What are the new network addresses?

A network manager requests a 300-workstation expansion of the network. The workstations are to be installed in a single broadcast domain. The correct given address is 10.0.0.0. The aim of the expansion is to use as few resources as possible.
* How would you use the least number of resources possible?
* What is the new network address, network range, and broadcast address?

## Summary

* Subnetting is crucial for creating effective address schemes in a network topology.
* It involves borrowing bits from the subnet mask to create additional subnetworks. The process includes determining the number of bits to borrow based on the required number of subnetworks.
* New network addresses are calculated by combining the borrowed bits with the original network address.
* Subnetting has limitations in terms of the maximum number of subnetworks that can be created.
* Network configuration per user aims to expand the network with minimal resource usage. 
* The appropriate subnet mask is selected to accommodate the required number of host addresses. 
* The network range and broadcast address are determined based on the chosen subnet mask. 
* Subnetting optimizes network management by efficiently allocating IP addresses and facilitating network expansion.

# VLSM

## What is VLSM?

VLSM (variable-length subnet mask) is a method by which a network is subnetted and the subnets are then subnetted further. (When only using CIDR, they are not subnetted further.) The process can be repeated several times to divide the subnets into various sizes and to ensure that IP addresses are not wasted. Formulas are applied to calculate the number of hosts and subnets. Knowing your address requirements will help determine the range of host addresses.

## VLSM Subnetting

As an example, we willl start with the network address 10.0.0.0/8. This address is subnetted into two additional networks. The subnetting process (CIDR) created the networks 10.0.0.0/9 and 10.128.0.0/9. After creating the networks, each was subnetted (VLSM) to create additional networks, similar to using CIDR. VLSM is useful when CIDR provides too many unused addresses for one network.

![VLSM Subnetting](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week2/VLSM%20Subnetting.png)

## Consider the Real World Scenario

As the new Agile Shield office continues to grow, additional devices will have to be added to the network. Based on what you have learned so far, is there an advantage for further subnetting the network using VLSM?

## Knowledge Check

What is the purpose of VLSM in a network?

A. To increase the number of available IP addresses in a subnet.
B. To improve network performance by increasing broadcast traffic.
C. To allow for the creation of subnets with varying number of hosts.
D. To enable communication between different networks using different IP address classes.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* To further ensure that addresses are not wasted, VLSM divides subnets into smaller subnets.
* Smaller subnets are subnets with fewer hosts and can be assigned smaller subnet masks.

# Network Address Scheme Design

## Network Planning

A network needs to be well-designed. Addresses must not be assigned randomly! Planning a network requires examination of how the organization is structured and how the subnets will be structured. Planning addresses involves deciding how many hosts per subnet there will be, how large each subnet will be, and how host addresses will be assigned. Knowing your address requirements will help determine the range of host addresses.

## Planning Considerations

* Prevent Duplication - In an inter-network structure, each host must have a unique address. Planning and documentation prevent the creation of duplicate addresses.
* Access Control - If addresses are randomly assigned, servers that provide resources to internal and external hosts will be unable to control access efficiently and effectively.
* Monitor - Network traffic is examined for source IP addresses generated or received from packets. With proper planning, finding problematic devices should be a simple process.

## Assignable Address Devices

* Clients - Most networks use DHCP to dynamically assign addresses, eliminating the need for network staff to do so and preventing entry errors. When the address scheme changes, the DHCP server must be reconfigured.
* Servers - In most networks, servers must be made available to remote users. The servers are assigned private internal addresses and the forwarding device will perform additional translations to public addresses. Servers are typically configured with static addresses.
* Routers/Switches - Routers and switches are assigned IP addresses. Switches can be managed remotely via the cloud. Routers are assigned IP addresses because they operate in Layer 3. Routers are typically configured with static addresses.
* Gateway - A gateway is a packet-forwarding device and is typically a firewall or router. Each interface that serves as a gateway for hosts in the network must be assigned an IP address.

## Consider the Real World Scenario

As the Network Administrator for Agile Shield, you need to design the network infrastructure for their new office to accommodate a total of 400 current network devices, with a future growth expectation of an additional 100 devices.
* Design the subnets: Explain how you would divide the network address 10.0.0.0 into various subnets to accommodate the new office's network devices. 
* Determine the new subnet mask address: Calculate and write down the new subnet mask address for each new subnet to accommodate up to 500 devices across the network. 
* Illustrate the new address scheme: Create a diagram or provide a written description that illustrates the new address scheme for the various subnets. Show the range of IP addresses allocated to each subnet and explain how the host addresses will be assigned.

## Summary

* Network address scheme design is crucial for a well-designed network and prevents the random assignment of addresses. Planning a network involves considering the organization's structure and subnet structure.
* Address planning includes determining the number of hosts per subnet, subnet size, and host address assignment.
* Planning and documentation prevent duplicate address creation and ensure efficient access control.
* Monitoring network traffic and proper planning help identify problematic devices.
* Clients typically use DHCP for dynamic address assignment, reducing errors and manual configuration. 
* Servers have private internal addresses and may require additional translations for remote access. 
* Routers and switches are assigned IP addresses, with switches being remotely managed via the cloud. 
* Gateways, such as firewalls or routers, serve as packet-forwarding devices and require assigned IP addresses for each interface.