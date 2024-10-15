# VLANs

Virtual Local Area Network (VLAN) is a common concept and practice among network administrators. Nowadays, most networks implement VLANs in one way or another. VLAN is a Layer 2 feature that allows virtual network segmentation, meaning that physical networks can be divided into separate logical networks. Each logical network is a VLAN and represents a separate broadcast domain. The same rules that govern LANs also apply to VLANs.

## VLANs Operations

Multiple ports are configured on the switch and associated with a VLAN, creating a logical barrier between end devices connected to the switch. This enables network administrators to create several Virtual LANs on a single switch. VLANs are logical, not physical, divisions. Transferring data between VLANs requires a router or other Layer 3 device.

## Benefits of Using VLANs

* Improved Security - VLANs help separate and isolate sensitive user data and reduce the chance of spreading malicious data and unauthorized user access via network traffic.
* Enhanced Performance - VLANs reduce the size of broadcast domains, enhance performance, and minimize  unnecessary traffic on the network.
* Simplified Management - VLANs allow administrators to group end devices and users by departments (such as by job roles), rather than by physical location. This improves network policy flexibility and reduces network costs.

## VLAN ID

When traffic passes through a VLAN, it must be identified to keep it separate from traffic in other VLANs. A unique ID identifies a VLAN in the network. There is complete separation between virtual networks, whereby users on VLAN 1 O cannot access user data on VLAN 20. On Cisco devices, the valid ID range for VLANs is 1 to 1005. There is also an additional extended range of valid VLAN IDs from 1006 to 4094. The extended range of VLAN IDs from 1 006 to 4094 is primarily used in large networks, such as an ISP network.

## VLAN Types

* Default VLAN - VLANs 1 and 1002-1005 are reserved and added automatically during device installation. These VLANs cannot be removed or renamed.
* Data VLAN - VLANs 2-1001 are commonly used for data exchanges. Their main function is to tag data traffic with an identifier.
* Voice VLAN - This type of VLAN is designed for VoIP (Voice over IP) network traffic.
* Management VLAN - Interface VLAN 1 is a management VLAN used for SVI. Management VLANs enable remote connection and conduct basic network functions.
* Native VLAN - Native VLANs are designed to forward untagged traffic, such as DTP and CDP, among switches. By default, VLAN 1 is a native and management VLAN.

## Default VLAN Settings

```
show vlan brief
```
The command shows that the switch is already pre-configured with VLAN 1, and all ports are associated with it by default. Additional VLANs are available in the switch configuration. They are reserved and known as default VLANs.

![Default VLAN Settings](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Default%20VLAN%20Settings.png)

## Switchport Modes

The switch interface operates in one of two main modes: Access or Trunk.
* Access - Access ports only carry traffic on the VLAN to which they belong. Access mode should only be defined on ports connected to end devices, such as PCs. As a security-related best practice, it is highly recommended to enable Access mode for a port before assigning it to a VLAN.
* Trunk - Trunk ports carry traffic for different VLANs and devices. The port sets unique identifier tags on the frame, using either the 802.1 Q or ISL encapsulation protocols. This ensures that each frame is directed to its intended VLAN.

## VLAN Configuration

```
vlan <id>
name <word>
```
The example on the right shows VLAN 100 and 200 creation, whereby a valid ID is any number between 2 and 1001 (1, 1002-1005 are occupied). It is recommended to assign an appropriate name to the VLAN upon creation.

![VLAN Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/VLAN%20Configuration.png)

## Interface Assignments

```
switchport mode access
switchport access vlan <id>
```
The assignment of hosts (end devices, such as PCs) to different VLANs is done by matching the interconnected interface to the appropriate VLAN. Tip: Simultaneously assigning multiple ports to a VLAN can be done using the range command.


![Interface Assignments](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Interface%20Assignments.png)

## Verifying VLAN Configuration

By running the show vlan brief command, it is easy to spot the two new VLANs and the interfaces assigned to them. To display the interface mode, use show interfaces swi tchport.

