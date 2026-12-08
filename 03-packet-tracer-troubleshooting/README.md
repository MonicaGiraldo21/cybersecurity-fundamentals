# 🌐 IPv4 and IPv6 Troubleshooting

I completed this Cisco Packet Tracer lab as part of my Certificate IV in Cyber Security at North Metropolitan TAFE. I diagnosed two connectivity issues and verified that both were resolved.

## 🔍 Troubleshooting Results

### IPv4 — PC1 to PC3

The ping from PC1 to PC3 failed. I used traceroute to identify the last reachable hop, then compared the router settings with the lab addressing table. I found an incorrect IPv4 address on R2’s serial interface.
<img width="432" height="198" alt="image" src="https://github.com/user-attachments/assets/6bb9eb1c-491e-42a4-9de5-17e2a9ba365c" />


**Result:** After correcting the address, I repeated the ping and confirmed that PC1 could reach PC3.

### IPv6 — PC2 to PC4

The ping from PC2 to PC4 failed. I checked PC4’s network settings and found that its IPv6 default gateway did not match the addressing table.

**Result:** After updating the default gateway, I repeated the ping and confirmed that PC2 could reach PC4 over IPv6.

## 💡 What I Learned

Ping helped me confirm each connectivity issue, and traceroute helped me narrow down where to look for the IPv4 fault. The addressing table gave me a reference for checking device settings, and repeating the original tests confirmed each fix.

[← Back to Cybersecurity Fundamentals](../README.md)
