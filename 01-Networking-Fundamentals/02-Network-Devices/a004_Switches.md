
# Network Switches – Complete CCNA Notes

**Technically Corrected | CCNA**

---

## 1. What is a Switch?

A Switch is a networking device used to connect multiple devices within a Local Area Network (LAN).

- It connects multiple devices, such as computers, laptops, printers, and servers.
- A traditional Layer 2 switch primarily operates at Layer 2 (Data Link Layer) of the OSI model.
- It forwards Ethernet frames based on MAC addresses.
- It uses Ethernet technology in traditional wired LANs.
- Its Ethernet ports commonly use RJ45 connectors, although some switches also support fiber-optic connections through SFP/SFP+ ports.

**Important:** A Layer 2 switch does not perform routing between different IP networks. However, devices belonging to different IP subnets can physically connect to the same Layer 2 switch.

---

## 2. How Does a Switch Work?

A Layer 2 switch operates at the Data Link Layer (Layer 2) of the OSI model.

It uses MAC addresses to learn the location of connected devices and forward Ethernet frames.

A switch maintains a table called the **MAC Address Table**, also known as the **CAM (Content Addressable Memory) Table**.

There are two important operations:

1. **MAC Address Learning** – Based on the source MAC address.
2. **Frame Forwarding** – Based on the destination MAC address.

### Example: MAC Address Learning

Suppose we have a switch connected to four devices:

![Switch connected to four devices](b0002_image.png)

| Device | Switch Port |
|---|---|
| A | Port 1 |
| B | Port 2 |
| C | Port 3 |
| D | Port 4 |

Initially, the switch's MAC address table is empty.

Now, suppose Device A wants to send data to Device C.

### Step 1: Learning the Source MAC Address

- Device A sends an Ethernet frame to the switch.
- The switch examines the source MAC address.
- It learns that Device A is connected to Port 1.
- It stores Device A's MAC address along with Port 1 in its CAM table.

### Step 2: Checking the Destination MAC Address

- The switch checks the destination MAC address (Device C).
- Since the switch doesn't know which port Device C is connected to, it floods the frame through all ports except the incoming port.

This process is called **Unknown Unicast Flooding**.

Device C receives the frame, while other devices discard it because the destination MAC address doesn't match theirs.

### Step 3: Learning Device C's MAC Address

When Device C sends a frame back, the switch learns Device C's source MAC address and associates it with Port 3.

### Step 4: Forwarding Future Frames

When Device A sends another frame to Device C:

- The switch checks the destination MAC address.
- It finds Device C's entry in its CAM table.
- It forwards the frame only through Port 3.

### Important Concepts

- **Source MAC Address** → Used for MAC address learning.
- **Destination MAC Address** → Used for frame forwarding.
- **Unknown Unicast** → Flooded to all ports except the incoming port.
- **Broadcast** → Flooded to all ports except the incoming port, within the same VLAN.
- **Known Unicast** → Forwarded only through the destination port.

---

## 3. Types of Switches Based on Management

There are two main types of switches based on their management capabilities.

### A. Managed Switch

A managed switch provides configuration, monitoring, and management capabilities.

We can access a managed switch through:

- **Console Cable:** Physical access for initial configuration and troubleshooting.
- **Telnet:** Remote access, but communication is unencrypted.
- **SSH (Secure Shell):** Secure remote command-line access.
- **HTTPS:** Secure web-based management interface.

Using a managed switch, we can configure VLANs, monitor traffic, configure security features, and manage network operations.

### B. Unmanaged Switch

An unmanaged switch is generally a plug-and-play networking device.

- It requires minimal or no configuration.
- It does not provide a normal administrative management interface.
- We cannot configure advanced features such as VLANs through a management interface.
- It is generally used in small and simple networks.

**Note:** An unmanaged switch is not accessed through a console cable. Console access is generally available on managed switches that provide a console interface.

---

## 4. Operating Systems Used in Cisco Switches

Cisco uses different network operating systems depending on the switch platform.

