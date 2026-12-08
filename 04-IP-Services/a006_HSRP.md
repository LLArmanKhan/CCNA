
# HSRP (Hot Standby Router Protocol)

## 1. What is FHRP?

**FHRP (First Hop Redundancy Protocol)** is a group of protocols used to provide redundancy for the default gateway in a network.

### Problem: Single Point of Failure

Let's assume we have a network containing:

- One Router
- One Switch
- Multiple end devices (PCs, laptops, etc.)
- An Internet/WAN connection connected to the router.

All the end devices are connected to the switch, and the switch is connected to the router.

Whenever an end device wants to communicate with a device outside its local network (e.g., the Internet), it forwards the packet to its configured default gateway.

The router then forwards the packet towards the Internet.

**But what happens if the router fails?**

If the router goes down, all the devices connected to that network may lose their connectivity to external networks because their only default gateway is unavailable.

This creates a **Single Point of Failure**.

### Solution: FHRP

FHRP solves this problem by providing multiple physical routers that work together and represent a single virtual default gateway.

Instead of depending on only one physical router, we configure two or more routers connected to the same LAN switch.

If the primary router fails, another router automatically takes over the packet-forwarding responsibility.

This increases:

- Network reliability
- Network availability
- Fault tolerance
- Gateway redundancy

Some examples of FHRP are:

1. HSRP (Hot Standby Router Protocol)
2. VRRP (Virtual Router Redundancy Protocol)
3. GLBP (Gateway Load Balancing Protocol)

---

## 2. What is HSRP?

**HSRP (Hot Standby Router Protocol)** is a Cisco-developed First Hop Redundancy Protocol (FHRP) that provides default gateway redundancy.

HSRP allows multiple physical routers to work together as a single virtual router.

It creates a **Virtual IP Address and a Virtual MAC Address** that are shared by the routers participating in the same HSRP group.

End devices use this Virtual IP Address as their default gateway instead of depending on the physical IP address of a particular router.

At a time:

- One router operates in the Active state.
- One router operates in the Standby state.
- Any additional routers participating in the group listen and can take over if required.

The Active Router forwards traffic on behalf of the virtual router, while the Standby Router acts as its backup.

If the Active Router fails, the Standby Router takes over.

---

## 3. Understanding HSRP Topology

Let's consider a network containing:

- Two Routers (R1 and R2)
- One Switch
- Multiple end devices

Both routers are connected to the same switch, and the switch connects multiple end devices.

### Physical IP Addresses

Router 1:

- Physical IP Address: 192.168.1.1

Router 2:

- Physical IP Address: 192.168.1.2

End devices:

- PC1: 192.168.1.5
- PC2: 192.168.1.6
- PC3: 192.168.1.7
- PC4: 192.168.1.8

Assume the subnet mask is 255.255.255.0.

Network ID: 192.168.1.0/24

### The Problem

Normally, we would configure one of the router's physical IP addresses as the default gateway.

For example:

Default Gateway = 192.168.1.1

But if Router 1 fails, the devices will lose their default gateway.

We could manually change the default gateway to 192.168.1.2, but this is not a practical solution in a large network.

Also, a typical end device uses one configured default gateway for this purpose; it does not automatically switch between multiple physical gateways just because one becomes unavailable.

### Solution: Virtual IP Address

To solve this problem, HSRP introduces a Virtual IP Address.

Let's assume our Virtual IP Address is:

**192.168.1.100**

Important points:

- This IP belongs to the HSRP group.
- It must belong to the same LAN subnet.
- It should not be assigned to any other device.
- It is not the physical IP address of either router.

Now, we configure both routers to participate in the same HSRP group and use this Virtual IP Address.

We configure all end devices with:

**Default Gateway = 192.168.1.100**

Now, the end devices do not need to know which physical router is currently Active.

HSRP manages the router selection automatically.

---

## 4. HSRP Active and Standby Routers

