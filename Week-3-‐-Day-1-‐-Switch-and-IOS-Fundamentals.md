# Switch Overview

Switches serve a crucial purpose in a Local Area Network (LAN) by facilitating communication and connectivity among network devices. They interconnect computers, printers, servers, and other devices, enabling efficient data exchange and resource sharing. Switches play a vital role in managing network traffic by directing data packets to their intended destinations, improving network performance, and by enhancing overall efficiency.

## MAC Addresses and MAC Address Tables

When it comes to forwarding frames between network devices, switches employ a process that involves examining the media access control (MAC) addresses present in the headers of data packets. The command used to display the MAC address table is: 

```
show mac-address-table
```

![MAC Address Table](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/MAC%20Address%20Table.png)

* Dynamic refers to a frame with a source MAC that arrives at a switch and updates the table with the MAC address for that port. 
* Static indicates a manually configured MAC address on a switch.

## Duplex Operation

Duplex operation refers to a network device's ability, such as a switch or a network interface card, to simultaneously send and receive data.
* Half-Duplex - Half-duplex communication allows data to flow in one direction at a time. Like a walkie-talkie.
* Full-Duplex - Full-duplex means that data can be transmitted in both directions, on a signal carrier, at the same time. Like a telephone.

## Port Speed

Port speed refers to the data transfer rate supported by a switch port. Higher port speeds, such as Gigabit Ethernet ( 1 Gbps) or 10 Gigabit Ethernet (10 Gbps), result in faster data transmission, reducing the time required to send and receive information. Faster port speeds enhance network performance, enable efficient handling of large data volumes, and support bandwidth-intensive applications. The default is for the switch port to auto-configure its speed based on signaling between the port and the connected device.

## Auto-Negotiation

Auto-negotiation tells connected devices to announce their capabilities, and then, based on the settings of the interconnected device at the other end, chooses the optimal speed and duplex mode. If one of the devices is configured with a different mode, a duplex mismatch will occur.

## Functionality and Advantages of Switches

The advantages of switches include:
* Switches intelligently analyze the MAC addresses of incoming data packets.
* Unlike older networking devices like hubs, switches do not indiscriminately broadcast data to all connected devices.
* This analysis allows switches to determine the appropriate destination ports for data forwarding.
* Optimizing network efficiency.
* Mitigating Collisions.

Core functionality: Switches create a network fabric that enables direct communication between devices.

## Consider the Real World Scenario

* In what ways could auto-negotiation play a role in limiting connectivity issues at AirTech1?
* How can duplex operation benefit AirTech1 's network in terms of data transmission efficiency and reliability?

## Knowledge Check

Switches facilitate communication between devices within a local area network (LAN).

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

What is the primary purpose of switches in a LAN?

A. Interconnecting LANs.

B. Routing network traffic.

C. Managing network security.

D. Interconnecting devices within a LAN.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

## Summary

* The purpose of switches in a LAN is to facilitate communication and interconnecting devices within a network.
* Switches forward frames using MAC addresses and a MAC address table to determine the appropriate port for delivery.
* Broadcast frames are sent to all devices, while unicast frames are targeted to specific devices. Introducing switches has an impact on business continuity.
* It helps minimize disruptions, uninterrupted operations, and reduced productivity losses.

# Cisco IOS Command-Line Interface (CLI)

Every network device, such as a switch or router, has an operating system that tells it how to forward packets and execute network operations. An operating system for a device is known as a network operating system (NOS). An NOS does not operate in the same way as PC and server operating systems. An Internetwork Operating System (IOS) is a CLl-based system that users interface with using text-based Cisco commands. Most Cisco devices, regardless of their size or type, run the IOS.

## IOS or iOS?

* Internetwork Operating System (IOS)
* iPhone Operating System (iOS)

It is interesting to note that the rights to the 10S name only belonged to Cisco at first.

## IOS Interface Features

