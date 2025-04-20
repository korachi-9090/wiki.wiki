# Module: Advanced Switching

This module covers enterprise switching technologies, focusing on VLANs, trunking, and Spanning Tree Protocol, which are essential for building scalable and resilient switched networks.

## Module Overview

Enterprise networks require segmentation, redundancy, and efficient traffic flow. This module teaches you how to implement these features using Cisco switches, including VLAN configuration, trunking protocols, and loop prevention mechanisms.

## Topics Covered

* [[VLAN Configuration|Topic-VLAN-Configuration]]
* [[Trunk Protocols|Topic-Trunk-Protocols]]
* [[Inter-VLAN Routing|Topic-Inter-VLAN-Routing]]
* [[Spanning Tree Protocol|Topic-Spanning-Tree-Protocol]]
* [[EtherChannel|Topic-EtherChannel]]

## Key Concepts

### Network Segmentation with VLANs

Virtual Local Area Networks (VLANs) allow network administrators to create separate broadcast domains within a switched network. This improves security, reduces congestion, and helps organize network resources logically instead of physically.

### Trunk Links

Trunk links carry traffic from multiple VLANs across a single physical connection. They use tagging protocols (802.1Q or ISL) to identify which VLAN each frame belongs to, allowing switches to maintain VLAN separation across the network infrastructure.

### Spanning Tree Protocol (STP)

STP prevents loops in redundant switch topologies by placing certain interfaces in a blocking state. This creates a loop-free logical topology while maintaining physical redundancy for fault tolerance.

## Hands-on Activities

* [[Creating and Assigning VLANs|Activity-Creating-and-Assigning-VLANs]]
* [[Configuring 802.1Q Trunks|Activity-Configuring-802.1Q-Trunks]]
* [[Setting Up Router-on-a-Stick|Activity-Setting-Up-Router-on-a-Stick]]
* [[Implementing Rapid PVST|Activity-Implementing-Rapid-PVST]]
* [[Configuring EtherChannel|Activity-Configuring-EtherChannel]]

## Related Terms

* [[VLAN|Term-VLAN]] - Virtual Local Area Network
* [[Trunk Port|Term-Trunk-Port]] - Switch port that carries multiple VLANs
* [[802.1Q|Term-802.1Q]] - IEEE standard for VLAN tagging
* [[STP|Term-STP]] - Spanning Tree Protocol
* [[RSTP|Term-RSTP]] - Rapid Spanning Tree Protocol
* [[BPDU|Term-BPDU]] - Bridge Protocol Data Unit

## Visual References

* [[VLAN Implementation|Diagram-VLAN-Implementation]]
* [[Trunk Configuration|Diagram-Trunk-Configuration]]
* [[STP States|Diagram-STP-States]]

## Assessment

* Complete [[Configuring VLANs and Trunking|Lab-Configuring-VLANs-and-Trunking]]
* Complete [[Implementing Inter-VLAN Routing|Lab-Implementing-Inter-VLAN-Routing]]
* Complete [[Troubleshooting STP Issues|Lab-Troubleshooting-STP-Issues]]

## Practical Scenarios

### Enterprise VLAN Implementation

Imagine you're tasked with implementing VLANs for a company with the following departments:
- Management (VLAN 10)
- Sales (VLAN 20)
- Engineering (VLAN 30)
- Guest Network (VLAN 40)

Each department needs to communicate with servers in the Data Center (VLAN 100). How would you configure the switches and routers to enable this communication while maintaining appropriate isolation?

### Redundant Switch Design

Design a network with four access switches connected to two distribution switches. How would you implement STP to ensure optimal traffic flow and redundancy? What would happen if one of the distribution switches failed?

---

[[Back to Course: Cisco Networking II|Course-Cisco-Networking-II]] | [[Next Module: Dynamic Routing Protocols|Module-Dynamic-Routing-Protocols]]