HSRP uses an election process to decide which router will become Active and which router will become Standby.

### Active Router

The Active Router is responsible for forwarding packets sent to the HSRP Virtual Router.

It handles the traffic received from end devices through the Virtual IP and Virtual MAC addresses.

### Standby Router

The Standby Router acts as the backup for the Active Router.

It monitors the Active Router through periodic HSRP Hello messages.

If the Active Router fails, the Standby Router takes over and becomes Active.

### Other Routers

If more than two routers participate in an HSRP group, one router is Active, one is Standby, and the remaining routers listen and can participate in a new election if required.

**Important:** Only one router is Active for a particular HSRP group at a time.

---

## 5. Virtual MAC Address

This is one of the most important concepts in HSRP.

Before understanding Virtual MAC, we need to understand why a MAC Address is required.

### Why do we need a MAC Address?

When a device wants to communicate with another device outside its local network, it sends the packet to its default gateway.

For example:

PC1:

- IP Address: 192.168.1.5
- Default Gateway: 192.168.1.100

The PC already knows the IP address of its default gateway.

However, to send an Ethernet frame over the local network, it also needs the destination MAC address.

Therefore, it uses ARP (Address Resolution Protocol).

### Normal Network: Without HSRP

In a normal network, suppose the router has:

- Physical IP: 192.168.1.1
- Physical MAC: MAC-R1

The PC sends an ARP Request:

"Who has 192.168.1.1? Tell me your MAC address."

The router replies with its Physical MAC Address.

The PC stores this IP-to-MAC mapping in its ARP Cache.

Now, whenever the PC wants to send traffic to an external network, it can use the router's Physical MAC Address as the destination MAC of the Ethernet frame.

### HSRP Network: With Virtual MAC

In HSRP, both participating routers share a Virtual IP Address and a Virtual MAC Address for the HSRP group.

For example:

- R1 Physical IP: 192.168.1.1
- R2 Physical IP: 192.168.1.2
- Virtual IP: 192.168.1.100
- Virtual MAC: 0000.0c07.ac01 (HSRP Version 1, Group 1)

Now, the PC sends an ARP Request:

"Who has 192.168.1.100? Tell me your MAC address."

The Active Router responds with the HSRP Virtual MAC Address.

The PC stores the following mapping in its ARP Cache:

192.168.1.100 → 0000.0c07.ac01

Now, the PC sends Ethernet frames to the Virtual MAC Address rather than the Physical MAC Address of a particular router.

**Important:** The Virtual MAC Address is not the Physical MAC Address of the Active Router. It is a separate MAC Address associated with the HSRP group.

### Does the Virtual MAC Address Change During Failover?

No.

The Virtual MAC Address remains the same when the Active Router changes.

For example:

Initially:

- R1 = Active
- R2 = Standby
- Virtual MAC = 0000.0c07.ac01

If R1 fails:

- R2 becomes Active.
- R1 is no longer forwarding traffic.
- R2 takes over the same Virtual MAC Address.

The Virtual MAC Address does not change.

Only the router responsible for handling traffic changes.

**Why is this important?**

Because the end devices have already stored the Virtual IP-to-Virtual MAC mapping in their ARP Cache.

They do not need to send a new ARP Request just because the Active Router changes.

They continue sending Ethernet frames to the same Virtual MAC Address, and the new Active Router handles the traffic.

The switch also updates its MAC address forwarding information so that frames destined for the Virtual MAC reach the new Active Router. HSRP uses ARP responses when taking over to help update the switch's MAC forwarding table.

---

## 6. ARP Request and ARP Cache in HSRP

Let's understand the complete process.

Assume:

- Virtual IP = 192.168.1.100
- Virtual MAC = 0000.0c07.ac01
- R1 = Active
- R2 = Standby

### Step 1: First Communication

PC1 wants to communicate with an external network.

It already knows its default gateway:

192.168.1.100

But it does not know the MAC address associated with this IP.