* Command Line - IOS uses a command line interface (CLI) to enable administrators and technicians to interact with the system via special Cisco commands.
* CLI - CLI is a means of interacting with programs by entering commands on a command line. Using a CLl-based system has many advantages, such as m1n1mum resource usage, faster ability to operate on the system, and others.
* Terminal Emulation - Many network devices are configured and managed using Terminal Emulation (TE) software, such as PuTTY. TE programs enable configuration of local devices using a serial cable or a remote management protocol, such as SSH.

## Cisco Packet Tracer

Cisco Packet Tracer is a network simulation tool developed by Cisco Systems. It is widely used for educational and training purposes to help individuals learn and practice networking concepts. Packet Tracer allows users to create a simulated network environment, design and configure different network devices, and observe how data packets move through the network.

## Access Methods

* Out-of-Band - This method uses a dedicated management console cable that must be physically connected to the device. Initial configuration is usually done using this method.
* In-Band - This method uses management protocols, such as SSH or Telnet, which access the device remotely over the network.

## Out-of-Band Management - H,ow Local Configuration Works

* Out-of-Band Management - Requires two main items:
* * PC with terminal software
* * Console cable
* Terminal - A network device is like a PC, but without a mouse, keyboard, or screen. A PC with a terminal provides a way to input commands and view output from the device.
* Console Cable - A console cable or management cable is like a bridge between the PC and the device. Almost every device has a designated console cable for this purpose. Older cables use an RS-232 connector; modern ones use USB.

## IOS Modes

* Permissions - IOS can operate in one of three work modes, each with different capabilities and permissions. For example, one mode may have a lower level of privileges compared with another mode.
* Modes - The division of modes is meant to separate the management levels and increase the efficiency of network device security and configuration.
* Structure - Cisco 10S modes have a hierarchical structure and are similar among switches and routers.
* User EXEC Mode - This mode has low-level capabilities but is useful for basic operations. It has a limited number of monitoring commands and does not allow device configuration changes.
* Privileged EXEC Mode - This mode has a large number of monitoring commands and device configuration viewing commands (show commands). It also enables file management operations, such as device configuration backups and IOS upgrades.
* Global Configuration Mode - Global configuration is the only mode that allows administrators to change device configuration. This mode is only accessible from the privileged EXEC mode.

## Commands For Navigating IOS Modes

Navigating the system and understanding the difference between the modes is very important when working in the system. The command used to move the user from user mode to privileged mode is:
```
enable
```
The command used to move the user from user mode to global configuration mode is:
```
configure terminal
```
The command used to the user one mode back is:
```
exit
```
![Commands](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Commands.png)

## IOS Error Messages

The command is correct but not complete:
```
Incomplete Command
```
Not enough characters were entered for the command to be recognized, or more than one command exists with the same name:
```
Ambiguous Command
```
The command was entered incorrectly (i.e., typo) or inserted in the wrong mode:
```
Invalid
```
![IOS Error Messages](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/IOS%20Error%20Messages.png)

## Hotkeys and Shortcuts

* TAB - Completes partial entry.
* CTRL + D - Erases the character at the cursor.
* CTRL + K - Erases all characters from the cursor to the end of the command link.
* ESC + D - Erases all characters from the cursor to the end of the word.
* CTRL + SHIFT + 6 - Break sequence used to abort DNS lookups, traceroutes, pints, etc.
* CTRL + W - Erases the word to the left of the cursor.
* CTRL + P - Recalls a command from the history buffer.
* CTRL + Z - Ends configuration mode and returns to privilege EXEC mode.

## Cisco Device Components

* RAM - Volatile memory that stores the system configuration (running-config) and tables (such as the MAC table).
* ROM - Non-volatile memory responsible for the power-on self-test (POST) process and bootstrap, which are the initial programs responsible for booting the IOS.
* Flash - Non-volatile memory that stores the operating system itself (IOS).
* NVRAM - Non-volatile memory that stores the startup config file.

## Consider the Real World Scenario