| Operating System | Usage |
|---|---|
| Cisco IOS | Traditional Cisco networking platforms |
| Cisco IOS XE | Modern enterprise switches and routers; uses a Linux-based software architecture |
| Cisco NX-OS | Cisco Nexus switches, primarily used in data centers |

Like routers, switches also have Flash storage where their operating system image can be stored.

---

## 5. Types of Switches Based on OSI Layers

There are two important types of switches.

### A. Layer 2 Switch

A Layer 2 switch operates at the Data Link Layer of the OSI model.

- It forwards Ethernet frames using MAC addresses.
- It maintains a MAC address table.
- It connects devices within the same VLAN.
- It does not perform normal IP routing between different networks.
- It supports VLANs to divide a physical LAN into multiple logical broadcast domains.

### B. Layer 3 Switch

A Layer 3 switch operates at both Layer 2 and Layer 3.

It combines the functionality of a Layer 2 switch and a router.

- It performs Layer 2 switching using MAC addresses.
- It performs Layer 3 routing using IP addresses.
- It can communicate between different IP networks.
- It maintains MAC address information and IP routing information.
- It can work as both a Layer 2 switch and a Layer 3 routing device.

**Important:** A Layer 3 switch can perform inter-VLAN routing, allowing devices belonging to different VLANs to communicate with each other.

---

## 6. Layer 2 vs Layer 3 Devices

A common misconception is that every device that understands IP is necessarily called a Layer 3 networking device.

Let's understand the difference.

| Layer 2 Networking | Layer 3 Networking |
|---|---|
| Works with MAC addresses | Works with IP addresses |
| Forwards Ethernet frames | Routes IP packets |
| Layer 2 switch | Router / Layer 3 switch |
| Does not perform IP routing | Performs IP routing |

### Important Correction

- Computers, laptops, phones, and tablets are end devices (hosts). They have IP addresses and can communicate using Layer 3 protocols.
- Routers and Layer 3 switches are Layer 3 forwarding devices because they perform IP routing.
- A Layer 2 switch can have an IP address for management purposes without becoming a Layer 3 routing device.

---

## 7. Management IP in a Layer 2 Switch

A Layer 2 switch does not perform normal IP routing, but it can still have an IP address for remote management.

This IP address is called a **Management IP**.

- A Layer 2 switch generally uses a Switch Virtual Interface (SVI) to configure its management IP.
- An SVI is a virtual interface associated with a VLAN.
- Through this management IP, we can remotely access the switch using SSH, Telnet, or HTTPS, depending on its configuration.
- The management IP does not enable the Layer 2 switch to route traffic between different networks.

A Layer 3 switch can have IP addresses on multiple routed interfaces and VLAN interfaces (SVIs), depending on its configuration.

---

## 8. Broadcast Domain

A **Broadcast Domain** is a logical network segment in which a Layer 2 broadcast frame can reach all devices within that segment.

Let's understand with a company example.

Suppose a company has four departments:

- Computer
- IT
- Electronics
- Mechanical

Each department has 125 employees.

We want to create separate broadcast domains for each department.

- Computer Department → Broadcast Domain 1
- IT Department → Broadcast Domain 2
- Electronics Department → Broadcast Domain 3
- Mechanical Department → Broadcast Domain 4

Now, if someone from the Computer Department sends a broadcast message, it reaches the other devices within the Computer Department's broadcast domain, but not the other three departments.

Therefore, we have four separate broadcast domains.

### Why Do We Keep Broadcast Domains Small?

A large broadcast domain can create unnecessary network traffic.

When broadcast traffic increases:

- More bandwidth is consumed.
- More devices need to process broadcast frames.
- Network performance can be affected.
- Network congestion may increase.

Therefore, we generally try to control broadcast traffic by dividing networks into smaller broadcast domains.

### How Do Switches and Routers Handle Broadcasts?

#### Layer 2 Switch

- Forwards broadcast frames.
- Floods them through all ports except the incoming port.
- Keeps broadcasts within the same VLAN.

