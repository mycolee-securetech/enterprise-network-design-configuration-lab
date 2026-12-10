# Exercise 13: Final Network Documentation and Project Review

## 1. Objective

The objective of this final exercise was to review the completed Enterprise Network Design and Configuration Lab, verify the network configuration, confirm connectivity, and document the final network design.

## 2. Final Network Topology

The network was designed using a star topology.

### Network Devices

- 1 Cisco 2911 Router (EDGE-ROUTER)
- 1 Cisco 2960 Switch (CORE-SWITCH)
- 2 End-user PCs (PC0 and PC1)

### Network Connections

- PC0 connects to CORE-SWITCH through FastEthernet0/1.
- PC1 connects to CORE-SWITCH through FastEthernet0/2.
- CORE-SWITCH connects to EDGE-ROUTER through GigabitEthernet0/1.

### Final Network Topology Screenshot

![Final network topology](../screenshots/exercise-13-final-network-topology.png)

## 3. Final IP Addressing Scheme

The network uses two separate IPv4 subnets.

| Device | VLAN | IP address | Default gateway |
|---|---|---|---|
| PC0 | 10 (HR) | 192.168.10.21 | 192.168.10.1 |
| PC1 | 20 (IT) | 192.168.20.21 | 192.168.20.1 |
| EDGE-ROUTER subinterface 0/0.10 | 10 | 192.168.10.1 | N/A |
| EDGE-ROUTER subinterface 0/0.20 | 20 | 192.168.20.1 | N/A |

Subnet mask: 255.255.255.0

## 4. Final VLAN Configuration

Two VLANs were configured on the CORE-SWITCH.

| VLAN ID | VLAN name | Assigned port |
|---|---|---|
| 10 | HR | FastEthernet0/1 |
| 20 | IT | FastEthernet0/2 |

Both VLANs were confirmed active using the `show vlan brief` command.

### VLAN Verification Screenshot

![Final VLAN verification](../screenshots/exercise-13-final-vlan-verification.png)

## 5. Final Router Configuration

Router-on-a-stick was implemented to enable communication between VLAN 10 and VLAN 20.

The router uses IEEE 802.1Q encapsulation on its subinterfaces.

| Router interface | IP address | VLAN |
|---|---|---|
| GigabitEthernet0/0.10 | 192.168.10.1 | 10 |
| GigabitEthernet0/0.20 | 192.168.20.1 | 20 |

The switch-to-router connection operates as an 802.1Q trunk, allowing VLANs 10 and 20.

## 6. Routing Table Verification

The `show ip route` command confirmed that both networks are directly connected to the router.

- 192.168.10.0/24 through GigabitEthernet0/0.10
- 192.168.20.0/24 through GigabitEthernet0/0.20

### Routing Table Screenshot

![Final routing table](../screenshots/exercise-13-final-routing-table.png)

## 7. Final DHCP Verification

Two DHCP pools were configured:

- HR-LAN for the 192.168.10.0/24 network.
- IT-LAN for the 192.168.20.0/24 network.

The router successfully assigned the following addresses:

| Device | Assigned address | DHCP status |
|---|---|---|
| PC0 | 192.168.10.21 | Automatic |
| PC1 | 192.168.20.21 | Automatic |

The `show ip dhcp binding` command confirmed both DHCP leases.

### DHCP Verification Screenshot

![Final DHCP verification](../screenshots/exercise-13-final-dhcp-verification.png)

## 8. Final Connectivity Testing

The following tests were completed successfully:

| Connectivity test | Result |
|---|---|
| PC0 to HR gateway | Successful |
| PC1 to IT gateway | Successful |
| PC0 to PC1 across VLANs | Successful |
| PC1 to PC0 across VLANs | Successful |

The repeated inter-VLAN ping tests completed with 0% packet loss.

## 9. Configuration Backup

The switch and router configurations were saved using:

`copy running-config startup-config`

This ensures that the saved configurations can be retained after a device restart.

The Packet Tracer project file was also saved.

## 10. Skills and Knowledge Gained

This project provided practical experience in:

- Enterprise network design.
- Cisco Packet Tracer network simulation.
- Network device configuration.
- IPv4 addressing and subnetting.
- Switch configuration using Cisco IOS.
- VLAN creation and management.
- Trunk port configuration.
- Router-on-a-stick and inter-VLAN routing.
- DHCP configuration and verification.
- Network connectivity testing.
- Troubleshooting network communication problems.
- Technical documentation and GitHub portfolio management.

## 11. Final Conclusion

The Enterprise Network Design and Configuration Lab was completed successfully.

The project demonstrated how to design and configure a small enterprise network using Cisco Packet Tracer. Two separate departments, HR and IT, were configured using VLANs and separate IP networks.

Inter-VLAN routing was implemented through router-on-a-stick, while DHCP provided automatic IP address assignment to both PCs.

Connectivity tests confirmed successful communication between the two VLANs. The final network configuration was verified and saved.

**Project Status: All 13 Exercises Completed**

**Author:** Mycolee SecureTech

**Project:** Enterprise Network Design and Configuration Lab

**GitHub Repository:** https://github.com/mycolee-securetech/enterprise-network-design-configuration-lab
