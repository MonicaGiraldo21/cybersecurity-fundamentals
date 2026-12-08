# 🌐 Dual-Stack Cisco Network

I completed this Cisco Networking Academy skills assessment as part of my Certificate IV in Cyber Security at North Metropolitan TAFE. I planned the addressing for two local networks, configured Cisco devices and client PCs, and verified connectivity over both IPv4 and IPv6.

## 🎯 Lab Objective

Build a network where devices on two LANs can communicate using both IP versions. Configure SSH for remote administration of the router.

## 🛠️ Addressing and Device Configuration

- **IPv4 subnetting.** I divided the assigned IPv4 address space into two subnets based on the host requirements. I documented the subnet masks and assigned addresses to the router interfaces, switch management interface, and client PCs.
- **IPv6 addressing.** I assigned a separate IPv6 prefix to each LAN and configured IPv6 addresses and default gateways on the client PCs.
- **Device management.** I configured the switch’s management interface and enabled SSH on the router for encrypted remote administration.

## 🧪 Verification and Results

I used `ipconfig /all` on the client PCs to record their network settings and check them against my addressing plan. I then ran separate IPv4 and IPv6 ping tests between the devices listed in the assessment.

The recorded tests passed for both protocols, confirming that the tested endpoints could communicate across the two LANs over IPv4 and IPv6.

## 💡 What I Learned

An addressing plan gives me a reference for configuring devices and tracing errors. In a dual-stack network, I verify IPv4 and IPv6 separately because each protocol has its own addressing and gateway settings.

[← Back to Cybersecurity Fundamentals](../README.md)
