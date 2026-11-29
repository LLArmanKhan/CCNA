# CCNA – OSPF (Open Shortest Path First)

## 1. Introduction to OSPF

**OSPF stands for Open Shortest Path First.**

OSPF is a dynamic routing protocol used by routers to exchange routing information and determine the best path to reach a destination network.

Important characteristics of OSPF:

1. OSPF is a **Dynamic Routing Protocol**.
2. OSPF is an **IGP (Interior Gateway Protocol)**.
3. It is used for routing within the same Autonomous System (AS).
4. OSPF uses **Dijkstra's Shortest Path First (SPF) Algorithm** to calculate the best path.
5. Its Administrative Distance (AD) is **110**.
6. Its metric is **Cost**.
7. It supports both IPv4 and IPv6.
8. It operates at **Layer 3 (Network Layer)**.
9. Its IP Protocol Number is **89**.
10. OSPF supports authentication.

---

## 2. Administrative Distance (AD)

**Administrative Distance (AD)** represents the trustworthiness or preference of a routing information source.

In simple words, when a router learns routes to the same destination from different sources, it uses Administrative Distance to decide which source it should trust.

**Rule: Lower AD = Higher Preference**

The lower the Administrative Distance, the more preferred the route source.

### Example

Suppose Router R1 has two possible routes to reach the same destination network:

- Route through R2 has an AD of 110.
- Route through R3 has an AD of 120.

In this situation, R1 prefers the route through R2 because its AD value is lower.

| Route source | Administrative Distance |
|---|---:|
| R2 route | 110 |
| R3 route | 120 |

Therefore, R1 selects the route through R2.

### Important AD values

- Administrative Distance ranges from **0 to 255**.
- Directly connected networks have an AD of **0**.
- OSPF has an AD of **110**.

For example, if a router's first interface is connected to a switch and its directly connected network is `10.0.0.0`, that connected network appears in the routing table with an AD of 0.

---

## 3. Metric in OSPF

A **Metric** is a value used by a routing protocol to determine which path is the best path to reach a destination network.

Different routing protocols use different metrics.

For example:

- RIP uses Hop Count.
- OSPF uses Cost.

### RIP example – Hop Count

Suppose R1 wants to reach a destination network.

There are two possible paths:

**Path 1:** R1 → R3

**Path 2:** R1 → R2 → R4

If both R3 and R4 can reach the destination network:

- Through R3, the destination is 1 hop away.
- Through R4, the destination is 2 hops away.

RIP prefers the path through R3 because it has fewer hops.

### OSPF example – Cost

OSPF uses Cost as its metric. Cost is primarily calculated based on interface bandwidth.

**Higher bandwidth generally means lower OSPF cost.**

Suppose R1 has two possible paths to reach a destination:

- Path through R3 has lower bandwidth.
- Path through R4 has higher bandwidth.

OSPF generally prefers the path through R4 because the higher-bandwidth link has a lower cost.

*Note: These are simplified examples to understand the concept. Actual OSPF path selection calculates the total cost across the path.*

---

## 4. OSPF Authentication

OSPF supports authentication to help ensure that routers exchange routing information with authorized OSPF neighbors.

Consider this example:

R1 is connected to R2, and both routers are configured to use OSPF.

Now suppose someone disconnects R2 and connects another router, R3, to R1.

Should R1 automatically trust R3 and establish an OSPF neighbor relationship?

Not necessarily.

If authentication is configured, R1 checks whether R3's authentication information is compatible with its own configuration.

If the authentication requirements are not satisfied, the routers cannot establish an OSPF neighbor relationship.

### Conditions for becoming OSPF neighbors

Some important parameters that must match or be compatible include:

1. **Area ID:** Both routers must belong to the same OSPF area on the connecting link.
2. **Authentication:** If authentication is enabled, the authentication configuration and credentials must be compatible.
3. **Hello Interval:** Both routers must use matching Hello intervals.
4. **Dead Interval:** Both routers must use matching Dead intervals.
5. **Area Flags:** Area-related options, such as stub-area settings, must be compatible.
6. **Network Configuration:** Relevant interface and network-type settings must be compatible.

**Important:** Router Priority does not need to match. It is used in the DR/BDR election process.

