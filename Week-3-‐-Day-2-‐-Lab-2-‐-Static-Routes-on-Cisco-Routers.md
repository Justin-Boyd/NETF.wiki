# Task 1

Open PC1's CMD, and test the connectivity to PC2 using the ping command. Investigate the failure by inspecting R1's routing table.

![Task 1](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%201.png)

![Task 1-2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%201-2.png)

# Task 2

On R1, access the global configuration mode and configure static routes to the following networks (excluding the 210.10.10.0 network, which is the external network) with the following settings and interfaces:
* The 192.168.0.64 network, with the 255.255.255.192 subnet mask using the serial 0/0/0 interface.
* The 192.168.0.128 network, with the 255.255.255.192 subnet mask using the serial 0/0/0 interface.
* The 192.168.0.196 network, with the 255.255.255.252 subnet mask using the serial 0/0/0 interface.

![Task 2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%202.png)

# Task 3

On the R2 Router, access the global configuration mode and configure next-hop static routes to the following networks (excluding the 210.10.10.0 network, which is the external network) with the following settings and interfaces:
* The 192.168.0.0 network, with the 255.255.255.192 subnet mask to the 192.168.0.193 network.
* The 192.168.0.128 network, with the 255.255.255.192 subnet mask to the 192.168.0.198 network.

![Task 3](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%203.png)

# Task 4

On the R3 router, access the global configuration mode and configure static routes to the following networks (excluding the 210.10.10.0 network, which is the external network) with the following settings and interfaces:
* The 192.168.0.0 network, with the 255.255.255.192 subnet mask using the serial 0/0/1 interface.
* The 192.168.0.64 network, with the 255.255.255.192 subnet mask using the serial 0/0/1 interface.
* The 192.168.0.192 network, with the 255.255.255.252 subnet mask using the serial 0/0/1 interface.

![Task 4](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%204.png)

# Task 5

Display the routing table of each router and verify the static route configurations.

![Task 5](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%205.png)

![Task 5-2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%205-2.png)

![Task 5-3](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%205-3.png)

# Task 6

Verify connectivity from PC1 to PC2 using the ping command.

![Task 6](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%206.png)

# Task 7

Determine the path between PC and PC2.

![Task 7](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Static%20Routes%20on%20Cisco%20Routers/Task%207.png)