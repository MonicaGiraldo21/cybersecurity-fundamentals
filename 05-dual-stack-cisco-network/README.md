# 🌐 Dual-Stack Cisco Network

I completed this Cisco Networking Academy skills assessment as part of my Certificate IV in Cyber Security at North Metropolitan TAFE. I planned the addressing for two local networks, configured Cisco devices and client PCs, and verified connectivity over both IPv4 and IPv6.

## 🎯 Lab Objective

Build a network where devices on two LANs can communicate using both IP versions. Configure SSH for remote administration of the router.

## 🛠️ Addressing and Device Configuration

- **IPv4 subnetting.** I divided the assigned IPv4 address space into two subnets based on the host requirements. I documented the subnet masks and assigned addresses to the router interfaces, switch management interface, and client PCs.
- **IPv6 addressing.** I assigned a separate IPv6 prefix to each LAN and configured IPv6 addresses and default gateways on the client PCs.
<img width="1089" height="320" alt="image" src="https://github.com/user-attachments/assets/ae2f4605-fc48-4992-968f-5dc2fc96a8a5" />

<img width="1089" height="320" alt="image" src="https://github.com/user-attachments/assets/552c6261-d158-4a01-a8f9-df21370e961c" />


- **Device management.** I configured the switch’s management interface and enabled SSH on the router for encrypted remote administration.
   <img width="988" height="78" alt="image" src="https://github.com/user-attachments/assets/fed2fcb3-b8a9-410f-81fe-7f432be69dbd" />

  <img width="555" height="219" alt="image" src="https://github.com/user-attachments/assets/dc4aac73-f36a-4bff-b056-76625a61699b" />

  <img width="1014" height="105" alt="image" src="https://github.com/user-attachments/assets/13a2553f-3bf7-4e43-9fbe-5a4c89f09560" />



## 🧪 Verification and Results

I used `ipconfig /all` on the client PCs to record their network settings and check them against my addressing plan. I then ran separate IPv4 and IPv6 ping tests between the devices listed in the assessment.

The recorded tests passed for both protocols, confirming that the tested endpoints could communicate across the two LANs over IPv4 and IPv6.

<img width="402" height="167" alt="image" src="https://github.com/user-attachments/assets/18230817-762e-4e13-8d77-37adaf2ada70" />

<img width="394" height="126" alt="image" src="https://github.com/user-attachments/assets/38b97e4d-3ad0-45c8-97ef-6f527615f498" />
<img width="548" height="484" alt="image" src="https://github.com/user-attachments/assets/9b179604-5094-4c89-8edf-da5681a00cd4" />
<img width="532" height="290" alt="image" src="https://github.com/user-attachments/assets/98d1dbde-a4e1-4009-8484-5df1118eb351" />





## 💡 What I Learned

An addressing plan gives me a reference for configuring devices and tracing errors. In a dual-stack network, I verify IPv4 and IPv6 separately because each protocol has its own addressing and gateway settings.

[← Back to Cybersecurity Fundamentals](../README.md)
