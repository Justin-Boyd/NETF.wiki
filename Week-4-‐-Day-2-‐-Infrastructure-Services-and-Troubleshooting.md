# DHCP Overview

## Dynamic Host Configuration Protocol (DHCP) Purpose

All devices on a network must have a unique IP address to communicate with each other. Network administrators are often responsible for assigning static IP addresses to network components, such as routers, servers, firewalls, etc. Assigning a static IP address for every endpoint in an organization can be time consuming. Many endpoints do not require a static IP address. DHCP automates IP address assignments, eliminating the need for manual allocation. Routers can serve as DHCP servers, improving efficiency in dynamic network environments.

## What is DHCP?

DHCP was designed to manage IP address allocation automatically on any network or device. It operates as a server with a range of IP addresses that it allocates dynamically to devices on the network. It also includes additional network information, such as the DNS server address, default gateway address, and more. DHCP is defined in RFC 2131.

## DHCP Characteristics

DHCP Protocol:
* OSI Model Layer - DHCP operates in the application layer of the OSI and TCP/IP models.
* Logical Ports - DHCP operates on UDP ports 67 (server) and 68 (client).
* Versions - DHCP supports both 1Pv4 (DHCPv4) and 1Pv6 (DHCPv6).

## DHCP Allocation Methods

The following methods offer flexible and efficient IP address management in networks.

DHCP Allocations:
* Dynamic Allocation - The DHCP server assigns an available IP address to the client from its address pool for a limited amount of time. 
This means that the client "leases" the address from the server for a period set by the administrator. At the end of the lease, the client requests an extension or a new address.
* Automatic Allocation - As in the dynamic allocation method, the client receives a randomly available IP address. But in this case, there is no time limit for the address. The client does not have to renew the lease for the address it was assigned.
* Reservation Address - The network administrator configures the DHCP server to allocate a specific IP address to a selected client device. The address is reserved for a specific device in advance based on its MAC address. This method is useful for devices such as network printers and others.

## DHCP Operation

DHCP uses dynamic, automatic, and reservation methods to allocate IP addresses. The DHCP process includes four basic steps, also known as DORA:
* Discover
* Offer
* Request
* Acknowledgment

The DORA sequence ensures a dynamic and automated allocation process.

## DHCP Process

The client device typically starts the process by contacting the server. The information passing between the client and server is encapsulated in dedicated DHCP packets. The DHCP server allocates the IP address and other information according to the chosen allocation method (dynamic, automatic, etc.). This process makes it easy for devices to connect to the network.
1. DHCP Discover - A client device that requires an IP address sends a discover message in broadcast to search for a DHCP server on the network.
2. DHCP Offer - After the server receives the discover message, it reserves an available IP address and offers it to the client along with the lease details.
3. DHCP Request - The client responds to the offer with a request to accept the offer or decline it.
4. DHCP Acknowledgement - After receiving the request message, the server sends the DHCPACK containing all necessary configuration information.

## DHCP Lease Renewal Process

Messages can be sent in unicast or broadcast.
* Step 1: DHCP Request - Before a lease expires, the client sends a DHCPREQUEST message directly to the DHCPv4 server that originally offered the I Pv4 address.
* Step 2: DHCP Acknowledgment - Upon receiving the DHCPREQUEST message, the server verifies it and, if possible, extends the lease information by returning a DHCPACK.

## Router vs Server

Router
* Used in small and medium-sized businesses.
* Easy to manage.
* Requires knowledge of Cisco 10S and the relevant configuration.
* Relatively low cost as no device is required other than the existing router.

Server
* Used in larger networks and enterprises.
* Easy to manage.
* Requires general knowledge of servers, especially DHCP servers.
* Relatively expensive, especially if the organization needs to buy a dedicated server to act as the DHCP server.

## DHCPv6

