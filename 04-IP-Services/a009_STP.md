
# Spanning Tree Protocol (STP) – Complete Notes

**CCNA Networking | Layer 2 | IEEE 802.1D**

## 1. What is STP?

STP (Spanning Tree Protocol) is a Layer 2 protocol used to prevent switching loops in networks containing multiple interconnected switches and redundant links.

- STP is standardized under IEEE 802.1D.
- It operates on Layer 2 switches and bridges.
- It does not operate on ordinary Layer 1 hubs or Layer 3 routers.
- Layer 2 firewalls or other bridging devices may support STP depending on their implementation.

### Why do we need STP?

Consider a network where multiple switches are connected through multiple links. These redundant links can create Layer 2 loops.

These loops can cause:

1. **Broadcast Storms:** Broadcast frames continuously circulate throughout the network, creating excessive traffic.
2. **MAC Address Table Instability:** Switches repeatedly receive the same source MAC address from different ports, causing MAC address table entries to change (MAC flapping).
3. **Duplicate Frames:** The same frame may reach a destination multiple times.
4. **Network Congestion:** Unnecessary traffic consumes network bandwidth and affects network performance.

To prevent these problems, we use STP.

## 2. How does a Switching Loop occur?

Let's understand this using the given diagram.

![alt text](b0013_image.png)

**Assume:**

- We have two switches: Switch 1 and Switch 2.
- PC A, B and C are connected to Switch 1.
- PC D, E and F are connected to Switch 2.
- Switch 1 and Switch 2 are connected through two links: Link 1 and Link 2.
- All PCs belong to the same VLAN (VLAN 1).

Let's say PC A sends a broadcast frame.

1. PC A sends a broadcast frame to Switch 1.
2. Switch 1 receives the broadcast frame and floods it out of all other forwarding ports except the port on which it received the frame.
3. Therefore, Switch 1 forwards the broadcast frame to PC B, PC C, and both inter-switch links.
4. Switch 2 receives the broadcast frame through Link 1.
5. Switch 2 floods the frame to PC D, PC E, PC F and Link 2.
6. Now Switch 1 receives the same broadcast frame again through Link 2.
7. Switch 1 again floods it through its other forwarding ports, including Link 1.
8. The same process continues repeatedly.

This creates a Layer 2 switching loop.

As a result, broadcast frames continuously circulate between switches, creating a Broadcast Storm.

### How does STP solve this problem?

STP identifies redundant paths and logically blocks the appropriate port to prevent Layer 2 loops.

In our example:

- Link 1 remains available for forwarding traffic.
- One end of Link 2 is placed into a blocking state.
- Link 2 remains physically connected but does not forward normal user data.

Therefore, the Layer 2 loop is eliminated.

**Important:** STP does not physically disconnect redundant links. It logically blocks selected ports. If the active path fails, STP can activate a previously blocked path.

## 3. Important STP Terminologies

### A. Bridge ID (BID)

Bridge ID is a unique identifier used by STP to identify a switch and elect the Root Bridge.

In traditional STP, Bridge ID consists of:

1. Bridge Priority
2. MAC Address

Technically, the Bridge ID is 8 bytes:

| Component | Size |
|---|---|
| Priority field (including System ID Extension) | 2 bytes |
| MAC Address | 6 bytes |
| **Total** | **8 bytes** |

**Bridge Priority:**

- The default priority is 32768.
- It is a configurable value.
- A lower priority value is preferred.
- On Cisco switches, priority is configured in multiples of 4096 when using the extended system ID format.

For example:

- 0
- 4096
- 8192
- 12288
- 16384
- 32768 (default)

**MAC Address:**

The MAC address is used as a tie-breaker if two switches have the same priority.

The switch with the lower MAC address wins.

**Remember:** The switch with the lowest Bridge ID becomes the Root Bridge.

### B. Root Bridge

The Root Bridge is the central reference point for STP topology calculations.

In a network containing multiple switches, STP elects one switch as the Root Bridge.

**How is the Root Bridge elected?**

The switch with the lowest Bridge ID becomes the Root Bridge.

The election follows this order:

1. Lowest Bridge Priority.
2. If priorities are equal, lowest MAC Address.

**Responsibilities of the Root Bridge:**

- It acts as the reference point for calculating the best paths in the Layer 2 topology.
- Other switches calculate their best path towards the Root Bridge.
- It originates Configuration BPDUs in traditional STP.

**One important correction:** The Root Bridge does not individually instruct every switch which user frame to forward or block. STP runs its algorithm, and switches independently determine their port roles and states based on received BPDUs.

### C. BPDU (Bridge Protocol Data Unit)

BPDU stands for Bridge Protocol Data Unit.

It is a control message used by STP-enabled switches to exchange information and calculate a loop-free Layer 2 topology.

**What information does BPDU contain?**

A BPDU contains information such as:

- Root Bridge ID
- Sender Bridge ID
- Root Path Cost
- Sender Port ID
- Timer information

**How does BPDU work?**

1. Switches exchange BPDU messages to share STP information.
2. They use this information to identify the Root Bridge.
3. They calculate the best path towards the Root Bridge.
4. They determine which ports should forward traffic and which ports should be blocked.

**BPDU frequency:**

