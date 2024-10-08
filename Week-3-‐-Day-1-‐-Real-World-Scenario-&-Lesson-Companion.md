# Scenario:


AirTech1 is a medium-sized aviation company that relies heavily on its internal network for various operations, including data transfer, communication, and access to critical resources. With a growing workforce and increasing reliance on digital processes, network downtime is a significant concern for the company.

Imagine you are in the role of a network administrator ensuring that AirTech1’s network is providing reliable and available services to run its most critical applications. Unfortunately, some of the recently deployed switches and other network equipment have not been properly configured during the initial configuration. Some of the configurations have reverted to the system defaults after scheduled restarts which resulted in impact to networking services.  You have noticed an increase in unauthorized access to the network and you believe that this may be related to the default configuration.

Alex, the engineer on-call, quickly identifies that there is a problem. As part of his role, he needs to provide a report about the error, along with an action plan outlining how to mitigate the problem. As the network administrator, you have been asked to develop a standard initial configuration that will be used to initially configure all switches in the environment. In addition, you have been asked to develop a plan to backup all configurations for safe keeping in the event that any of the network switches encounter failures that may require you to deploy new gear. 

By the end of this lesson, you should be able to provide AirTech1 with a report of your findings and a detailed plan to ensure that moving forward networking services will be reliable, highly available and secure.

## Task 1: Define the Dependencies

* What are the main assumptions underlying the scenario?
* What are the resources needed to successfully navigate the scenario?
* What skills or knowledge must be acquired before tackling the scenario?
* Who are the stakeholders that may be impacted by the scenario and how?

## Task 2: Assess the Needs

* What skills or knowledge are needed to successfully address the needs of the scenario?
* What are the different perspectives or viewpoints that should be considered when addressing the needs of the scenario?
* How can the scenario be evaluated to determine whether the identified needs have been effectively addressed?

## Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* What potential challenges or obstacles may arise during the implementation process and how can they be overcome?
* What stakeholders (e.g., customers, employees, shareholders, regulators) must be considered when implementing the solution and how can their needs be addressed?
* How can the implementation plan be evaluated to determine whether the solution was effective in addressing the scenario?

# Lesson Companion

## Switch & IOS Fundamentals

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Switch Overview

1. What do switches facilitate among network devices?
2. Which command displays the MAC address table?
3. What is a duplex operation?
4. What is the difference between full-duplex and half-duplex operations?
5. How are commands typically entered in the syntax and structure of Cisco IOS commands?
6. Define port speed.
7. What is auto-negotiation?
8. Describe the purpose of switches in local area networks.
9. What is the core functionality of switches?
10. List the four advantages of switches.
11. How do switches enhance network performance?

## Cisco IOS Command-Line Interface (CLI)

1. What does NOS stand for?
2. How do users interface with an internetwork operating system that is CLI-based?
3. What is the difference between IOS and iOS?
4. Fill in the chart about IOS interface features:
* Command Line - 
* CLI - 
* Terminal Emulation - 
5. Define and describe the two types of access methods.  
6. Fill in the chart about IOS modes:
* User EXEC Mode - 
* Privileged EXEC Mode - 
* Global Configuration Mode - 
7. Fill in the chart about commands for navigating IOS mode:
* enable - 
* configure terminal - 
* exit - 
8. Fill in the chart about IOS error messages:
* Incomplete Command - 
* Ambiguous Command - 
* Invalid Input - 
9. Describe the four Cisco device components.  
10. List the device boot process.

## Initial Device Configuration

1. What is the Device Name Command and what does it allow administrators to do?
2. Fill in the chart with a description of each Cisco IOS CLI command:
* Device Name - hostname <device name> - 
* Create User Account - username <user-name> - 
* Secure Privileged Mode - enable password <password> - 
* Security Message - banner motd #security-message# - 
* Encrypt Passwords - service password-encryption - 
* Save Device Configuration - copy running-config startup-config - 
* Secure Console Access - line console 0 & login local - 
* Verify Configuration - show running-config or show run - 

## Switch Port Security

1. List and describe the two common risks of switch environments.
2. What is MAC spoofing?
3. Fill in the chart about violation modes in Cisco switches:
* Protect - 
* Restrict - 
* Shutdown - 
4. What is the difference between manual and sticky ways to secure ports in a network?
5. What are the maximum allowed MAC addresses and how do they secure a network?
6. What is err-disabled and how does it secure a network?
7. Fill in the chart about security commands:
* Enable Port Security - 
* Port Security Configuration - 
* Port Security Show Commands - 

## Remote Access

1. What are the advantages of remote management?
2. What is Telnet remote-access protocol?
3. How is SSH different from Telnet?
4. What is RSA encryption?
5. What is asymmetric encryption?
6. What does virtual teletype (VTY) enable?
7. What is a switched virtual interface?
8. What must be configured before an SSH session can be established?