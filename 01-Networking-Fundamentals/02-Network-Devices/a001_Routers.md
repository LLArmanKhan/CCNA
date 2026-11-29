# CCNA – ROUTERS
## Complete Networking Study Notes

---

# 1. Introduction to Routers

A **Router is an intelligent networking device that operates at Layer 3 (Network Layer) of the OSI model.**

It is also known as an **Internetworking Device** because it enables communication between different IP networks.

The primary function of a router is to route and forward packets from one network to another using destination IP addresses.

Unlike hubs, bridges and Layer 2 switches, which are generally used to connect devices within the same LAN, routers are primarily used to connect different networks.

### Why Do We Need a Router?

Consider two different networks:

- **Network 1:** 10.0.0.0
- **Network 2:** 192.168.1.0

Suppose a device from Network 1 wants to communicate with a device from Network 2.

A Layer 2 switch alone cannot perform routing between these different IP networks.

We need a Layer 3 device, such as a **Router or Layer 3 Switch**, to establish communication between them.

### How Are Devices Connected to a Router?

Generally, in larger networks, we do not connect every PC directly to a router.

Instead, we use the following arrangement:

**PCs → Switch → Router**

For example:

- Multiple PCs are connected to Switch 1.
- Switch 1 is connected to one interface of the router.
- Another switch is connected to the router's second interface.
- PCs connected to the second switch belong to another network.

This is a common arrangement in larger networks.

However, we can also connect a PC directly to a router if the router has a suitable interface and configuration.

---

# 2. Main Function of a Router

The primary function of a router is to **route IP packets from one network to another**.

When a router receives a packet, it:

1. Checks the Destination IP address.
2. Consults its Routing Table.
3. Identifies the destination network.
4. Determines the appropriate next hop or outgoing interface.
5. Forwards the packet towards its destination.

### What is a Routing Table?

A Routing Table is a table maintained by a router that contains information about available networks and the paths or next hops used to reach them.

The router uses this information to decide where incoming packets should be forwarded.

---

# 3. Practical Working of a Router

Let's understand how a router actually works with a practical example.

## 3.1 Network Topology

Consider a network in which one router has two interfaces.

![alt text](b0001_image.png)

- **Port 1:** Connected to Switch 1, which is connected to PC-A, PC-B and PC-C.
- **Port 2:** Connected to Switch 2, which is connected to PC-D, PC-E, PC-F and PC-G.

The two switches belong to different IP networks.

### Network Configuration

| Device / Interface | IP Address / Network |
|---|---|
| Router Port 1 | 10.0.0.0 Network |
| Router Port 2 | 192.168.1.0 Network |
| PC-A | 10.0.0.1 |
| PC-D | 192.168.1.1 |

Suppose PC-A wants to communicate with PC-D.

Since PC-A and PC-D belong to two different networks, they need a router to communicate with each other.

## 3.2 Step-by-Step Working

### Step 1: PC-A Generates Data

PC-A generates data that it wants to send to PC-D.

PC-A checks the destination IP address and identifies that PC-D belongs to a different network.

Therefore, PC-A sends the data to its **Default Gateway (Router Port 1)**.

The Ethernet frame contains:

- **Source MAC Address:** MAC address of PC-A.
- **Destination MAC Address:** MAC address of Router Port 1 (Default Gateway).

The IP packet contains:

- **Source IP Address:** 10.0.0.1 (PC-A).
- **Destination IP Address:** 192.168.1.1 (PC-D).

### Step 2: Frame Reaches the Router

PC-A sends the frame to Switch 1.

Switch 1 forwards the frame to Router Port 1.

Now, the frame reaches the router.

### Step 3: Router Checks the Destination IP Address

The router receives the frame and removes the Layer 2 header.

It then checks the destination IP address of the packet.

**Destination IP: 192.168.1.1**

The router consults its Routing Table and identifies that the destination network (192.168.1.0) is connected to its Port 2.

Therefore, the router decides to forward the packet through Port 2.

### Step 4: Router Checks the ARP Table