#### Router / Layer 3 Device

- Does not forward ordinary Layer 2 broadcasts between interfaces.
- Separates broadcast domains.

For example, if a Layer 2 switch receives a broadcast frame, it forwards it to other ports belonging to the same VLAN.

However, a router does not forward that Layer 2 broadcast to another network.

### Default Broadcast Domain in a Layer 2 Switch

By default, all switch ports belong to VLAN 1, unless configured otherwise.

Therefore, a default Layer 2 switch has:

- One default VLAN.
- One broadcast domain.

Even if we connect hundreds of Layer 2 switches together, they can remain part of the same broadcast domain, provided their connected ports belong to the same VLAN and there is no Layer 3 boundary.

To create multiple broadcast domains, we use **VLANs**.

---

## 9. VLAN (Virtual Local Area Network)

VLAN stands for **Virtual Local Area Network**.

A VLAN is used to logically divide a physical Layer 2 network into multiple separate broadcast domains.

By default, a Layer 2 switch has all its ports assigned to VLAN 1.

However, by configuring VLANs, we can create multiple logical networks within the same physical switching infrastructure.

### Why Do We Use VLANs?

Suppose a company has two departments:

- HR Department
- Accounts Department

We want HR devices to communicate within the HR department and Accounts devices to communicate within the Accounts department.

We can achieve this by creating separate VLANs.

For example:

| VLAN | Department |
|---|---|
| VLAN 10 | HR |
| VLAN 20 | Accounts |

Now:

- All HR devices are assigned to VLAN 10.
- All Accounts devices are assigned to VLAN 20.

Both departments can use the same physical switch infrastructure, but their broadcast traffic remains logically separated.

![VLANs separating HR and Accounts](b0003_image.png)

### Important Points

- Each VLAN represents a separate broadcast domain.
- Devices in the same VLAN can communicate at Layer 2, provided the required connectivity exists.
- Devices in different VLANs require Layer 3 routing to communicate with each other.
- VLANs are not exclusive to Layer 2 switches; Layer 3 switches also support VLANs.

---

## 10. Types of Switch Ports

Switch ports can operate as different types depending on their configuration.

The two important Layer 2 switchport types are:

1. Access Port
2. Trunk Port

### A. Access Port

An access port belongs to a single VLAN.

It is generally used to connect end devices such as:

- Computers
- Laptops
- Printers
- Servers (when using a single VLAN)

For example:

Suppose we have a switch with 10 computers.

- Ports 1–5 belong to VLAN 10.
- Ports 6–10 belong to VLAN 20.

All these ports are access ports because each port belongs to only one VLAN.

**Important:** Frames sent by an ordinary endpoint through an access port are generally untagged. The switch internally associates them with the port's assigned VLAN.

### B. Trunk Port

A trunk port carries traffic belonging to multiple VLANs over a single physical connection.

It is generally used to connect:

- One switch to another switch.
- A switch to a router.
- A switch to a Layer 3 switch.
- A switch to a VLAN-aware server or other network device.

A trunk port allows multiple VLANs to communicate across interconnected switches without requiring a separate physical link for every VLAN.

Trunk ports commonly use **IEEE 802.1Q (Dot1Q) tagging**.

802.1Q adds a VLAN tag to Ethernet frames so the receiving switch can identify which VLAN the frame belongs to.

### Important Points

- An access port normally carries traffic for one VLAN.
- A trunk port can carry traffic for multiple VLANs.
- A trunk has an allowed VLAN list that determines which VLANs can cross it.
- The native VLAN on an 802.1Q trunk is normally transmitted untagged by default.
- Both switches must have compatible trunk configurations for the intended VLAN traffic to pass.

---

## 11. Understanding Access and Trunk Ports Through an Example

Suppose we have a switch with 30 connected devices.

We divide these devices into three VLANs:

