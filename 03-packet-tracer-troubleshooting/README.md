# 🌐 IPv4 and IPv6 Troubleshooting

I completed this Cisco Packet Tracer lab as part of my Certificate IV in Cyber Security at North Metropolitan TAFE. I diagnosed two connectivity issues and verified that both were resolved.

## 🔍 Troubleshooting Results

### IPv4 — PC1 to PC3

The ping from PC1 to PC3 failed. I used traceroute to identify the last reachable hop, then compared the router settings with the lab addressing table. I found an incorrect IPv4 address on R2’s serial interface.


<img width="432" height="198" alt="image" src="https://github.com/user-attachments/assets/6bb9eb1c-491e-42a4-9de5-17e2a9ba365c" />

<img width="466" height="142" alt="image" src="https://github.com/user-attachments/assets/88595354-59f8-4c59-91cc-47bb54c5d18a" />

<img width="472" height="133" alt="image" src="https://github.com/user-attachments/assets/0e3b9205-bd78-4a6b-b408-ae9b69429dfc" />




**Result:** After correcting the address, I repeated the ping and confirmed that PC1 could reach PC3.

<img width="432" height="198" alt="image" src="https://github.com/user-attachments/assets/86595a46-536f-4b2d-9013-9010c609652d" />

### IPv6 — PC2 to PC4

The ping from PC2 to PC4 failed. I checked PC4’s network settings and found that its IPv6 default gateway did not match the addressing table.


<img width="488" height="151" alt="image" src="https://github.com/user-attachments/assets/809edb1c-f8ad-49f7-8798-065199505f96" />


<img width="435" height="114" alt="image" src="https://github.com/user-attachments/assets/db525252-a861-45d0-b8ec-ba31cd8b26a2" />


**Result:** After updating the default gateway, I repeated the ping and confirmed that PC2 could reach PC4 over IPv6.


<img width="622" height="447" alt="image" src="https://github.com/user-attachments/assets/be626a72-f330-4c5c-978d-1165d936eec2" />


## 💡 What I Learned

Ping helped me confirm each connectivity issue, and traceroute helped me narrow down where to look for the IPv4 fault. The addressing table gave me a reference for checking device settings, and repeating the original tests confirmed each fix.

[← Back to Cybersecurity Fundamentals](../README.md)
