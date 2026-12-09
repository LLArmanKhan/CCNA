# Linux Commands – Lecture 2

## 1. `wc` – Word Count

The `wc` command is used to count information from a file.

It provides three main counts by default:

1. Number of lines.
2. Number of words.
3. Number of bytes.

**Syntax:**
```bash    
wc filename
```

**Examples:**
```bash
wc file.txt
wc -l file.txt
wc -w file.txt
wc -c file.txt
```

- `-l` = Lines
- `-w` = Words
- `-c` = Bytes

The `wc` command can also work with multiple files.

## 2. `cut` – Extract Specific Data

The `cut` command is used to extract specific bytes, characters or fields (columns) from a file.

**Syntax and Examples:**

```bash
cut -b 3-7 file.txt
```
Extracts bytes 3 to 7.

```bash
cut -c 3-7 file.txt
```
Extracts characters 3 to 7.

```bash
cut -f 3 file.txt
```
Extracts the third field (column), assuming TAB-separated data.

```bash
cut -d ',' -f 3 file.txt
```
Extracts the third field from comma-separated data.

- `-b` = Bytes
- `-c` = Characters
- `-f` = Fields / Columns
- `-d` = Delimiter

## 3. `tee` – Display and Save Output

The `tee` command is used when we want to display command output on the terminal and save the same output into a file simultaneously.

**Syntax:**
```bash
command | tee filename
```

**Example:**
```bash
echo "Hello Linux" | tee file.txt
```

The output will be displayed on the terminal and also stored in `file.txt`.

## 4. `sort` – Sort File Contents

The `sort` command is used to arrange the contents of a file in a particular order.

By default, it sorts lines in ascending alphabetical order.

**Syntax:**
```bash
sort filename
```

**Important Options:**

```bash
sort -r file.txt
```
Sorts in reverse order.

```bash
sort -n file.txt
```
Sorts numerically.

```bash
sort -nr file.txt
```
Sorts numerically in descending order.

**Important:** The `sort` command only displays sorted data. It does not modify the original file by default.

To save sorted data into another file:

```bash
sort file.txt > sorted.txt
```

## 5. `diff` – Compare Two Files

The `diff` command is used to compare two files and identify the differences between their contents.

**Syntax:**
```bash
diff file1.txt file2.txt
```

It displays the differences between the two files, such as added, deleted or changed lines.

**Important:**
- `diff` compares two files.
- It displays the actual content differences.
- It does not modify the original files.

---

## Quick Revision

| Command | Purpose |
|---|---|
| `wc` | Counts lines, words and bytes |
| `cut` | Extracts specific data |
| `tee` | Displays and saves output |
| `sort` | Sorts file contents |
| `diff` | Compares two files |

---

# SSH (Secure Shell)

## 1. What is SSH?

- SSH stands for **Secure Shell**.
- It is an Application Layer protocol used to securely access and manage remote computers or servers over a network.
- Using SSH, we can access a remote server's terminal from our local computer and execute commands on it.
- SSH encrypts communication between the client and the server.

**Example:** We can use SSH to remotely access an AWS EC2 Linux instance from our Windows laptop.

## 2. SSH Port and Protocol

- SSH uses **TCP port 22** by default.
- It uses the TCP protocol for reliable communication.
- SSH operates at the Application Layer.

## 3. SSH Connection

**Syntax:**

```bash
ssh username@IP_address
```

**Example:**

```bash
ssh ubuntu@192.168.1.10
```

- `ssh` → Command to establish an SSH connection.
- `ubuntu` → Username of the remote server.
- `192.168.1.10` → IP address of the remote server.

After successful authentication, we get access to the remote server's terminal.

## 4. SSH Key-Based Authentication

SSH supports authentication using a Public Key and a Private Key.

A Public-Private Key Pair consists of two mathematically related cryptographic keys.

- **Private Key:** Stored securely on the client (our laptop).
- **Public Key:** Stored on the remote server.

