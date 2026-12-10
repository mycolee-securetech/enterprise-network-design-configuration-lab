# Exercise 9 – Testing Network Connectivity

## Objective
To test communication between PC0, PC1, and the EDGE-ROUTER using the ping command in Cisco Packet Tracer.

## What Is Ping?
Ping is a network troubleshooting command used to test whether one device can communicate with another device over a network.

It sends test packets to a destination and checks whether replies are received.

## Tools Used
- Cisco Packet Tracer
- PC0
- PC1
- Cisco 2960 Switch
- Cisco 2911 Router
- Command Prompt

## Practical Activities

### 1. Testing PC0 to PC1 Connectivity

Opened PC0's Command Prompt and entered:

`ping 192.168.1.11`

Result:
- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

This confirmed successful communication between PC0 and PC1.

### 2. Testing PC0 to Router Connectivity

Entered the following command on PC0:

`ping 192.168.1.1`

Result:
- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

This confirmed that PC0 could communicate with EDGE-ROUTER.

### 3. Testing PC1 to Router Connectivity

Opened PC1's Command Prompt and entered:

`ping 192.168.1.1`

Result:
- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

This confirmed that PC1 could also communicate with EDGE-ROUTER.

## Connectivity Test Summary

| Test | Destination | Result |
|---|---|---|
| PC0 to PC1 | 192.168.1.11 | Successful |
| PC0 to Router | 192.168.1.1 | Successful |
| PC1 to Router | 192.168.1.1 | Successful |

All three tests completed with 0% packet loss.

## Screenshot Evidence

### PC0 to PC1 Ping Test
![PC0 to PC1 Ping](../screenshots/exercise-09-pc0-to-pc1-ping.png)

### PC0 to Router Ping Test
![PC0 to Router Ping](../screenshots/exercise-09-pc0-to-router-ping.png)

### PC1 to Router Ping Test
![PC1 to Router Ping](../screenshots/exercise-09-pc1-to-router-ping.png)

## Learning Outcomes

Through this exercise, I learned how to:

- Use the ping command to test network connectivity.
- Test communication between two computers.
- Test communication between a computer and a router.
- Interpret ping results and packet loss.
- Confirm that devices are communicating successfully.

## Conclusion

All three connectivity tests were successful, with four packets received and zero packet loss in each test.

This confirmed that PC0, PC1, and EDGE-ROUTER can communicate successfully within the configured network.
