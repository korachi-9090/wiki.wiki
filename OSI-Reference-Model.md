# OSI Reference Model
The Open Systems Interconnection (OSI) model is a conceptual framework that standardizes network communication functions into seven distinct layers. It was developed by the International Organization for Standardization (ISO) in 1984 to promote interoperability between diverse communication systems.

## Purpose and Importance
The OSI model serves several critical functions in networking:
- Provides a standard framework for understanding network operations
- Breaks complex networking processes into manageable layers
- Facilitates modular design and troubleshooting
- Enables different vendors' products to interoperate
- Serves as a teaching tool and common language for networking professionals

## The Seven Layers
The OSI model divides network communication into seven hierarchical layers, each performing specific functions:

### Layer 7: Application Layer
- **Function**: Provides network services directly to end-user applications
- **Examples**: HTTP, HTTPS, FTP, SMTP, DNS, Telnet, SSH
- **PDU**: Data
- **Devices**: Gateways, application firewalls
- **Security Concerns**: Application vulnerabilities, data validation issues, authentication problems

### Layer 6: Presentation Layer
- **Function**: Translates, encrypts, and compresses data
- **Examples**: SSL/TLS, JPEG, MPEG, ASCII, EBCDIC
- **PDU**: Data
- **Devices**: Format converters
- **Security Concerns**: Weak encryption, improper data formatting, certificate issues

### Layer 5: Session Layer
- **Function**: Establishes, manages, and terminates connections between applications
- **Examples**: NetBIOS, RPC, SQL
- **PDU**: Data
- **Devices**: Session controllers
- **Security Concerns**: Session hijacking, unauthorized access

### Layer 4: Transport Layer
- **Function**: Ensures reliable end-to-end data delivery, segmentation, flow control
- **Examples**: TCP, UDP, SPX
- **PDU**: Segments (TCP) or Datagrams (UDP)
- **Devices**: Firewalls, load balancers
- **Security Concerns**: Port scanning, SYN flooding, connection hijacking

### Layer 3: Network Layer
- **Function**: Handles logical addressing and routing between networks
- **Examples**: IP, ICMP, OSPF, BGP
- **PDU**: Packets
- **Devices**: Routers, multilayer switches
- **Security Concerns**: IP spoofing, routing attacks, packet sniffing

### Layer 2: Data Link Layer
- **Function**: Manages physical addressing and access to the network medium
- **Examples**: Ethernet, PPP, HDLC, Frame Relay
- **PDU**: Frames
- **Devices**: Switches, bridges, NICs
- **Security Concerns**: MAC spoofing, ARP poisoning, VLAN hopping

### Layer 1: Physical Layer
- **Function**: Transmits raw bit streams over physical medium
- **Examples**: Ethernet cables, fiber optics, wireless signals
- **PDU**: Bits
- **Devices**: Hubs, repeaters, cables, connectors
- **Security Concerns**: Eavesdropping, physical tampering, signal interference

## Data Encapsulation
As data travels down the OSI model from sender to network:
1. User data begins at the Application layer
2. Each layer adds its header (and sometimes trailer) information
3. Original data becomes increasingly encapsulated with control information
4. At the receiving end, each layer strips off and processes its corresponding header

## Protocol Data Units (PDUs)
Each layer has a specific name for the data unit it handles:
- Application, Presentation, Session: Data
- Transport: Segments (TCP) or Datagrams (UDP)
- Network: Packets
- Data Link: Frames
- Physical: Bits

## Practical Application in Cybersecurity
Understanding the OSI model helps security professionals:
- Identify which layer an attack targets
- Implement appropriate security controls at each layer
- Troubleshoot security issues systematically
- Design defense-in-depth strategies across multiple layers

## Memory Aids
A common mnemonic for remembering the OSI layers from top to bottom:
- "**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing"
  - **A**pplication, **P**resentation, **S**ession, **T**ransport, **N**etwork, **D**ata Link, **P**hysical

From bottom to top:
- "**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way"
  - **P**hysical, **D**ata Link, **N**etwork, **T**ransport, **S**ession, **P**resentation, **A**pplication

## Related Topics
* [[Comparing OSI and TCP/IP]]
* [[TCP/IP Protocol Suite]]
* [[Security by OSI Layer]]
* [[Layer Analysis with Wireshark]]

## Key Terms
* [[Encapsulation]]
* [[Protocol Data Unit]]
* [[Headers and Trailers]]

---
[[Network Models and OSI|Back to Network Models and OSI]]