Before forwarding the packet, the router needs the MAC address of PC-D.

Therefore, the router checks its **ARP Table** to see whether the MAC address corresponding to PC-D's IP address (192.168.1.1) is available.

There are two possibilities:

**Case 1: MAC Address is Available**

- The router finds the MAC address in its ARP Table.
- It uses that MAC address to create the outgoing frame.

**Case 2: MAC Address is Not Available**

- The router broadcasts an ARP Request on the destination network.
- It asks which device has the IP address 192.168.1.1.
- PC-D replies with its MAC address.
- The router can now use that MAC address.

### Step 5: Router Creates a New Frame

After obtaining the destination MAC address, the router creates a new Layer 2 frame.

The new frame contains:

- **Source MAC Address:** MAC address of Router Port 2.
- **Destination MAC Address:** MAC address of PC-D.

The IP addresses remain unchanged in ordinary routing without NAT:

- **Source IP Address:** 10.0.0.1 (PC-A).
- **Destination IP Address:** 192.168.1.1 (PC-D).

### Step 6: Data Reaches PC-D

The router forwards the new frame through Port 2.

The frame reaches Switch 2.

Switch 2 forwards it to PC-D.

Finally, PC-D receives the data.

## 3.3 Important Concept: IP Address vs MAC Address During Routing

This is one of the most important concepts in networking.

When a packet travels through a router:

| Address | What Happens? |
|---|---|
| Source IP Address | Generally remains unchanged |
| Destination IP Address | Generally remains unchanged |
| Source MAC Address | Changes at the next network hop |
| Destination MAC Address | Changes at the next network hop |

This assumes ordinary routing without NAT or other address transformations.

**In simple words:**

- IP addresses identify the original source and final destination.
- MAC addresses are used for delivery over the current Layer 2 link.

---

# 4. Types of Routers

Routers are broadly classified into two types based on their expandability.

## 4.1 Non-Modular Routers

Non-modular routers have a fixed number of interfaces.

We cannot increase the number of interfaces according to our requirements.

**Example:**

Suppose we purchase a non-modular router with 8 interfaces.

- It will always have 8 interfaces.
- We cannot add more interfaces to increase its capacity.

## 4.2 Modular Routers

Modular routers allow us to increase the number of interfaces according to our requirements.

These routers contain modules that can be installed to add more interfaces.

However, the number of interfaces can only be increased up to a certain limit.

**Example:**

Suppose a modular router supports:

- 4 modules.
- Each module supports a maximum of 8 interfaces.

Total interfaces:

4 × 8 = **32 interfaces**

We can increase the number of interfaces, but only up to the maximum capacity supported by the router.

---

# 5. Cisco Operating Systems

Cisco routers and switches use different operating-system families.

These operating systems provide the commands and features required to configure, manage and troubleshoot networking devices.

Different operating-system families support different networking features and practical use cases.

## 5.1 Cisco IOS (Classic IOS)

- Versions: 11.x, 12.x and 15.x.
- Used in traditional enterprise networking devices.

### What Can We Do Using Cisco IOS?

- Configure router and switch interfaces.
- Configure IP addresses.
- Configure Static Routing.
- Configure Dynamic Routing protocols such as RIP, OSPF, EIGRP and BGP, depending on the supported image.
- Configure VLANs and trunking on supported switches.
- Configure ACLs (Access Control Lists).
- Configure NAT (Network Address Translation).
- Configure DHCP.
- Enable Telnet and SSH access.
- Perform basic network monitoring and troubleshooting.

**Practical Use:**

Used in traditional enterprise networks for configuring routers and switches, connecting LANs and WANs, routing traffic and troubleshooting network connectivity.

## 5.2 Cisco IOS XE

- Versions: 16.x and 17.x.
- Used in modern enterprise routers and switches.
- Supports advanced routing, security, network automation and WAN features.

### What Can We Do Using Cisco IOS XE?