### AWS EC2 Example

When creating an AWS EC2 instance, we can create or select an SSH Key Pair.

- AWS provides the Private Key (`.pem` file) for download.
- The corresponding Public Key is configured on the EC2 instance.
- We store the Private Key securely on our local computer.
- We never share or send our Private Key to the server.

### How Does Authentication Work?

1. Our local computer sends an SSH connection request to the remote server.
2. The server checks the configured Public Key for the requested user.
3. The server sends a cryptographic challenge.
4. Our local SSH client uses the Private Key to generate a digital signature for the challenge.
5. The client sends that signature to the server.
6. The server uses the corresponding Public Key to verify the signature.
7. If verification is successful, authentication succeeds and the server allows access.

**Important:**
- Private Key → Used to digitally sign.
- Public Key → Used to verify the signature.
- Private Key is never sent to the server.
- The Private Key does not directly encrypt the challenge.

## 5. SSH Encryption

- SSH encrypts communication between the client and server.
- Once the SSH connection is established, commands and their responses travel through an encrypted channel.
- Public-Key Authentication and SSH Communication Encryption are two different concepts.

## 6. SSH vs Telnet

| SSH | Telnet |
|---|---|
| Secure remote access | Unencrypted remote access |
| Communication is encrypted | Communication is unencrypted |
| Uses TCP port 22 by default | Uses TCP port 23 by default |
| Recommended | Generally insecure |

## 7. Useful SSH Commands

**Connect to a remote server:**

```bash
ssh username@IP_address
```

**Connect using a specific Private Key:**

```bash
ssh -i devops.pem username@IP_address
```

**Connect using a different port:**

```bash
ssh -p 2222 username@IP_address
```

**Exit from the remote server:**

```bash
exit
```

**Generate an SSH Key Pair:**

```bash
ssh-keygen
```

**Copy the Public Key to a remote Linux server:**

```bash
ssh-copy-id username@server_ip
```

## 8. Quick Revision

| Concept | Description |
|---|---|
| Full Form | Secure Shell |
| OSI Layer | Application Layer |
| Transport Protocol | TCP |
| Default Port | 22 |
| Authentication | Password or Public-Key Authentication |
| Private Key | Stored on client |
| Public Key | Stored on server |
| Private Key Operation | Digital Signing |
| Public Key Operation | Signature Verification |
| Communication | Encrypted |

**Final Understanding:** SSH allows us to securely access remote servers using an encrypted connection. In Public-Key Authentication, the client proves possession of its Private Key, while the server verifies the proof using the corresponding Public Key.

---

# Linux Commands – Disk, Processes, Memory & System Monitoring

## 1. Disk Storage Management

### A. `df` – Disk Free

The `df` command stands for **Disk Free**.

It is used to display information about filesystem disk space, including:
- Total disk space available.
- Used disk space.
- Available (free) disk space.
- Percentage of disk space used.
- Filesystem mount points.

**Syntax:**

```bash
df
```

This displays disk usage information in the default block format.

**Human-Readable Format:**

```bash
df -h
```

- `-h` stands for human-readable.
- Displays storage information in KB, MB, GB, etc., instead of raw blocks.

**Example:**

```bash
df -h
```

**Important:**
- `df` provides information about the filesystems mounted on the system.
- It does not show the individual disk space consumed by every directory.
- If we want to check the filesystem containing a particular directory or file, we can specify its path.

Example:

```bash
df -h /home
```

This displays the disk usage of the filesystem on which `/home` is located.

---

### B. `du` – Disk Usage

The `du` command stands for **Disk Usage**.

It is used to determine how much disk space is consumed by a particular file or directory.

It helps us identify which files or directories are consuming more storage.

**Syntax:**

```bash
du filename
```

```bash
du directory_name
```

**Human-Readable Format:**

```bash
du -h filename
```

```bash
du -h directory_name
```

- `-h` displays the storage information in a human-readable format (KB, MB, GB).

