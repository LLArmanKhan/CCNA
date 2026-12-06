
# Network Monitoring – SNMP and Syslog

# 1. SNMP (Simple Network Management Protocol)

## 1.1 Introduction to SNMP

SNMP is an Application Layer (Layer 7) protocol used for monitoring and managing network devices.

In a network, we have multiple devices such as routers, switches, firewalls, and servers. Monitoring each device individually is difficult. SNMP helps us monitor these devices from a centralized location called the SNMP Server.

SNMP provides information about the current status and performance of network devices.

**For example, SNMP can monitor:**
- CPU utilization.
- Memory utilization.
- Disk utilization.
- Interface status (Up/Down).
- Interface and link-related information, such as speed and traffic statistics.

This information helps network administrators understand the health and performance of their network.

## 1.2 SNMP Architecture (Manager and Agent)

SNMP follows a Manager-Agent architecture.

There are two main components:

### 1. SNMP Manager (SNMP Server)

- The SNMP Manager is the central monitoring system.
- It collects information from different network devices.
- It sends requests to SNMP Agents and receives their responses.
- It displays device information to the network administrator.

### 2. SNMP Agent (Network Devices)

- An SNMP Agent runs on managed network devices such as routers, switches, and firewalls.
- It collects information about its device.
- It responds to requests received from the SNMP Manager.
- It can also send notifications when important events occur.

**Example:** A router acts as an SNMP Agent, while the centralized monitoring server acts as the SNMP Manager.

## 1.3 SNMP Versions

SNMP has multiple versions, including:

- SNMPv1
- SNMPv2c
- SNMPv3

SNMPv2c is commonly used in many networks, while SNMPv3 provides authentication and encryption features for more secure communication.

## 1.4 SNMP UDP Port Numbers

SNMP uses UDP for communication.

| UDP Port | Purpose |
|---|---|
| 161 | SNMP requests and responses (Polling) |
| 162 | SNMP traps and notifications received by the Manager |

**Remember:**
- Port 161 is mainly used for SNMP queries and responses.
- Port 162 is used by the Manager to receive notifications.

## 1.5 SNMP Polling and Trapping

The SNMP Manager can receive information from network devices using two methods:

1. Polling
2. Trapping

### A. SNMP Polling

Polling is a request-response communication method in which the SNMP Manager requests information from network devices.

In simple words, the SNMP Manager periodically asks network devices for their information, and the devices respond with the requested information.

**How Polling Works:**

1. The SNMP Manager sends a polling request to an SNMP Agent.
2. The SNMP Agent receives the request.
3. The Agent provides the requested information.
4. The Agent sends a Response message containing that information to the SNMP Manager.
5. The Manager receives and stores/displays the information.

**Example:**

Suppose we have an SNMP Manager monitoring a router.

The Manager sends a request:

"Router, what is your current CPU utilization?"

The router's SNMP Agent responds:

"My current CPU utilization is 45%."

Similarly, the Manager can request information about:
- CPU utilization.
- Memory utilization.
- Interface status.
- Network traffic.
- Packet statistics.

In this way, the Manager regularly collects information about network devices.

### How Frequently Does Polling Happen?

Polling is generally performed periodically, but there is no fixed universal polling interval.

The polling frequency is configured by the network administrator through the SNMP Manager or Network Monitoring Software.

For example:

- Every 30 seconds – Check router CPU utilization.
- Every 1 minute – Check switch interface status.
- Every 5 minutes – Check server memory utilization.
- Every 10 minutes – Collect network traffic statistics.

**Example: 1-Minute Polling Interval**

Suppose the administrator configures a polling interval of 1 minute.

| Time | Manager Request | Agent Response |
|---|---|---|
| 10:00 AM | Check CPU | CPU = 30% |
| 10:01 AM | Check CPU | CPU = 45% |
| 10:02 AM | Check CPU | CPU = 80% |
| 10:03 AM | Check CPU | CPU = 55% |

The Manager sends a new request every 60 seconds and receives the latest available information.

**Important:** The polling interval is configurable. Different devices and different types of information can have different polling intervals.

For example, a core router may be monitored every 30 seconds, while a less critical device may be monitored every 5 minutes.

### Types of Polling

**1. Scheduled Polling**

- Polling happens automatically at a configured time interval.
- The Manager continuously sends requests according to its schedule.
- Example: Checking a router's CPU utilization every 1 minute.

**2. On-Demand (Manual) Polling**

- An administrator or monitoring application manually initiates a request whenever required.
- It does not need to wait for the next scheduled polling cycle.
- Example: An administrator immediately checks the CPU utilization of a router while troubleshooting.

### Important Characteristics of Polling