- Configure advanced routing protocols such as OSPF, EIGRP and BGP.
- Configure NAT and advanced ACLs.
- Configure VPN technologies.
- Configure QoS (Quality of Service) for traffic prioritization.
- Configure MPLS and Segment Routing on supported platforms.
- Use APIs and programmability features for network automation.
- Perform network monitoring and management.

**Practical Use:**

Commonly used in enterprise networks, branch offices, campus networks and WAN infrastructure.

It is useful for managing large enterprise networks, implementing security policies and automating network operations.

## 5.3 Cisco NX-OS

- Primarily designed for data-center networking.
- Mainly used in Cisco Nexus switches and supported data-center platforms.

### What Can We Do Using Cisco NX-OS?

- Configure Layer 2 switching and Layer 3 routing.
- Configure VLANs, STP and EtherChannel.
- Configure OSPF, BGP and IS-IS on supported platforms.
- Configure VXLAN and EVPN.
- Configure multicast routing.
- Configure VRF for network segmentation.
- Configure data-center network redundancy and high availability.

**Practical Use:**

Mainly used in data centers to connect servers, storage systems and other networking devices.

It is used to build scalable data-center networks, manage traffic between different network segments and implement VXLAN-based network architectures.

## 5.4 Cisco IOS XR

- Designed primarily for service-provider and large-scale carrier networks.
- Used in high-capacity routing platforms.

### What Can We Do Using Cisco IOS XR?

- Configure advanced routing protocols such as BGP, OSPF and IS-IS.
- Configure MPLS and MPLS Traffic Engineering.
- Configure Segment Routing.
- Configure IPv4 and IPv6 routing.
- Configure L2VPN and L3VPN services.
- Configure advanced routing policies.
- Configure high availability and redundant network operations.

**Practical Use:**

Used by Internet Service Providers (ISPs) and telecommunications companies to manage large-scale networks, ISP backbones, Internet traffic and connections between different service-provider networks.

### Comparison of Cisco Operating Systems

| Operating System | Main Practical Use |
|---|---|
| Cisco IOS | Traditional enterprise routing and switching |
| Cisco IOS XE | Modern enterprise networking, security and automation |
| Cisco NX-OS | Data-center networking |
| Cisco IOS XR | ISP and service-provider backbone networks |

**Note:** Available commands and features depend on the device model, software release and installed license.

---

# 6. Router Interfaces and Ports

Routers have different interfaces that are used for physical connectivity and remote management.

## 6.1 Console Port

The console port is used to physically access and configure a router.

We use a console cable to connect a PC to the router.

**Example:**

Suppose a network administrator is sitting next to a router and wants to configure it physically.

In this situation, the administrator connects the PC to the router using a console cable and performs the required configurations.

## 6.2 Ethernet Port

Ethernet ports are used to connect a router to a switch or another Ethernet network.

We generally use an RJ45 connector and Ethernet cable to establish this connection.

**Example:**

Router → Ethernet Cable → Switch → End Devices

The switch then connects the different devices in the network.

---

# 7. Methods of Accessing a Router

There are different methods through which we can access and configure a router.

## 7.1 Console Access

- Used for physical or local access.
- Requires a console cable.
- The administrator connects a PC directly to the router to perform configurations.

## 7.2 Remote Access

We can remotely access a router using:

1. Telnet
2. SSH

### Telnet

- Used for remote access to a router.
- Transfers data in plaintext format.
- Does not encrypt communication.

### SSH (Secure Shell)

- Used for remote access to a router.
- Transfers data in encrypted form.
- More secure than Telnet.

### Difference Between Telnet and SSH

| Telnet | SSH |
|---|---|
| Transfers data in plaintext | Transfers data in encrypted form |
| Less secure | More secure |
| Used for remote access | Used for remote access |

---

# 8. Router Memory

A router contains four main types of memory:

1. RAM
2. ROM
3. NVRAM
4. Flash Memory

## 8.1 RAM (Random Access Memory)

RAM is a **volatile memory**.

It stores the information required while the router is operating.

It includes:

- Running IOS.
- Running Configuration File.
- Routing Table.
- ARP Table.

