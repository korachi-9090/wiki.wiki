# Topic: Spanning Tree Protocol

This topic covers Spanning Tree Protocol (STP), its operation, configuration, and variants used in enterprise networks to prevent switching loops while maintaining redundancy.

## What is Spanning Tree Protocol?

[[Spanning Tree Protocol|Term-STP]] is a Layer 2 protocol that ensures a loop-free topology in redundant switched networks. Without STP, redundant links between switches would create broadcast storms, MAC address table instability, and duplicate frame delivery - effectively bringing down the network.

## How STP Works

### Core Concepts

1. **Root Bridge Election**: Switches elect a root bridge (switch) using Bridge Protocol Data Units (BPDUs)
2. **Root Port Selection**: Each non-root switch selects one root port with the best path to the root bridge
3. **Designated Port Selection**: Each network segment selects one designated port
4. **Blocking State**: All other ports are placed in blocking state to prevent loops

### STP Port States

1. **Blocking**: Does not forward frames; listens for BPDUs
2. **Listening**: Transitional state; does not forward frames
3. **Learning**: Builds MAC table; does not forward frames
4. **Forwarding**: Normal operation; forwards frames
5. **Disabled**: Administratively shut down

### Spanning Tree Timers

* **Hello Time**: Interval between BPDU transmissions (default: 2 seconds)
* **Forward Delay**: Time spent in listening and learning states (default: 15 seconds)
* **Max Age**: Maximum time to store a BPDU (default: 20 seconds)

## STP Variants

### 802.1D (Original STP)

The original IEEE standard with slow convergence (30-50 seconds).

### 802.1w (Rapid STP)

Rapid Spanning Tree Protocol (RSTP) provides faster convergence (1-5 seconds) by:
* Reducing the number of port states from 5 to 3
* Introducing new port roles
* Using enhanced BPDU processing

### Per-VLAN Spanning Tree (PVST+)

Cisco proprietary protocol that runs a separate STP instance for each VLAN.

### Rapid Per-VLAN Spanning Tree (Rapid PVST+)

Combines RSTP's fast convergence with PVST+'s per-VLAN approach.

### Multiple Spanning Tree Protocol (MSTP)

IEEE 802.1s standard that maps multiple VLANs to a smaller number of spanning-tree instances.

## STP Configuration

### Basic STP Configuration

```
Switch(config)# spanning-tree mode {pvst | rapid-pvst | mst}
```

### Root Bridge Configuration

```
Switch(config)# spanning-tree vlan vlan-id priority priority-value
```
or
```
Switch(config)# spanning-tree vlan vlan-id root {primary | secondary}
```

### Port Configuration

```
Switch(config-if)# spanning-tree port-priority priority-value
Switch(config-if)# spanning-tree cost cost-value
```

### STP Enhancements

* **PortFast**: For access ports connected to end devices
* **BPDU Guard**: Protects against unauthorized switch connections
* **Root Guard**: Prevents external switches from becoming root
* **Loop Guard**: Additional protection against STP failures

## STP Troubleshooting

### Common Issues

* Incorrect root bridge placement
* Suboptimal traffic paths
* Convergence delays
* Unstable STP topology due to hardware/software issues

### Verification Commands

```
show spanning-tree
show spanning-tree vlan vlan-id
show spanning-tree interface interface-id
show spanning-tree summary
```

## Hands-on Practice

* [[Implementing Rapid PVST|Activity-Implementing-Rapid-PVST]]
* [[STP Troubleshooting|Activity-STP-Troubleshooting]]
* [[Configuring STP Security Features|Activity-Configuring-STP-Security-Features]]

## Related Terms

* [[BPDU|Term-BPDU]] - Bridge Protocol Data Unit
* [[Root Bridge|Term-Root-Bridge]] - Primary switch in STP topology
* [[Designated Port|Term-Designated-Port]] - Port selected to forward traffic on a segment
* [[Switching Loop|Term-Switching-Loop]] - Undesirable condition in redundant networks
* [[Network Convergence|Term-Network-Convergence]] - Process of achieving a stable state after topology change

---

[[Back to Module: Advanced Switching|Module-Advanced-Switching]] | [[Next Topic: EtherChannel|Topic-EtherChannel]]