| Devices | VLAN | Department |
|---|---|---|
| 1–10 | VLAN 10 | HR |
| 11–20 | VLAN 20 | Accounts |
| 21–30 | VLAN 30 | IT |

All 30 device-facing ports are access ports because every device belongs to one VLAN.

Now, suppose we connect another switch to this switch.

Instead of creating separate physical connections for VLAN 10, VLAN 20, and VLAN 30, we use one trunk link.

That trunk carries traffic for all three VLANs.

### Important Technical Correction to the Overlapping VLAN Example

You mentioned that devices 5–15 could belong to VLAN 40 in addition to their existing VLANs, and therefore their ports would become trunk ports.

This is not how ordinary access ports work.

An ordinary access port belongs to one VLAN at a time. It cannot simultaneously be an access port in VLAN 10 and VLAN 40.

For example:

- Port 5 belongs to VLAN 10.
- Port 6 belongs to VLAN 10.
- Port 11 belongs to VLAN 20.

If we want multiple VLANs to travel through a port, we configure that port as a trunk.

A trunk is not created simply because an end device belongs to multiple VLANs. The connected device must also support the required VLAN tagging or trunk functionality.

---

## 12. Understanding Your HR and Accounts Diagram

In your uploaded diagram, we have two switches connected to each other.

We create two VLANs:

- VLAN 10 → HR Department
- VLAN 20 → Accounts Department

The port assignments are:

| Switch | Port | Connected Device / Link | Port Type | VLAN |
|---|---|---|---|---|
| Switch 1 | Port 1 | HR | Access | VLAN 10 |
| Switch 1 | Port 2 | HR | Access | VLAN 10 |
| Switch 1 | Port 3 | Accounts | Access | VLAN 20 |
| Switch 1 | Port 4 | Switch 2 | Trunk | VLAN 10, 20 |
| Switch 2 | Port 5 | Switch 1 | Trunk | VLAN 10, 20 |
| Switch 2 | Port 6 | HR | Access | VLAN 10 |
| Switch 2 | Port 7 | Accounts | Access | VLAN 20 |
| Switch 2 | Port 8 | Accounts | Access | VLAN 20 |

### How Does Broadcast Communication Work?

#### Case 1: HR Device Sends a Broadcast

Suppose an HR device connected to Switch 1, Port 1, sends a broadcast frame.

1. Switch 1 receives the broadcast on Port 1.
2. It floods the broadcast to other ports in VLAN 10, excluding Port 1.
3. The frame travels through Port 4, which is a trunk port.
4. The trunk carries the VLAN 10 frame to Switch 2 through Port 5.
5. Switch 2 floods the frame to its other VLAN 10 ports, including Port 6.
6. The Accounts devices connected to Ports 7 and 8 do not receive this broadcast.

#### Case 2: Accounts Device Sends a Broadcast

Suppose an Accounts device connected to Switch 2, Port 7, sends a broadcast frame.

1. Switch 2 receives the broadcast on Port 7.
2. It floods the broadcast to other ports in VLAN 20, excluding Port 7.
3. The frame travels through Port 5 (trunk).
4. Switch 1 receives it through Port 4.
5. Switch 1 floods the broadcast to Port 3.
6. HR devices do not receive this broadcast.

### Final Understanding of the Diagram

- Port 1, 2 and 6 → Access ports in VLAN 10 (HR).
- Port 3, 7 and 8 → Access ports in VLAN 20 (Accounts).
- Port 4 and 5 → Trunk ports carrying VLAN 10 and VLAN 20.

Even though both switches are physically connected, HR and Accounts remain in separate broadcast domains.

---

## 13. Layer 2 Ports vs Layer 3 Ports

Another important concept is the difference between Layer 2 ports and Layer 3 ports.

### A. Layer 2 Port (Switchport)

A Layer 2 port works at the Data Link Layer.

- It forwards Ethernet frames using MAC addresses.
- It can be configured as an access port or trunk port.
- It is generally used to connect end devices or other switches.
- It belongs to a VLAN.