**Useful Commands:**

**1. Check the size of a particular directory:**

```bash
du -sh directory_name
```

- `-s` stands for summarize.
- Displays only the total disk usage of the specified directory instead of listing all its subdirectories.
- `-h` displays the result in a human-readable format.

**2. Check the size of individual subdirectories:**

```bash
du -h directory_name
```

**3. Check the size of a particular file:**

```bash
du -h filename
```

**Important Difference Between `df` and `du`:**

| `df` | `du` |
|---|---|
| Displays filesystem disk usage. | Displays disk space consumed by files and directories. |
| Shows total, used and available space. | Shows how much space a particular file or directory occupies. |
| Useful for checking overall filesystem storage. | Useful for identifying storage consumption by specific directories or files. |

---

## 2. Process Management

A process is a program or command that is currently executing in the operating system.

Every process is assigned a unique **Process ID (PID)**.

### A. `ps` – Process Status

The `ps` command stands for **Process Status**.

It is used to display information about currently running processes.

It provides information such as:
- Process ID (PID).
- Terminal associated with the process.
- CPU time.
- Command associated with the process.

**Syntax:**

```bash
ps
```

By default, it displays processes associated with the current terminal session.

**Example:**

```bash
ps
```

This may display information such as:

```text
PID     TTY       TIME       CMD
1250    pts/0     00:00:00   bash
```

Here:
- `PID`: Process ID.
- `CMD`: Command being executed.
- `bash`: The Bash shell process.

**To display all processes:**

```bash
ps aux
```

This displays processes running across the system, including processes belonging to other users.

---

### B. `top` – Display Running Processes

The `top` command is used to monitor running processes in real time.

It provides information about:
- Running processes.
- Process IDs (PIDs).
- CPU utilization.
- Memory utilization.
- System load.
- Process status.

**Syntax:**

```bash
top
```

Unlike `ps`, which provides a snapshot of processes, `top` continuously refreshes the information.

**Important:**
- Press `q` to exit the `top` interface.

---

### C. `kill` – Terminate a Process

The `kill` command is used to send a signal to a process, usually to terminate it.

We identify the process using its Process ID (PID).

**Syntax:**

```bash
kill PID
```

By default, the `kill` command sends the `SIGTERM` (Signal 15) signal.

- It requests the process to terminate gracefully.
- The process gets an opportunity to perform cleanup operations before exiting.

**Example:**

```bash
kill 1250
```

This sends a termination request to the process having PID 1250.

**Forcefully Terminate a Process:**

```bash
kill -9 PID
```

Example:

```bash
kill -9 1250
```

- `-9` sends the `SIGKILL` signal.
- It forcefully terminates the process.
- The process cannot catch or ignore this signal and cannot perform its normal cleanup operations.

**Important Difference:**

| Command | Signal | Function |
|---|---|---|
| `kill PID` | SIGTERM (15) | Requests graceful termination. |
| `kill -9 PID` | SIGKILL (9) | Forcefully terminates the process. |

**Note:** Always prefer normal termination using `kill PID` first. Use `kill -9` only when necessary.

---

## 3. RAM and Memory Management

### A. `free` – Display Memory Usage

The `free` command is used to display information about the system's memory utilization.

It provides information about:
- Total RAM.
- Used RAM.
- Free RAM.
- Shared memory.
- Buffer and cache memory.
- Available memory.
- Swap memory utilization.

**Syntax:**

```bash
free
```

This displays memory information in the default format, generally in KB.

**Human-Readable Format:**

```bash
free -h
```

- `-h` stands for human-readable.
- Displays memory information in KB, MB, GB, etc.

**Example:**

```bash
free -h
```

This displays RAM and swap memory statistics in an easy-to-understand format.

**Important:**
- RAM is the primary memory used by running processes.
- Swap is disk space used as an extension of memory management when required.
- The `available` column gives an estimate of how much memory can be made available for new applications without swapping.