![Verifying VLAN Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Verify%20VLAN%20Configuration.png)

## Voice VLAN Configuration

```
switchport voice vlan <id>
```
Voice VLANs enable easier management of VoIP over the network. The example on the right shows how a voice VLAN is set up on an interface.

Note: VoIP settings on the network are necessary, but they are not within the scope of this course.

![Voice VLAN Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Voice%20VLAN%20Configuration.png)

## Consider the Real World Scenario

* What are the different departments, or "neighborhoods," within EduTech Solutions that need to be separated using VLANs?
* How can VLANs be used to address the access requirements of different departments within EduTech Solutions?
* How does implementing VLANs in EduTech Solutions' network infrastructure improve network performance and why is it beneficial for the company?
* In what ways do VLANs simplify network management and support scalability and flexibility at EduTech Solutions?

## Knowledge Check

VLANs partition a physical network into smaller logical segments. Devices within a VLAN communicate seamlessly, mimicking a shared physical network.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* VLANs allow a single physical switch to be divided into smaller mini-switches.
* VLANs enable network administrators to create separate logical domains within a physical network.
* Communication between different VLANs in a LAN requires a router.
* VLANs help improve performance, security, and organization within a network.

# Trunk Protocols

Trunk mode is designed to transmit multiple VLAN traffic sessions to a remote device over the same physical connection, such as a switch or router. This is done by tagging frames with the source VLAN, ensuring that the trunk link forwards the VLAN frames to the same VLAN on another switch. This helps maintain the isolation of other devices. Trunk mode ensures that relevant information stays among devices within the same VLAN (such as switches). However, routing among VLANs still requires a router.

## Trunking Protocols

Encapsulating a VLAN tag is the responsibility of two main trunking protocols.
* Inter-Switch Link - ISL is a proprietary protocol developed by Cisco that only operates on Cisco equipment. The protocol adds VLAN information to ethernet frames.
* IEEE 802.1Q - 802.1 q or dot1 q is an industry standard developed by IEEE that allows trunk link creation between various vendor switches. Cisco uses this standard as its default trunk protocol. Unlike ISL, 802.1 q encapsulates the VLAN info in the frame.

## Trunk Configuration

The swi tchpo rt mode trunk command sets the interface to trunk mode and creates trunk links. To display the trunk's configuration, run the show interfaces trunk command.

Note: The swi tchport mode trunk command creates a static trunk link, without using the DTP protocol.

![Trunk Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Trunk%20Configuration.png)

## DTP

Dynamic Trunking Protocol (DTP) is a protocol developed by Cisco to automate the creation of trunk links, mainly to save time and prevent misconfiguration. DTP operates on Cisco switches by default and uses a special packet to "negotiate" the interconnected interfaces. DTP is also responsible for selecting the trunk protocol on both sides. DTP can be disabled on specific ports for security purposes (such as to prevent switch spoofing attacks).

## DTP Modes

The protocol includes two port modes for interface negotiation.
* Dynamic Auto - This mode, which is the default for every port, is passive and does not negotiate. Instead, it waits until an explicit request is received from the other side and then establishes the trunk link.
* Dynamic Desirable - This mode actively attempts to change the mode of the interconnected interface via DTP packets, to establish a trunk link. Once a directly interconnected port is set to trunk, dynamic auto, or dynamic desirable, a link is established.

## DTP Mode Configuration

```
switchport mode dynamic <mode>
```
The example on the right shows the configuration of DTP modes on the switches' interconnected interfaces.

Remember: Dynamic auto is the default mode.

To display the interface mode, use show interfaces switchport.

![DTP Mode Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/DTP%20Mode%20Configuration.png)

## Disabling DTP

```
switchport nonegotiate
```
Since using DTP can make the switch vulnerable to a VLAN attack, it is best to disable DTP on a port connected to an end device. Configuring the port in access mode is not enough, and nonegotiate is required. To display the interface mode, use show interfaces switchport.

