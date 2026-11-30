# DHCP (Dynamic Host Configuration Protocol)

## 1. What is DHCP?

DHCP stands for **Dynamic Host Configuration Protocol**.

DHCP is a network protocol that automatically assigns IP addresses and other network configuration parameters to devices (clients) in a network.

Whenever a device connects to a network and requests an IP address, the DHCP server provides an available IP address to that device.

- DHCP mostly provides Private IP addresses because it is generally used in Local Area Networks (LANs).
- However, DHCP can also assign Public IP addresses. For example, an ISP can use DHCP to assign a public IP address to a customer's router.

### Why Do We Need DHCP?

We can manually configure IP addresses on computers. This is called **Static IP Configuration**.

But imagine a network having thousands of computers. Manually configuring and maintaining IP addresses for every computer becomes difficult and can also lead to configuration errors.

Therefore, we use a DHCP server to automatically assign IP addresses to clients.

## 2. DHCP Client and DHCP Server

DHCP works at the Application Layer of the TCP/IP model and follows the **Client-Server Architecture**.

There are two main components:

**I. DHCP Client:**

The device that requests an IP address from the DHCP server.

**II. DHCP Server:**

The device that automatically assigns IP addresses to DHCP clients.

The DHCP server maintains a pool of available IP addresses and assigns them to clients whenever they request an IP address.

### Where Can We Configure a DHCP Server?

We can configure a DHCP server on different network devices, such as:

- Router
- Firewall
- Switch
- Other devices that support DHCP server functionality

For a DHCP server to provide IP addresses to clients, it must be present in the network or must be reachable by those clients.

In other words:

- The DHCP server can be in the same network as the clients.
- Alternatively, it can be in another network, provided that the clients can reach it through a DHCP Relay Agent.

We will understand DHCP Relay in detail later.

## 3. DHCP Scope

A DHCP server administrator defines a range of IP addresses that the server can allocate to clients.

This range is called a **DHCP Scope**.

**Example:**

Suppose we configure a DHCP server with the following IP address range:

- Starting IP: `192.168.1.10`
- Ending IP: `192.168.1.200`

Now, whenever a device requests an IP address, the DHCP server can allocate an available IP address from this range.

This defined range is called a Scope.

**Important:** The DHCP server can only allocate valid and available host IP addresses from its configured scope. Network addresses, broadcast addresses and excluded addresses cannot be assigned to ordinary clients.

## 4. Dynamic IP Address Allocation and Lease Time

DHCP dynamically allocates IP addresses to clients for a specific period called a **Lease Time**.

**For example:**

- Suppose a DHCP server assigns `192.168.1.10` to my computer.
- The lease time is 15 minutes.
- Before the lease expires, my computer sends a DHCP Request to renew the IP address.
- If the DHCP server approves the renewal, my computer can continue using the same IP address.
- If the lease expires without renewal, the server can make that IP address available for another device.

**Note:** DHCP clients normally attempt to renew their leases automatically before they expire. They don't necessarily wait until the entire lease time is over.

## 5. DHCP Lease Table

A DHCP server maintains a **DHCP Lease Table**.

It keeps track of which IP address has been assigned to which client.

**For example:**

| MAC Address | Assigned IP Address |
|---|---|
| AA:BB:CC:11:22:33 | 192.168.1.10 |
| AA:BB:CC:44:55:66 | 192.168.1.11 |
| AA:BB:CC:77:88:99 | 192.168.1.12 |

This helps the DHCP server maintain the mapping between client MAC addresses and their assigned IP addresses.

## 6. What Information Does DHCP Provide?

A DHCP server provides multiple network configuration parameters to its clients.

**I. IP Address:** Assigns an IP address to the client.

**II. Subnet Mask:** Defines which bits represent the network portion and which bits represent the host portion of an IP address.

**III. Domain Name:** Provides the domain name associated with the network.

**IV. Default Gateway:** Provides the IP address of the router that the client uses to communicate with devices outside its local network.

**V. DNS Server:** Provides the IP address of the DNS server, which resolves domain names into IP addresses.

**VI. WINS Server:** Can provide the IP address of a Windows Internet Name Service (WINS) server, which resolves NetBIOS names into IP addresses in legacy Windows networks.

