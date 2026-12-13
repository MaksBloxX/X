# Computer Networks Lab Report: Star Topology Implementation

# 1. Objective / Aim

- To understand the basic concept and structure of Star Topology.
- To implement a Star Topology network using Cisco Packet Tracer.
- To configure static IPv4 addresses for all connected PCs.
- To test network connectivity using the ping command.

# 2. Equipment & Software Required

- **Simulation Software:** Cisco Packet Tracer.
- **Network Devices:** 1 × Cisco 2960 Switch.
- **End Devices:** 4 × PC-PT.
- **Cables:**
  - Copper Straight-Through Cable.

# 3. Theoretical Background

A **Star Topology** is a network arrangement in which all devices are connected to a central device, usually a switch or hub. All data communication between connected devices passes through this central device.

In this experiment, a Star Topology is implemented using one Cisco 2960 switch connected to four PCs. Each PC communicates with other devices through the central switch.

# 4. Network Topology Design

**Fig-1: Star Topology**

[Insert your Cisco Packet Tracer topology screenshot here.]

# 5. IP Addressing Table

| **Device Name** | **Interface** | **IP Address** | **Subnet Mask** | **Default Gateway** |
|---|---|---|---|---|
| PC0 | FastEthernet0 | 192.168.10.2 | 255.255.255.0 | N/A |
| PC1 | FastEthernet0 | 192.168.10.3 | 255.255.255.0 | N/A |
| PC2 | FastEthernet0 | 192.168.10.4 | 255.255.255.0 | N/A |
| PC3 | FastEthernet0 | 192.168.10.5 | 255.255.255.0 | N/A |

# 6. Procedure / Methodology

## Step 1: Device Placement and Physical Connections

1. Launch Cisco Packet Tracer and open a blank workspace.
2. Place one **Cisco 2960 Switch** in the center of the workspace (`Switch1`).
3. Place four **PC-PT End Devices** around the central switch (`PC0`, `PC1`, `PC2`, `PC3`).
4. Using **Copper Straight-Through cables**, connect each PC to the central switch:
   - Connect `PC0` (FastEthernet0) to `Switch1`.
   - Connect `PC1` (FastEthernet0) to `Switch1`.
   - Connect `PC2` (FastEthernet0) to `Switch1`.
   - Connect `PC3` (FastEthernet0) to `Switch1`.

## Step 2: Logical Network Configuration

1. Click on `PC0`, navigate to the **Desktop** tab, and select **IP Configuration**.
2. Select **Static** and assign the following parameters:
   - IP Address: `192.168.10.2`
   - Subnet Mask: `255.255.255.0`
3. Repeat the configuration process for the remaining PCs according to the IP Addressing Table:
   - Set `PC1` to `192.168.10.3 / 24`.
   - Set `PC2` to `192.168.10.4 / 24`.
   - Set `PC3` to `192.168.10.5 / 24`.

## Step 3: Link Status Verification

1. Wait until all network connections become active (Green).
2. Verify the physical connection status between all PCs and the central switch.
3. Ensure that all PCs are connected to the same logical subnet.

# 7. Verification & Results

## 7.1 Command-Line ICMP Connectivity Testing

To verify end-to-end communication in the Star Topology network, ICMP Echo Requests can be executed from PC0 (`192.168.10.2`) to PC3 (`192.168.10.5`).

### Command Output: PC0 Command Prompt

```text
Packet Tracer PC Command Line v1.0

PC> ping 192.168.10.5
```

**[Insert Ping Command Output Screenshot Here]**


A *Ring Topology* is a network arrangement in which each device is connected to two neighboring devices, forming a closed circular path. Data travels through the network from one device to another until it reaches its destination.

In this experiment, a Ring Topology is implemented using four Cisco 2960 switches connected in a closed-loop arrangement. Each switch is connected to one PC to establish communication between all connected devices.

A *Mesh Topology* is a network arrangement in which devices are interconnected with multiple direct links. In a full mesh topology, every device is directly connected to every other device, providing multiple communication paths.

In this experiment, a Mesh Topology is implemented using four Cisco 2960 switches interconnected through six links. Each switch is connected to one PC to establish communication between all connected devices.

A *Hybrid Topology* is a network arrangement that combines two or more different network topologies, such as Bus, Star, Ring, or Mesh. It provides flexibility in network design by combining the advantages of different topologies.

In this experiment, a Hybrid Topology is implemented using multiple Cisco 2960 switches connected in a combination of linear and interconnected arrangements. Five PCs are connected to different switches to establish communication across the network.
