# Exercise 7 – Configuring the Cisco Router

## Objective
To learn how to configure a Cisco 2911 router using the Command Line Interface (CLI) and assign an IP address to its network interface.

## Tools Used
- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- Two PCs
- Copper Straight-Through Cable

## Practical Activities

### 1. Adding the Router
Added a Cisco 2911 router to the existing network topology.

### 2. Connecting the Router
Connected the router to the CORE-SWITCH using a Copper Straight-Through cable.

Connection details:
- Router: GigabitEthernet0/0
- Switch: GigabitEthernet0/1

### 3. Accessing the Router CLI
Opened the router CLI and entered privileged EXEC mode using:

`enable`

Entered global configuration mode using:

`configure terminal`

### 4. Setting the Router Hostname
Used:

`hostname EDGE-ROUTER`

This changed the router's default hostname to EDGE-ROUTER.

### 5. Configuring the Router Interface
Selected the interface connected to the switch:

`interface gigabitEthernet 0/0`

Assigned the IP address:

`ip address 192.168.1.1 255.255.255.0`

Activated the interface:

`no shutdown`

### 6. Verifying the Router Configuration
Used:

`show ip interface brief`

The output confirmed:

- Interface: GigabitEthernet0/0
- IP address: 192.168.1.1
- Status: up
- Protocol: up

### 7. Saving the Configuration
Used:

`copy running-config startup-config`

The router displayed `[OK]`, confirming that the configuration was saved successfully.

## Network Addressing

| Device | IP Address |
|---|---|
| EDGE-ROUTER | 192.168.1.1 |
| CORE-SWITCH | 192.168.1.2 |
| PC0 | 192.168.1.10 |
| PC1 | 192.168.1.11 |

Subnet Mask: 255.255.255.0

## Screenshot Evidence

### Router Configuration and Interface Verification
![Exercise 7 - Router Configuration](../screenshots/exercise-07-router-configuration.png)

### Saving the Router Configuration
![Exercise 7 - Router Configuration Saved](../screenshots/exercise-07-router-save.png)

## Learning Outcomes

Through this exercise, I learned how to:

- Add a Cisco router to a network topology.
- Connect a router to a switch.
- Access the router CLI.
- Configure a router hostname.
- Assign an IP address to a router interface.
- Activate and verify a router interface.
- Save router configurations.

## Conclusion

This exercise provided practical experience configuring a Cisco 2911 router. The router was successfully connected to the CORE-SWITCH, assigned the management network address 192.168.1.1, and saved.

The router will serve as the default gateway for the PCs in the next stage of the project.