* Make a prediction: What type of network operating system (NOS) does AirTech 1 use for its switches and routers? Is it the Cisco IOS or a different NOS?
* Considering AirTech1's reliance on Cisco IOS modes for network device security and configuration, can you provide an example of how the differentiation between "User EXEC Mode" and "Privileged EXEC Mode" could enhance network management and security in a real-world aviation environment like AirTech1?

## Knowledge Check

What is the main advantage of using a CLl-based system such as the Cisco IOS?

A. It requires less memory usage than other types of interfaces.

B. It provides a graphical user interface that is easy to use.

C. It allows administrators to interact with the system using special Cisco commands.

D. It requires a dedicated management console cable for remote access.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* The IOS is an operating system for network devices, such as switches and routers. It is a CLl-based system and users interface with it using text-based Cisco commands.
* Most Cisco devices, regardless of their size or type, run the IOS.
* The IOS has three work modes: User EXEC mode, privileged EXEC mode, and global configuration mode.
* Navigating the system and understanding the difference between the modes is crucial when working in the system. 
* The IOS boot process consists of four steps: POST and bootstrap program load, locating and loading the IOS image, locating and applying the configuration file, and loading the switch/router configuration into RAM.

# Initial Device Configuration

## Device Name

Command:
```
hostname <device name>
```
What does this do?
* Allows administrators to assign unique hostnames to devices, facilitating easier identification and management in network environments.

![Device Name](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Device%20Name.png)

## Create User Account

Command:
```
username <user-name> password <password> 
```
What does this do?
* Allows administrators to set up individual user accounts with unique credentials, enhancing device security by ensuring only authorized access.

![Create User Account](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Create%20User%20Account.png)

## Secure Privileged Mode

Command:
```
enable password <password> 
```
What does this do?
* Cisco IOS enhances network infrastructure security by enabling password authentication for accessing the privileged EXEC mode. This feature requires an encrypted password, ensuring that only authorized users can modify critical device settings.

![Secure Privileged Mode](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Secure%20Privileged%20Mode.png)

## Security Message

Command:
```
banner motd #security-message# 
```
What does this do?
* Cisco IOS enables administrators to display a custom security message to users during the device login process, thereby increasing awareness about security policies and legal disclaimers each time a user logs into the system.

![Security Message](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Security%20Message.png)

## Encrypt Passwords

Command:
```
service password-encryption 
```
What does this do?
* The 'service password-encryption' command in Cisco IOS uses Cisco Type 7 encryption to secure plaintext passwords in the configuration file, reducing the risk of password compromise on Cisco devices.

![Encrypt Passwords](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Encrypt%20Passwords.png)

## Save Device Configuration

Command:
```
copy running-config startup-config 
```
What does this do?
* Copies the device configuration from the RAM to the NVRAM (non-volatile memory). If the configuration isn't saved to the NVRAM, all configurations that were performed will be lost if the device is rebooted or loses power.

![Save Device Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Save%20Device%20Configuration.png)

## Secure Console Access

Command:
```
line console O & login local 
```
What does this do?
* This command configures the console port on a Cisco device to require users to authenticate using the local username database.

![Secure Console Access](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Secure%20Console%20Access.png)

## Verify Configuration

Command:
```
show running-config or show run 
```
What does this do?
* Verify Configuration for the Cisco IOS CLI is a way to check if everything is set up correctly. It ensures that the commands entered work as expected. 

![Verify Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Verify%20Configuration.png)

## Consider the Real World Scenario

* What are the key steps involved in analyzing the configuration of a Cisco IOS device?
* How can Alex apply his knowledge of Cisco IOS commands to configure basic settings on a Cisco switch?
* What role do Cisco IOS commands play in effectively managing and configuring network devices?

## Knowledge Check

The Cisco CLI can be used for configuring, monitoring, and troubleshooting network devices.

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

What is the purpose of the "enable password" command in the Cisco CLI?

A. To reset the device to its factory default settings

B. To configure a password for securing remote access

C. To set a password for accessing the privileged EXEC mode