![Disabling DTP](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Disabling%20DTP.png)

## Port Configuration Options

The following table lists the results of each mode combination on opposite ends of the connection.

![Port Configuration Options](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Port%20Configuration%20Options.png)

## Native VLAN

What is a Native VLAN?

Native VLANs process untagged frames when they reach trunk ports. Untagged frames are frames that do not have a source or destination VLAN. VLAN 1 is the default Native VLAN.

Why is Native VLAN Required?

Without Native VLANs, sending and receiving updates for protocols, such as CDP, VTP, DTP, and STP, among interconnected switches would not be possible, since trunk ports drop untagged frames.

## Important Native VLAN Points

Some essential points regarding Native VLANs: 
* Best Practice - A best practice regarding Native VLANs is to reassign them to non-default VLANs, such as VLAN 200, for security purposes. Doing so can mitigate double tagging attacks.
* Identical Native VLAN - The same Native VLAN must be used on both ends of the Trunk link. If not, untagged frames will not be delivered correctly and the switch's OS will continuously send warning messages to the user, in the form of: "¾CDP-4-NATIVE_ VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (200), with S2 GigabitEthernet0/1 (1 )."

## Native VLAN Configuration

```
switchport trunk native vlan <id>
```
The following example shows how to change the default native VLAN on two interconnected switches. To display the Native VLAN settings, use show interfaces trunk.

![Native VLAN Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Native%20VLAN%20Configuration.png)

## Consider the Real World Scenario

* How does the use of trunk mode in switchports enable efficient communication and collaboration between different departments within EduTech Solutions, ultimately enhancing the company's ability to provide innovative educational technology solutions?
* How does the Dynamic Trunking Protocol (DTP) simplify the setup of trunk links in EduTech Solutions' network, supporting seamless communication between VLANs while maintaining network security?

## Knowledge Check

Trunk ports are configured to carry traffic for multiple VLANs and they also tag frames with VLAN information. This tagging is necessary to differentiate and manage traffic from different VLANs as it traverses the network.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Switchport operates in two modes, access and trunk, and helps facilitate communication in and between VLANs.
* Trunk ports allow communications between different VLANs, whereas Access ports can only carry traffic for one VLAN.
* ISL and IEEE 802.1 Qare two trunking protocols used to encapsulate a VLAN tag.
* DTP is a protocol developed by Cisco that helps switches automatically figure out the best way to connect their interfaces and decide on which trunking protocol to use.
* A native VLAN is the default VLAN on a switch that carries untagged traffic.
* Native VLANs allow devices on different switches to communicate without the need for VLAN tagging, simplifying network configurations and enhancing compatibility.

# Inter-VLAN Routing

Although VLANs are logical segments, they still operate within the framework of a network, which means they are also broadcast domains. Switches, which operate at Layer 2, cannot move traffic across different VLANs or broadcast domains. Routing data among different VLANs requires a Layer 3 device, such as a router. Other network devices such as a multilayer network device, also known as a multilayer switch or Layer 3 switch, combine the functions of a router and a switch to support the routing of IP packets across VLANs. A Layer 3 switch (also known as a multilayer switch) can be used for routing among VLANs, which can also reduce the amount of network components needed to handle the traffic.

## Router-on-a-stick

The most common technique for inter-VLAN routing is called router-on-a-stick. This method is effective because it only requires a single physical connection between the switch and the router, avoiding the need for additional components and costs.

## Subinterface

* Multiple IP Addresses - Multiple IP addresses are possible because a router's single physical interface is segmented into multiple logical interfaces, called subinterfaces.
* Logical Interface - Each subinterface is configured with a unique IP address and subnet mask. Each subinterface represents a default gateway for a specific VLAN.

Simple rule: The number of VLANs dictates the number of subinterfaces.

![Subinterface Command](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Subinterface%20Command.png)

## The Switch Side

```
switchport mode trunk
```
On the switch side, set the local interface connected to the router to Trunk mode. This enables VLAN tagging towards the switch.

