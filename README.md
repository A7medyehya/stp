# STP & Rapid PVST+ Lab

## Project Overview
In this lab, I built a small network topology using **4 Cisco switches and 2 PC** to understand how Spanning Tree Protocol (STP) works and how it prevents Layer 2 switching loops.

I configured **Rapid PVST** and used different verification commands to observe Root Bridge election, Root Ports, Designated Ports, and Alternate Ports.

## Network Topology
- 4 Cisco switches connected together.
- 1 PC connected to Switch 3.
- Multiple connections between switches to create redundant paths.

## Configuration

### 1. Enable Rapid PVST+
Configured Rapid PVST+ on all four switches:

```cisco
configure terminal
spanning-tree mode rapid-pvst
```

### 2. Verify STP Configuration

**Command:**
```cisco
show spanning-tree
```

This command displays STP information, including:

- **Root ID:** Information about the elected Root Bridge.
- **Bridge ID:** Information about the local switch.
- **Root Path Cost:** Total path cost to reach the Root Bridge.
- **Root Port:** The best port used to reach the Root Bridge.
- **Designated Port:** The forwarding port responsible for a network segment.
- **Alternate Port:** A backup path that is placed in a discarding state to prevent loops.

**Important notes:**
- If the output displays `This bridge is the root`, the local switch is the Root Bridge.
- If a port is marked `Root FWD`, it is the Root Port and is forwarding traffic.
- If a port is marked `Desg FWD`, it is a Designated Port in the forwarding state.
- If a port is marked `Altn BLK`, it is an Alternate Port in the blocking/discarding state.

### 3. Verify STP Summary

**Command:**
```cisco
show spanning-tree summary
```

This command provides a summary of the STP configuration, including:

- Current Spanning Tree mode.
- Number of VLANs using spanning tree.
- PortFast configuration status.
- BPDU Guard status.
- Other global STP settings.

It is useful for quickly checking whether Rapid PVST+ is enabled.

### 4. Check a Specific VLAN

**Command:**
```cisco
show spanning-tree vlan 1
```

Displays detailed spanning-tree information for VLAN 1, including Root Bridge information, Bridge ID, Root Path Cost, and individual port roles and states.

## Key Concepts Learned

| STP Concept | Description |
|---|---|
| Root Bridge | The central reference switch selected by STP. |
| Root Port | The best path toward the Root Bridge on a non-root switch. |
| Designated Port | The forwarding port selected for a network segment. |
| Alternate Port | A redundant path kept in the discarding state. |
| Path Cost | A value used by STP to select the best path to the Root Bridge. |
| Rapid PVST+ | Cisco's per-VLAN implementation of Rapid Spanning Tree Protocol. |

## Learning Outcomes
- Understanding how STP prevents Layer 2 loops.
- Understanding Root Bridge election.
- Identifying Root, Designated, and Alternate Ports.
- Configuring Rapid PVST+.
- Verifying STP operation using Cisco IOS commands.
- Understanding how redundant links are handled by STP.