D. To display the current configuration without passwords

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* Cisco commands are essential for managing and securing Cisco devices. They enable administrators to view and analyze the device's configuration, configure local access for management, save and load configuration files, and enhance security through password encryption.
* "hostname": Sets the local network device name.
* "username" and "password": Creates a local user account on the device.
* "enable password": Enables password authentication when accessing the privileged EXEC mode.
* "banner motd": Displays a security message each time a user logs in to the system .
* "service password-encryption": Encrypts plaintext passwords stored in the Cisco device's configuration file, enhancing security by protecting sensitive information.
* "copy running-config startup-config": Saves the current running configuration of a Cisco device to non-volatile memory, specifically the startup configuration, ensuring that the desired settings are retained after device reboots.
* "line console 0": Configures the console port on a Cisco device for local management and configuration through a direct serial connection.
* "login local": Enables local authentication to access the device's CLI through the console port, requiring valid credentials for authentication.
* "show running-config": Displays the current running configuration of a Cisco device, providing a comprehensive view of its settings and parameters.

# Switch Port Security

## Risks in a Switched Environment

* MAC Spoofing - MAC spoofing occurs when attackers change their physical PC address to conceal their true identity and pose as someone else.
* * An attacker may spoof a MAC address with a legitimate MAC address to bypass an access control mechanism, such as port security.
* CAM Table Overflow - CAM (Content Addressable Memory) table overflow is an attack that targets a switch's MAC table. The aim is to flood the table with a large number of fake addresses. When the list of addresses exceeds the maximum size of the table, the switch initiates its fallback mode and begins to act as a hub. This means that every frame is forwarded to every host on the network.

## Port Security

The port security feature is used to restrict input to an interface by limiting access to a specific port. This port is in relation to selected MAC addresses of workstations. When secure MAC addresses are assigned to a port, the port does not forward packets with source addresses outside the defined group. By default, port security is not defined by switches and requires configuration.

## Violation Modes

Violation modes in Cisco switches are important for handling unauthorized access. The three violation modes are shown in the table. Administrators must choose the most suitable mode for their purposes to effectively enforce security policies and control network access.
* Protect
* * Logs access attempts in case of a violation.
* * * Ethernet frames with unauthorized source MAC addresses will be dropped. In this violation mode, the switch does not provide notification regarding the event.
* Restrict
* * Limits traffic without errors.
* * * Ethernet frames with unauthorized source MAC addresses will be dropped. The switch provides notification of security violations and keeps count of the number of violations.
* Shutdown
* * This is the default violation mode. It disables the port for high security but may disrupt the network.
* * * The port will be shut down and logged automatically. The port must then be manually reset to become operational again.

## Manual vs Sticky

Depending on the network's security requirements, there are two methods for associating MAC addresses to secure network ports:
* Manual - Requires static configuration of each permitted MAC address and its assignment to an interface. This is the most secure method, but it is very time-consuming and open to faulty configuration.
* Sticky - By default, MAC addresses are learned dynamically and stored temporarily in memory. For increased security, the port can be configured to be "sticky" which allows the dynamically learned MAC addresses to persist in memory providing a fast, scalable, and more secure method of operation.

## Max and Err-Disabled

Cisco switches use max and err-disabled features to secure the network:
* Maximum Allowed MAC Addresses: Limits the number of MAC addresses stored and triggers actions when exceeded. Although the default number of allowed MAC addresses in port security is one, the number can be changed within the range of 1 to 3072.
* Err-Disabled: The port may have been disabled automatically by the switch operating system due to a port security shutdown mode violation. To determine if err-disabled was turned off for a port, run the show interfaces [interface-id] status command.

![Max and Err-Disabled](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Max%20and%20Err-Disabled.png)

## Port Security Requirements

Access Mode: Responsible for traffic flow. Should only be defined on ports connected to endpoint devices, such as PCs. You can configure port security on interfaces that you configured as access ports with access mode. To secure ports, network admins should configure access modes for endpoint devices like PCs. Only authorized MAC addresses should be allowed, with a limit on the number that can be learned. If unauthorized access is detected, take action. Configure the aging time for dynamically learned MAC addresses and enable secure MAC address learning to prevent spoofing. This enhances security and controls access to network resources.

