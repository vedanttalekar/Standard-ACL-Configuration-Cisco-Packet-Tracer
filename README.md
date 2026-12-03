 Standard ACL Configuration – Cisco Packet Tracer

Project Overview
This project demonstrates the configuration and practical implementation of a Standard Access Control List (ACL) using Cisco Packet Tracer.

A Standard ACL filters network traffic based on the source IP address.

 Project Objectives
- Understand Standard ACL.
- Configure numbered ACL.
- Deny traffic from a specific source IP address.
- Permit traffic from other source IP addresses.
- Apply ACL to a router interface.
- Verify ACL using ping testing.

Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4
- Standard Access Control List

ACL Configuration

 Step 1: Create Standard ACL


enable
configure terminal
access-list 10 deny host 10.1.1.102
access-list 10 permit any


 Step 2: Apply ACL to Interface


interface gigabitEthernet 0/0/1
ip access-group 10 out


Step 3: Verify ACL


show access-lists
show ip interface gigabitEthernet 0/0/1


 Testing
Connectivity is tested using ping commands.

- Denied source IP: 10.1.1.102
- Other source IPs: Permitted by the ACL

Expected Result
Traffic from the denied source IP is blocked, while traffic from other source IP addresses is permitted.

Conclusion
This project helped me understand how to configure, apply and verify Standard ACLs in Cisco Packet Tracer.

It demonstrates the use of access control lists to manage network traffic.


Project: Standard ACL Configuration  
Platform: Cisco Packet Tracer  
Domain: Networking / CCNA