---

## 4. `fuser` – Identify Processes Using Files and Ports

The `fuser` command is used to identify which processes are accessing or using a particular file, directory, or network socket.

It displays the Process IDs (PIDs) of the processes using the specified resource.

### A. Check Which Process Is Using a File

**Syntax:**

```bash
fuser filename
```

This displays the PIDs of processes currently accessing the specified file.

### B. Display Detailed Information

```bash
fuser -v filename
```

- `-v` stands for verbose.
- Displays detailed information, including the user, PID, access type and command.

### C. Kill Processes Using a File

```bash
fuser -k filename
```

- `-k` sends a termination signal to the processes using the specified file.
- By default, it sends SIGKILL.

**Note:** Use this carefully because it can forcefully terminate processes.

### D. Check Whether a Port Is Already Occupied

The `fuser` command can also be used to identify processes using a particular network port.

**Syntax:**

```bash
fuser -v -n tcp PORT_NUMBER
```

Example:

```bash
fuser -v -n tcp 8080
```

This identifies processes using TCP port 8080.

### E. Kill a Process Using a Particular Port

```bash
fuser -k -n tcp 8080
```

This terminates processes using TCP port 8080.

**Important:**
- `-n` specifies the namespace.
- `tcp` specifies the TCP network namespace.
- `-k` terminates the processes using the specified resource.
- Appropriate permissions may be required to identify or terminate processes belonging to other users.

---

## 5. `nohup` – Run Processes After Terminal Disconnection

The `nohup` command stands for **No Hang Up**.

It is used to run a command or process so that it continues executing even after the user disconnects from the terminal or closes the terminal session.

Normally, when a terminal session ends, processes associated with that session may receive a SIGHUP (Hang Up) signal.

`nohup` makes the command ignore this signal.

### A. Basic Syntax

```bash
nohup command
```

Example:

```bash
nohup python3 script.py
```

This runs the Python script while ignoring the SIGHUP signal.

### B. Store Output in a Log File

When we execute a command using `nohup`, its output is redirected to a file named `nohup.out` by default if standard output is connected to a terminal.

We can also specify our own log file.

**Example:**

```bash
nohup python3 script.py > nohup.log 2>&1 &
```

Explanation:

- `nohup`: Prevents the command from being terminated by SIGHUP.
- `python3 script.py`: Command being executed.
- `>`: Redirects standard output to a file.
- `nohup.log`: File in which output is stored.
- `2>&1`: Redirects standard error to the same location as standard output.
- `&`: Runs the process in the background.

### C. Append Logs to an Existing File

```bash
nohup python3 script.py >> nohup.log 2>&1 &
```

- `>>` appends new output to the existing file.
- Existing log information is preserved.
- `>` would overwrite the existing file contents.

**Important Example:**

Suppose we have two commands, A and B, and we want to collect their output in the same log file.

First command:

```bash
nohup command_A >> nohup.log 2>&1 &
```

Second command:

```bash
nohup command_B >> nohup.log 2>&1 &
```

Now, the output from both commands will be appended to the same `nohup.log` file.

**Important:**
- `nohup` is not specifically a log collection command.
- Its primary purpose is to keep a command running despite terminal disconnection.
- Output redirection is used to collect and store logs.
- `nohup` does not automatically combine output from multiple commands; we must redirect them to the same file.

---

## 6. `vmstat` – Virtual Memory Statistics

The `vmstat` command stands for **Virtual Memory Statistics**.

It is used to monitor and display various system performance statistics.

Unlike the `free` command, which mainly provides memory utilization information, `vmstat` provides a broader overview of system performance.

It provides information about:

1. **Process Statistics**
   - Number of running processes.
   - Number of blocked processes.

2. **Memory Statistics**
   - Total memory information.
   - Free memory.
   - Buffer and cache memory.

3. **Swap Memory Statistics**
   - Swap memory activity.
   - Memory being swapped in and out.

