# Scenario:

The CloudFlare DDoS Attack in 2014

In 2014, CloudFlare, a cybersecurity provider and content delivery network, was slammed by a DDoS attack estimated at approximately 400 gigabits per second of traffic. The attack, directed at a single CloudFlare customer and targeted on servers in Europe, was launched using a vulnerability in the Network Time Protocol (NTP), which is used to ensure that computer clocks are accurate. Even though the attack was directed at just one of CloudFlare’s customers, it was so powerful that it significantly degraded CloudFlare’s own network.

Why the CloudFlare Attack Matters

This attack illustrates a technique where attackers use spoofed source addresses to send fake NTP server responses to the attack target’s servers. This type of attack is known as a “reflection attack,” since the attacker is able to “bounce” bogus requests off of the NTP server, while hiding their own address. Due to a weakness in the NTP, the amplification factor of the attack can be up to 206 times, making NTP servers a very effective DDoS tool. Shortly after the attack, the U.S. Computer Emergency Readiness Team explained that NTP amplification attacks are “especially difficult to block” because “responses are legitimate data coming from valid servers.”

Lessons Learned and Preventative Measures:

Your goal is to provide a bulleted list with specific strategies cybersecurity providers can use to proactively prevent NTP amplification attacks based on lessons learned from the CloudFlare DDos attack.

[Learn more about the CloudFlare 2014 Attack](https://www.google.com/url?q=https://www.cloudflare.com/learning/ddos/famous-ddos-attacks/&sa=D&source=editors&ust=1728912513838024&usg=AOvVaw1_XvLXcZDn6_NkjYqnqm52)

## Task 1: Define the Dependencies

* What are the prerequisites required to understand the scenario?
* What are the key factors that influence the scenario?
* What skills or knowledge must be acquired before tackling the scenario?

## Task 2: Assess the Needs

* What resources are required to address the needs of the scenario and how can they be acquired?
* What are the different perspectives or viewpoints that should be considered when addressing the needs of the scenario?
* What are the potential risks or consequences of not addressing the needs of the scenario and how can they be mitigated?
* How can the scenario be evaluated to determine whether the identified needs have been effectively addressed?

## Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* How can the solution be broken down into smaller, manageable tasks?
* What potential challenges or obstacles may arise during the implementation process and how can they be overcome?
* How can the implementation plan be evaluated to determine whether the solution was effective in addressing the scenario?

# Lesson Companion

## Infrastructure Services & Troubleshooting

Use this lesson companion to help you synthesize and retain information that will be integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Dynamic Host Configuration Protocol (DHCP) Overview

1. Why use DHCP?
2. What is DHCP?
3. DHCP operates in the application layer of which two models?
4. Use the table below to describe the following DHCP allocation methods:
* Dynamic Allocation | 
* Automatic Allocation | 
* Reservation Address | 
5. Which acronym is used to remember the steps of the DHCP process? What does each letter in the acronym stand for?  
6. Briefly describe what happens in each step of the DHCP process.
7. What are the steps of the DHCP lease renewal process?
8. List one similarity and one difference between a router and a server.
9. List two facts that differentiate an IPv6 from an IPv4.
10. Which DCHPv6 allocation method can obtain an IPv6 global address without the services of a DHCP server?

## NAT Overview

1. What is network address translation (NAT)?
2. Why use NAT?
3. NAT can operate in one of three methods. What are the three methods?
4. List several advantages and disadvantages of NAT.
5. Fill in the chart about NAT address terminology:
* Inside Local | 
* Outside Local | 
* Inside Global | 
* Outside Global | 
6. Briefly describe what occurs at each step of the NAT operation process.
7. Use the table below to elaborate on each NAT method:
* Static NAT: One-to-One NAT | 
* Dynamic NAT: Many-to-Many NAT | 
* NAT Overload: Many-to-One NAT | 
8. List five differences between NAT vs. PAT.
9. What is NAT64 and what does it do? 

## Troubleshooting Methods

1. What is documentation and what does it include?
2. Briefly describe what occurs at each step of the troubleshooting process.
3. Use the chart below to state and describe the three Open Systems Interconnection (OSI) troubleshooting methods:
* 
* 
* 
4. Which top IOS show command verifies network reachability?
5. What is extended ping used for?
6. Describe the purpose of a traceroute.

## Log Events & Syslog Server

1. What is syslog?
2. Why are logs useful?
3. Fill in the chart about syslog storage methods:
* 
* 
* 
* 
4. What is a syslog server?
5. What are two of the most important pieces of information that syslog messages include?
6. Which five pieces of information are included in a log message format?

## Network Time Protocol (NTP)

1. What is Network Time Protocol?
2. What are the two ways that date and time for network devices can be set?
3. What is a stratum model?
4. Which command is used for manual time and date setting?