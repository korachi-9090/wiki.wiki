# Lab: Configuring VLANs and Trunking

## Overview

This hands-on lab will guide you through the process of configuring Virtual Local Area Networks (VLANs) and trunk links in a Cisco switched network. You'll create multiple VLANs, assign ports to those VLANs, and establish trunk links between switches to carry traffic from multiple VLANs.

## Learning Objectives

By the end of this lab, you will be able to:
1. Create and name VLANs on Cisco switches
2. Assign access ports to specific VLANs
3. Configure 802.1Q trunk links between switches
4. Verify VLAN and trunk configurations
5. Troubleshoot common VLAN issues

## Prerequisites

* [[VLAN|Term-VLAN]] concepts
* [[Trunk Port|Term-Trunk-Port]] concepts
* Basic Cisco IOS command line knowledge

## Required Materials

* GNS3 or Cisco Packet Tracer with the lab topology file
* Two or more Cisco switches (virtual or physical)
* Several virtual PCs or hosts
* Lab worksheet (provided)

## Estimated Time

90 minutes

## Network Topology

```
                  Trunk Link
+-------------+---------------+-------------+
|  Switch 1   |               |  Switch 2   |
+-------------+               +-------------+
| F0/1  F0/2  |               | F0/1  F0/2  |
+--+-----+----+               +--+-----+----+
   |     |                       |     |
   |     |                       |     |
+--+--+  +--+--+              +--+--+  +--+--+
| PC1 |  | PC2 |              | PC3 |  | PC4 |
+-----+  +-----+              +-----+  +-----+
VLAN 10  VLAN 20              VLAN 10  VLAN 20
```

## Lab Setup

1. Open GNS3 or Packet Tracer and load the provided lab topology file
2. Ensure all devices are powered on and ready for configuration
3. Verify basic connectivity between the switches

## Lab Tasks

### Part 1: Creating VLANs

1. Access Switch 1 command line and enter global configuration mode:
   ```
   Switch1> enable
   Switch1# configure terminal
   ```

2. Create and name VLANs:
   ```
   Switch1(config)# vlan 10
   Switch1(config-vlan)# name MANAGEMENT
   Switch1(config-vlan)# exit
   Switch1(config)# vlan 20
   Switch1(config-vlan)# name SALES
   Switch1(config-vlan)# exit
   Switch1(config)# vlan 30
   Switch1(config-vlan)# name ENGINEERING
   Switch1(config-vlan)# exit
   ```

3. Verify VLAN creation:
   ```
   Switch1(config)# exit
   Switch1# show vlan brief
   ```

4. Repeat the same VLAN creation steps on Switch 2

### Part 2: Assigning Ports to VLANs

1. Configure access ports on Switch 1:
   ```
   Switch1# configure terminal
   Switch1(config)# interface fastEthernet 0/1
   Switch1(config-if)# switchport mode access
   Switch1(config-if)# switchport access vlan 10
   Switch1(config-if)# exit
   Switch1(config)# interface fastEthernet 0/2
   Switch1(config-if)# switchport mode access
   Switch1(config-if)# switchport access vlan 20
   Switch1(config-if)# exit
   ```

2. Configure access ports on Switch 2:
   ```
   Switch2# configure terminal
   Switch2(config)# interface fastEthernet 0/1
   Switch2(config-if)# switchport mode access
   Switch2(config-if)# switchport access vlan 10
   Switch2(config-if)# exit
   Switch2(config)# interface fastEthernet 0/2
   Switch2(config-if)# switchport mode access
   Switch2(config-if)# switchport access vlan 20
   Switch2(config-if)# exit
   ```

### Part 3: Configuring Trunk Links

1. Configure the trunk port on Switch 1:
   ```
   Switch1# configure terminal
   Switch1(config)# interface gigabitEthernet 0/1
   Switch1(config-if)# switchport mode trunk
   Switch1(config-if)# switchport trunk allowed vlan all
   Switch1(config-if)# exit
   ```

2. Configure the trunk port on Switch 2:
   ```
   Switch2# configure terminal
   Switch2(config)# interface gigabitEthernet 0/1
   Switch2(config-if)# switchport mode trunk
   Switch2(config-if)# switchport trunk allowed vlan all
   Switch2(config-if)# exit
   ```

### Part 4: Verifying Configuration

1. Verify VLAN assignments:
   ```
   Switch1# show vlan brief
   Switch2# show vlan brief
   ```

2. Verify trunk configuration:
   ```
   Switch1# show interfaces trunk
   Switch2# show interfaces trunk
   ```

3. Verify connectivity:
   - PCs in the same VLAN should be able to ping each other (PC1 can ping PC3, PC2 can ping PC4)
   - PCs in different VLANs should not be able to communicate without a router

## Troubleshooting

* **Issue:** Unable to see VLANs on the second switch
  **Solution:** Check if VTP domain names match or if VLANs were manually created on both switches

* **Issue:** Trunk link not establishing
  **Solution:** Verify that both ends of the link are configured as trunk ports with matching allowed VLANs

* **Issue:** Devices in the same VLAN cannot communicate across switches
  **Solution:** Verify trunk configuration and ensure the VLAN is allowed on the trunk

## Additional Challenges

1. Add VLAN 30 (ENGINEERING) and assign ports to it
2. Configure Voice VLAN for IP phones
3. Restrict certain VLANs from traversing the trunk link
4. Configure a native VLAN other than VLAN 1

## Conclusion

In this lab, you've successfully configured VLANs and trunk links in a switched network. You've learned how to create VLANs, assign ports to VLANs, and establish trunk links to carry traffic from multiple VLANs across switches.

## Next Steps

* [[Implementing Inter-VLAN Routing|Lab-Implementing-Inter-VLAN-Routing]]
* [[Configuring VTP|Lab-Configuring-VTP]]

---

[[Back to Module: Advanced Switching|Module-Advanced-Switching]]