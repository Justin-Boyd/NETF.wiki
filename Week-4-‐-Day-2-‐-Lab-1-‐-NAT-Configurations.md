# Task 1

In the first (top) network, configure Static NAT on R1 - Static to translate PC1's internal IP (192.168.1.20) to the external IP 80.80.80.1.

![Task 1](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%201.png)

# Task 2

Verify the Static NAT configuration by pinging the remote server (200.200.200.200) from PC1 - Static. Then, inspect the ping packet as it leaves the R1 - Static router (80.80.80.1) to confirm that the source IP was translated to the public IP. Use both show ip nat translations and show ip nat statistics to verify the translations.

Note: Ensure commands are executed next to the connectivity test.

![Task 2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%202-2.png)

# Task 3

In the second network (middle), configure Dynamic NAT on R1 - Dynamic to translate PC1's internal network range (192.168.1.0/24) to a pool of external IP addresses (80.80.80.5 - 80.80.80.9).

Note: Please scroll down to view the Dynamic Network in the Packet Tracer window.

![Task 3](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%203.png)

# Task 4

Verify the Dynamic NAT configuration by pinging the remote server (200.200.200.200) from all PCs (PC1 - Dynamic, PC2 - Dynamic and PC3 - Dynamic). Inspect the ping packets as they leave the R1 - Dynamic router (80.80.80.1) to verify that each PC is using a different external IP from the pool.

Note: Ensure commands are executed next to the connectivity test.

![Task 4](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%204.png)

![Task 4-2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%204-2.png)

![Task 4-3](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%204-3.png)

![Task 4-4](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%204-4.png)

# Task 5

In the third network (bottom), configure NAT Overload (PAT) on R1 - PAT to allow multiple internal devices to share a single external IP address using different ports.

Note: Please scroll down to view the Overload (PAT) Network in the Packet Tracer window.

![Task 5](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%205.png)

# Task 6

Verify the NAT Overload (PAT) configuration by pinging the remote server (200.200.200.200) from all PCs (PC1 - PAT, PC2 - PAT and PC3 - PAT). Inspect the ping packets as they leave the R1 - PAT router (80.80.80.1) to ensure all PCs share the same external IP but use different ports.

Note: Ensure commands are executed next to the connectivity test.

![Task 6](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%206.png)

![Task 6-2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%206-2.png)

![Task 6-3](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%206-3.png)

![Task 6-4](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/NAT%20Configurations/Task%206-4.png)