Unlike IPv4, IPv6 uses multiple types of addresses from different hosts. DHCPv6 was developed due to the usage of various address formats and prefixes instead of subnet masks in networks. DHCPv6 also supports more allocation methods than DHCPv4. DHCPv6 is defined in RFC 2460.

EXAMPLE: an IPv6 host can automatically generate an IP address internally using stateless address auto-configuration (SLAAC) or the EUl-64 process for link-local addresses.

## DHCPv6 Allocation Methods

* SLAAC - The device can obtain an 1Pv6 global address without the services of a DHCP server. The device uses ICMPv6 for advertisement messages to provide addressing and other configuration information that would normally be provided by a DHCP server.
* Stateless DHCPv6 - Tells the client to use the information in the router advertisement (RA) message for addressing, while additional configuration parameters are available from a DHCPv6 server. The client then communicates with a stateless DHCPv6 server to obtain additional information not provided in the RA message, such as a DNS server address.
* Stateful DHCPv6 - Like DHCPv4, addressing information and configuration need to be obtained from a DHCPv6 server.

## Consider the Real World Scenario

* Would the use of either static or dynamic addressing methods mitigate the type of cyber attack experienced by CloudFlare?
* Are there any other mitigation strategies that could be implemented to avoid this type of Distributed Denial of Service (DDoS) NTP reflection attack?

## Knowledge Check

SLAAC stands for:

A. Stateful Address Autoconfiguration

B. Stateless Address Autoconfiguration

C. Stateful DHCPv6

D. Stateless DHCPv6

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which message in the DHCP process confirms the lease request?

A. DHCP Discover

B. DHCP Offer

C. DHCP Request

D. DHCP Acknowledgment

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

What protocol does DHCP use, and what are its logical ports?

A. Uses TCP, on ports 67 (server) and 68 (client)

B. Uses UDP, on ports 67 (server) and 68 (client)

C. Uses UDP, on ports 80 (server) and 81 (client)

D. Uses TCP, on ports 80 (server) and 81 (client)

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

## Summary

* DHCP (Dynamic Host Configuration Protocol) automates IP address assignments on networks, eliminating manual allocation effort.
* It operates as a server with a range of IP addresses allocated dynamically to devices, alongside additional network information.
* DHCP operates in the application layer of the OSI and TCP/IP models using UDP ports 67 (server) and 68 (client).
* It supports both 1Pv4 and 1Pv6, offering dynamic allocation (leased addresses), automatic allocation (no time limit), and reservation allocation (MAC-based).
* The DHCP process involves Discover (client searches for server), Offer (server provides IP and lease details), Request (client accepts offer), and Acknowledgment (server confirms IP assignment).
* DHCP lease renewal process includes Request (before lease expires) and Acknowledgment (server extends lease).
* In smaller setups, routers handle DHCP, while servers are used in larger networks, requiring general server knowledge.
* DHCPv6 was developed due to 1Pv6's varied addressing formats, offering SLAAC (without DHCP), stateless DHCPv6 (additional info), and stateful DHCPv6 (addressing and config from server).
* Stateless DHCPv6 uses router advertisement (RA) for addressing, while stateful DHCPv6 mirrors DHCPv4 with server-based addressing and config retrieval.

# NAT Overview

Network address translation (NAT) is an essential network service that converts a private address to a public address and vice versa. NAT is usually enabled on a firewall or router device at the edge of the local network and the beginning of the outside network. Access to the internet from any home-based, corporate, or local network is only possible through NAT. NAT is defined in RFC 2663.

## Why Use NAT?

Although 1Pv4 is required for a device to communicate properly, the number of available addresses is being depleted rapidly, and, at this rate, a worldwide address shortage is imminent. To save addresses and slow the depletion, private addresses were separated from public addresses. Private addresses uniquely identify devices within a network, such as a computer connected to an internal server. Private IP addresses are defined in RFC 1918. Public addresses identify groups of computers outside of a local network.

## Private IP Space

