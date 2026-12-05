# Network Troubleshooting Guide

## Project Overview

This project demonstrates practical Windows networking troubleshooting skills through simulated IT Support scenarios.

The primary objective is to understand how to diagnose common network connectivity problems using Windows Command Prompt and PowerShell.

## Technologies & Tools Used

- Windows 10/11
- Command Prompt (CMD)
- Windows PowerShell
- IPv4
- DNS
- DHCP
- ICMP
- TCP/IP
- Network Troubleshooting Commands

## Ticket #1001: Wi-Fi Connected but No Internet

### Problem Description

A user reports that their computer is connected to Wi-Fi but cannot access the Internet.

### Possible Causes

- Incorrect IP configuration
- Default Gateway issue
- DHCP problem
- DNS resolution failure
- Connectivity or application-related issue

### Troubleshooting Commands

**1. IP Configuration**

```cmd
ipconfig /all
```

Purpose: Check IPv4 address, subnet mask, default gateway, DNS server and DHCP status.

**2. Local TCP/IP Stack Test**

```cmd
ping 127.0.0.1
```

Result: Successful.

**3. Default Gateway Connectivity**

```cmd
ping 192.168.1.1
```

Result: Successful, 0% packet loss.

**4. External IP Connectivity**

```cmd
ping 1.1.1.1
```

Result: Successful, 0% packet loss.

**5. DNS Resolution Test**

```cmd
nslookup google.com
```

Result: DNS resolution successful using Google Public DNS (8.8.8.8).

**6. TCP Port 443 Connectivity**

```powershell
Test-NetConnection google.com -Port 443
```

Result:

```text
TcpTestSucceeded : True
```

## Initial Findings

- Local TCP/IP stack test passed.
- Default gateway was reachable.
- External IP connectivity was successful.
- DNS resolution was successful.
- TCP connectivity to port 443 was successful.

  
## Root Cause Analysis

**Root Cause Status:** Not Identified.

The reported issue could not be reproduced on the tested Windows computer.

The initial tests showed successful connectivity to the default gateway, external IP address, DNS server and TCP port 443.

Further investigation on the affected user's device is required to identify the actual root cause.

**Ticket Status:** Pending Further Investigation.


## Conclusion

The initial tests did not indicate an obvious basic IP configuration, gateway, DNS or TCP port 443 connectivity failure on the tested Windows computer.

Further investigation would be necessary to identify browser-specific, proxy, VPN, firewall or application-related issues.


## Troubleshooting Evidence (Screenshots)

The following screenshots show the results of the network troubleshooting tests performed during this practice.

### 1. IP Configuration
![IP Configuration](Ticket-1001/IP%20configuration%20-%20ipconfig%20all.png)

### 2. Loopback Connectivity Test
![Loopback Test](Ticket-1001/Loopback%20connectivity%20test.png)

### 3. Default Gateway Ping Test
![Gateway Ping](Ticket-1001/Default%20gateway%20ping%20test.png)

### 4. External IP Connectivity Test
![External IP Test](Ticket-1001/External%20IP%20connectivity%20test.png)

### 5. DNS Resolution Test
![DNS Resolution](Ticket-1001/DNS%20resolution%20test%20(%60nslookup%60).png)

### 6. TCP Port 443 Connectivity Test
![TCP Port 443 Test](Ticket-1001/TCP%20port%20443%20connectivity%20test.png)

## Learning Outcomes

Through this practical exercise, I learned how to:

- Inspect Windows IP configurations.
- Test local and external network connectivity.
- Identify DNS resolution results.
- Verify TCP connectivity.
- Follow a structured troubleshooting methodology.
- Document technical findings.

## Project Type

Personal Home Lab / Simulated IT Support Practice.

This project is for educational and portfolio purposes. It does not represent professional employment experience.