4. **I/O Statistics**
   - Blocks received from block devices.
   - Blocks sent to block devices.

5. **System Statistics**
   - Number of interrupts.
   - Number of context switches.

6. **CPU Statistics**
   - CPU time spent executing user processes.
   - CPU time spent executing system processes.
   - Idle CPU time.
   - Time spent waiting for I/O.

### A. Basic Command

```bash
vmstat
```

Displays virtual memory and system statistics.

### B. Display Statistics at Regular Intervals

```bash
vmstat 1
```

Displays updated system statistics every 1 second.

```bash
vmstat 5
```

Displays updated system statistics every 5 seconds.

### C. Display Memory Statistics

```bash
vmstat -s
```

Displays a summary of memory-related and other system statistics.

**Important:**

- `free` mainly focuses on RAM and swap memory utilization.
- `vmstat` provides a broader view of processes, memory, swap, I/O, system activity and CPU utilization.
- In interval-based monitoring, the first report generally represents averages since the last boot, while subsequent reports represent activity during the specified interval.

---

## 7. Quick Revision – Important Linux Commands

| Command | Purpose |
|---|---|
| `df` | Displays filesystem disk usage. |
| `df -h` | Displays filesystem disk usage in human-readable format. |
| `du` | Displays disk usage of files and directories. |
| `du -sh directory` | Displays the total size of a directory. |
| `ps` | Displays processes associated with the current terminal. |
| `ps aux` | Displays processes across the system. |
| `top` | Monitors running processes in real time. |
| `kill PID` | Requests graceful termination of a process. |
| `kill -9 PID` | Forcefully terminates a process. |
| `free` | Displays RAM and swap memory utilization. |
| `free -h` | Displays memory information in human-readable format. |
| `fuser filename` | Identifies processes using a file. |
| `fuser -v filename` | Displays detailed information about processes using a file. |
| `fuser -k filename` | Terminates processes using a file. |
| `fuser -v -n tcp 8080` | Identifies processes using TCP port 8080. |
| `nohup command` | Runs a command that ignores the SIGHUP signal. |
| `vmstat` | Displays virtual memory and system performance statistics. |
| `vmstat 1` | Displays updated system statistics every second. |
| `vmstat -s` | Displays a summary of system statistics. |

---

## 8. Important Differences – Quick Understanding

### A. `df` vs `du`

- `df`: How much space is used and available on the filesystem?
- `du`: How much space is consumed by this particular file or directory?

### B. `ps` vs `top`

- `ps`: Provides a snapshot of processes.
- `top`: Continuously monitors processes and system utilization.

### C. `free` vs `vmstat`

- `free`: Mainly displays RAM and swap memory utilization.
- `vmstat`: Displays broader system statistics, including processes, memory, swap, I/O and CPU.

### D. `fuser` vs `kill`

- `fuser`: Identifies which processes are using a particular file, directory or network socket.
- `kill`: Sends a signal to a process using its PID.

### E. `nohup` vs `&`

- `nohup`: Makes a command ignore the SIGHUP signal.
- `&`: Runs a command in the background.

They are commonly used together:

```bash
nohup command > output.log 2>&1 &
```

---

# Linux Commands – System Information, User Management & Package Management

## 1. `uname` – System and Kernel Information

### A. What is `uname`?

`uname` stands for **Unix Name**.

The `uname` command is used to display information about the operating system kernel.

### B. Different Options of `uname`

| Command | Description |
|---|---|
| `uname` | Displays the kernel name. |
| `uname -r` | Displays the kernel release version. |
| `uname -v` | Displays kernel version and build information. |
| `uname -n` | Displays the system's network hostname (nodename). |
| `uname -p` | Displays the processor type, if available. |
| `uname -m` | Displays the machine hardware architecture (e.g., x86_64). |
| `uname -a` | Displays all available system information together. |

**Example:**

```bash
uname
uname -r
uname -v
uname -n
uname -p
uname -m
uname -a
```