- Polling is generally performed periodically.
- The polling interval is configurable.
- Manual or on-demand polling can also be initiated.
- It follows a request-response mechanism.
- The SNMP Manager initiates the request.
- The SNMP Agent responds with the requested information.
- It uses two-way communication.

**Remember:**

Polling = Manager Asks → Agent Responds.

The Agent's reply is called a RESPONSE message, not a TRAP message.

---

### B. SNMP Trapping

Trapping is an event-driven notification mechanism.

Unlike polling, the SNMP Agent does not wait for the Manager to request information.

Whenever an important configured event occurs on a network device, the Agent can directly send a notification to the SNMP Manager.

In simple words, the device itself informs the SNMP Manager about an important event without waiting for a request.

### How Trapping Works

1. An important event occurs on a network device.
2. The SNMP Agent detects that event.
3. The Agent generates a Trap notification.
4. The notification is sent directly to the SNMP Manager.
5. The Manager receives the notification and can generate an alert for the network administrator.

### Example: Interface Goes Down

Suppose a switch is connected to an SNMP Manager.

The switch has multiple interfaces, and one of its interfaces is connected to a server.

Suddenly, the server's network cable gets disconnected.

What happens?

1. The switch detects that its connected interface has gone DOWN.
2. The SNMP Agent running on the switch detects this event.
3. The Agent generates an SNMP Trap notification.
4. The Trap is automatically sent to the SNMP Manager.
5. The Manager receives the notification and displays an alert indicating that the interface has gone DOWN.

**Important:** The SNMP Manager did not send any request asking whether the interface was UP or DOWN. The Agent independently detected the event and notified the Manager.

### Does Trapping Happen Periodically?

No. Normal SNMP Trapping is event-driven, not periodic.

Unlike polling, trapping does not have a fixed time interval such as 1 minute, 5 minutes, or 10 minutes.

A Trap is generated whenever a configured event occurs.

For example:

| Time | Event | Trap Notification |
|---|---|---|
| 10:00 AM | Interface goes DOWN | Link-down Trap |
| 10:15 AM | Interface comes UP | Link-up Trap, if configured |
| 10:40 AM | Authentication failure | Relevant Trap, if supported and configured |
| 11:20 AM | Device reboot | Relevant notification, if supported and configured |

If no relevant event occurs, no Trap may be generated.

Similarly, if multiple configured events occur within a short period, multiple Trap notifications can be sent.

**Important:** Not every event automatically generates a Trap. The device must support the notification, and the relevant event notification must be configured or enabled.

### Important Characteristics of Trapping

- Trapping is event-driven.
- It does not happen periodically.
- It happens when a configured event occurs.
- The SNMP Agent initiates the notification.
- The Agent sends the notification without waiting for a request from the Manager.
- Normal SNMP Traps are generally one-way notifications.
- The Manager can generate alerts after receiving the notification.

**Remember:**

Trapping = Agent Detects an Event → Agent Notifies Manager.

---

### C. Polling and Trapping Working Together

Polling and Trapping are not alternatives. Both can work simultaneously in the same network.

**Example:**

Suppose a Data Center has a switch connected to an SNMP Manager.

The administrator configures:

- Polling interval: Every 1 minute.
- Interface monitoring: Enabled.
- Interface link-down notification: Enabled.

Now consider the following situation:

| Time | Activity |
|---|---|
| 10:00:00 | Manager polls the switch and receives interface status = UP. |
| 10:00:20 | The network cable gets disconnected and the interface goes DOWN. |
| 10:00:21 | Agent sends a Link-down Trap to the Manager. |
| 10:01:00 | The scheduled polling cycle runs again. |
| 10:01:00 | Manager receives interface status = DOWN. |

Notice that the Manager received information about the interface failure through the Trap before the next scheduled polling cycle.

However, the scheduled polling continues normally.

**Therefore:**
- Polling regularly collects device information.
- Trapping immediately notifies the Manager about configured events.
- Both mechanisms work together to provide better network monitoring.

---

### D. SNMP Trap vs SNMP Inform

SNMP also provides another notification mechanism called SNMP Inform.

**1. SNMP Trap**

- The Agent sends a notification to the Manager.
- The Manager does not send an acknowledgement.
- The Agent does not receive confirmation that the notification was successfully received.
- It is generally a one-way notification mechanism.

**2. SNMP Inform**

- The Agent sends a notification to the Manager.
- The Manager sends an acknowledgement (Response).
- If the acknowledgement is not received, the Agent can retransmit the notification.
- It provides more reliable notification delivery than a normal Trap.

### Polling vs Trapping – Final Comparison

