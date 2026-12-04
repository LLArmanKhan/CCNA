
# Port Security

## 1. What is Port Security?

Port Security is a Layer 2 security feature used on switches to control which devices can access a particular switch port based on their MAC addresses.

It helps prevent unauthorized devices from accessing the network through a switch port.

**Example:**

Suppose we have a switch with Port 1, and we want only three specific devices to connect to that port:
- Device A – MAC Address A
- Device B – MAC Address B
- Device C – MAC Address C

We configure Port Security to:
- Allow a maximum of 3 MAC addresses.
- Allow only the MAC addresses of Device A, B and C.

If another device (Device D) connects to that port, a Port Security violation occurs because its MAC address is not authorized.

## 2. Maximum MAC Address Limit

Port Security allows us to define the maximum number of MAC addresses that can be learned or allowed on a particular switch port.

For example:
- Maximum MAC addresses = 3.
- Only three secure MAC addresses are allowed.
- If another unauthorized MAC address appears, a security violation occurs.

## 3. Types of Secure MAC Addresses

### A. Static Secure MAC Address

The network administrator manually configures the MAC addresses that are allowed on a switch port.

### B. Dynamic Secure MAC Address

The switch automatically learns MAC addresses from incoming traffic and adds them to its secure MAC address table.

These addresses are generally lost after a switch reboot unless saved through the configuration.

### C. Sticky Secure MAC Address

The switch dynamically learns MAC addresses and adds them to its running configuration as secure MAC addresses.

These addresses can be retained after a reboot if the running configuration is saved to the startup configuration.

## 4. Port Security Violation Modes

When an unauthorized device connects to a secured port, the switch takes action according to the configured violation mode.

### A. Protect

- Drops frames from unauthorized MAC addresses.
- Does not forward unauthorized traffic.
- Does not generate normal Port Security violation notifications.

### B. Restrict

- Drops frames from unauthorized MAC addresses.
- Increments the security violation counter.
- Can generate syslog messages and SNMP notifications.
- The port remains operational.

### C. Shutdown

- Places the port into the error-disabled state.
- Stops normal traffic forwarding through that port.
- Generates a violation notification and increments the violation counter.
- The port generally requires recovery before it can operate again.

### Port Security Violation Modes – Comparison

| Mode | Action | Port Status |
|---|---|---|
| Protect | Drops unauthorized traffic | Remains up |
| Restrict | Drops traffic + records violation | Remains up |
| Shutdown | Disables the port | Error-disabled |

## 5. Error-Disabled State

When Port Security is configured with the Shutdown violation mode and an unauthorized MAC address is detected, the switch places that port into an error-disabled state.

The port can be recovered manually or through configured automatic recovery.

## 6. Where Can Port Security Be Used?

Port Security is a Layer 2 switch security feature.

- **Switches:** Supported on compatible Layer 2 switchports.
- **Bridges:** MAC-based access control is conceptually relevant, but traditional Cisco Port Security is a switch feature and is not universally supported on bridges.
- **Routers:** Traditional Port Security is generally not supported on routed interfaces.
- **Firewalls:** Traditional switch Port Security is not directly applicable, although some firewalls provide their own MAC-based access-control features.

### Why is Port Security primarily used on switches?

Because it controls which source MAC addresses are allowed to send traffic through a particular Layer 2 switch port.

## 7. Important Limitation

Port Security provides MAC address-based access control, but it does not provide complete protection against MAC spoofing.

An unauthorized device could potentially impersonate an authorized device by using its MAC address.

**Key Takeaway:** Port Security is a Layer 2 switch security feature that restricts access to switch ports based on MAC addresses, limits the number of permitted devices, and defines actions to take when a security violation occurs.