## Enable Port Security

Commands:
```
switchport mode access AND switchport port-security
```
How to enable:
* Enabling port security is done in interface configuration mode, which is set by using interface [interface-id]. 
* Set access mode with switchport mode access. For port security to operate correctly, the interface must be configured as an access port. 
* Enable port security on the interface with the command: switchport port-security.

![Enable Port Security](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Enable%20Port%20Security.png)

## Port Security Configuration

Command:
```
switchport port-security [configuration] [value]
```
How to Configure:
* Port security is configured by setting up each component individually with the same structure.
* Enter violation to define the type of violation rule to be applied to the port.
* Use the commands MAC address and maximum to define sticky learning of up to five addresses.

![Port Security Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Port%20Security%20Configuration.png)

## Port Security Show Commands

Command:
```
show port-security
```
Presents the authorized MAC addresses associated with the port.

Command:
```
show port-security interface [interface-id]
```
View a specific interface (provides more detailed information).

![Port Security Show Commands](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Port%20Security%20Show%20Commands.png)

## Consider the Real World Scenario

* In the scenario of AirTech1 experiencing intermittent connectivity issues, how can implementing port security in Cisco switches help mitigate the impact of such network disruptions? Provide specific examples or strategies.
* In the context of AirTech1's network, which method of securing ports - manual or sticky - would be more suitable considering the company's security needs and the potential impact on operational efficiency? Explain your choice and discuss the advantages and disadvantages of each method in the given scenario.

## Knowledge Check

Port security is a feature used to secure which component of a Cisco switch?

A. VLANs

B. MAC addresses

C. IP addresses

D. Routing Protocols

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Port security can only be configured on access ports.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

Which violation mode is the most restrictive and shuts down the port when an unauthorized access attempt is detected?

A. Protect

B. Restrict

C. Shutdown

D. Disabled

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which command is used to write the current port security configuration to the switch's startup configuration file?

A. Port Security Write

B. Save Port Security

C. Copy Running-Config Startup-Config

D. Memory Write

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* Port security in a Cisco switched environment is implemented to improve security and control of network resources.
* There are three different violation modes (protect, restrict, and shutdown) that handle unauthorized access attempts.
* Enable specific interfaces with port security using a command.
* Configuration commands are used to define and customize port security settings.
* The "show port-security" command is used to display current port security settings.
* To restrict access to switch ports, enforce authorized MAC addresses.
* Enhance network security by defining and enforcing port security policies.
* Monitor and manage port status to protect against unauthorized access attempts.

# Remote Access

Today, other than for initial configuration, most access to deployed switches is done remotely. Remote access enables administrators to manage and monitor their network devices from anywhere in the network. This is important because some switches may be located in physically inaccessible areas. Two common remote-access protocols used in switches today: SSH and Telnet.

## Advantages of Remote Management

What are the advantages of remote management and how does it differ from local management?

Remote Management:
* Allows administrators to access and manage network devices from anywhere.
* Provides flexibility and convenience for network management.

## Telnet vs SSH

Telnet and SSH are two remote-access protocols for CLI management.
* Telnet
* * Sends data in plaintext, rendering it vulnerable to unauthorized access.
* * Developed many years ago to enable users to manage devices from anywhere via a simple and minimal configuration.
* * Involves a potential security risk because usernames and passwords are sent in plaintext on TCP port 23.
* SSH
* * Encrypts data, providing a more secure and private connection.
* * Has authentication, data integrity, and port forwarding features, making it a better option for remote access, especially in confidential environments.
* * Operates on TCP port 22, and usernames and passwords are encrypted.

## SSH Encryption

Asymmetric cryptography relies on the RSA algorithm and is a popular encryption method used today. It involves the use of both public and private keys that are mathematically linked but different from each other. The public key is widely shared, while the private key is only given to designated individuals. This approach ensures the confidentiality of the CIA triad and prevents authentication rejection.

