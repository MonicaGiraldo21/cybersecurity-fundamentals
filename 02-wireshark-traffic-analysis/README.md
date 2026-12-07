# Wireshark Network Traffic Analysis

## Project Overview

This project documents practical network traffic analysis exercises completed as part of my Certificate IV in Cyber Security studies.

The lab explored how network traffic can be captured, inspected and analysed using Wireshark, with a focus on network protocols, encryption and Man-in-the-Middle (MITM) risks.

## Objectives

- Understand Man-in-the-Middle attacks.
- Identify network protocols and their associated ports.
- Analyse captured Telnet and SSH traffic.
- Compare unencrypted HTTP with encrypted HTTPS.
- Examine QUIC and TLS 1.3.
- Analyse TFTP packet captures and file transfers.
- Understand the security risks of transmitting data without encryption.

## Tools and Technologies

- Wireshark
- TCP/IP
- Ethernet
- Telnet
- SSH
- HTTP / HTTPS
- TLS 1.3
- QUIC
- FTP / TFTP

## Practical Exercises and Findings

### 1. Man-in-the-Middle (MITM)

Studied how attackers can position themselves between communicating devices to intercept or potentially modify network traffic.

Examined techniques including:
- ARP poisoning
- DNS hijacking
- Routing protocol attacks
- Wireless deauthentication

### 2. Telnet Traffic Analysis

Analysed a sample Telnet packet capture using Wireshark.

Findings:
- Telnet uses TCP port 23.
- Telnet traffic is transmitted without encryption.
- Following a TCP stream can reveal readable session information.
- Unencrypted communication can expose sensitive information.

### 3. SSH Traffic Analysis

Captured an SSH session and examined its traffic in Wireshark.

Findings:
- SSH uses TCP port 22.
- SSH encrypts communication between client and server.
- Packet capture was possible, but the session contents were not readable in the analysed stream.

### 4. HTTP and HTTPS Analysis

Compared HTTP and HTTPS traffic using Wireshark.

Findings:
- HTTP commonly uses TCP port 80.
- HTTPS commonly uses TCP port 443.
- HTTP traffic in the sample exercise was readable in Wireshark.
- HTTPS traffic was protected by TLS encryption.
- TLS provides confidentiality, authentication and integrity.

### 5. QUIC and TLS 1.3

Examined QUIC traffic using Wireshark.

Findings:
- QUIC operates over UDP.
- QUIC supports encrypted communication.
- The analysed Client Hello information identified TLS 1.3.

### 6. TFTP Packet Analysis

Analysed a sample TFTP packet capture.

Identified protocols at different network layers:

| Layer | Protocol |
|---|---|
| Network | IPv4 |
| Transport | UDP |
| Application | TFTP |

Also examined packet information and the process of exporting transferred objects from Wireshark.

## Security Lessons

This practical work demonstrated why encryption is essential for protecting network communications.

Key lessons:
- Unencrypted protocols can expose sensitive information.
- SSH provides stronger protection than Telnet.
- HTTPS protects web traffic using TLS.
- Packet analysis helps identify communication protocols and potential security weaknesses.
- Network monitoring is an important part of cybersecurity investigation.

## Skills Demonstrated

- Network traffic analysis
- Packet inspection
- Protocol identification
- TCP stream analysis
- Understanding encryption
- Network security awareness
- Wireshark filtering and investigation

## Learning Context

Based on practical exercises completed during Certificate IV in Cyber Security studies.

This portfolio report is a sanitised, independently written summary of the lab work.


## Practical Lab Screenshots

The following screenshots demonstrate my hands-on experience analysing network traffic using Wireshark.

### 1. Telnet Packet Analysis
![Telnet Traffic](01-telnet-packet-list.webp)

### 2. Telnet Session Analysis
![Telnet Session](02-telnet-session.webp)

### 3. Network Commands
![Network Commands](03-terminal-ping-and-commands.webp)

### 4. TCP Stream Analysis
![TCP Stream](04-tcp-stream-analysis.webp)

### 5. HTTP Traffic Analysis
![HTTP Analysis](05-http-request-response.webp)

### 6. TLS Traffic Analysis
![TLS Analysis](06-tls-packet-analysis.webp)

### 7. Encrypted TCP Stream
![Encrypted TCP](07-encrypted-tcp-stream.webp)

### 8. QUIC Traffic Analysis
![QUIC Analysis](08-quic-packet-analysis.webp)

