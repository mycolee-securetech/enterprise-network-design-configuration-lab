# Exercise 11 – Understanding and Configuring VLANs

## Objective
To understand Virtual Local Area Networks (VLANs) and configure separate VLANs on a Cisco 2960 switch.

## What is a VLAN?
VLAN stands for Virtual Local Area Network.

A VLAN allows a network administrator to divide one physical switch into multiple logical networks.

VLANs help organizations separate departments, improve network organization, and limit unnecessary communication between devices.

## Lab Environment
- Cisco Packet Tracer
- Cisco 2960 Switch (CORE-SWITCH)
- PC0
- PC1

## VLAN Design

Two VLANs were created:

| VLAN ID | VLAN Name | Department | Assigned Device |
|---|---|---|---|
| 10 | HR | Human Resources | PC0 |
| 20 | IT | Information Technology | PC1 |

## VLAN Configuration

The following commands were entered on the switch:

### Creating VLAN 10

```bash
configure terminal
vlan 10
name HR
```

### Creating VLAN 20

```bash
exit
vlan 20
name IT
```

### Assigning PC0 to VLAN 10

```bash
exit
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
```

### Assigning PC1 to VLAN 20

```bash
exit
interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
```

## Verification

The following command was used:

```bash
show vlan brief
```

The output confirmed:

- VLAN 10 (HR) was active on Fa0/1.
- VLAN 20 (IT) was active on Fa0/2.
- Both VLANs were successfully created.

The configuration was saved using:

```bash
copy running-config startup-config
```

## Screenshot Evidence

### VLAN Configuration
![Exercise 11 - VLAN Configuration](../screenshots/exercise-11-vlan-configuration.png)

### VLAN Configuration Save Confirmation
![Exercise 11 - VLAN Save Confirmation](../screenshots/exercise-11-vlan-save.png)

## What I Learned

Through this exercise, I learned:

- What VLANs are and why organizations use them.
- How to create VLANs on a Cisco switch.
- How to assign switch ports to specific VLANs.
- How to verify VLAN assignments using `show vlan brief`.
- How VLANs separate devices into different logical networks.

## Conclusion

I successfully created VLAN 10 (HR) and VLAN 20 (IT) on the Cisco 2960 switch.

PC0 was assigned to VLAN 10, while PC1 was assigned to VLAN 20.

This exercise improved my understanding of network segmentation and VLAN configuration in enterprise networking.

**Note:** Devices in separate VLANs cannot communicate directly at Layer 2. Communication between VLANs requires inter-VLAN routing.