## 7. DHCP Port Numbers

DHCP uses UDP (User Datagram Protocol).

It uses two port numbers:

- **UDP Port 67:** DHCP Server
- **UDP Port 68:** DHCP Client

| Component | Port | Purpose |
|---|---:|---|
| DHCP Client | 68 | Sends requests |
| DHCP Server | 67 | Receives client requests |
| DHCP Server | 67 | Sends responses |
| DHCP Client | 68 | Receives server responses |

**In simple terms:**

- Client sends from port 68 to port 67.
- Server sends from port 67 to port 68.

## 8. DORA Process (How DHCP Works)

DHCP uses the **DORA process** to assign an IP address to a client.

DORA stands for:

1. Discover
2. Offer
3. Request
4. Acknowledge

Let's understand all four steps in detail.

### Step 1: DHCP Discover

When a new device connects to a network, it does not have an IP address.

Therefore, it doesn't know where the DHCP server is located.

So, the client broadcasts a DHCP Discover message to find available DHCP servers in the network.

The Discover message contains:

| Field | Value |
|---|---|
| Source IP | 0.0.0.0 |
| Destination IP | 255.255.255.255 |
| Source MAC | Client's MAC address |
| Destination MAC | FF:FF:FF:FF:FF:FF |
| Source UDP Port | 68 |
| Destination UDP Port | 67 |

**Why does the client use these addresses?**

- Source IP is `0.0.0.0` because the client doesn't have an IP address yet.
- Destination IP is `255.255.255.255` because the client wants to broadcast the message to the local network.
- Source MAC is the client's own MAC address.
- Destination MAC is `FF:FF:FF:FF:FF:FF`, which is the Ethernet broadcast MAC address.

Now, all devices in the local broadcast domain receive this message.

Other devices ignore it, while the DHCP server processes it because the message is intended for DHCP servers.

### Step 2: DHCP Offer

After receiving the Discover message, the DHCP server checks its available IP address pool.

It selects an available IP address and sends a DHCP Offer message to the client.

**For example:**

The DHCP server offers:

`192.168.1.10`

Along with the IP address, it can also provide:

- Subnet Mask
- Default Gateway
- DNS Server
- Lease Time

The server's Offer can be broadcast or unicast depending on the client's state and the broadcast flag.

### Step 3: DHCP Request

Now, suppose the client receives offers from multiple DHCP servers.

**For example:**

- DHCP Server 1 offers `192.168.1.10`.
- DHCP Server 2 offers `192.168.1.20`.
- DHCP Server 3 offers `192.168.1.30`.

The client selects one offer, let's say from DHCP Server 1.

Now, the client broadcasts a DHCP Request message to indicate that it has selected the offer from DHCP Server 1.

**Why is the Request message broadcast?**

Because there can be multiple DHCP servers in the same network.

When the client broadcasts its Request message:

- DHCP Server 1 understands that its offer has been selected.
- DHCP Servers 2 and 3 understand that their offers have not been selected.

Therefore, the other DHCP servers can withdraw their offers and make their offered IP addresses available again.

### Step 4: DHCP Acknowledge (ACK)

Finally, the selected DHCP server sends a DHCP Acknowledge message to the client.

It confirms that the selected IP address has been allocated to the client.

Now, the client can configure its network interface and start communicating over the network.

![alt text](b0007_image.png)

### Complete DORA Communication

**Important: Which DORA messages are broadcast?**

- Discover – Broadcast
- Offer – Can be broadcast or unicast
- Request – Broadcast (during the initial allocation process)
- Acknowledge – Can be broadcast or unicast

**Remember:** Discover and Request are broadcast in the initial DHCP allocation process.

## 9. DHCP Communication Across Routers

One important thing to understand is that routers do not normally forward broadcast messages from one network to another.

Let's understand this with an example.

![alt text](b0008_image.png)

Suppose:

- We have a client in Network A.
- We have a router connecting Network A and Network B.
- Our DHCP server is located in Network B.

Now, the client broadcasts a DHCP Discover message.

The router will not forward this broadcast message to Network B by default.

So, how will the client communicate with the DHCP server?

For this, we use a **DHCP Relay Agent**, also called DHCP Relay.