RSA encryption is a widely used asymmetric cryptographic algorithm that ensures secure data transmission. It works by generating a pair of keys, one public and one private, using the mathematical properties of prime numbers. The public key encrypts data, while the private key decrypts it. RSA is used in various protocols such as SSH and SSL/TLS. Its security is based on the difficulty of factoring large integers. This complexity grows exponentially, so even larger numbers are needed to maintain robust security measures. ECC (Elliptic-Curve Cryptography) produces smaller, faster, and more efficient cryptographic keys and is gaining popularity.

## Asymmetric Encryption

Asymmetric encryption is when two different keys are used to encrypt and decrypt messages. The keys are mathematically related in a way that messages encrypted with one key, typically the public key, cannot be decrypted by it. Decryption can only be done with the corresponding private key in the key pair. This method is considered more complex and slower than symmetric encryption, which uses one key for both encryption and decryption.

![Asymmetric Encryption](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week3/Asymmetric%20Encryption.png)

## Virtual Teletype

Virtual Teletype (VTY) is a CLI feature found in network devices that enables the creation of remote-access connections without requiring any hardware components. Switches generally have 16 lines numbered from O to 15, while routers have five VTY lines numbered from O to 4. With VTY lines, administrators can remotely manage the device's configuration and operations, providing flexibility and convenience in network management.

## Switched Virtual Interface (SVI)

A switched virtual interface (SVI) is a logical interface within the network device such as a switch that can be used for remote administrative access by protocols such as Telnet or Secure Shell (SSH). The SVI is typically configured with an IP address allowing administrators to manage the switch remotely. If no SVls exist, remote administration by using Telnet or SSH will not be possible. If the switch is functioning as a Layer 3 Switch, the SVI acts as the gateway for devices on that network, just as a router would.

## SSH Configuration

Before an SSH session can be established, several items need to be configured:
1. Change the default host name.
2. Create a user account.
3. Set the enable password.
4. Configure a domain name.
5. Set a security message.
6. Enable VTY lines and limit protocol access.
7. Enable Layer 3 connectivity.
8. Generate SSH keys.

## Consider the Real World Scenario

* How can the implementation of remote management protocols like Telnet or SSH help Alex and the IT team in efficiently troubleshooting and resolving the problem? Discuss the advantages and disadvantages of each protocol and recommend the most suitable option for AirTech1's network environment.
* AirTech1 wants to enhance the security of its network by implementing SSH for remote management. What specific steps should the IT team take to configure SSH for secure remote access to their switches?

## Knowledge Check

The SSH protocol encrypts data, providing a more secure and private connection compared to Telnet, which sends data in plaintext and is vulnerable to unauthorized access.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

What encryption method does SSH use to provide a more secure and private connection?

A. Asymmetric cryptography

B. Symmetric cryptography

C. Pre-Shared Key

D. MFA

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What is the purpose of the Switched Virtual Interface (SVI) in Layer 2 switches?

A. It facilitates direct communication between different VLANs.

B. It creates multiple broadcast domains for enhanced network security.

C. It establishes remote access connections for network administrators.

D. It enables network segmentation and inter-VLAN communication.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* Remote access allows administrators to manage network devices from anywhere, providing flexibility and convenience for network management.
* Telnet and SSH are two remote-access protocols; Telnet sends data in plaintext, while SSH encrypts data for better security.
* SSH uses asymmetric cryptography with public and private keys to ensure secure data transmission. 
* Virtual Teletype (VTY) allows the creation of remote-access connections without hardware components, enabling remote management of network devices.
* Switched Virtual Interface (SVI) in Layer 2 switches enables remote administration for administrators.
* In Layer 3 switches, the SVI acts as the gateway for devices on that network, just as the router would.
* SSH configuration requires changing the default hostname, creating user accounts, setting passwords, and enabling VTY lines and Layer 3 connectivity.