Routing and ARP information are maintained in the router's working memory while it operates.

### Example

Suppose we are configuring a router and making changes to its configuration.

These changes become effective immediately after applying them.

However, if we do not save the configuration and the router loses power or restarts, the unsaved changes will be lost.

## 8.2 NVRAM (Non-Volatile RAM)

NVRAM is non-volatile memory, which means its stored data is retained even when the router is powered off.

It stores the router's saved configurations, also known as the **Startup Configuration**.

When we save our configuration changes, they are stored in NVRAM.

When the router starts again, the saved configuration is loaded from NVRAM into RAM.

## 8.3 ROM (Read-Only Memory)

ROM contains the boot-up instructions required to start the router.

It contains the bootstrap program and instructions required during the router's startup process.

When we power on a router, it performs the initial startup process and checks whether the required hardware components are functioning properly.

## 8.4 Flash Memory

Flash Memory stores the operating system (IOS) installed on the router.

When the router starts, the IOS image is loaded from Flash Memory into RAM.

### Types of Flash Memory

**1. Internal Flash Memory**

- Has a fixed storage capacity.
- Its capacity cannot be increased.

**2. External Flash Memory**

- Its storage capacity can be expanded.
- Expansion is possible up to the supported limit.

**Example:**

If we have 32 GB of Flash Memory, we may be able to expand it to 64 GB, depending on the supported capacity.

---

# 9. Router Boot-Up Process

The router follows a boot-up process when it is powered on.

There are four main steps:

## Step 1: POST (Power-On Self-Test)

- The router performs a Power-On Self-Test.
- It checks the hardware components.
- It validates whether the CPU, modules and other hardware devices are working properly.

## Step 2: ROM (Bootstrap Process)

- ROM loads the bootstrap program.
- The bootstrap program initiates the boot-up process.
- It identifies which operating system needs to be loaded.

If multiple operating-system images are available, the boot process identifies which IOS image should be loaded.

## Step 3: Flash Memory

- Flash Memory contains the operating system.
- The IOS image is loaded from Flash Memory into RAM.

## Step 4: NVRAM

- NVRAM contains the saved router configurations.
- The saved configurations are loaded from NVRAM into RAM.

This completes the basic router boot-up process.

### Boot-Up Process at a Glance

**POST → ROM → Flash Memory → NVRAM**

---

# 10. Cisco IOS Command Line Interface (CLI) Modes

When we access a router and perform configurations using the Command Line Interface (CLI), we have three main modes.

These modes have different privileges and allow us to execute different commands.

The three modes are:

1. User EXEC Mode
2. Privileged EXEC Mode
3. Global Configuration Mode

## 10.1 User EXEC Mode

- It is the most basic mode.
- Provides limited access to commands.
- Only a limited number of commands can be executed in this mode.
- Mainly used for basic monitoring.

## 10.2 Privileged EXEC Mode

- It provides more privileges than User EXEC Mode.
- Supports more commands.
- Mainly used for monitoring, verification and troubleshooting the router.

## 10.3 Global Configuration Mode

- Used for configuring the router.
- Provides access to global configuration commands.
- Used to make configuration changes to the router.

### Comparison of CLI Modes

| Mode | Privilege Level | Main Purpose |
|---|---|---|
| User EXEC Mode | Basic | Basic commands |
| Privileged EXEC Mode | Higher | Monitoring and troubleshooting |
| Global Configuration Mode | Configuration access | Router configuration |

---

# 11. Types of Routing

Routing is broadly classified into two types:

1. Static Routing
2. Dynamic Routing

## 11.1 Static Routing

In Static Routing, the network administrator manually defines the routes that packets must follow to reach their destination.

The path is predefined by the network administrator.

### Example

Suppose a packet needs to travel from Router 1 to Router 5.

The network administrator defines the following path:

**Router 1 → Router 3 → Router 4 → Router 5**

The packet follows this predefined path unless the administrator changes the routing configuration.

### Characteristics of Static Routing