![The Switch Side](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/The%20Switch%20Side.png)

## Inter-VLAN Routing Configuration

On the router side:
1. Enter the physical interface and enable it.
2. Create a subinterface.
3. Configure interface encapsulation on 802.1 q and assign the appropriate VLAN ID.
4. Configure the VLAN's corresponding IP address and mask (default gateway).
5. Repeat this process for every VLAN.

![Inter-VLAN Routing Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Inter-VLAN%20Routing%20Configuration.png)

## Verify Configuration

* Use show ip interface brief to display the interface settings and mode.
* The show running-config command shows additional details, such as the interface and its VLAN ID.

![Verify Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Verify%20Configuration.png)

## Consider the Real World Scenario

* Which method of inter-VLAN routing should EduTech Solutions implement and why?
* Which hardware devices will be required to facilitate inter-VLAN communication?

## Knowledge Check

Layer 2 devices like switches operate within a single VLAN or broadcast domain, forwarding frames based on MAC addresses. To move traffic across VLANs, Layer 3 devices like routers are needed.

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

## Summary

* Routing data among different VLANs requires a Layer 3 device, such as a router or a multilayer network device.
* The most common technique for inter-VLAN routing is called router-on-a-stick because it only requires a single physical connection between the switch and the router.
* The router-on-a-stick interface is configured as a trunk port to facilitate inter-VLAN communication.
* The number of VLANs dictates the number of subinterfaces, created to differentiate between the VLANs on the router interface, which consist of multiple IP addresses and a logical interface.

# ACLs Overview

ACL (Access Control List) is a rule-based feature that allows network administrators and engineers to configure basic traffic filtering. ACL is a series of commands that, based on information in the packet header, determine whether to drop a packet or forward it.

## ACL Use

ACLs are used in:
* Computer networks (firewalls, switches, and routers)
* Computer file systems (servers and workstation)
* Web portals (Canvas, Amazon.com)
* Cloud configurations (Amazon Web Service VPC, Microsoft Azure VNET)

## Stateless vs Stateful

Firewalls are an example of a device that contain ACLs. Nowadays, most decent firewalls are stateful.
* Stateless firewalls look at source and destination with conditions that allow or block traffic.
* Stateful firewalls understand the details of a connection and allow the return traffic.

## ACL Advantages

Advantages of configuring an access control list on a device:
* Network Performance - Network performance can be improved by allowing only relevant services to communicate with devices across the network. For example, restricting the network to block video traffic can improve network performance.
* Securing the Network - In a network environment, users may be restricted from accessing sensitive services. ACLs provide a basic level of network security by allowing some hosts to access parts of the network, while preventing others from accessing the same parts.

## Additional ACL Capabilities

ACLs can also restrict the following:
* Routing protocol advertisement messages
* Packets from security protocols
* Packets from other protocols, such as ICMP

## Standard vs Extended

Standard ACLs and extended ACLs differ in the parameters each examines in the process.
* Standard ACLs - Standard ACLs only examine the source IP address when implementing restrictions. Cisco recommends to place this type of ACL as close to the destination device as possible.
* Extended ACLs - Extended ACLs filter packets according to the following parameters: Protocol type, source or destination IP address, and source or destination port. Cisco recommends to place this type of ACL as close to the source as possible.

## Traffic Direction

When configuring ACL traffic direction, inbound or outbound must be specified on an interface. This is done so that the router implements the proper restrictions when examining the source network and destination.
* Inbound ACL - Configures the ACL for inbound traffic. The router will examine incoming traffic to the interface.
* Outbound ACL - Configures the ACL for outbound traffic. The router will examine outgoing traffic from the interface.

## Wildcards

Wildcards are inverted subnet masks that can be used in statements in both extended and standard ACLs. 

For example, 255.255.255.0 

(binary equivalent = 11111111 .11111111.11111111 . 00000000) 

inverts to a wildcard mask of 0.0.0.255 

