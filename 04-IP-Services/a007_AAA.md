
# AAA Server (Authentication, Authorization and Accounting)

## 1. What is an AAA Server?

AAA stands for:

1. Authentication
2. Authorization
3. Accounting

An AAA Server is a centralized server used to manage and control user access to networking devices such as routers, switches and firewalls.

### Why do we need an AAA Server?

Suppose we have a large company with:

- Thousands of networking devices.
- Hundreds of network engineers.
- Different network engineers with different experience levels and responsibilities.

Now, every network engineer needs access to networking devices to perform different tasks, such as troubleshooting, configuring devices and monitoring the network.

However, every engineer should not have the same level of access.

For example:

- Fresher: Can only view device configurations and status.
- Experienced Engineer: Can perform basic configurations.
- Senior Engineer: Can perform advanced configurations and make major changes.

Now, if we manually configure usernames, passwords and access privileges on thousands of networking devices, it becomes very difficult.

**Problems with manual configuration:**

1. We have to create user accounts on every networking device.
2. If a new network engineer joins, we have to create their account on every device.
3. If an engineer leaves the company, we have to remove their account from every device.
4. We have to manage different privilege levels on every device.
5. It is difficult to manage and maintain thousands of devices manually.

Therefore, manual management is inefficient and not scalable.

### Solution: AAA Server

Instead of configuring every user separately on every networking device, we create a centralized AAA Server.

All networking devices communicate with this centralized server to verify users and their access permissions.

**How it works:**

1. A network engineer tries to access a router or switch.
2. The networking device sends an authentication request to the AAA Server.
3. The AAA Server checks the user's credentials.
4. If authentication is successful, the server checks the user's authorization and privileges.
5. Based on the server's response, the networking device allows or denies access.

This makes user management centralized, efficient and scalable.

**Important:** The networking device does not independently manage all user credentials when centralized AAA is configured. It acts as an AAA client and communicates with the AAA Server. The device still enforces the access decision.

---

## 2. Three Components of AAA

AAA has three main components:

### A. Authentication – Who are you?

Authentication means verifying the identity of a user.

In simple words, it checks whether the person trying to access the networking device is a legitimate user or not.

**For example:**

Suppose a network engineer wants to access a router.

The router asks for:

- Username
- Password

The AAA Server verifies whether the provided credentials match the stored user information.

- If credentials are correct → Authentication successful.
- If credentials are incorrect → Authentication failed.

**Purpose:** To verify the identity of the user.

### B. Authorization – What can you do?

Authorization determines what actions a user is allowed to perform after successful authentication.

Different network engineers can have different privilege levels.

**For example:**

| User | Authorization |
|---|---|
| Fresher | View configurations and device status |
| Network Engineer | Perform basic configurations |
| Senior Engineer | Perform advanced configurations |
| Network Administrator | Full administrative access |

For example, a fresher might be allowed to execute show commands but not configuration commands.

A senior engineer might have permission to configure interfaces, routing protocols and VLANs.

**Purpose:** To define what an authenticated user can do on a networking device.

### C. Accounting – What did you do?

Accounting keeps a record of user activities on networking devices.

It helps administrators monitor and track what users have done.

For example, suppose a network engineer accesses a router and performs some operations.

The accounting system can record:

- Which user accessed the router.
- When the user logged in and logged out.
- Which commands the user executed (depending on configuration).
- What changes the user made.
- How long the user accessed the device.

These records are useful for auditing, monitoring and troubleshooting.

**Purpose:** To maintain records of user activities.

### Remember AAA

| Component | Question |
|---|---|
| Authentication | Who are you? |
| Authorization | What can you do? |
| Accounting | What did you do? |

---

## 3. AAA Server Protocols – TACACS+ and RADIUS

There are two important protocols used to implement AAA:

1. TACACS+ (Terminal Access Controller Access-Control System Plus)
2. RADIUS (Remote Authentication Dial-In User Service)

We install and configure the appropriate AAA server software/service on a server to provide centralized AAA services.

Both TACACS+ and RADIUS can provide centralized authentication, authorization and accounting.

### A. TACACS+

- Uses TCP port 49.
- Encrypts the entire packet body, except the TACACS+ header.
- Separates Authentication, Authorization and Accounting processes.
- Commonly used for administrative access to network devices.

### B. RADIUS

- Uses UDP port 1812 for Authentication and Authorization.
- Uses UDP port 1813 for Accounting.
- Encrypts only the password field in its traditional protocol packet format, not the entire packet.
- Combines Authentication and Authorization in its access-request process.

### TACACS+ vs RADIUS