- Routes are manually configured.
- The network administrator defines the path.
- The path is predefined.
- Configuration and management become difficult in large networks because routes must be managed manually.

## 11.2 Dynamic Routing

In Dynamic Routing, routers automatically learn routes from other routers.

They use routing protocols and their respective algorithms to learn available routes.

Routers select the best path based on metrics and other route-selection rules.

They continuously learn and update routing information.

### Example

Suppose Router 1 has multiple possible paths to reach Router 5.

The routers exchange routing information and select the best available path according to the routing protocol's metric and selection rules.

### Characteristics of Dynamic Routing

- Routers automatically learn routes.
- Routes are selected based on metrics.
- Routers determine the best available path.
- Routing information is continuously updated.
- It is more suitable for large networks compared to manually managing every route through Static Routing.

---

# 12. Types of Dynamic Routing Protocols

Dynamic Routing Protocols are broadly classified into two categories:

1. IGP (Interior Gateway Protocol)
2. EGP (Exterior Gateway Protocol)

## 12.1 Autonomous System (AS)

Before understanding IGP and EGP, we need to understand Autonomous Systems.

An **Autonomous System (AS)** is a logical grouping of IP networks and routers operating under a common routing administration and routing policy.

In simple words, it represents a group of networks managed under a common routing authority.

There are two types of routing communication:

- Within the same Autonomous System.
- Between different Autonomous Systems.

## 12.2 IGP (Interior Gateway Protocol)

IGP is used for routing within the same Autonomous System.

It is used when routers need to exchange routing information within the same autonomous system.

### IGP Protocols

The following protocols are included under IGP:

**1. RIP (Routing Information Protocol)**

**2. IGRP (Interior Gateway Routing Protocol)**

**3. OSPF (Open Shortest Path First)**

**4. EIGRP (Enhanced Interior Gateway Routing Protocol)**

**5. IS-IS (Intermediate System to Intermediate System)**

## 12.3 EGP (Exterior Gateway Protocol)

EGP is used for routing between different Autonomous Systems.

The main protocol discussed under EGP is:

**BGP (Border Gateway Protocol)**

BGP is mainly used for routing between different autonomous systems across the Internet.

### Comparison Between IGP and EGP

| IGP | EGP |
|---|---|
| Interior Gateway Protocol | Exterior Gateway Protocol |
| Used within the same AS | Used between different ASes |
| RIP, IGRP, OSPF, EIGRP, IS-IS | BGP |

---

# 13. Important Characteristics of a Router

1. A router is an intelligent networking device.
2. It operates at Layer 3 (Network Layer) of the OSI model.
3. It is an internetworking device.
4. It connects different IP networks.
5. It forwards packets using Destination IP addresses.
6. It maintains a Routing Table.
7. It determines the next hop or outgoing interface for packets.
8. Each routed interface belongs to its respective IP subnet.
9. Each router interface forms a separate broadcast domain.
10. Routers do not forward Layer 2 broadcasts between interfaces by default.
11. Routers can be used in both LAN and WAN environments.
12. They are commonly used to connect different networks and provide connectivity to the Internet.

---

# 14. Quick Revision – Complete Router Chapter

| Topic | Important Points |
|---|---|
| Router | Layer 3 networking device |
| Main Function | Routes and forwards IP packets |
| Router Type | Modular and Non-Modular |
| Cisco OS | IOS, IOS XE, NX-OS, IOS XR |
| Router Interfaces | Console and Ethernet |
| Local Access | Console Cable |
| Remote Access | Telnet and SSH |
| Memory | RAM, ROM, NVRAM, Flash |
| Boot Process | POST → ROM → Flash → NVRAM |
| CLI Modes | User EXEC, Privileged EXEC, Global Configuration |
| Routing Types | Static and Dynamic |
| Dynamic Routing Categories | IGP and EGP |
| IGP Protocols | RIP, IGRP, OSPF, EIGRP, IS-IS |
| EGP Protocol | BGP |
| Autonomous System | Logical grouping under common routing administration |

---