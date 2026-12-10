# Exercise 10 – Configuring DHCP

## Objective
To configure Dynamic Host Configuration Protocol (DHCP) on a Cisco router so that computers can automatically receive IP addresses and network settings.

## What is DHCP?
DHCP stands for Dynamic Host Configuration Protocol. It automatically assigns IP addresses, subnet masks, and default gateways to devices on a network.

Instead of manually entering network settings on every computer, a DHCP server provides these settings automatically.

## Lab Environment
- Cisco Packet Tracer
- Cisco 2911 Router (EDGE-ROUTER)
- Cisco 2960 Switch (CORE-SWITCH)
- PC0
- PC1

## Network Configuration

| Device | IP Address |
|---|---|
| EDGE-ROUTER | 192.168.1.1 |
| CORE-SWITCH | 192.168.1.2 |
| PC0 | 192.168.1.21 (DHCP) |
| PC1 | 192.168.1.22 (DHCP) |

Subnet Mask: `255.255.255.0`

Default Gateway: `192.168.1.1`

## DHCP Configuration on the Router

The following commands were entered on the router:

```bash
enable
configure terminal
ip dhcp excluded-address 192.168.1.1 192.168.1.20
ip dhcp pool OFFICE-LAN
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
exit
end
copy running-config startup-config
```

The DHCP pool was named `OFFICE-LAN`.

The excluded-address command reserves addresses for devices that use static IP configurations, preventing DHCP from assigning those addresses to clients.

## Configuring the PCs

PC0 and PC1 were configured to obtain their network settings automatically.

Steps:
1. Opened each PC.
2. Selected Desktop.
3. Opened IP Configuration.
4. Selected DHCP.
5. Waited for the router to assign an IP address.

## Results

Both computers successfully received IP addresses automatically.

- PC0 received `192.168.1.21`.
- PC1 received `192.168.1.22`.
- Both received subnet mask `255.255.255.0`.
- Both received default gateway `192.168.1.1`.

The router's DHCP binding table confirmed both assignments.

## Screenshot Evidence

### PC0 DHCP Configuration
![Exercise 10 - PC0 DHCP Configuration](../screenshots/exercise-10-pc0-dhcp.png)

### PC1 DHCP Configuration
![Exercise 10 - PC1 DHCP Configuration](../screenshots/exercise-10-pc1-dhcp.png)

### Router DHCP Bindings
![Exercise 10 - Router DHCP Bindings](../screenshots/exercise-10-router-dhcp-bindings.png)

## What I Learned

Through this exercise, I learned:

- What DHCP is and why it is important.
- How to configure a DHCP pool on a Cisco router.
- How to reserve IP addresses using the excluded-address command.
- How to configure computers to obtain IP addresses automatically.
- How to verify DHCP assignments using the `show ip dhcp binding` command.

## Conclusion

I successfully configured DHCP on the Cisco router. Both PCs received their IP addresses automatically, and the router's DHCP binding table confirmed the assignments.

This exercise improved my understanding of automated IP address management in an enterprise network.