| Feature | TACACS+ | RADIUS |
|---|---|---|
| Transport | TCP | UDP |
| Port | 49 | 1812, 1813 |
| Encryption | Entire packet body (except header) | Password field |
| AAA separation | Separate processes | Authentication and Authorization combined |
| Common use | Network device administration | Network access, Wi-Fi, VPN, etc. |

---

## 4. Working of a RADIUS Server

Let's understand the working with an example.

Suppose we have:

- One RADIUS Server.
- One Router.
- One Network Engineer.

### IP Addresses

| Device | IP Address |
|---|---|
| Router | 192.168.1.1 |
| RADIUS Server | 10.1.1.1 |

The RADIUS Server contains the user authentication information (or accesses an external user database).

Let's understand the complete process.

### Step 1: User sends an access request

The network engineer wants to access the router using Telnet.

```bash
telnet 192.168.1.1
```

The request reaches the router.

### Step 2: Router communicates with the RADIUS Server

The router is configured to use the RADIUS Server for authentication.

Therefore, instead of checking a locally configured username and password, it communicates with the RADIUS Server.

The router sends an Access-Request to the RADIUS Server.

### Step 3: Router asks for username and password

The router prompts the user to enter their username and password.

For example:

```text
Username: Arman
Password: ********
```

### Step 4: Credentials are forwarded to the RADIUS Server

The router sends a RADIUS Access-Request containing the user's credentials and other required information to the RADIUS Server.

### Step 5: RADIUS Server verifies the credentials

The RADIUS Server checks whether the username and password are valid.

- If credentials are valid → Access-Accept.
- If credentials are invalid → Access-Reject.

### Step 6: Router acts on the response

If the router receives Access-Accept, it allows the user to log in.

If it receives Access-Reject, it denies access.

### RADIUS authentication flow

```text
Network Engineer
       |
       | Wants to access the router
       |
       v
Telnet / SSH request
       |
       v
Router (AAA Client)
192.168.1.1
       |
       | RADIUS Access-Request / Response
       |
       v
RADIUS Server
10.1.1.1 – Verifies credentials
       |
       | Access-Accept / Access-Reject
       |
       v
Access granted / Access denied
```

---

## 5. AAA Client and AAA Server

This is an important CCNA concept.

### AAA Client:

- Networking devices such as routers, switches and firewalls act as AAA clients.
- They communicate with the AAA Server.
- They forward authentication requests and enforce the server's response.

### AAA Server:

- The centralized server running the AAA service.
- It verifies user credentials.
- It provides authorization information.
- It maintains accounting records.

**For example:**

| Device | Role |
|---|---|
| Router | AAA Client |
| Switch | AAA Client |
| Firewall | AAA Client |
| RADIUS Server | AAA Server |
| TACACS+ Server | AAA Server |

**Important:** The router or switch is called an AAA client because it communicates with the AAA Server. The end user (network engineer) is not the AAA client.

---

## 6. Important CCNA Points

1. AAA stands for Authentication, Authorization and Accounting.
2. AAA provides centralized user access management.
3. TACACS+ and RADIUS are commonly used AAA protocols.
4. TACACS+ uses TCP port 49.
5. RADIUS uses UDP port 1812 for authentication/authorization and UDP port 1813 for accounting.
6. Networking devices act as AAA clients.
7. The centralized server acts as the AAA Server.
8. Authentication verifies the identity of a user.
9. Authorization determines what an authenticated user can do.
10. Accounting records user activities.
11. RADIUS sends Access-Request, Access-Accept or Access-Reject messages.
12. AAA can also be configured with local authentication as a fallback if the centralized server becomes unavailable.

**One important correction to remember:** RADIUS does not simply receive an IP address and decide whether that IP is allowed. It generally authenticates using user credentials and can also consider additional attributes, such as the NAS/device, port, and network access information. The user's IP address alone is not the normal basis for authentication.

---

## 7. Quick Revision

| Term | Meaning |
|---|---|
| AAA | Authentication, Authorization, Accounting |
| Authentication | Who are you? |
| Authorization | What can you do? |
| Accounting | What did you do? |
| TACACS+ | AAA protocol using TCP 49 |
| RADIUS | AAA protocol using UDP 1812/1813 |
| AAA Client | Router, switch, firewall |
| AAA Server | Centralized authentication/authorization server |
| Access-Accept | Request accepted |
| Access-Reject | Request rejected |

# 8. Reference

**Video:** CCNA Course Video in Hindi 2025 | CCNA Playlist 2025 | CCNA | CCNA Training Video | CCNA Day 26

**Channel:** Networkers Guru

**Link:** https://youtu.be/m5KesbYZwmw?si=LmMNUq63l3iVYF9C
