# Course: Network Security Essentials

This course introduces the fundamental concepts, tools, and techniques used to secure network infrastructure in small to medium-sized environments. Students will gain hands-on experience implementing a variety of security controls including firewalls, VPNs, intrusion detection systems, and traffic analysis tools.

## Course Overview

**Course Code:** CIS 274  
**Credits:** 5  
**Format:** 30% Lecture / 70% Lab-Based  
**Duration:** 10 Weeks  
**Primary Lab:** Build a complete secured network with pfSense, VPN, and IDS implementation  

This hands-on course focuses on practical implementation of network security controls using industry-standard tools and best practices. Students will learn to deploy and configure pfSense as a firewall/router, set up VPN tunnels, implement intrusion detection systems, and analyze network traffic for security threats.

## Course Modules

* [[Network Security Fundamentals|Module-Network-Security-Fundamentals]]
* [[Firewall Implementation|Module-Firewall-Implementation]]
* [[Network Address Translation and Port Forwarding|Module-NAT-Port-Forwarding]]
* [[Virtual Private Networks|Module-Virtual-Private-Networks]]
* [[Intrusion Detection Systems|Module-Intrusion-Detection-Systems]]
* [[Traffic Analysis and Packet Inspection|Module-Traffic-Analysis]]
* [[Secure Network Design|Module-Secure-Network-Design]]

## Weekly Breakdown

### Week 1: Introduction to Network Security Concepts
* CIA triad (Confidentiality, Integrity, Availability)
* Defense in depth strategies
* Security zones and network segmentation
* DMZ implementation concepts
* **Lab:** [[Security Zones and DMZ Mapping|Lab-Security-Zones-DMZ]]

### Week 2: Introduction to pfSense Firewall
* pfSense architecture and features
* Installation and initial setup
* Interface configuration
* Dashboard and monitoring
* **Lab:** [[pfSense Installation and Configuration|Lab-pfSense-Installation]]

### Week 3: Firewall Rules and NAT
* Firewall rule creation and evaluation order
* Best practices for firewall policy design
* Network Address Translation (NAT) concepts
* Port forwarding implementation
* **Lab:** [[Firewall Rules and NAT Configuration|Lab-Firewall-Rules-NAT]]

### Week 4: DHCP, DNS, and Logging in pfSense
* DHCP server configuration
* DNS resolver/forwarder setup
* System and service logs
* Log analysis and monitoring
* **Lab:** [[Network Services and Logging|Lab-Network-Services-Logging]]

### Week 5: VPN Technologies Overview
* VPN concepts and protocols
* OpenVPN architecture
* Client configuration and distribution
* Authentication methods
* **Lab:** [[OpenVPN Remote Access Configuration|Lab-OpenVPN-Remote-Access]]

### Week 6: IPsec VPN Implementation
* IPsec protocols and modes
* Site-to-site VPN design
* Tunnel configuration
* Troubleshooting VPN connections
* **Lab:** [[Site-to-Site IPsec VPN Setup|Lab-Site-to-Site-IPsec]]

### Week 7: Intrusion Detection Concepts
* IDS vs. IPS technologies
* Signature-based detection
* Anomaly-based detection
* Snort/Suricata architecture
* **Lab:** [[IDS Implementation with Snort|Lab-IDS-Implementation]]

### Week 8: Network Traffic Analysis
* Packet capture techniques
* Protocol analysis with Wireshark
* Traffic baseline establishment
* Identifying suspicious traffic patterns
* **Lab:** [[Traffic Capture and Analysis|Lab-Traffic-Capture-Analysis]]

### Week 9: Secure Network Design
* Network architecture best practices
* Security control selection and placement
* Documentation standards
* Risk assessment considerations
* **Lab:** [[Secure Network Design Project|Lab-Secure-Network-Design]]