## 10. DHCP Relay Agent (DHCP Helper Address)

### What is DHCP Relay?

DHCP Relay Agent is used when DHCP Clients and the DHCP Server are located in different networks or broadcast domains.

- DHCP Discover is a broadcast message.
- Routers do not normally forward broadcast messages between different networks.
- Therefore, a DHCP Server in another network cannot directly receive the client's DHCP Discover broadcast.
- DHCP Relay Agent solves this problem by forwarding DHCP client requests to the DHCP Server using Unicast.

**Purpose:** To allow DHCP Clients to obtain IP addresses from a DHCP Server located in a different network.

### Why Do We Need DHCP Relay?

Suppose a DHCP Client is connected to Router Interface G0/0, while the DHCP Server is connected to Router Interface G0/1.

When the client needs an IP address, it sends a DHCP Discover broadcast.

The router receives this broadcast but does not forward it to another network by default.

As a result, the DHCP Server cannot receive the Discover message.

To solve this problem, we configure DHCP Relay on the router.

### DHCP Relay Topology

Example Network:

- Network N0: `192.168.10.0/24`
- Network N1: `192.168.20.0/24`
- Network N2: `192.168.30.0/24`

Router Interfaces:

| Interface | IP Address | Connected Network |
|---|---|---|
| G0/0 | 192.168.10.1 | N0 |
| G0/1 | 192.168.20.1 | N1 |
| G0/2 | 192.168.30.1 | N2 |

Devices:

- PC-A connected to N0.
- DHCP Server connected to N1 with IP `192.168.20.10`.
- PC-B connected to N2.

### DHCP Relay – Step-by-Step Working

DHCP Relay works with the DHCP DORA process.

#### Step 1: DHCP Discover (Client → Router)

When a client needs an IP address, it sends a DHCP Discover broadcast.

Packet Information:

| Field | Value |
|---|---|
| Source IP | 0.0.0.0 |
| Destination IP | 255.255.255.255 |
| Source UDP Port | 68 |
| Destination UDP Port | 67 |

The router receives this broadcast on its client-facing interface.

#### Step 2: Router Processes the DHCP Request

The router identifies the DHCP request and processes it as a DHCP Relay Agent.

Two important actions take place:

**A. GIADDR Field**

The router inserts the IP address of its client-facing interface into the GIADDR field.

For example:

```text
GIADDR = 192.168.10.1
```

GIADDR stands for Gateway IP Address.

It identifies the network from which the DHCP client request originated.

**B. Unicast Forwarding**

The router forwards the DHCP request to the configured DHCP Server using Unicast.

Example:

```text
DHCP Server IP = 192.168.20.10
```

The relay request is forwarded using UDP port 67 as both source and destination port.

**Note:** The outer IP packet's source address and the DHCP message's GIADDR are separate fields.

#### Step 3: DHCP Server Receives the Request

The DHCP Server receives the relayed DHCP Discover.

It checks the GIADDR field.

Example:

```text
GIADDR = 192.168.10.1
```

The server understands that the client belongs to Network N0 (`192.168.10.0/24`).

It selects the appropriate DHCP address pool.

Example DHCP Pools:

| Pool | Network | Available IP |
|---|---|---|
| Pool N0 | 192.168.10.0/24 | 192.168.10.100 |
| Pool N2 | 192.168.30.0/24 | 192.168.30.100 |

Since GIADDR belongs to N0, the server selects Pool N0.

#### Step 4: DHCP Offer (Server → Router → Client)

The DHCP Server generates a DHCP Offer containing the offered IP address and other network configuration.

Example:

```text
Offered IP = 192.168.10.100
```

The server sends the response to the relay agent.

The router receives the response and forwards the DHCP Offer to the correct client.

#### Step 5: DHCP Request (Client → Router → Server)

The client receives the DHCP Offer and sends a DHCP Request to accept the offered IP address.

The router receives this request and relays it to the DHCP Server using Unicast.

#### Step 6: DHCP ACK (Server → Router → Client)

The DHCP Server verifies the request and sends a DHCP ACK.

The router forwards the ACK to the client.

The client can now use the assigned IP address.



### What is GIADDR?

GIADDR stands for Gateway IP Address.

