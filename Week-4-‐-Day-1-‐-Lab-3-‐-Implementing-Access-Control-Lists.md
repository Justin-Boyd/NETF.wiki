# Task 1

In R2, access global configuration mode and create a numbered standard access list called "1".

![Task 1](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%201.png)

# Task 2

While connected to the R2 router's CLI, make sure you are in global configuration mode and set the following configurations:
1. Deny traffic from the Marketing network 172.16.2.0 0.0.0.2555 to the Server farm.
2. Allow all other network traffic.

![Task 2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%202.png)

# Task 3

While connected to the R2 router's CLI, make sure you are in global configuration mode and apply the standard ACL rule numbered 1 on the Gigabitethernet 0/0 interface for outbound traffic.

![Task 3](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%203.png)

# Task 4

Verify connectivity from a Marketing PC and a Management PC to Server1, located in the Server farm. The Marketing PC ping should fail.

![Task 4](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%204.png)

![Task 4-2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%204-2.png)

# Task 5

In R1, access global configuration mode and create a standard ACL rule named BLOCK_HOST (case-sensitive).

![Task 5](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%205.png)

# Task 6

While connected to the R1 router's CLI, make sure you are in access-list configuration mode and set the following configurations:
1. Deny network traffic from the PC3 host.
2. Allow all other network traffic.

![Task 6](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%206.png)

# Task 7

While connected to the R1 router's CLI, make sure you are in global configuration mode and apply the standard ACL rule named BLOCK_HOST on the Gigabitethernet 0/0 interface for outbound traffic.

![Task 7](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%207.png)

# Task 8

Verify connectivity from PC3 in the Management's network to PC1, which is located in the R&D network, and from PC4 in the Management's network to PC2, which is located in the R&D network. The test for connection between PC3 and PC1 should fail.

![Task 8](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%208.png)

![Task 8-2](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%208-2.png)

# Task 9

In R2, access global configuration mode and create a numbered extended access list called "100".

![Task 9](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%209.png)

# Task 10

IN R2, access global configuration mode and set the following configurations:
1. Deny traffic from the Marketing PC5 to host R&D PC2.
2. Allow all other network traffic.

![Task 10](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%2010.png)

# Task 11

While connected to the R2 router's CLI, make sure you are in global configuration mode and apply the extended ACL rule on the Gigabitethernet 0/1 interface for inbound traffic.

![Task 11](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%2011.png)

# Task 12

Verify connectivity from R&D PC2 to Marketing PC5 and Marketing PC6. The test for communication between R&D PC2 and Marketing PC5 should fail.

![Task 12](https://github.com/Justin-Boyd/NETF/blob/main/Images/Labs/Implementing%20Access%20Control%20Lists/Task%2012.png)