According to RFC 1918, three address spaces are reserved for devices in a private network (LAN). Their usage is unlimited and they can be freely implemented.
* 10.0.0.0-10.255.255.255/8 - 255.0.0.0
* 172.16.0.0-172.31.255.255/12 - 255.240.0.0
* 192.168.0.0-192.168.255.255/16 - 255.255.0.0

## NAT Operation

The NAT process is transparent to users and any evidence of its operation is stored in a special table in the NAT-enabled device. This helps hide the internal network from the internet and adds an extra layer of security. NAT operates in one of three methods:
* Static 
* Dynamic 
* Port Address Translation (PAT)

Each method uses a specific address terminology to describe its operation. Theoretically, the maximum number of private addresses that can be translated into one public address is 65,536.

## NAT Advantages and Disadvantages

Advantages:
* Prevents 1Pv4 address depletion (PAT) by allowing multiple devices to share a single public IP.
* Flexible network design and address scheme by allowing users to renumber internal IP addresses.
* Provides an additional layer of security by hiding internal IP addresses and provides internet connectivity to devices on private networks.

Disadvantages:
* Accessing internal resources requires special configuration and makes troubleshooting more challenging.
* Reduces network performance and resource availability. Difficult to troubleshoot issues remotely.
* NAT interferes with integrity checks because it modifies values in the headers.

## NAT Address Terminology

* Inside Local - The source IP address of the local device in the private network. For example: 10.0.0.5/24.
* Outside Local - The IP address of the destination device as viewed from the inside local device (the destination LAN). For example: A remote web server.
* Inside Global - The public IP address used by the inside local device for identification and access to the internet. For example: The IP address on an interface facing a WAN.
* Outside Global - The IP address of the destination device as viewed from the outside network (the NAT-enabled router). For example: A remote web server.

## NAT Operation Steps

* Step 1 - A host on the local network sends a request to an external destination (outside local), such as a web server.
* Step 2 - The NAT-enabled device receives the request and changes the local device source address (inside local) to the public IP configured on the WAN interface (inside global).
* Step 3 - The mapped address pair is saved in the device's NAT table and forwarded to the external destination IP (outside global) on the internet.
* Step 4 - The web server receives the request and replies with a public source IP.
* Step 5 - The NAT-enabled device receives the reply from the web server and converts the public destination address to the original private address (based on the NAT table). The local host then receives the server's reply.

## NAT Methods: Static NAT

This is a permanent mapping of a single private IP to a specific single public address. This method is not meant to conserve 1Pv4 addresses, but to allow access to internal resources from an outside network.

![Static NAT](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/NAT%20Methods%20-%20Static%20NAT.png)

## NAT Methods: Dynamic NAT

This method is not meant to conserve addresses. Multiple IP addresses are mapped dynamically by the router to a pool of public addresses. The conversion is done on a first-come, first-serve basis.

![Dynamic NAT](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/NAT%20Methods%20-%20Dynamic%20NAT.png)

## NAT Methods: NAT Overload

NAT overload or port address translation (PAT) is the most common method and is used to conserve addresses. In this method, multiple private IP addresses are converted into a single public address. To distinguish the traffic from different devices, the source port number is also used for the inside global address.

![NAT Overload](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/NAT%20Methods%20-%20NAT%20Overload.png)

## Network Address Translation vs. Port Address Translation

Network Address Translation (NAT)
* Private IP addresses are translated into the public IP address.
* NAT can be considered PAT's superset.
* Uses the 1Pv4 address.
* Has three types: Static, dynamic, and overload (PAT).

Port Address Translation (PAT)
* Private IP addresses are translated into the public IP address via port numbers.
* PAT can be considered a dynamic NAT.
* Uses an 1Pv4 address with a port number.
* Has one type: Overload.

## What Is NAT64?

Network address translation 1Pv6 to 1Pv4 (NAT64) technology facilitates communication between 1Pv6-only and 1Pv4-only hosts and networks. The solution allows enterprises and ISPs to accelerate I Pv6 adoption while simultaneously handling 1Pv4 address depletion.