Therefore, it sends an ARP Request:

"Who has 192.168.1.100?"

### Step 2: ARP Reply

Since R1 is currently Active, it replies with the HSRP Virtual MAC Address:

192.168.1.100 → 0000.0c07.ac01

### Step 3: ARP Cache

PC1 stores this mapping in its ARP Cache.

Now it knows which MAC Address to use when sending traffic to its default gateway.

### Step 4: Next Communication

When PC1 wants to send another packet outside its local network, it does not need to send another ARP Request for every packet.

It simply checks its ARP Cache and uses the already-known Virtual MAC Address.

### Step 5: Router Failure

Suppose R1 fails and R2 becomes Active.

The Virtual IP and Virtual MAC remain unchanged.

PC1 continues sending frames to the same Virtual MAC Address.

Now R2 handles those frames.

**Important:** ARP mappings are cached for a limited time. A new ARP Request may be required if the entry expires, gets deleted, or is unavailable. However, normal HSRP failover does not require end devices to learn a different gateway MAC address.

---

## 7. Physical IP, Physical MAC, Virtual IP and Virtual MAC

We must understand the difference between these four addresses.

| Address | Purpose |
|---|---|
| Physical IP | Individually identifies a router's interface at Layer 3 |
| Physical MAC | Identifies the router's physical interface at Layer 2 |
| Virtual IP | Common default gateway IP shared by the HSRP group |
| Virtual MAC | Common MAC address used by the Active Router for the virtual gateway |

### Example

Router 1:

- Physical IP: 192.168.1.1
- Physical MAC: MAC-R1

Router 2:

- Physical IP: 192.168.1.2
- Physical MAC: MAC-R2

HSRP Group:

- Virtual IP: 192.168.1.100
- Virtual MAC: 0000.0c07.ac01

Important points:

1. Both routers retain their own Physical IP Addresses.
2. Both routers retain their own Physical MAC Addresses.
3. The Virtual IP Address does not replace the Physical IP Address.
4. The Virtual MAC Address does not replace the Physical MAC Address.
5. The Active Router handles traffic destined for the Virtual MAC Address.
6. When another router becomes Active, it takes over the same Virtual IP and Virtual MAC.

**Note:** The Virtual IP and Virtual MAC are used for the shared default gateway on the LAN side. When the router forwards traffic through its WAN interface, it uses the appropriate outgoing interface and next-hop Layer 2 addressing. The Virtual MAC is not used as the destination MAC on every link throughout the Internet.

---

## 8. HSRP Priority

HSRP uses a Priority-based election process to select the Active Router.

The router with the higher priority generally becomes the Active Router.

For example:

Router 1:

- Priority = 110

Router 2:

- Priority = 100

Therefore:

- R1 becomes Active.
- R2 becomes Standby.

### What if both routers have the same priority?

If two routers have the same HSRP priority, the router with the higher IP address on its HSRP-enabled interface wins the election.

Example:

R1:

- Physical Interface IP = 192.168.1.1
- Priority = 100

R2:

- Physical Interface IP = 192.168.1.2
- Priority = 100

Since both have the same priority, R2 wins because its interface IP address is higher.

Therefore:

- R2 = Active
- R1 = Standby

### Default Priority

The default HSRP priority is 100.

A higher priority value gives a router a better chance of becoming Active.

---

## 9. HSRP Preemption

Preemption controls whether a router with a higher priority can take over the Active role after it becomes available again.

Let's understand with an example.

Initially:

- R1 Priority = 110
- R2 Priority = 100
- R1 = Active
- R2 = Standby

Now R1 fails.

R2 becomes Active.

After some time, R1 becomes available again.

Will R1 automatically become Active again?

Not necessarily.

By default, HSRP preemption is disabled in common Cisco IOS configurations.

If preemption is not enabled, R2 can continue as Active even after R1 comes back.

If preemption is enabled on R1, its higher priority allows it to take back the Active role.