(binary equivalent = 00000000. 00000000. 00000000 .11111111 )

## ACL Order

The order of statements in an ACL is crucial. 
* Check Order - ACEs (Access Control Entries), which represent the order of statements in the ACL, are crucial and must be carefully planned. The router checks each packet's parameters against the ACEs to find a matching condition. When a condition is met, the ACL is applied and additional ACEs are ignored.
* Implicit Deny - At the end of every ACL, there is an invisible statement called implicit deny. When no match is found for a packet, the implicit deny is applied to the packet. 

Note: Each ACL must have at least one permit statement!

## Consider the Real World Scenario

* In what ways can access control lists (ACLs) enhance network security within EduTech Solutions' VLANs by controlling traffic flow and implementing granular policies?

## Summary

* ACLs are generally associated with logical access controls and allow network administrators and engineers to configure basic traffic filtering.
* Stateless ACLs consider each packet independently, filtering based on static criteria.
* Stateful ACLs provide more control and flexibility by maintaining information about connection states and making filtering decisions based on the context and history of the traffic.
* Implementing ACLs can help secure the network and lead to increased network performance.
* In addition to restricting users, networks, and devices, an ACL can also restrict protocols.
* When configuring ACL traffic direction, both inbound or outbound must be specified on the router interface.
* Wildcards are used in ACLs to filter a host, network, or range of addresses on a given network to either allow or decline access. 

# Standard ACL

Standard ACLs are placed as close to the destination as possible. Cisco set this rule because placing standard ACLs at the source of traffic will prevent communication with any network hosting interfaces to which the ACL applies. Standard ACLs only filter traffic according to the source IP address.

## Named vs Numbered

ACLs can be assigned unique names or numbers.
* Standard Named ACL - Standard named ACLs allow unique names to be assigned to ACLs.
* Standard Numbered ACL - Standard numbered ACLs allow unique numbers to be assigned to ACLs. The standard numbered ACL range includes 1-99 and 1300-1999.

## Standard Numbered ACLs

1. Beginning syntax to configure a numbered ACL
2. Decimal number from 1 to 99 or 1300 to 1999 (only for standard ACLs).
3. deny denies access if the conditions match, permit permits access if the conditions match, and remark adds a remark about entries.
4. IP of the network or host from which the packets were sent. You can specify any instead of using a 32-bit address.
5. 32-bit wildcard mask that will be applied on the source.

![Standard Numbered ACLs Breakdown](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/ACL%20Command%20Breakdown.png)

![Standard Numbered ACLs](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/ACL%20Command.png)

## Standard ACL Examples

Scenario #1: 
* A network administrator decided that new users on network 10.0.0.0/24 will not have access to the server network, but will be able to communicate with neighboring network 192.168.0.0/24. 

Scenario #2: 
* After malicious software was discovered on Host A, an administrator decided to temporarily block access from the Host to 10.0.0.0/24 until the threat was removed.

![Standard ACL Examples](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Standard%20ACL%20Example.png)

## Standard Numbered ACL Config Example

ACL configuration example based on scenario #1.
* Step 1 - Create a numbered ACL using the access-list command.
* Step 2 - Choose the interface to which the ACL will apply using the interface command.
* Step 3 - ip access-group 1 out command links ACL 1 to the GigabitEthernet 0/3 interface in the outbound direction.

![Standard Numbered ACL Config Example](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Standard%20Number%20ACL%20Config.png)

## Standard Named ACL Config Example

ACL configuration example based on scenario #2.
* Step 1 - Use the ip access-list standard command to create a named ACL.
* Step 2 - In ACL configuration mode, create deny and permit ACE statements.
* Step 3 - Apply the ACL on an interface using the ip access-group command and specify the traffic direction (in or out).

![Standard Named ACL Config Example](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Standard%20Named%20ACL%20Config.png)

## Verify ACL Settings

ACL rules can be verified in different ways, one of which is by searching the running-config file using an include filter. Run show running-config to display the interfaces to which each ACL is applied. The show access-list command can also be used.