## Knowledge Check

Which NAT method involves a permanent one-to-one mapping of a private IP address to a public IP address?

A. Static NAT

B. Dynamic NAT

C. NAT Overload (PAT)

D. NAT64

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What does the term "Inside Local" refer to in NAT?

A. Public IP address of the local device

B. Private IP address of the local device

C. Public IP address of the destination device

D. Private IP address of the destination device

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

NAT64 is a technique for translating 1Pv6 addresses to 1Pv4 addresses.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

What is the primary purpose of Network Address Translation (NAT) in computer networking?

A. Encrypting network traffic for enhanced security

B. Facilitating communication between networks

C. Load balancing network traffic

D. A method of translating private IP addresses to public IP address

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

What are the disadvantages of NAT? (Select all that apply.)

A. Limited peer-to-peer connectivity

B. Potential issues with certain applications

C. Increased administrative overhead

D. Complexity for remote access

<details><summary>Answer</summary>
  <pre>
  All
  </pre>
</details>

## Summary

* NAT is a technique used to translate IP addresses between different networks.
* Private IP Space refers to the reserved IP address ranges used for private networks.
* NAT is transparent to users, storing any evidence of its operation in a special table.
* NAT operates in Static, Dynamic and Port Address Translation (PAT) methods.
* NAT has certain advantages, such as flexibility and additional security, but it also has some disadvantages, such as requiring special configurations and difficult troubleshooting.
* Some of the terminology used in NAT includes inside local, inside global, outside local, and outside global addresses.
* The NAT operation involves local hosts sending requests to external destinations, the NAT device changing local device source addresses to public IPs, saving the address pairs in the NAT table, forwarding the requests to external destinations, and converting public destination addresses back to original private addresses for the local host to receive replies.
* One-to-One NAT provides a unique public IP address for each internal IP address.
* Many-to-Many NAT provides a range of public IP addresses that can be used for translation with multiple internal IP addresses.
* Many-to-One NAT allows multiple internal IP addresses to share a single public IP address.
* NAT64 is a technique used for translating 1Pv4 addresses to 1Pv6 addresses.

# Troubleshooting Methods

Issues can and will arise, even in networks that were designed using the most advanced technologies. This lesson covers the ways network issues can be resolved and the tools that can help resolve them quickly and efficiently. An important aspect of network troubleshooting, also described in this lesson, is the usage of discovery protocols.

## Troubleshooting

* Documentation - Quick and efficient troubleshooting is based, in part, on continuous and detailed network-related documentation.
* What Does Documentation Include? - Network documentation includes the following: Physical and logical topological diagrams, network and end device backup configuration files, IP and MAC addressing schemes, and network performance baselines.

## Troubleshooting Steps

1. Gather Information - The first and most important step is gathering information and symptoms from network devices, end systems, and users.
2. Isolate the Problem - Based on the symptoms, eliminate variables until a single problem or a set of related problems is identified as the cause.
3. Implement a Solution - Consider the severity of the problem and the impact of the solution. Then, begin planning, testing, and documenting possible solutions.
4. Problem Solved? - If the problem was not solved, repeat steps two and three again and deepen the research.
5. Documentation - Document every step you took in the process for future reference.

## Gathering Information

1. Question end users
2. Protocol Analyzers (Wireshark, etc.)
3. Physical troubleshooting tools ( cable tester, others)
4. Network Management software
5. CMD network commands
6. show and debug commands
7. IP SLA: Monitors network performance in real-time
8. Neighbor Discovery Protocols

## OSI Troubleshooting Methods

* Bottom-Up - The starting point is at the bottom of the OSI model: The physical layer. The examination starts from the network's infrastructure, such as cables and NICs.
* Top-Down - The starting point is at the top of the OSl model: The application layer. The examination starts from the application itself.
* Divide and Conquer - The starting point is not predefined as in the other methods. A particular layer is selected and examined; if the layer functions, then the layer above it is examined. If the layer is faulty, then the layer below it should be examined.