Layer 2 ports are commonly used on Layer 2 switches and Layer 3 switches.

### B. Layer 3 Port (Routed Port)

A Layer 3 port operates at the Network Layer.

- We can directly configure an IP address on it.
- It forwards IP packets using routing.
- It does not belong to a Layer 2 VLAN in the same way as a switchport.
- It is generally used to connect different networks or Layer 3 devices.

Layer 3 routed ports are available on Layer 3 switches and routers.

### Difference Between Layer 2 and Layer 3 Ports

| Feature | Layer 2 Port | Layer 3 Port |
|---|---|---|
| Also called | Switchport | Routed Port |
| Works with | MAC addresses | IP addresses |
| VLAN membership | Yes | No Layer 2 VLAN membership |
| IP configuration | Not directly on the physical port | Directly configured |
| Port configuration | Access / Trunk | Routed interface |
| Main function | Switching | Routing |

### Important: Layer 3 Switch Can Perform Both Functions

A Layer 3 switch can operate in two ways:

1. **As a Layer 2 switch** – Its ports can be configured as access or trunk ports.
2. **As a Layer 3 device** – Its physical ports can be configured as routed ports with IP addresses.

This gives Layer 3 switches the ability to perform both switching and routing.

---

## 14. How Many Broadcast Domains Does a Switch Have?

Let's summarize this concept:

| Device / Configuration | Broadcast Domains |
|---|---|
| Layer 2 switch with default configuration | 1 (VLAN 1) |
| Layer 2 switch with 3 active VLANs | 3 |
| Multiple interconnected switches with the same VLAN | One shared broadcast domain for that VLAN |
| Layer 3 switch with 3 VLANs | 3 Layer 2 broadcast domains |
| Router with N active Layer 3 interfaces, each in a separate network | N broadcast domains |

**Important:** The number of broadcast domains is not necessarily equal to the number of physical ports or interfaces. VLANs and Layer 3 boundaries determine broadcast domain separation.

---

## 15. Quick Revision – Switches

| Concept | Important Point |
|---|---|
| Switch | Connects multiple devices in a LAN |
| Default Layer 2 operation | OSI Layer 2 |
| MAC Learning | Based on source MAC address |
| Frame Forwarding | Based on destination MAC address |
| CAM Table | Stores MAC addresses and associated ports |
| Default VLAN | VLAN 1 |
| VLAN | Creates separate broadcast domains |
| Access Port | Belongs to one VLAN |
| Trunk Port | Carries multiple VLANs |
| 802.1Q | VLAN tagging protocol |
| Layer 2 Switch | Performs switching using MAC addresses |
| Layer 3 Switch | Performs switching and IP routing |
| Management IP | Allows remote management of a Layer 2 switch |
| SVI | Virtual interface associated with a VLAN |
| Inter-VLAN Routing | Communication between different VLANs |
| Broadcast Domain | Logical area where a Layer 2 broadcast can reach devices |

---

## 16. Important Terms to Remember

- **MAC Address Table / CAM Table:** Stores learned MAC addresses and their associated switch ports.
- **Unknown Unicast Flooding:** Flooding a frame when the destination MAC address is not present in the MAC address table.
- **VLAN:** Virtual Local Area Network.
- **Access Port:** A switchport assigned to a single VLAN.
- **Trunk Port:** A switchport that carries traffic from multiple VLANs.
- **IEEE 802.1Q:** Standard used for VLAN tagging.
- **Broadcast Domain:** A logical segment within which Layer 2 broadcast frames are forwarded.
- **SVI:** Switch Virtual Interface.
- **Inter-VLAN Routing:** Routing traffic between different VLANs.
- **Routed Port:** A physical switch port configured as a Layer 3 interface.

---

## 17. References

**Video:** CCNA Full Course Day 18 | CCNA Training 2025 | What is VLAN | VLAN Explained Simply

**Channel:** Networkers Guru

**Link:** https://youtu.be/BfiZ5h5s9_o?si=uCv7S3jYqbhB4RC1