Therefore:

- Preemption disabled: A recovered higher-priority router does not automatically take back the Active role.
- Preemption enabled: A recovered higher-priority router can take back the Active role.

**Remember:** Priority decides which router should be preferred, while Preemption controls whether a returning higher-priority router can reclaim the Active role.

---

## 10. HSRP Interface Tracking

Interface Tracking is used to monitor the status of an interface or another tracked object and adjust the HSRP priority when a failure occurs.

Let's understand why this is important.

Suppose:

- R1 is Active.
- R2 is Standby.
- Both routers are connected to the LAN switch.
- Both routers also have WAN connections to the Internet.

Now, suppose R1's WAN connection goes down.

The LAN interface of R1 may still be working.

Therefore, R1 may continue to remain Active even though it cannot reach the Internet through its WAN connection.

This creates a problem because devices will continue sending their traffic to R1.

### Solution: Interface Tracking

We configure HSRP to track the WAN interface or an appropriate reachability object.

When the tracked WAN interface fails:

1. R1's HSRP priority decreases.
2. R2 now has the higher priority.
3. If the configuration permits the priority-based takeover, R2 becomes Active.
4. R2 handles the traffic.

When R1's WAN interface recovers, its priority increases again.

If preemption is enabled, R1 can reclaim the Active role.

**Important:** HSRP does not automatically detect every Internet or upstream connectivity failure. Interface tracking or object tracking must be configured to detect the relevant failure and trigger the required priority change.

---

## 11. HSRP Group Number

HSRP uses a Group Number to identify routers that belong to the same HSRP group.

All routers participating in the same HSRP group on a LAN must use the same Group Number.

The group also shares:

- Virtual IP Address
- Virtual MAC Address
- HSRP configuration and election process

For example:

R1:

- HSRP Group = 1

R2:

- HSRP Group = 1

Both routers participate in the same HSRP group.

If the routers are configured with different group numbers, they belong to different HSRP groups and will not operate as the same virtual gateway.

---

## 12. HSRP Versions

HSRP has two versions:

1. HSRP Version 1
2. HSRP Version 2

The routers participating in the same HSRP group must use compatible HSRP versions.

### HSRP Version 1

- Group Number Range: 0–255
- Virtual MAC Address Format: 0000.0c07.acXX
- Hello Multicast Address: 224.0.0.2

Example:

Group Number = 1

Virtual MAC = 0000.0c07.ac01

### HSRP Version 2

- Group Number Range: 0–4095
- Virtual MAC Address Format: 0000.0c9f.fXXX
- Hello Multicast Address: 224.0.0.102

Example:

Group Number = 1

Virtual MAC = 0000.0c9f.f001

### Difference Between Version 1 and Version 2

| Feature | HSRP v1 | HSRP v2 |
|---|---|---|
| Group Number | 0–255 | 0–4095 |
| Virtual MAC | 0000.0c07.acXX | 0000.0c9f.fXXX |
| Hello Multicast IP | 224.0.0.2 | 224.0.0.102 |
| UDP Port | 1985 | 1985 |

HSRP Version 2 supports a larger group number range and provides improvements to identification and management.

---

## 13. HSRP UDP Port Number

HSRP uses:

**UDP Port Number: 1985**

Routers exchange periodic HSRP Hello messages using UDP to communicate their status.

These messages help routers:

- Identify other HSRP routers.
- Monitor the Active Router.
- Detect router failures.
- Participate in Active/Standby elections.

HSRP Version 1 and Version 2 both use UDP port 1985.

Their multicast destination addresses are different.

---

## 14. Complete HSRP Working Example

Let's understand the complete working of HSRP.

Assume we have:

| Device | IP Address |
|---|---|
| Router 1 | 192.168.1.1 |
| Router 2 | 192.168.1.2 |
| Virtual IP | 192.168.1.100 |
| PC1 | 192.168.1.5 |
| PC2 | 192.168.1.6 |

