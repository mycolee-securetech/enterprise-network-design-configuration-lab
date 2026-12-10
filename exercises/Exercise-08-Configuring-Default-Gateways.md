# Exercise 8 – Configuring Default Gateways

## Objective
To configure the default gateway on PC0 and PC1 so they can use the router to communicate with devices outside their local network.

## What Is a Default Gateway?
A default gateway is a network device that forwards traffic from a local network to other networks. In this lab, the Cisco 2911 router serves as the default gateway.

## Tools Used
- Cisco Packet Tracer
- PC0
- PC1
- Cisco 2911 Router

## Practical Activities

### 1. Configuring PC0
Opened PC0, selected Desktop, and accessed IP Configuration.

Entered the router's IP address in the Default Gateway field:

`192.168.1.1`

Kept the existing IP address and subnet mask unchanged.

### 2. Configuring PC1
Opened PC1, selected Desktop, and accessed IP Configuration.

Entered the same default gateway:

`192.168.1.1`

Kept the existing IP address and subnet mask unchanged.

### 3. Verifying the Configurations

Both PCs were checked to confirm that their IP addresses, subnet masks, and default gateways were correct.

## Network Addressing

| Device | IP Address | Default Gateway |
|---|---|---|
| PC0 | 192.168.1.10 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 192.168.1.1 |
| EDGE-ROUTER | 192.168.1.1 | Not applicable |

Subnet Mask: `255.255.255.0`

## Screenshot Evidence

### PC0 Default Gateway Configuration
![PC0 Default Gateway](../screenshots/exercise-08-pc0-default-gateway.png)

### PC1 Default Gateway Configuration
![PC1 Default Gateway](../screenshots/exercise-08-pc1-default-gateway.png)

## Learning Outcomes

Through this exercise, I learned how to:

- Understand the purpose of a default gateway.
- Configure a default gateway on a PC.
- Use a router as the gateway for a local network.
- Verify IP addressing and gateway settings.

## Conclusion

Both PCs were successfully configured to use the EDGE-ROUTER at `192.168.1.1` as their default gateway. This prepares the network for connectivity testing in the next exercise.