## Software Tools

Network management software (NMS) provide excellent tools for troubleshooting. NMS continuously monitors network activity and establishes a clear basline for reference purposes. This enables network administrators to promptly identify issues, and, in some cases, to predict the occurence of such issues.

## Top IOS show Commands

* show interfaces - Outputs a large volume of information, including interface errors, bandwidth utilization, and interface spped.
* show ip route - Verifies network reachability. It will indicate if routing protocols are operating as they should be.
* show ip interface brief - Only presents information about interfaces associated with the IP protocol. The command outputs a detailed summary of interface statuses and IP addresses.
* show running-config - Displays the complete device configuration that is being used at the time.
* show startup-config - Displays the complete device configuration that is being used when it loads.

## Extended Ping & Traceroute Commands

* Extended Ping: Extended ping is used to perform advanced checks of network connectivity. It is also able to change the source IP on the packet leaving the router.
* Traceroute: The traceroute command traces the path (hops) that data packets take from the source device to a destination device, and shows where routing failures occur along the way.

![Extended Ping & Traceroute Commands](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Extended%20Ping%20%26%20Traceroute%20Commands.png)

## Consider the Real World Scenario

* Based on the troubleshooting methods you've learned (Bottom-Up, Top-Down, Divide & Conquer), which approach do you think would have been most effective in identifying and mitigating the NTP amplification attack on CloudFlare's network?
* In the context of the Cloud Flare DDoS attack, describe how network management software (NMS) could have played a crucial role in the troubleshooting process.

## Knowledge Check

Traceroute is a command used to:

A. Map the network path between devices

B. Determine the IP address of a device

C. Check the availability of a specific port

D. Perform a DNS lookup

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Extended ping can be used to specify the source IP address, size, and timing of ICMP echo requests.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* The troubleshooting process is used to diagnose and resolve basic network issues effectively.
* Troubleshooting is used to analyze complex network problems and apply appropriate troubleshooting techniques to resolve them efficiently.
* Open Systems Interconnection (OSI) Troubleshooting Methods is a framework that helps troubleshoot network problems by understanding the different layers of the OSI model and how protocols work together.
* Top IOS show commands are a set of useful show commands in Cisco IOS for troubleshooting network issues.
* Extended ping is a command that allows you to send ICMP echo requests to a target device with extended options.
* Traceroute is command used to test network connectivity by map the network path and measure the transit times between devices.

# Log Events & Syslog Server

Syslog is a standard for logging messages. Each device records actions and events that occur, similar to a diary. Among other tasks, network administrators need to monitor the network to ensure smooth, errorless functionality. Monitoring the network improves troubleshooting capabilities and helps identify issues such as device health and network load. The syslog protocol is documented in RFC 5424.

## System Log Events

System notification logging increases a network administrator's awareness of hardware or software malfunctions, service status, and security accountability. In some cases, logs can be used to predict component failures. Log analysis can help administrators troubleshoot the system and can be useful to information security experts when investigating security breaches. Syslog messages can be stored locally on the device or on a syslog server in the network.

## Device Logs

Log storage takes up space and can degrade system performance.
* Log message count is limited due to buffer size.
* Collecting logs from separate devices can take a long time.
* RAM is erased upon device power off.

## Syslog Storage Methods

* Logging Buffer - A logging buffer is a predetermined storage space allocated on RAM for syslog messages.
* Console Line - Console line is a method of viewing messages locally via the console window.
* Terminal Line - Terminal line is a method of viewing messages via a CLI program (such as Putty).
* Syslog Server - If a syslog server is configured on the device, the device will send all syslog messages to the server over the UDP 514 port.

## Syslog Server

