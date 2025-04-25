# Network Models and OSI
This topic covers the fundamental frameworks for understanding how networks operate, with special focus on the OSI (Open Systems Interconnection) reference model.

## Overview
Network models provide a conceptual framework for understanding the complex interactions and operations of computer networks. These models break down network communications into distinct layers, making it easier to understand, standardize, and troubleshoot network operations.

## The OSI Reference Model
The OSI (Open Systems Interconnection) model is a conceptual framework that standardizes network communication functions into seven distinct layers. Each layer serves a specific purpose and interacts with the layers directly above and below it.

### Layer 7: Application
- Provides network services directly to end-users
- Examples: HTTP, FTP, SMTP, DNS
- Security concerns: Application vulnerabilities, authentication issues

### Layer 6: Presentation
- Handles data translation, encryption, and compression
- Examples: SSL/TLS, JPEG, MPEG
- Security concerns: Weak encryption, improper data handling

### Layer 5: Session
- Manages connections and sessions between applications
- Examples: NetBIOS, RPC
- Security concerns: Session hijacking, unauthorized access

### Layer 4: Transport
- Ensures reliable data delivery between hosts
- Examples: TCP, UDP
- Security concerns: Port scanning, DoS attacks, improper segmentation

### Layer 3: Network
- Handles logical addressing and routing
- Examples: IP, ICMP, routing protocols
- Security concerns: IP spoofing, routing attacks

### Layer 2: Data Link
- Manages physical addressing and access to media
- Examples: Ethernet, MAC addresses, switches
- Security concerns: MAC spoofing, ARP poisoning

### Layer 1: Physical
- Transmits raw bit streams over physical medium
- Examples: Cables, hubs, signals
- Security concerns: Tapping, interference, physical access

## TCP/IP Model
While the OSI model is theoretical, the TCP/IP model is the practical implementation used in today's networks.

- Application Layer (Comparable to OSI layers 5-7)
- Transport Layer (Comparable to OSI layer 4)
- Internet Layer (Comparable to OSI layer 3)
- Network Interface Layer (Comparable to OSI layers 1-2)

## Practical Applications
Understanding these models helps cybersecurity professionals:
- Identify at which layer specific attacks operate
- Implement appropriate security controls for each layer
- Troubleshoot network issues systematically
- Communicate effectively about network concerns

## Hands-on Examples
- Mapping network traffic to appropriate OSI layers
- Observing how data is encapsulated as it moves down the model
- Using Wireshark to view headers from different layers

## Related Topics
* [[TCP/IP Protocol Suite]]
* [[Network Devices]]
* [[Network Protocol]]

## Key Terms
* [[Encapsulation]]
* [[Protocol]]
* [[PDU (Protocol Data Unit)]]

---
[[Module-Basic-Networking-Concepts|Back to Basic Networking Concepts]]