# 🌐 NAT and Port Address Translation

I completed this Cisco Packet Tracer lab as part of my Certificate IV in Cyber Security at North Metropolitan TAFE. The lab compared two ways to configure Port Address Translation (PAT) on Cisco routers.

## 🎯 Lab Objective

Allow multiple devices on an internal network to share outside IPv4 addresses. PAT uses port numbers to distinguish connections that share the same address.

## 🛠️ Configurations

- **PAT with an address pool:** The router translates eligible internal traffic using addresses from a configured pool. Multiple connections can share an address from that pool.
- **Interface-based PAT:** The router uses its outside interface address for translation. Internal devices share that address when they connect to external services.

## 🧪 Verification

The lab calls for generating traffic from internal clients and checking the router’s translation table with `show ip nat translations`. The expected result is to see how each client’s private address and port map to a translated address and port.

[← Back to Cybersecurity Fundamentals](../README.md)