**Important:**
- `uname -r` → Kernel release.
- `uname -v` → Kernel version/build details.
- `uname -n` → Hostname.
- `uname -a` → All available information.

---

## 2. `whoami` – Current Logged-in Username

### A. What is `whoami`?

The `whoami` command displays the username of the currently effective user.

It tells us which user account is currently being used to execute commands.

**Example:**

```bash
whoami
```

Output:

```text
ec2-user
```

Here, `ec2-user` is the current username.

**Important:**
- `whoami` displays the username, not the hostname.
- If we use `sudo whoami`, the output will generally be `root` because the command runs with root privileges.

---

## 3. `who` – Currently Logged-in Users

### A. What is `who`?

The `who` command displays information about users who are currently logged into the system.

It helps administrators identify which users are actively logged into a Linux machine.

### B. Information Provided by `who`

Depending on the system, it can display:

1. Username of the logged-in user.
2. Terminal through which the user is connected.
3. Login date and time.
4. Remote hostname or IP address, if available.

**Example:**

```bash
who
```

Sample Output:

```text
ec2-user  pts/0  2026-12-10 10:30 (192.168.1.10)
admin     pts/1  2026-12-10 10:45 (192.168.1.20)
```

Here:
- `ec2-user` and `admin` are usernames.
- `pts/0` and `pts/1` represent their terminal sessions.
- The timestamps represent their login times.
- The IP addresses indicate their remote login sources.

### C. Practical Example

Suppose a team has 10 users who have access to a server.

- 5 users are currently logged in.
- 5 users are not currently logged in.

If we execute:

```bash
who
```

It displays information about the currently logged-in sessions, not all 10 registered users.

### D. Difference Between `who` and `whoami`

| `who` | `whoami` |
|---|---|
| Displays currently logged-in users. | Displays the current effective username. |
| Can display multiple users. | Displays one username. |
| Provides login time and terminal information. | Does not provide login information. |

---

## 4. `which` – Locating a Command

### A. What is `which`?

The `which` command is used to locate the executable file associated with a command.

It searches for the command in directories listed in the system's `PATH` environment variable and displays its absolute path.

### B. Example

We know that Linux commands are generally stored in directories such as:

- `/bin`
- `/usr/bin`
- `/sbin`
- `/usr/sbin`

For example, the `cat` command is commonly available to normal users.

If we execute:

```bash
which cat
```

Output:

```text
/usr/bin/cat
```

This tells us that the executable file for the `cat` command is located at:

```text
/usr/bin/cat
```

### C. Important Points

- `which` is mainly used to locate executable commands.
- It searches directories specified in the `PATH` variable.
- It displays the absolute path of the executable if found.
- It does not search for arbitrary files or directories.

**Example:**

```bash
which ls
which python3
which sudo
```

---

## 5. `id` – User and Group Information

### A. What is `id`?

In Linux, every user has a unique User ID (UID).

Similarly, every group has a unique Group ID (GID).

The `id` command displays information about a user, including:

1. User ID (UID).
2. Primary Group ID (GID).
3. Primary Group Name.
4. Supplementary Groups and their IDs.

### B. Understanding User and Group IDs

**1. UID (User ID)**

- Every Linux user is assigned a unique UID.
- It is used by the operating system to identify users.

**2. GID (Group ID)**

- Every Linux group has a unique GID.
- Groups help administrators manage permissions for multiple users.

**3. Primary Group**

- Every user has one primary group.
- Files created by a user generally inherit that user's primary group as their owning group.

**4. Supplementary Groups**

- A user can belong to multiple supplementary groups.
- These groups provide additional permissions and access to resources.

### C. Example

```bash
id
```

Sample Output:

```text
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),10(wheel)
```

Explanation:

- `uid=1000(ec2-user)` → User ID and username.
- `gid=1000(ec2-user)` → Primary Group ID and group name.
- `groups=1000(ec2-user),10(wheel)` → All groups to which the user belongs.