HSRP Configuration:

- Group Number = 1
- Virtual IP = 192.168.1.100
- R1 Priority = 110
- R2 Priority = 100

### Initial Condition

Since R1 has the higher priority:

- R1 = Active
- R2 = Standby

All PCs use 192.168.1.100 as their default gateway.

When a PC sends an ARP Request for the Virtual IP, R1 responds with the HSRP Virtual MAC Address.

The PC stores the mapping in its ARP Cache.

Now all traffic destined for external networks is forwarded to the Active Router through the Virtual MAC Address.

### When Router 1 Fails

1. R2 detects that R1 is no longer operating as Active.
2. R2 takes over the Active role.
3. R2 takes over the Virtual IP and Virtual MAC.
4. The switch updates its MAC forwarding information to direct frames to the new Active Router.
5. End devices continue using the same Default Gateway and Virtual MAC Address.

Therefore, the network can continue operating without manually changing the default gateway configuration on end devices.

### When Router 1 Recovers

If Preemption is configured, R1 can become Active again because it has the higher priority.

If Preemption is not configured, R2 may continue as Active.

---

## 15. Important Points to Remember

1. FHRP stands for First Hop Redundancy Protocol.
2. HSRP stands for Hot Standby Router Protocol.
3. HSRP is a Cisco-developed FHRP.
4. HSRP provides default gateway redundancy.
5. HSRP uses a Virtual IP Address and Virtual MAC Address.
6. End devices use the Virtual IP as their Default Gateway.
7. The Active Router forwards traffic for the virtual gateway.
8. The Standby Router acts as the backup.
9. Only one router is Active per HSRP group at a time.
10. HSRP uses Priority to elect the Active Router.
11. If priorities are equal, the higher HSRP interface IP address wins.
12. Default HSRP priority is 100.
13. Preemption allows a higher-priority router to reclaim the Active role.
14. Interface Tracking helps trigger failover when a WAN or another tracked interface fails.
15. Physical IP and Physical MAC Addresses do not get replaced by Virtual IP and Virtual MAC Addresses.
16. Virtual MAC remains the same when the Active Router changes.
17. End devices normally do not need a new ARP mapping during standard HSRP failover.
18. HSRP uses UDP port 1985.
19. HSRP has Version 1 and Version 2.
20. Routers in the same HSRP group must use the same HSRP version and group configuration.

---

## Quick Revision

| Term | Meaning |
|---|---|
| FHRP | First Hop Redundancy Protocol |
| HSRP | Hot Standby Router Protocol |
| Active Router | Router forwarding traffic for the virtual gateway |
| Standby Router | Backup router |
| Virtual IP | Shared default gateway IP |
| Virtual MAC | Shared gateway MAC Address |
| Priority | Used to select the preferred Active Router |
| Preemption | Allows a higher-priority router to reclaim Active status |
| Interface Tracking | Monitors interfaces/objects and adjusts HSRP priority |
| UDP Port | 1985 |
| HSRP v1 Multicast | 224.0.0.2 |
| HSRP v2 Multicast | 224.0.0.102 |
| HSRP v1 MAC | 0000.0c07.acXX |
| HSRP v2 MAC | 0000.0c9f.fXXX |

**Most Important Concept:**

In a normal network, end devices communicate with their default gateway using the router's Physical IP and Physical MAC Address.

In an HSRP network, end devices communicate with a Virtual IP and Virtual MAC Address.

If the Active Router fails, another router takes over the same Virtual IP and Virtual MAC Address. Therefore, end devices do not need to change their default gateway configuration.

This is how HSRP provides First Hop Redundancy.

# 16. Reference

**Video:** Cisco CCNA Training Video 2025 | CCNA Full Playlist in Hindi 2025 | CCNA Video Day 25

**Channel:** Networkers Guru

**Link:** https://youtu.be/LMugCD8nO2A?si=wuBoySgzi6ZBz7TP