### Week 10: Final Project and Review
* Integration of security components
* Testing and validation techniques
* Security assessment reporting
* **Lab:** [[Comprehensive Network Security Implementation|Lab-Comprehensive-Security-Implementation]]

## Learning Outcomes

By the end of this course, you will be able to:

1. Explain core network security concepts including the CIA triad, defense in depth, and access control
2. Install and configure pfSense as a multi-purpose network security appliance
3. Create and manage firewall rules based on security policy requirements
4. Implement Network Address Translation (NAT) and port forwarding securely
5. Configure and troubleshoot both OpenVPN and IPsec VPN tunnels
6. Deploy intrusion detection systems using Snort or Suricata
7. Analyze network traffic to identify potential security threats
8. Apply network hardening techniques to reduce the attack surface
9. Design network topologies with appropriate security zones and controls
10. Document security implementations with proper diagrams and configuration details

## Key Terms

* [[CIA Triad|Term-CIA-Triad]]
* [[Defense in Depth|Term-Defense-in-Depth]]
* [[Firewall|Term-Firewall]]
* [[Network Address Translation|Term-NAT]]
* [[Virtual Private Network|Term-VPN]]
* [[Intrusion Detection System|Term-IDS]]
* [[Demilitarized Zone|Term-DMZ]]
* [[Access Control List|Term-ACL]]
* [[OpenVPN|Term-OpenVPN]]
* [[IPsec|Term-IPsec]]

## Lab Exercises

* [[Security Zones and DMZ Mapping|Lab-Security-Zones-DMZ]]
* [[pfSense Installation and Configuration|Lab-pfSense-Installation]]
* [[Firewall Rules and NAT Configuration|Lab-Firewall-Rules-NAT]]
* [[Network Services and Logging|Lab-Network-Services-Logging]]
* [[OpenVPN Remote Access Configuration|Lab-OpenVPN-Remote-Access]]
* [[Site-to-Site IPsec VPN Setup|Lab-Site-to-Site-IPsec]]
* [[IDS Implementation with Snort|Lab-IDS-Implementation]]
* [[Traffic Capture and Analysis|Lab-Traffic-Capture-Analysis]]
* [[Secure Network Design Project|Lab-Secure-Network-Design]]
* [[Comprehensive Network Security Implementation|Lab-Comprehensive-Security-Implementation]]

## Required Tools

* [[pfSense|Tool-pfSense]] firewall/router platform
* [[VirtualBox|Tool-VirtualBox]] or [[VMware|Tool-VMware]] for virtualization
* [[Snort|Tool-Snort]] or [[Suricata|Tool-Suricata]] for intrusion detection
* [[Wireshark|Tool-Wireshark]] for packet capture and analysis
* [[OpenVPN|Tool-OpenVPN]] and [[IPsec|Tool-IPsec]] for VPN tunneling

## Assessment Components

* Weekly Labs & Security Reports (40%)
* Midterm Practical - pfSense Firewall Setup (20%)
* Final Project - Secured Network Build (30%)
* Participation & Lab Engagement (10%)

## Certification Alignment

This course content aligns with portions of the CompTIA Security+ and CySA+ certification exams, particularly in the areas of network security, firewalls, VPNs, and intrusion detection systems.

## Additional Resources

* [[pfSense Documentation|Resource-pfSense-Documentation]]
* [[Snort Rule Writing Guide|Resource-Snort-Rule-Writing]]
* [[Wireshark Packet Analysis Tutorial|Resource-Wireshark-Analysis]]
* [[VPN Troubleshooting Guide|Resource-VPN-Troubleshooting]]
* [[Network Security Design Patterns|Resource-Security-Design-Patterns]]

---

[[Back to Quarter 2|Quarter-2-Networking-Deep-Dive-and-Security-Basics]] | [[Previous Course: Cisco Networking II|Course-Cisco-Networking-II]] | [[Next Course: Windows Server Fundamentals|Course-Windows-Server-Fundamentals]]