### D. Checking Another User's Information

```bash
id username
```

Example:

```bash
id ec2-user
```

This displays the UID, primary GID and supplementary groups of the specified user.

---

## 6. `sudo` – Superuser Do

### A. What is `sudo`?

`sudo` stands for **Superuser Do**.

It allows an authorized user to execute a command with elevated privileges, generally as the root user.

In Linux, certain administrative operations require root privileges.

Examples include:

1. Shutting down the system.
2. Rebooting the system.
3. Installing or removing system packages.
4. Creating or deleting users.
5. Modifying system configuration files.

A normal user cannot perform every administrative operation directly.

### B. Why Do We Need `sudo`?

Suppose a Linux system has 100 administrative commands that normally require root privileges.

However, the root administrator wants to allow a particular group of users to execute only certain administrative commands.

Instead of sharing the root password with everyone, the administrator can configure `sudo` permissions.

These permissions can be controlled through the `sudoers` configuration.

### C. How Does `sudo` Work?

Suppose a normal user wants to execute a command that requires root privileges.

Without sudo:

```bash
shutdown
```

The user may receive a permission error.

Using sudo:

```bash
sudo shutdown
```

The system checks whether the user is authorized to execute that command.

If authorized, the command executes with elevated privileges.

**Important Concept:**

The normal user is not directly executing the administrative operation with their ordinary privileges. The command is executed with the privileges specified by the sudo configuration.

### D. Understanding the `sudo` Group

Linux distributions use different groups for sudo privileges.

Examples:

- Ubuntu/Debian → `sudo` group.
- RHEL/CentOS/Amazon Linux → Commonly `wheel` group.

On many distributions, members of these groups are granted broad sudo permissions by default.

However, the administrator can configure restricted permissions through the `/etc/sudoers` file.

### E. Adding a User to the Sudo Group

On Ubuntu/Debian:

```bash
sudo usermod -aG sudo username
```

On Amazon Linux/RHEL:

```bash
sudo usermod -aG wheel username
```

Here:
- `usermod` modifies an existing user account.
- `-a` means append.
- `-G` specifies supplementary groups.
- `username` is the user being modified.

### F. Understanding `/etc/sudoers`

The `/etc/sudoers` file defines which users or groups can execute commands using sudo.

For example, an administrator can configure:

- Which users can execute sudo commands.
- Which groups have administrative privileges.
- Which specific commands users can execute.
- Whether a password is required.

**Important:** A user who belongs to the sudo or wheel group does not automatically gain permission to add or remove other users from that group. They need appropriate administrative privileges.

### G. Executing Commands Using sudo

Syntax:

```bash
sudo command
```

Examples:

```bash
sudo shutdown
sudo reboot
sudo dnf install package_name
sudo useradd username
```

---

## 7. `shutdown` – Shutting Down the System

### A. What is `shutdown`?

The `shutdown` command is used to shut down or power off a Linux system.

It can be used to shut down:
- A physical server.
- A virtual machine.
- An AWS EC2 instance.

**Example:**

```bash
sudo shutdown
```

To shut down immediately:

```bash
sudo shutdown now
```

To schedule a shutdown after 5 minutes:

```bash
sudo shutdown +5
```

**Important:** Shutting down an EC2 instance from inside Linux is different from terminating it. A shutdown normally stops the instance; it does not delete the EC2 instance.

---

## 8. `reboot` – Restarting the System

### A. What is `reboot`?

The `reboot` command is used to restart the Linux operating system.

During reboot:
1. The operating system shuts down.
2. Running services are stopped.
3. The system starts again.

**Example:**

```bash
sudo reboot
```

**Difference:**

| `shutdown` | `reboot` |
|---|---|
| Shuts down the system. | Restarts the system. |
| System stops running. | System starts again after restarting. |

---

## 9. Package Managers – YUM and DNF