It is a field inside the DHCP message used by the DHCP Relay Agent.

The relay agent inserts the IP address of its client-facing interface into GIADDR.

The DHCP Server uses GIADDR to identify the client's originating subnet.

Based on GIADDR, the DHCP Server selects the appropriate DHCP address pool.

**Example:**

```text
Client Network = 192.168.10.0/24
Router G0/0 = 192.168.10.1

GIADDR = 192.168.10.1
```

**Important:** GIADDR contains the client-facing interface IP, not necessarily the server-facing interface IP.

### Client-Facing vs Server-Facing Interface

**Client-Facing Interface:**

The router interface connected to the network where DHCP Clients are located.

**Server-Facing Interface:**

The router interface connected to the network where the DHCP Server is located.

Example:

| Interface | Role |
|---|---|
| G0/0 | Client-facing interface for N0 |
| G0/1 | Server-facing interface for N1 |
| G0/2 | Client-facing interface for N2 |

### DHCP Relay and Unicast

The complete communication works as follows:

1. DHCP Clients initially send DHCP Discover as Broadcast.
2. The router receives the broadcast on the client-facing interface.
3. The router processes the request as a DHCP Relay Agent.
4. The router forwards the DHCP request to the DHCP Server using Unicast.
5. The DHCP Server sends its response back through the relay agent.
6. The router delivers the response to the appropriate client.

**Broadcast:** A message sent to all relevant devices in a broadcast domain.

**Unicast:** A message sent to one specific destination.

### DHCP Relay Configuration – Helper Address

Cisco uses the `ip helper-address` command to configure DHCP Relay.

The helper address represents the DHCP Server's IP address.

We configure the helper address on the client-facing interface.

**Remember:**

- `ip helper-address` = Where to forward the DHCP request.
- GIADDR = Which client network the request came from.

DHCP Relay allows multiple networks to use a centralized DHCP Server.

## 11. DHCP Scope vs Superscope

### DHCP Scope

A Scope is a defined range of IP addresses that a DHCP server can allocate to clients.

**Example:**

`10.0.1.10 – 10.0.1.200`

This is one DHCP Scope.

### DHCP Superscope

A Superscope is a collection of multiple DHCP scopes grouped together on a DHCP server.

**For example:**

- Scope 1: `10.0.1.10 – 10.0.1.200`
- Scope 2: `10.0.2.10 – 10.0.2.200`

When we combine these scopes, we create a Superscope.

### Benefits / Uses of Superscope

I. It helps manage multiple IP subnets configured on the same physical network.

II. It allows a DHCP server to manage multiple scopes together.

III. It can help when an existing subnet's IP address range is exhausted and an additional subnet is introduced on the same physical network.

IV. It makes managing multiple scopes easier.

**Important:** A Superscope does not simply combine two ranges into one larger subnet. Each individual scope still belongs to its own IP subnet. It is also not a mechanism for automatically increasing the IP pool whenever one scope becomes full.

## 12. Quick Revision

| Topic | Important Information |
|---|---|
| Full Form | Dynamic Host Configuration Protocol |
| TCP/IP Layer | Application Layer |
| Architecture | Client-Server |
| Transport Protocol | UDP |
| Server Port | 67 |
| Client Port | 68 |
| IP Allocation | Dynamic |
| Address Type | Mostly Private IP |
| Lease | Time period for which an IP is allocated |
| Scope | Defined range of IP addresses |
| Superscope | Collection of multiple DHCP scopes |
| Lease Table | Maintains client MAC-to-IP allocation information |
| DHCP Process | DORA |
| Relay Agent | Forwards DHCP messages across subnets |
| Helper Address | Configures the DHCP Relay destination |
| GIADDR | Identifies the client's originating subnet |

**DORA = Discover → Offer → Request → Acknowledge**

**DHCP Relay = Broadcast request → Relay Agent → Unicast to DHCP Server**

## 13. Reference

**Video:** Dynamic Host Configuration Protocol (DHCP)-Hindi/Urdu | How DHCP works | CCNA Full course in hindi

**Channel:** Technical Guftugu

**Link:** https://youtu.be/FhezqYWp2r4?si=rlJo0xt7r8JOAxv