# Exercise 6 – Configuring the Cisco 2960 Switch

## Objective
To learn how to access and configure a Cisco 2960 switch using the Command Line Interface (CLI).

## Tools Used
- Cisco Packet Tracer
- Cisco 2960 Switch
- Two PCs
- Command Line Interface (CLI)

## Practical Activities

### 1. Accessing the Switch CLI
Opened the Cisco 2960 switch and accessed its CLI.

### 2. Entering Privileged EXEC Mode
Used the command:

`enable`

This provided access to privileged switch commands.

### 3. Entering Global Configuration Mode
Used:

`configure terminal`

This allowed configuration changes to be made.

### 4. Setting the Switch Hostname
Used:

`hostname CORE-SWITCH`

This changed the switch name from its default hostname to CORE-SWITCH.

### 5. Configuring the Management Interface
Selected VLAN 1:

`interface vlan 1`

Assigned the management IP address:

`ip address 192.168.1.2 255.255.255.0`

Activated the interface:

`no shutdown`

### 6. Verifying the Configuration
Used:

`show ip interface brief`

The output confirmed:

- VLAN 1 IP address: 192.168.1.2
- Interface status: up
- Line protocol: up
- FastEthernet0/1: up/up
- FastEthernet0/2: up/up

### 7. Saving the Configuration
Used:

`copy running-config startup-config`

The switch displayed `[OK]`, confirming that the configuration was saved successfully.

## Network Addressing

| Device | IP Address |
|---|---|
| PC0 | 192.168.1.10 |
| PC1 | 192.168.1.11 |
| CORE-SWITCH | 192.168.1.2 |

Subnet Mask: 255.255.255.0

## Screenshot Evidence

### Switch Configuration and Interface Verification
![Exercise 6 - Switch Configuration](../screenshots/exercise-06-switch-configuration.png)

### Saving the Switch Configuration
![Exercise 6 - Configuration Saved](../screenshots/exercise-06-switch-save.png)

## Learning Outcomes

Through this exercise, I learned how to:

- Access a Cisco switch through its CLI.
- Navigate between configuration modes.
- Change a switch hostname.
- Assign a management IP address.
- Activate and verify a VLAN interface.
- Save configurations using the startup configuration.

## Conclusion

This exercise provided practical experience configuring a Cisco 2960 switch. The switch was successfully renamed CORE-SWITCH, assigned a management IP address, and saved its configuration.

This is an important step in building and managing an enterprise network.