### A. What is a Package Manager?

A package manager is a software management tool used to install, remove, update and manage software packages in Linux.

It also handles software dependencies.

A dependency is another package or component required by a particular software package to function correctly.

### B. Different Package Managers

Different Linux distributions use different package managers.

| Package Manager | Commonly Used In |
|---|---|
| APT | Ubuntu, Debian |
| YUM | Older RHEL/CentOS-based systems |
| DNF | Modern Fedora and RHEL-based systems |
| Pacman | Arch Linux |
| Portage | Gentoo Linux |

### C. What is YUM?

YUM stands for **Yellowdog Updater, Modified**.

It is a package manager traditionally used in older versions of RHEL and CentOS.

It provides functionalities such as:

1. Installing packages.
2. Removing packages.
3. Updating packages.
4. Managing package dependencies.

### D. What is DNF?

DNF stands for **Dandified YUM**.

It is the successor to YUM and was developed to improve package management, dependency resolution and performance.

DNF is used in modern Fedora and several RHEL-based Linux distributions.

**Important:**
- DNF is the successor to YUM.
- DNF provides improved dependency management.
- DNF uses Python 3.
- Python 3 is a runtime dependency for DNF in relevant distributions.

### E. Understanding Package Dependencies

Suppose DNF requires Python 3 to function.

If Python 3 is removed or damaged, DNF may stop working.

For example, if we forcefully delete Python 3 files using:

```bash
sudo rm -rf /path/to/python3
```

We may break DNF and other system components that depend on Python.

This is why system dependencies should always be managed through the package manager instead of forcefully deleting their files.

**Important:** Never forcefully remove system-level dependencies without understanding their impact.

### F. Important DNF Commands

**1. Install a Package**

```bash
sudo dnf install package_name
```

Installs the specified package.

**2. Remove a Package**

```bash
sudo dnf remove package_name
```

Removes the specified package.

**3. Update Packages**

```bash
sudo dnf update
```

Updates installed packages for which updates are available.

**4. List Available Packages**

```bash
dnf list
```

Displays package information from configured repositories.

**5. List Installed Packages**

```bash
dnf list --installed
```

Displays packages currently installed on the system.

**6. Check Available Updates**

```bash
dnf check-update
```

Checks whether installed packages have newer versions available.

---

## 10. `passwd` – Changing or Setting User Passwords

### A. What is `passwd`?

The `passwd` command is used to change or set the password of a Linux user.

It can be used by a user to change their own password.

An administrator with appropriate privileges can also set or change another user's password.

### B. Changing Your Own Password

```bash
passwd
```

The system generally asks for:

1. Current password.
2. New password.
3. Confirmation of the new password.

### C. Setting Another User's Password

Syntax:

```bash
sudo passwd username
```

Example:

```bash
sudo passwd ec2-user
```

The administrator can use this command to set a new password for the specified user.

**Important:**
- A normal user can generally change their own password.
- Root or an authorized sudo user can change another user's password.
- Password characters are generally not displayed while typing them in the terminal.

---

# Quick Revision – Linux Commands

| Command | Purpose |
|---|---|
| `uname` | Displays kernel name. |
| `uname -r` | Displays kernel release. |
| `uname -v` | Displays kernel build/version information. |
| `uname -n` | Displays hostname. |
| `uname -a` | Displays all available system information. |
| `whoami` | Displays current effective username. |
| `who` | Displays currently logged-in users. |
| `which` | Locates an executable command in PATH. |
| `id` | Displays UID, GID and group information. |
| `sudo` | Executes authorized commands with elevated privileges. |
| `shutdown` | Shuts down the system. |
| `reboot` | Restarts the system. |
| `dnf install` | Installs a package. |
| `dnf remove` | Removes a package. |
| `dnf update` | Updates packages. |
| `dnf list` | Lists package information. |
| `dnf check-update` | Checks available package updates. |
| `passwd` | Changes or sets a password. |