In traditional STP (802.1D), the Root Bridge sends Configuration BPDUs every 2 seconds by default.

These BPDUs are propagated through designated switches and ports throughout the network.

**Important distinction:** BPDUs are control messages, not ordinary user data frames.

## 4. STP Port States

In traditional STP (IEEE 802.1D), there are five port states.

### 1. Disabled State

- The port does not participate in STP.
- It does not forward user data.
- It does not process STP BPDUs.
- Typically, the port is administratively shut down or otherwise unavailable.

### 2. Blocking State

- The port does not forward normal user data frames.
- It does not learn MAC addresses.
- It receives and processes BPDUs.
- It participates in STP topology calculations.

For example, suppose Switch 1 and Switch 2 have two connections.

If STP blocks one port, normal user data cannot pass through that port.

However, the port can still receive BPDUs to monitor the network topology.

**Important correction:** A blocking port does not forward received BPDUs to another switch as ordinary traffic. It processes them as STP control messages.

### 3. Listening State

- The port receives and processes BPDUs.
- It participates in STP topology calculations.
- It does not forward user data frames.
- It does not learn MAC addresses.

The purpose of this state is to allow switches to determine the loop-free topology before forwarding traffic.

### 4. Learning State

- The port receives user data frames but does not forward them.
- It learns source MAC addresses.
- It starts building its MAC Address Table.
- It continues processing BPDUs.

The purpose of this state is to populate the MAC Address Table before forwarding begins.

### 5. Forwarding State

- The port forwards normal user data frames.
- It learns source MAC addresses.
- It receives and processes BPDUs.
- It actively participates in forwarding network traffic.

![alt text](b0014_image.png)

## 5. STP Port Roles

Port States and Port Roles are two different concepts.

- Port State tells us what a port is currently doing.
- Port Role tells us what responsibility that port has in the STP topology.

There are three important port roles in traditional STP.

### A. Root Port (RP)

A Root Port is the port on a non-root switch that provides the best path towards the Root Bridge.

**Important points:**

- Every non-root switch has exactly one Root Port in a single spanning-tree instance, assuming it has an active path to the Root Bridge.
- The Root Port provides the lowest total Root Path Cost towards the Root Bridge.
- The Root Bridge itself does not have a Root Port.

**For example:**

Suppose Switch 1 is the Root Bridge and Switch 2 is a non-root switch.

Switch 2 selects one of its ports as the Root Port based on the best path towards Switch 1.

### B. Designated Port (DP)

A Designated Port is the port responsible for forwarding traffic on a particular network segment.

**Important points:**

- Every network segment has one Designated Port.
- All operational ports on the Root Bridge are Designated Ports in traditional STP.
- A Designated Port provides the best path from its segment towards the Root Bridge.

### C. Non-Designated Port

A Non-Designated Port is a port that is not selected as either a Root Port or a Designated Port.

- It is placed in the Blocking state in traditional STP.
- It does not forward normal user data.
- It helps prevent Layer 2 switching loops.

## 6. How STP Selects Root Ports and Designated Ports

This is an important concept.

STP uses Root Bridge information and Root Path Cost to determine the appropriate port roles.

**Root Port selection:**

Every non-root switch selects the port with the lowest total Root Path Cost towards the Root Bridge.

**Designated Port selection:**

On each network segment, STP selects the switch offering the best path towards the Root Bridge. The port of that switch connected to the segment becomes the Designated Port.

If there is a tie, STP uses additional tie-breakers, including Bridge ID and Port ID.

**Important technical correction to your explanation:**

You mentioned that the opposite end of a Designated Port will always be a Root Port.

That is not always true.

For example:
- If the opposite end belongs to a non-root switch and that link is its best path towards the Root Bridge, it will be a Root Port.
- If it is not the best path, it can be a Non-Designated Port and remain Blocking.

Therefore, DP and RP are not automatically decided based on each other.

## 7. Understanding STP Using Our Diagram

Let's assume Switch 1 has the lowest Bridge ID and becomes the Root Bridge.

![alt text](b0013_image.png)

**In our topology:**

**Switch 1 (Root Bridge):**

- Both ports connecting to Switch 2 are Designated Ports.
- The Root Bridge does not have a Root Port.

**Switch 2 (Non-Root Bridge):**

- One port is selected as the Root Port.
- The other port becomes a Non-Designated Port and enters the Blocking state.

Therefore:
- Link 1 carries normal user data.
- Link 2 is blocked at one end.
- The Layer 2 loop is eliminated.

If Link 1 fails, STP can recalculate the topology and allow the previously blocked path to become active.

## 8. Quick Revision

| Concept | Important Point |
|---|---|
| STP | Prevents Layer 2 switching loops |
| Standard | IEEE 802.1D |
| Layer | Layer 2 |
| Bridge ID | Priority + MAC Address |
| Default Priority | 32768 |
| Root Bridge | Switch with lowest Bridge ID |
| BPDU | STP control messages |
| Default BPDU Hello Time | 2 seconds |
| Root Port | Best path towards Root Bridge |
| Designated Port | Best path on a network segment |
| Non-Designated Port | Blocking port in classic STP |
| Blocking | No user data forwarding |
| Learning | Learns MAC addresses |
| Forwarding | Forwards user data |