![Verify ACL Settings](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Verify%20ACL%20Settings.png)

## Consider the Real World Scenario

* Discuss the importance of regularly reviewing and updating ACLs in EduTech Solutions' network to adapt to evolving security threats and changes in departmental access requirements.

## Summary

* Standard ACLs are placed as close to the destination as possible and only consider the source IP address.
* Named and numbered ACLs differ in how ACLs are identified and referenced within network devices by allowing unique names or numbers to be assigned to ACLs.

# Extended ACL

Extended ACLs filter packets based on the following attributes:
* Source and destination IP addresses
* Source and destination Layer 4 protocols (UDP and TCP)
* Protocol type or number. For example: IP, HTTPS, 80, etc.
* Extended ACLs use the following range of numbers: 100 to 199 and 2000 to 2699.

## Extended ACL Placement

Configure extended ACLs as close as possible to the source of the traffic being filtered. Doing so ensures that traffic will be denied and prevented from traversing the network infrastructure. It's important to understand that even if the ACL is not placed as close as possible to the source, the ACL will still operate as it should.

## Extended Numbered ACLs

1. Syntax used to configure a numbered ACL.
2. Decimal numbers. Extended ACLs use 100-199 and 2000-2699.
3. deny denies access if the conditions match, permit permits access if the conditions match, and remark adds a remark about entries.
4. The name of the protocol being used: IP, TCP, UDP, ICMP, etc.
5. The source and destination of the network traffic, which can be host or a network 32-bit address. The any option can be used and different combinations can also be used.
6. For logical port configuration, the following operators can be used for more control: lt (less than), gt (greater than), eq (equal to), neq (not equal to), and range (inclusive range).

![Extended Numbered ACLs Breakdown](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Extended%20Numbered%20ACL%20Breakdown.png)

![xtended Numbered ACLs](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Extended%20Numbered%20ACLs.png)

## Extended ACL Examples

Scenario #1:
* Due to new procedures and changes in the organizational structure, Hosts A and C are not allowed to communicate.

Scenario #2:
* The network administrator decided that the enterprise department on network 10.0.0.0/24 cannot access the FTP service on the FTP server due to the risk of exposing sensitive information. It can, however, receive services from the same server, such as DHCP.

![Extended ACL Examples](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Extended%20ACL%20Example.png)

## Extended Numbered ACL Config Example

ACL configuration examples based on scenario #1 .
* Step 1 - Create a numbered ACL using the access-list command.
* Step 2 - Choose the interface for which the ACL will apply using the interface command.
* Step 3 - ip access-group 1 in command links ACL 1 to the GigabitEthernet 0/1 interface in the inbound direction.

![Extended Numbered ACL Config Example](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Extended%20Numbered%20ACL%20Configuration.png)

## Extended Named ACL Config Example

ACL configuration examples based on scenario #2.
* Step 1 - Use the ip access-list standard command to create a named ACL.
* Step 2 - In ACL configuration mode, create deny and permit ACE statements.
* Step 3 - Apply the ACL on an interface using the ip access-group command and specify the traffic direction (in or out).

![Extended Named ACL Config Example](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Extended%20Named%20ACL%20Configuration.png)

## Verify ACL Settings

ACL rules can be verified in various ways, one of which is by searching the running-config file using an include filter. To view the interfaces where each ACL is applied, execute the show running-config command. The show access-list command can also be used.

![Verify ACL Settings](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Verify%20Extended%20ACL%20Settings.png)

## Consider the Real World Scenario

* What are some specific examples of ACL rules that can be applied to allow or deny specific types of traffic between VLANs within EduTech Solutions' network?
* How does the combination of VLANs and ACLs help protect sensitive educational data, critical systems, and network resources from unauthorized access or malicious activities?

## Summary

* Extended ACLs are placed as close to the source of the traffic as possible and allow filtering based on a combination of source and destination IP addresses, protocols, port numbers, and other parameters.