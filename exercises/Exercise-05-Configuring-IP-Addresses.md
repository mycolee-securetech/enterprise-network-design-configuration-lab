# Exercise 5: Configuring IP Addresses

## 1. Objective
To configure static IPv4 addresses on two desktop computers in Cisco Packet Tracer and understand how IP addressing enables communication within a local area network.

## 2. Tools Used
- Cisco Packet Tracer
- Cisco 2960 Switch
- PC0
- PC1

## 3. What is an IP Address?
An Internet Protocol (IP) address is a numerical address assigned to a device on a network. It allows devices to identify each other and communicate over the network.

## 4. IP Address Configuration

Static IPv4 addresses were manually assigned to both computers.

### PC0 Configuration
- IP Address: 192.168.1.10
- Subnet Mask: 255.255.255.0
- Default Gateway: Not configured
- DNS Server: Not configured

### PC1 Configuration
- IP Address: 192.168.1.11
- Subnet Mask: 255.255.255.0
- Default Gateway: Not configured
- DNS Server: Not configured

## 5. Network Addressing Plan

Both computers belong to the same network: 192.168.1.0/24.

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |

## 6. Learning Outcomes
- Understood the meaning of an IP address.
- Learned how to configure static IPv4 addresses.
- Assigned unique IP addresses to network devices.
- Understood the purpose of a subnet mask.
- Identified devices belonging to the same IP network.

## 7. Screenshot Evidence

### PC0 IP Configuration
![PC0 IP Configuration](../screenshots/exercise-05-pc0-ip-configuration.png)

### PC1 IP Configuration
![PC1 IP Configuration](../screenshots/exercise-05-pc1-ip-configuration.png)

## 8. Conclusion
This exercise successfully configured static IPv4 addresses on two computers connected to a Cisco 2960 switch. Both devices were assigned unique IP addresses within the same network, establishing the addressing foundation for subsequent connectivity testing.