| Feature | Polling | Trapping |
|---|---|---|
| Initiator | SNMP Manager | SNMP Agent |
| Communication | Request-Response | Unsolicited notification |
| Message | GET Request | TRAP |
| Agent Reply | RESPONSE | No acknowledgement for normal Trap |
| Timing | Periodic or on-demand | Event-driven |
| Frequency | Configurable interval | No fixed interval |
| Purpose | Regularly collect device information | Notify about important events |
| Communication | Two-way | Generally one-way |

---

## 1.6 How to Create an SNMP Server?

A normal server can be configured to work as an SNMP monitoring server by installing suitable network monitoring software.

**Examples of monitoring software:**

- Nagios
- WhatsUp Gold
- SolarWinds

**Working:**

1. Start with a normal server.
2. Install the required monitoring software.
3. Configure the monitoring application.
4. Add the IP addresses of the network devices that need to be monitored.
5. Enable and configure SNMP Agents on those network devices.

Once configured, the server works as an SNMP Manager and starts collecting information from the managed devices.

Network devices generally have SNMP Agent functionality built into their operating system or firmware. Therefore, we usually enable and configure the SNMP Agent instead of installing separate software on every router or switch.

---

# 2. Syslog (System Logging Protocol)

## 2.1 Introduction to Syslog

Syslog is a protocol used to collect, transmit, and store log messages generated by network devices and systems.

In a large network, multiple devices such as routers, switches, firewalls, and servers generate different types of log messages.

Managing these logs individually is difficult. Therefore, Syslog provides a centralized logging mechanism in which logs from multiple devices are collected and stored at a single location called the Syslog Server.

These logs help network administrators understand what is happening inside their network and troubleshoot problems.

## 2.2 SNMP vs Syslog – Fundamental Difference

SNMP and Syslog are both useful for network monitoring, but they serve different primary purposes.

**SNMP:** Primarily monitors the health, status, and performance of network devices.

For example:
- CPU utilization.
- Memory utilization.
- Disk utilization.
- Interface Up/Down status.
- Interface and link statistics.

**Syslog:** Collects and stores event messages, error messages, warnings, and operational logs generated by network devices.

For example:
- OSPF-related events.
- BGP-related events.
- EIGRP-related events.
- Interface state changes.
- Authentication failures.
- Debugging and error messages.

SNMP helps us understand the current condition of a device, whereas Syslog helps us understand what events occurred on that device.

## 2.3 Types of Messages Collected by Syslog

Network devices generate different types of messages. Syslog collects these messages and sends them to the centralized Syslog Server.

Some important categories include:

### 1. Protocol-Based Messages

These messages are generated by network protocols.

**Examples:**
- OSPF neighbor-state changes.
- BGP connection or neighbor-state changes.
- EIGRP-related events.

For example, when an OSPF neighbor relationship goes down, the router may generate a Syslog message describing the event.

### 2. Service-Based Messages

Messages generated by different services running on a network device.

### 3. Debugging Messages

These messages provide detailed information about the internal working of a device or protocol.

They are useful when troubleshooting because they help administrators understand what happened and identify the possible cause of a problem.

### 4. Error and Warning Messages

These messages indicate problems, failures, or unusual conditions occurring on a device.

### 5. Informational Messages

These messages provide information about normal operations and events occurring on a device.

## 2.4 Front-End and Back-End Messages

Network devices generate messages related to both visible operations and background activities.

**Front-End Messages:**

These are messages related to operations or events that can be directly observed through the device's interface or management access.

**Back-End Messages:**

These are messages related to internal operations happening in the background.

For example, routers exchange OSPF Hello packets to discover and maintain neighbor relationships. These exchanges happen internally and are not necessarily visible as ordinary user-facing messages.

If the expected Hello packets are not received within the configured interval, the OSPF neighbor relationship may go down.

The router can generate a Syslog message about this event, which can be sent to the Syslog Server.

This information helps the network administrator investigate why the OSPF adjacency was lost.

**Important:** Syslog stores messages generated by the device. It does not automatically capture every packet exchanged between routers.

## 2.5 How to Create a Syslog Server?

Creating a Syslog Server is similar to setting up an SNMP Server.

We start with a normal server and install suitable Syslog server software or a logging application.

After installation, we configure the server to receive and store log messages from different network devices.

**Working:**

1. Start with a normal server.
2. Install the required Syslog software.
3. Configure the Syslog Server.
4. Configure the network devices that need to send their logs.
5. Configure the Syslog Server's IP address on those devices.

Once configured, the devices start forwarding their generated log messages to the centralized Syslog Server.

## 2.6 Working of Syslog

Syslog generally involves three main components:

1. **Syslog Devices:** Routers, switches, firewalls, and other devices that generate log messages.
2. **Syslog Server:** Receives and stores log messages from different devices.
3. **Network Administrator:** Monitors the logs and takes necessary action.

**Working Process:**

