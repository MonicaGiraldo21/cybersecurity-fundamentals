# 🔥 Linux Firewalls and Cisco Access Control Lists

I completed this lab as part of my Certificate IV in Cyber Security at North Metropolitan TAFE. I worked with two types of traffic filtering: a host firewall on a CentOS 8 virtual machine and an extended access control list (ACL) on a Cisco router in Packet Tracer.

## 🐧 CentOS 8 — Controlling SSH Access

I used a CentOS 8 virtual machine with a bridged network adapter and tested remote access from another lab machine using PuTTY. I used `firewall-cmd --list-all` to inspect the firewall zone and its allowed services, and `systemctl status sshd` to check whether the SSH service was running.


<img width="594" height="398" alt="image" src="https://github.com/user-attachments/assets/54d19766-fe6c-45e5-8527-1ba481702903" />

The lab compared three firewall states:

1. **SSH allowed by service name.** The firewall permits new SSH connections over TCP port 22.
2. **SSH removed from the allowed services.** New SSH connections are blocked even while `sshd` is running.
3. **TCP port 22 allowed explicitly.** The firewall permits SSH traffic again through a port rule.

   <img width="822" height="333" alt="image" src="https://github.com/user-attachments/assets/4ddeac75-a948-4c7d-96bf-a62e71a8aacb" />


   <img width="575" height="152" alt="image" src="https://github.com/user-attachments/assets/eef9b5d2-77a4-459f-81f5-d14ed2a3602f" />


   <img width="855" height="120" alt="image" src="https://github.com/user-attachments/assets/afd057d6-fa3b-4a48-9f89-e09ab27fb9a6" />


   <img width="834" height="119" alt="image" src="https://github.com/user-attachments/assets/d7f9c0b7-8d71-416f-9669-686eca751bbd" />



   

This exercise showed why checking the service and checking the firewall are separate troubleshooting steps. A service can be listening while the firewall blocks incoming connections.

## 🌐 Cisco Packet Tracer — Filtering HTTP Traffic

I configured an extended ACL on a Cisco router to block HTTP traffic from the client subnet to the lab web server. The deny entry matched the source subnet, the destination server, and TCP destination port 80. A broader permit entry followed it to allow other IP traffic.

Cisco IOS applies the first matching ACL entry. The HTTP deny entry had to come before the broader permit entry so it could match the intended traffic.


<img width="725" height="98" alt="image" src="https://github.com/user-attachments/assets/fb90f7bf-41e4-4dc0-8f5f-97ce82ed63c5" />


<img width="725" height="123" alt="image" src="https://github.com/user-attachments/assets/20174fa3-25ea-4ba2-b60d-16075959522f" />



## 🧪 Verification Plan

- **CentOS:** Attempt a new PuTTY connection after each firewall change. Compare the connection result with the status of `sshd`.
- **Cisco ACL:** Confirm that the website is reachable before applying the ACL. After applying it, repeat the browser test and ping the server. The expected result is that HTTP fails while the server still responds to ICMP.


  <img width="578" height="270" alt="image" src="https://github.com/user-attachments/assets/67e7b845-ad2e-4251-92a7-bd0be27f5f27" />


## 💡 What I Learned

When troubleshooting access, I check three things: whether the host is reachable, whether the service is running, and whether the firewall permits the service’s protocol and port. Each check answers a different question about where the connection could be failing.

[← Back to Cybersecurity Fundamentals](../README.md)