A syslog server is a computer that runs syslog software. The syslog software concentrates logs from all devices (PC, router, etc.) on the network into one centralized location, which makes management and log backup easier. It also offers a convenient user interface. This way of working is more efficient than storing logs in RAM. Many free and enterprise versions of syslog exist, such as the Kiwi Syslog Viewer.

## Severity & Facility

Syslog messages include several pieces of information, the most important being:
Message Severity - The urgency of the log message is represented by its severity level, which is a number value from Oto 7. Level O indicates emergencies, and 7 indicates system debugging. The values also represent critical malfunctions and system warnings.
Message Facility - The facility parameter indicates the source that generated the message, which, for example, can be a network card or routing protocol. The facility can be a hardware component, protocol, or system service.

## Syslog Message Severity Levels

The table lists syslog severity levels with their number values. The lower the number, the higher the severity.

![Syslog Message Severity Levels](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Syslog%20Message%20Security%20Levels.png)

## Log Message Format

![Log Message Format](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Log%20Message%20Format.png)

1. Timestamp: Records the time and date of the log (this service is disabled by default and should be enabled so the system has the correct time info).
2. Facility: The category of the source that created the log message. In the example above, link represents the state of the router's hardware ports.
3. Severity: The severity level number indicates the message type.
4. Mnemonic: A device-specific code that identifies the log message.
5. Text Description: The log/event description and other details.

Enable Gig 0/1 Log

![Log Message Format](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Log%20Message%20Format%202.png)

## Syslog Configuration Commands

Typical configuration commands used to set up syslog on a Cisco device:
* Logging host - Sets the destination syslog server
* Logging trap - Determines what log severity levels to send to the server
* Service timestamps log datetime msec - Attaches time information to the alerts
* Logging console - Shows system messages on the screen of the console connection (enabled by default)
* Terminal monitor - Shows system messages on the screen of a remote connection (Telnet, SSH)
* Logging buffered - Saves system messages to the RAM (enabled by default)

## Syslog Config Example

```
logging host
```
Sets the destination IP of the syslog server; all logs are sent to the server. logging trap: Sends all severity log levels to the server 
(level 7 and above). The remaining commands in the example on the right are used to add time records.

![Syslog Config Example](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Syslog%20Config%20Example.png)

## Consider the Real World Scenario

* How could the use of syslog monitoring and analysis have helped in detecting and mitigating the Cloudflare DDoS attack in 2014?

## Knowledge Check

Which Cisco command is used to set the severity level for logging messages?

A. logging trap

B. logging host

C. logging level

D. logging severity

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What is the purpose of the syslog message severity levels?

A. To specify the type of log storage method

B. To categorize the severity of log messages

C. To set the syslog server address

D. To configure the log message format

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Syslog messages can be stored locally on a Cisco device or sent to a remote syslog server.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Syslog is a logging standard where devices record events like a diary, aiding network administrators in monitoring and troubleshooting for improved functionality and issue detection.
* System logs provide valuable insights for network administrators by tracking hardware/software issues, service status, security, and aiding in predictive maintenance and security investigations. 
* Device logs consume space, impact performance, have message limits, slow collection, and RAM clears on power-off. 
* A syslog server collects and centralizes logs from network devices for easier management and backup, providing an efficient alternative to storing logs in RAM, with options like the Kiwi Syslog Viewer available.
* Syslog messages contain crucial data such as message severity (urgency level from Oto 7) and message facility (source of the message).
* Syslog has severity levels with increasing severity as numbers decrease.
* The log message format includes timestamp, facility, severity, mnemonic, and text description for effective logging.
* These commands configure Syslog on Cisco devices, including setting the server destination, defining log severity levels, adding timestamps, displaying messages on console/terminal, and saving messages to RAM.

# Network Time Protocol (NTP)

Network Time Protocol (NTP) is responsible for the synchronization of the time and date across all devices on the network. NTP is a simple client-server protocol and is implemented in networks everywhere. It is very easy to set up and even has an authentication mechanism for security. NTP operates on UDP port 123 and is defined in RFC 1305.

