# Module: Firewall Fundamentals

This module introduces the core concepts of network firewalls, their types, and how they protect networks by enforcing access control policies and traffic monitoring.

## Module Overview

Firewalls are the first line of defense in network security. This module covers the principles of firewall operation, different types of firewalls, and practical implementation using pfSense. You'll learn how to create and manage firewall rules to control traffic flow and secure a network.

## Topics Covered

* [[Firewall Concepts and Architecture|Topic-Firewall-Concepts]]
* [[Types of Firewalls|Topic-Firewall-Types]]
* [[Firewall Rule Design|Topic-Firewall-Rule-Design]]
* [[pfSense Firewall Implementation|Topic-pfSense-Implementation]]
* [[Firewall Testing and Validation|Topic-Firewall-Testing]]

## Key Concepts

### What is a Firewall?

A firewall is a network security device that monitors and filters incoming and outgoing network traffic based on an organization's previously established security policies. It acts as a barrier between a trusted internal network and untrusted external networks, such as the Internet.

### Firewall Functions

* **Access Control**: Permits or denies network traffic based on rules
* **Packet Filtering**: Examines packets and determines if they should be allowed
* **Stateful Inspection**: Tracks the state of active connections
* **Network Address Translation (NAT)**: Hides internal IP addresses from external networks
* **Virtual Private Network (VPN) Support**: Enables secure remote access
* **Logging and Monitoring**: Records traffic information for analysis

### Firewall Placement

Firewalls can be placed at different points in a network:

* **Perimeter Firewalls**: Located at the boundary between internal and external networks
* **Internal Firewalls**: Positioned between different segments of an internal network
* **Host-based Firewalls**: Installed on individual devices
* **Cloud Firewalls**: Protect cloud-based resources and applications

## Types of Firewalls

### Packet Filtering Firewalls

The most basic type that examines packets in isolation based on predefined rules, typically using:
* Source and destination IP addresses
* Source and destination ports
* Protocol (TCP, UDP, ICMP)

### Stateful Inspection Firewalls

Keeps track of the state of active connections and makes decisions based on context:
* Maintains a state table of legitimate connections
* More intelligent than simple packet filtering
* Can prevent many types of attacks that packet filters cannot

### Proxy Firewalls (Application-Level Gateways)

Acts as an intermediary between clients and servers:
* Inspects traffic at the application layer
* Provides deep content inspection
* Can filter specific types of content or commands
* Often used for web filtering and content control

### Next-Generation Firewalls (NGFW)

Modern firewalls combine multiple security functions:
* Traditional firewall capabilities
* Intrusion Prevention System (IPS)
* Deep packet inspection
* Application awareness and control
* User identity integration
* Threat intelligence

## Hands-on Activities

* [[Installing pfSense on Virtual Machine|Activity-Installing-pfSense]]
* [[Configuring Network Interfaces in pfSense|Activity-Configuring-pfSense-Interfaces]]
* [[Creating Basic Firewall Rules|Activity-Creating-Basic-Firewall-Rules]]
* [[Testing Firewall Rule Effectiveness|Activity-Testing-Firewall-Rules]]
* [[Implementing NAT on pfSense|Activity-Implementing-NAT]]

## Related Terms

* [[Firewall|Term-Firewall]] - Network security system that monitors and controls traffic
* [[Stateful Firewall|Term-Stateful-Firewall]] - Firewall that tracks connection states
* [[DMZ|Term-DMZ]] - Demilitarized Zone network segment
* [[NAT|Term-NAT]] - Network Address Translation
* [[VPN|Term-VPN]] - Virtual Private Network
* [[IPS|Term-IPS]] - Intrusion Prevention System

## Visual References

* [[Firewall Architecture|Diagram-Firewall-Architecture]]
* [[Firewall Rule Processing|Diagram-Firewall-Rule-Processing]]
* [[Defense in Depth|Diagram-Defense-in-Depth]]

## Assessment

* Complete [[Setting Up pfSense Firewall|Lab-Setting-Up-pfSense-Firewall]]
* Complete [[Configuring Firewall Rules|Lab-Configuring-Firewall-Rules]]
* Complete [[Testing Firewall Security|Lab-Testing-Firewall-Security]]

---

[[Back to Course: Network Security Essentials|Course-Network-Security-Essentials]] | [[Next Module: Network Access Control|Module-Network-Access-Control]]