---

## 5. OSPF Hello Packets

Before two routers can establish an OSPF neighbor relationship, they need to discover each other.

OSPF uses **Hello Packets** for this purpose.

When OSPF is enabled on a router interface, the router sends Hello Packets to discover other OSPF routers on the same network link.

### OSPF Multicast Address

OSPF uses the multicast address:

`224.0.0.5`

This address is known as **AllSPFRouters**.

OSPF routers listening on the same link can receive Hello Packets sent to this multicast address.

For example:

Suppose R1 through R10 are connected to the same network segment and are running OSPF.

When R5 sends a Hello Packet to `224.0.0.5`, other OSPF routers on that link can receive it.

However, receiving a Hello Packet does not automatically mean that a router will become a neighbor. The receiving router checks the relevant OSPF parameters before establishing the relationship.

*Note: The multicast address operates within the local network link; it does not reach every OSPF router across the entire network.*

### Information carried in Hello Packets

Some important information carried in an OSPF Hello Packet includes:

1. Router ID
2. Hello Interval
3. Dead Interval
4. Area ID
5. Router Priority
6. Authentication information
7. Area-related flags and options

These details help routers identify each other and determine whether they can establish an OSPF neighbor relationship.

---

## 6. Hello Interval and Dead Interval

Two important timers in OSPF are:

- Hello Interval
- Dead Interval

### Hello Interval

The Hello Interval defines how frequently an OSPF router sends Hello Packets to its neighbors.

On broadcast and point-to-point networks, the default Hello Interval is generally **10 seconds**.

This means that routers periodically send Hello Packets to maintain their neighbor relationships.

### Dead Interval

The Dead Interval defines how long a router waits without receiving a valid Hello Packet before declaring its neighbor down.

On broadcast and point-to-point networks, the default Dead Interval is generally **40 seconds**.

### Example

Suppose R1 and R2 are OSPF neighbors.

- R1 sends Hello Packets periodically.
- R2 also sends Hello Packets periodically.
- If R1 stops receiving valid Hello Packets from R2 and the Dead Interval expires, R1 declares R2 down.

The OSPF neighbor relationship is then removed, and OSPF recalculates the available paths if necessary.

---

## 7. OSPF Updates – Triggered and Partial Updates

OSPF is a Link-State routing protocol. It does not work like RIP, which periodically sends its routing table to neighbors.

OSPF shares link-state information using Link-State Advertisements (LSAs).

### Triggered Updates

A triggered update occurs when an important network topology change happens.

For example:

Suppose R1 is connected to R2.

R2 has three networks:

- `192.168.1.0`
- `192.168.2.0`
- `192.168.3.0`

R1 has learned about these networks through OSPF.

Now suppose the network `192.168.2.0` goes down.

R2 detects the change and advertises the updated link-state information to its OSPF neighbors.

R1 receives this information and updates its understanding of the network topology.

Similarly, if a new network is added, the change can also be advertised.

### Partial Updates

OSPF generally advertises the changed link-state information rather than sending the entire routing table whenever a small change occurs.

For example, if only `192.168.2.0` goes down, OSPF advertises the relevant change instead of unnecessarily sending the complete routing table.

### Full Updates

OSPF routers also synchronize their link-state databases when establishing relationships and can exchange database information when required.

**Important:** OSPF uses LSAs and Link-State Database synchronization. It should not be understood as a protocol that simply sends its entire routing table periodically like RIP.

---

## 8. OSPF Areas

OSPF is an **Area-Based Routing Protocol**.

This means that an OSPF network can be divided into multiple logical areas to organize the routing network.

For example:

- Area 0
- Area 1
- Area 2
- Area 3
- Area 4

Each area can contain multiple routers. An area can also contain just one router.

### Backbone Area – Area 0

Area 0 is known as the **Backbone Area**.

It is the central area of an OSPF network.

Other OSPF areas are designed to connect to Area 0.

For example:

- Area 1 connects to Area 0.
- Area 2 connects to Area 0.
- Area 3 connects to Area 0.
- Area 4 connects to Area 0.

This provides a logical backbone through which different OSPF areas can communicate.

### Example

Imagine Area 0 and Area 2.

