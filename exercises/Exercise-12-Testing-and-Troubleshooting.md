# Exercise 12: Network Testing and Troubleshooting

## 1. Objective

The objective of this exercise was to test network connectivity, identify network problems, troubleshoot VLAN communication issues, and verify successful communication between separate VLANs.

## 2. Initial Network Problem

After assigning the two PCs to separate VLANs, network communication was restricted.

- PC0 was assigned to VLAN 10 (HR).
- PC1 was assigned to VLAN 20 (IT).
- PC0 could not initially communicate with PC1.
- PC0 also could not reach its original default gateway.

These results demonstrated VLAN isolation and helped identify the need for inter-VLAN routing.

## 3. Troubleshooting and Configuration

To resolve the communication problems, the following configurations were applied.

### A. Switch Trunk Configuration

The switch port connecting the router was configured as a trunk port.

- Interface: GigabitEthernet0/1
- Trunk encapsulation: IEEE 802.1Q
- Allowed VLANs: 10 and 20

The trunk allows traffic from both VLANs to travel between the switch and router.

### B. Router-on-a-Stick Configuration

Router subinterfaces were created to provide gateways for both VLANs.

| Interface | VLAN | IP address |
|---|---|---|
| GigabitEthernet0/0.10 | 10 | 192.168.10.1 |
| GigabitEthernet0/0.20 | 20 | 192.168.20.1 |

The 802.1Q encapsulation method was configured on both subinterfaces.

### C. DHCP Configuration

Separate DHCP pools were configured for the two networks.

| DHCP pool | Network | Default gateway |
|---|---|---|
| HR-LAN | 192.168.10.0/24 | 192.168.10.1 |
| IT-LAN | 192.168.20.0/24 | 192.168.20.1 |

The router successfully assigned these addresses:

- PC0: 192.168.10.21
- PC1: 192.168.20.21

## 4. Network Testing Results

The following connectivity tests were performed.

| Test | Result |
|---|---|
| PC0 to its gateway (192.168.10.1) | Successful |
| PC1 to its gateway (192.168.20.1) | Successful |
| PC0 to PC1 across VLANs | Successful |
| PC1 to PC0 across VLANs | Successful |
| Switch trunk verification | Successful |
| Router subinterface verification | Successful |
| DHCP binding verification | Successful |

Both inter-VLAN ping tests completed with 0% packet loss on the repeat tests.

## 5. Troubleshooting Evidence

### Initial VLAN Isolation Test

![Initial VLAN isolation test](../screenshots/exercise-12-vlan-isolation-test.png)

### Initial Gateway Failure

![Initial gateway failure](../screenshots/exercise-12-pc0-gateway-failure.png)

### PC0 DHCP Configuration

![PC0 DHCP configuration](../screenshots/exercise-12-pc0-dhcp.png)

### PC1 DHCP Configuration

![PC1 DHCP configuration](../screenshots/exercise-12-pc1-dhcp.png)

### PC0 Gateway Ping

![PC0 gateway ping](../screenshots/exercise-12-pc0-gateway-ping.png)

### PC1 Gateway Ping

![PC1 gateway ping](../screenshots/exercise-12-pc1-gateway-ping.png)

### Successful Inter-VLAN Communication

![PC0 to PC1 ping](../screenshots/exercise-12-inter-vlan-ping.png)

### Reverse Inter-VLAN Communication

![PC1 to PC0 ping](../screenshots/exercise-12-reverse-inter-vlan-ping.png)

### Router Subinterface Verification

![Router subinterfaces](../screenshots/exercise-12-router-subinterfaces.png)

### Router DHCP Bindings

![Router DHCP bindings](../screenshots/exercise-12-router-dhcp-bindings.png)

## 6. Key Learning Outcomes

Through this exercise, I learned how to:

- Test network connectivity using the ping command.
- Identify communication problems caused by VLAN separation.
- Configure and verify switch trunk ports.
- Configure router-on-a-stick for inter-VLAN routing.
- Configure separate DHCP pools for multiple VLANs.
- Verify router interfaces and DHCP address assignments.
- Troubleshoot network connectivity systematically.

## 7. Conclusion

This exercise demonstrated how to identify and resolve network communication problems in an enterprise network.

After configuring the switch trunk, router subinterfaces, and separate DHCP pools, both VLANs were able to communicate successfully through the router.

The switch and router configurations were saved successfully.

**Exercise 12 Status: Completed**

**Author:** Mycolee SecureTech  
**Project:** Enterprise Network Design and Configuration Lab