1. Network devices generate log messages when different events occur.
2. These devices forward their log messages to the Syslog Server.
3. The Syslog Server collects and stores the messages centrally.
4. The server can be configured to generate alerts and notifications for important events.
5. The Network Administrator receives these alerts through configured methods such as email or other notification systems.
6. The administrator investigates the issue and takes the required action.

A Syslog architecture can contain multiple devices sending logs to one centralized server. It can also include a Syslog relay that forwards messages from other devices.

## 2.7 Syslog Severity Levels (0–7)

Syslog messages are classified into eight severity levels based on their importance.

The severity level ranges from 0 to 7.

- Level 0 represents the most severe condition.
- Level 7 represents the least severe condition.

As the severity number increases, the importance of the message decreases.

| Level | Severity | Meaning |
|---|---|---|
| 0 | Emergency | System is unusable. |
| 1 | Alert | Immediate action is required. |
| 2 | Critical | Critical condition. |
| 3 | Error | Error condition. |
| 4 | Warning | Warning condition. |
| 5 | Notice | Normal but significant event. |
| 6 | Informational | Informational message. |
| 7 | Debug | Detailed debugging information. |

**Remember the order:**

Emergency → Alert → Critical → Error → Warning → Notice → Informational → Debug.

### Example: Understanding Severity Levels

Suppose we have a banking system that maintains logs related to credit card transactions.

If someone enters an incorrect PIN multiple times, the system can generate log messages recording those failed attempts.

The banking system can be configured with rules to detect repeated failed attempts. For example, after three incorrect PIN attempts, the system may temporarily block the card.

The Syslog system can record the failed attempts and help generate an alert for the responsible administrator.

The administrator or an automated banking security system can then take the necessary action, such as temporarily blocking the card and notifying the customer.

**Note:** Syslog records and reports events; the actual card-blocking action is performed by the banking application's security mechanism, not by Syslog itself.

## 2.8 Applications and Advantages of Syslog

### 1. Centralized Logging

Logs from multiple network devices are collected and stored at one centralized location, making management easier.

### 2. Troubleshooting

Syslog helps administrators investigate network problems by providing event history, error messages, and debugging information.

### 3. Network Security

Syslog can record security-related events, such as unsuccessful login attempts and unauthorized access attempts.

### 4. Event Monitoring

Administrators can monitor important events occurring across network devices.

### 5. Historical Analysis

Since logs can be stored over time, administrators can examine previous events to understand when and how a problem occurred.

---

# 3. SNMP vs Syslog – Final Comparison

| Feature | SNMP | Syslog |
|---|---|---|
| Full form | Simple Network Management Protocol | System Logging Protocol |
| Primary purpose | Monitoring device health and performance | Collecting and storing event logs |
| Information | CPU, memory, disk, interface status | Errors, warnings, protocol events, debugging messages |
| Communication | Polling and trapping | Devices send log messages to the server |
| Main use | Performance and status monitoring | Troubleshooting and security monitoring |
| Server | SNMP Manager | Syslog Server |
| Device component | SNMP Agent | Syslog client/device |

### Practical Example

Suppose an interface on a router goes down.

- SNMP can tell us that the interface is down.
- SNMP Trapping can notify the Manager about the interface-down event.
- Syslog can provide a log message recording the interface-down event and other related events generated by the router.

Both technologies complement each other and help network administrators monitor, manage, and troubleshoot large networks.

---

# 4. Important Concepts to Remember for CCNA

- SNMP is primarily used for device health and performance monitoring.
- SNMP works on a Manager-Agent architecture.
- SNMP Manager is the centralized monitoring system.
- SNMP Agent runs on managed network devices.
- SNMP Polling is request-response communication.
- In polling, the Manager sends a GET request and the Agent sends a RESPONSE.
- Polling is generally periodic, but can also be initiated on demand.
- The polling interval is configurable by the administrator.
- SNMP Trapping is an event-driven notification mechanism.
- In trapping, the Agent detects an event and sends a notification directly to the Manager.
- Normal SNMP Traps do not require acknowledgement.
- SNMP INFORM notifications expect acknowledgement.
- UDP Port 161 is used for SNMP requests and responses.
- UDP Port 162 is used for SNMP traps and notifications received by the Manager.
- Syslog is primarily used for collecting and analyzing device logs.
- Syslog uses severity levels from 0 to 7, where 0 is the most severe and 7 is the least severe.
- Both SNMP and Syslog help administrators manage and troubleshoot large networks.

These two technologies work together to provide better visibility into network health, performance, events, and failures.

# 5. Reference

**Video:** CCNA Playlist 2025 | CCNA Training Videos 2025 | CCNA Full Course Day 24

**Channel:** Networkers Guru

**Link:** https://youtu.be/5eSzt_Kp6e0?si=eaa6cTmStkcDlnAu