If Area 2 is not directly connected to Area 0, an appropriate OSPF design must provide connectivity to the backbone through an Area Border Router (ABR).

In a normal multi-area OSPF design, every non-backbone area must connect to Area 0.

---

## 9. Types of OSPF Routers

There are different types of routers in an OSPF network.

### A. Backbone Router

A router that has at least one interface connected to Area 0 is known as a **Backbone Router**.

It participates in the OSPF backbone area.

### B. Area Border Router (ABR)

An **Area Border Router** connects two or more OSPF areas.

For example:

- One interface belongs to Area 0.
- Another interface belongs to Area 1.

This router acts as an ABR because it connects different OSPF areas.

An ABR helps exchange routing information between the areas it connects.

### C. Autonomous System Boundary Router (ASBR)

An **Autonomous System Boundary Router** connects the OSPF routing domain to another routing domain or external routing source.

For example:

- One side uses OSPF.
- Another side uses EIGRP or RIP.

The router that connects these routing domains can act as an ASBR when it redistributes external routes into OSPF.

---

## 10. Three Important OSPF Tables

OSPF maintains three important tables or databases to manage its routing information.

### A. Neighbor Table

The Neighbor Table contains information about the OSPF neighbors discovered by a router.

For example:

Suppose R1 has four directly connected OSPF neighbors:

- R2
- R3
- R4
- R5

R1 maintains information about these neighbors in its Neighbor Table.

This information helps R1 track its OSPF neighbor relationships.

**Important:** OSPF neighbors must be reachable through a common network link. R1 and R3 cannot become direct OSPF neighbors simply because R1 is connected to R2 and R2 is connected to R3.

### B. Topology Table (Link-State Database)

The Link-State Database (LSDB) contains link-state information about the OSPF area.

It is used to understand the network topology.

For example:

Suppose R1 has multiple possible paths to reach a destination network.

The LSDB contains the link-state information needed by OSPF to understand the available network topology and calculate paths.

OSPF uses Dijkstra's algorithm on this information to calculate the shortest-path tree.

### C. Routing Table

The Routing Table contains the best routes selected by the router for forwarding packets.

For example:

Suppose OSPF calculates multiple possible paths to reach a destination network.

After calculating the paths and comparing their costs, OSPF selects the best path.

The selected route is then installed in the routing table, provided it is preferred and eligible for installation.

### Quick Comparison

| OSPF Table / Database | What does it contain? |
|---|---|
| Neighbor Table | Information about OSPF neighbors |
| Topology Table / LSDB | Link-state information and network topology |
| Routing Table | Best routes selected for packet forwarding |

---

## 11. Quick Revision

| Topic | OSPF Information |
|---|---|
| Full Form | Open Shortest Path First |
| Protocol Type | Dynamic Routing Protocol |
| Category | IGP |
| Algorithm | Dijkstra's SPF Algorithm |
| Administrative Distance | 110 |
| Metric | Cost |
| Cost Based On | Primarily bandwidth |
| Layer | Layer 3 – Network Layer |
| IP Protocol Number | 89 |
| IP Support | IPv4 and IPv6 |
| Multicast Address | 224.0.0.5 |
| Default Hello Interval | 10 seconds (broadcast and point-to-point) |
| Default Dead Interval | 40 seconds (broadcast and point-to-point) |
| Backbone Area | Area 0 |
| Neighbor Discovery | Hello Packets |
| Authentication | Supported |
| Main OSPF Tables | Neighbor Table, LSDB, Routing Table |

### Remember These Three Things

1. **Administrative Distance (AD)** helps decide which routing information source is preferred.
2. **Metric (Cost)** helps OSPF select the best path among routes learned through OSPF.
3. **Dijkstra's Algorithm** calculates the shortest-path tree using the link-state database.

OSPF organizes a network into areas, discovers neighbors using Hello Packets, exchanges link-state information, builds its topology database, calculates the best paths, and installs selected routes in the routing table.

   ---

## 12. References

**Video:** CCNA Full Course in Hindi 2025, Complete CCNA Course Day 13 by Pradeep Sir

**Channel:** Networkers Guru

**Link:** https://youtu.be/sIMUnBl-MZQ?si=Fh6-ksIo5F06OdIy