## Time Configuration

Date and time for network devices can be set in one of two ways:
* Manual Configuration - This method requires users to manually set the time and date on each device on the network. It is not recommended to work this way for various reasons, among which is the lack of scalability for large networks. (Setting the clock on every device will waste valuable time.)
* Automatic Configuration - This method requires an available and configured NTP server. Only the server's IP address needs to be set on network devices. This ensures that all devices on the network will be automatically set to the most accurate time and date. Cisco routers can be configured to act as NTP servers.

## NTP Operation

* NTP Usage - Cisco routers and switches (and many other devices around the world) use NTP to determine the date and time, although routers and switches can also act as NTP servers.
* Stratum Model - Stratum levels define the distance from high-precision reference clocks, which begin with stratum 0, to devices connected hierarchically. Servers linked to the reference clock are stratum 1, devices that receive the time from the servers are stratum 2, and so on. To avoid delays, a maximum of 15 levels are allowed.
* Services - Accurate time settings are crucial for many protocols and device functions. For example, DHCP leases and syslog events are time-sensitive services. Timestamps are extremely important for troubleshooting, management, and network security.

## Manual Time and Date Setting

```
clock set <hh:mm:ss> <day> <month-name> <year>
```
Setting the clock manually has two drawbacks:
* A device can become out of sync if it is shut down.
* Setting every device clock can waste valuable time.

![Manual Time and Date Setting](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/Manual%20Tame%20and%20Date%20Setting.png)

## NTP Configuration

To make R1 set the clock with an external NTP server, use the ntp server command together with the server's IP.
```
show clock or show ntp status 
```
Verifies the device time information.
```
log timestamp
```
Logs device messages and events with a time and date. Run this command once the device clock is tuned correctly.

![NTP Configuration](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/NTP%20Configuration.png)

## NTP Master

```
ntp master <1-15>
```
A network device, such as a router or a switch, can act as an NTP server. When the device is configured as the NTP master, it provides time synchronization to other devices (clients) in the network. The stratum value of < 1-15> is optional. It indicates the distance from a reference clock (stratum 1 being the most accurate). If the stratum parameter is not specified, the device will default to stratum 8.

![NTP Master](https://github.com/Justin-Boyd/NETF/blob/main/Images/Weeks/Week4/NTP%20Master.png)

## Consider the Real World Scenario

* How could the vulnerability in the Network Time Protocol (NTP) have been exploited to launch the DDoS attack on CloudFlare in 2014?
* What preventive measures can cybersecurity providers implement to block or mitigate NTP amplification attacks based on the lessons learned from the CloudFlare DDoS attack?

## Knowledge Check

What does NTP stand for?

A. Network Timing Protocol

B. Network Time Protocol

C. Network Traffic Protocol

D. Network Transfer Protocol

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which command is used to manually set the time and date on a Cisco device?

A. clock set

B. ntp set

C. time set

D. date set

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

What is the purpose of the NTP master command?

A. To configure a device as the authoritative time source

B. To synchronize with an external NTP server

C. To set the local clock of the device

D. To enable NTP logging

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

## Summary

* Network Time Protocol (NTP) ensures synchronized time and date across network devices through a simple client-server protocol with easy setup and added security through authentication.
* Due to scalability issues, manually configuring network devices' date and time is discouraged. Instead, using an NTP server's IP address allows automatic and accurate time configuration for all network devices, including Cisco routers.
* NTP enables Cisco routers and switches to determine and distribute accurate time, acting as servers across hierarchical stratum levels, vital for time-sensitive services, troubleshooting, management, and security.
* Cisco routers can have their clocks synchronized with an external NTP server using the "ntp server" command, verify time info with "show clock" or 
* "show ntp status," and enable timestamped logs using "log timestamp" once the clock is accurate.
* The "ntp master" command configures a network device as an NTP server by specifying a stratum value and the hop count from a precise time source.