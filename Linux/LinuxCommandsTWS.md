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
| `kill PID` | Requests graceful termination of a process (sigterm). |
| `kill -9 PID` | Forcefully terminates a process (sigkill). |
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

### C. Difference Between `who` and `whoami`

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

### B. Example

```bash
id
```

Sample Output:

```text
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),10(wheel)
```

### C. Checking Another User's Information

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

However, the root administrator wants to allow a particular group of users to execute administrative commands.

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

---

## **3.&#x20;**`umask`**&#x20;– Set Default File and Directory Permissions**

### **1. What is umask?**

- `umask` stands for **User File Creation Mode Mask**.
- `umask` is a value that determines the default permissions assigned to newly created files and directories in a Linux system.
- Whenever a user creates a new file or directory, the `umask` value determines which permissions will be restricted for:
  1. Owner (User)
  2. Group
  3. Others
- Different users on the same Linux system can have different `umask` values.

### **2. Example:&#x20;**`umask 0022`

- Suppose a user's `umask` value is `0022`.
- Whenever that user creates a new file, the default permissions will be:

| Permission Category | Permission           |
| ------------------- | -------------------- |
| Owner (User)        | Read + Write (`rw-`) |
| Group               | Read (`r--`)         |
| Others              | Read (`r--`)         |

\- Therefore, the resulting file permission will be `644` (`rw-r--r--`).

**Important:** Linux uses different default permission bases for files and directories:

- Files: `666` (Read + Write for everyone).
- Directories: `777` (Read + Write + Execute for everyone).

For `umask 0022`:

| Type      | Default Permission | umask | Final Permission |
| --------- | ------------------ | ----- | ---------------- |
| File      | 666                | 022   | 644              |
| Directory | 777                | 022   | 755              |

### **3. Important Points**

- The `umask` value can be different for different users on the same Linux system.
- Changing the `umask` value changes the default permissions of newly created files and directories.
- `umask` does not directly assign permissions; it **removes/restricts permissions** from the default permission values.
- Existing files and directories are not affected when the `umask` value is changed.

### **4. Commands**

```
umask       # Display the current umask value
umask 0022  # Set the umask value to 0022
```

**Remember:** `umask` determines the default permissions of newly created files and directories by restricting specific permissions.

---

In Linux, both `tar`**&#x20;and&#x20;**`zip`**&#x20;are used to combine multiple files and directories into a single archive**, but they work differently.

## **1. What is TAR?**

`tar` stands for **Tape Archive**.

- It combines multiple files and directories into a single archive file.
- By default, `tar` does **not compress** the files; it only archives them.
- It is commonly used for backups and transferring directories in Linux.
- Compression can be added using tools like gzip or bzip2.

**Example:**

```
tar -cvf backup.tar folder/
```

Here:

- `c` – Create a new archive.
- `v` – Verbose (display files being processed).
- `f` – Specify the archive filename.

To extract:

```
tar -xvf backup.tar
```

## **2. What is ZIP?**

`zip` is an archiving and compression utility.

- It combines multiple files and directories into a single archive.
- It also compresses the files to reduce their size.
- It is commonly used for file sharing and cross-platform compatibility.
- ZIP files can be easily opened in Windows, Linux, and macOS.

**Example:**

```
zip -r backup.zip folder/
```

Here:

\- `r` – Recursively include files and subdirectories.

To extract:

```
unzip backup.zip
```

## **3. TAR vs ZIP – Difference**

| Feature               | TAR                        | ZIP              |
| --------------------- | -------------------------- | ---------------- |
| Full form             | Tape Archive               | Zip Archive      |
| Archiving             | Yes                        | Yes              |
| Compression           | No, by default             | Yes, by default  |
| File extension        | `.tar`                     | `.zip`           |
| Linux usage           | Very common                | Common           |
| Windows compatibility | Requires suitable software | Widely supported |
| Directory support     | Yes                        | Yes, using `-r`  |

## **4. Important TAR Variations**

TAR can be combined with compression utilities.

| Extension  | Meaning                      |
| ---------- | ---------------------------- |
| `.tar`     | Archive only, no compression |
| `.tar.gz`  | TAR + GZIP compression       |
| `.tar.bz2` | TAR + BZIP2 compression      |
| `.tar.xz`  | TAR + XZ compression         |

Examples:

**Create TAR.GZ:**

```
tar -czvf backup.tar.gz folder/
```

**Extract TAR.GZ:**

```
tar -xzvf backup.tar.gz
```

## **5. Quick Revision**

Remember these three points:

1. **TAR:** Combines multiple files into one archive but does not compress by default.
2. **ZIP:** Combines and compresses files into one archive.
3. **TAR.GZ:** First creates a TAR archive and then compresses it using GZIP.

Important for Linux

**The key difference:** TAR is primarily an archiving tool, whereas ZIP performs both archiving and compression.

---

# **Linux File Transfer Commands – SCP and Rsync**

## **1.&#x20;**`scp`**&#x20;– Secure Copy**

### **1. What is SCP?**

- `scp` stands for **Secure Copy Protocol**.
- It is used to securely copy files and directories from one device to another device or from one server to another server.
- It uses SSH (Secure Shell) for secure communication between devices.
- We can use SCP to transfer:
  1. Files from a local device to a remote server.
  2. Files from a remote server to a local device.
  3. Files between two remote servers.

### **2. Basic Syntax**

```
scp options source destination
```

### **3. Copy Files from Local Device to Remote Server**

- Let's say we want to send files from our local device to a remote server.
- To access the server using SSH key-based authentication, we need the appropriate private key on our local device.
- We use the `-i` option to specify the identity file (private key).

**Syntax:**

```
scp -i /path/to/private_key source destination
```

### **4. Important Points**

- SCP uses SSH for secure file transfer.
- The private key is stored on the local device and is used for authentication.
- SCP copies files and directories but does not continuously synchronize them.
- If we modify the original file after transferring it, the copied file will not automatically update.

## **2.&#x20;**`rsync`**&#x20;– Remote Synchronization**

### **1. What is Rsync?**

- `rsync` is a command used to synchronize files and directories between two different locations.
- For example, suppose we have a file on our local device and want to copy it to another device.
- After copying, if we make changes to the original file, we can run `rsync` again to synchronize those changes with the destination.
- It efficiently transfers differences between files instead of unnecessarily transferring all unchanged data.
- It can synchronize files:
  1. On the same machine.
  2. Between two different Linux machines.
  3. Between a local device and a remote server.

### **2. Basic Syntax**

```
rsync options source destination
```

### **3. Synchronize Files from Local Device to Remote Server**

- Similar to SCP, we can use SSH authentication with a private key when synchronizing files with a remote server.
- However, unlike SCP, `rsync` uses the `-e` option to specify the remote shell (SSH) and its authentication options.

**Syntax:**

```
rsync -e "ssh -i /path/to/private_key" options source destination
```

**Explanation:**

- `rsync` – Synchronization command.
- `-e` – Specifies the remote shell to use.
- `ssh -i` – Uses SSH with the specified private key.
- `~/.ssh/mykey.pem` – Path of the private key on our local device.
- `-a` – Archive mode; preserves important file attributes.
- `-v` – Verbose mode; displays detailed information about the transfer.
- `-z` – Compresses data during transfer.
- `notes.txt` – Source file.
- `ubuntu@192.168.1.100` – Remote server's username and IP address.
- `/home/ubuntu/` – Destination directory on the remote server.

### **4. Important Points**

- `rsync` can copy and synchronize files and directories.
- It transfers only the required changes whenever possible.
- We need to run `rsync` again to synchronize subsequent changes; it does not automatically update files continuously in the background.
- It supports local as well as remote synchronization.

## **3. Difference Between SCP and Rsync**

| Feature              | SCP                                         | Rsync                                    |
| -------------------- | ------------------------------------------- | ---------------------------------------- |
| Full form            | Secure Copy Protocol                        | Remote Synchronization                   |
| Primary purpose      | Copy files and directories                  | Synchronize files and directories        |
| SSH support          | Yes, built-in                               | Yes, through SSH                         |
| Incremental transfer | No                                          | Yes                                      |
| Compression          | Not directly configurable like rsync's `-z` | Supports `-z`                            |
| Repeated updates     | Copies files again                          | Transfers required changes when possible |
| Local transfer       | Yes                                         | Yes                                      |

## **4. Quick Revision**

- **SCP:** Used to securely copy files and directories from one device to another.
- **Rsync:** Used to copy and synchronize files and directories efficiently.
- **SCP&#x20;**`-i`**:** Specifies the private key (identity file).
- **Rsync&#x20;**`-e`**:** Specifies the remote shell, such as SSH.
- **Rsync&#x20;**`-a`**:** Archive mode.
- **Rsync&#x20;**`-v`**:** Verbose mode.
- **Rsync&#x20;**`-z`**:** Compresses data during transfer.

---

# **Linux Networking Commands – Ping and Netstat**

## **1.&#x20;**`ping`**&#x20;– Check Network Connectivity**

### **1. What is ping?**

- `ping` command is used to check network connectivity between two devices over a network.
- It helps us determine whether our local machine can reach a remote server or website.
- For example, if we execute `ping google.com`, we are checking whether our machine can reach Google's server and whether it responds to our connectivity requests.
- It works by sending **ICMP Echo Request** packets to the destination and waiting for **ICMP Echo Reply** packets.

### **2. Basic Syntax**

```
ping website_name
```

**Example:**

```
ping google.com
```

- This command sends ICMP Echo Request packets to Google's server.
- If we receive ICMP Echo Reply packets, it indicates that the destination is responding.

### **3. Important Points**

- `ping` is used for basic network connectivity testing.
- It helps identify whether a remote device or server is reachable.
- It also displays Round Trip Time (RTT), which tells us how much time a packet takes to travel to the destination and back.
- A successful ping does not guarantee that the website itself is working properly. It only indicates that the destination is responding to ICMP requests.
- Similarly, a failed ping does not necessarily mean the server is down because ICMP traffic may be blocked by a firewall.

## **2.&#x20;**`netstat`**&#x20;– Network Statistics**

### **1. What is netstat?**

- `netstat` stands for **Network Statistics**.
- It is a Linux networking command used to display information about network connections, listening ports, routing tables and network statistics.
- It helps us understand which TCP/UDP connections are active, which ports are listening and which processes are associated with network connections.

### **2. Practical Scenario – Understanding the Use of netstat**

Suppose there is a website that we are unable to use.

1. First, we use the `ping` command to check whether we can reach the website's server.
2. The ping command is successful, which indicates that the server is responding to ICMP requests.
3. However, we are still unable to use the website.
4. We investigate further and discover that the website requires a particular port, for example, `12345`.
5. We check our machine's network connections and listening ports using `netstat`.
6. We discover that a particular process is already using the port we need.
7. After investigating the process and resolving the port conflict, we try accessing the website again.

**Important clarification:** A port being occupied does not automatically mean it is causing the website issue. Also, a local port conflict generally needs to be investigated on the machine where the application is running. `netstat` helps us identify the process and its associated port.

### **3. Important netstat Options**

| Option | Description                                                          |
| ------ | -------------------------------------------------------------------- |
| `-t`   | Displays TCP connections.                                            |
| `-u`   | Displays UDP connections.                                            |
| `-l`   | Displays only listening sockets.                                     |
| `-a`   | Displays all connections and listening sockets.                      |
| `-p`   | Displays the PID and program name associated with a connection.      |
| `-e`   | Displays extended information, including user and inode information. |
| `-n`   | Displays IP addresses and port numbers in numerical format.          |
| `-r`   | Displays the routing table.                                          |
| `-i`   | Displays network interface statistics.                               |

### **4. Examples of netstat Commands**

**1. Display network connections**

```
netstat
```

\- Displays active network connections and their associated information.

**2. Display TCP connections**

```
netstat -t
```

\- Displays TCP connections.

**3. Display UDP connections**

```
netstat -u
```

\- Displays UDP connections.

**4. Display listening connections**

```
netstat -l
```

\- Displays sockets that are in the listening state.

**5. Display listening TCP connections**

```
netstat -tl
```

\- Displays only TCP sockets that are in the listening state.

**6. Display extended information**

```
netstat -e
```

\- Displays extended information about network connections, including user and inode details.

**7. Display process information**

```
netstat -p
```

\- Displays the Process ID (PID) and program name associated with network connections, where permitted. 

**8. Display listening TCP connections with extended and process information**

```
netstat -tlep
```

- `-t` → TCP connections.
- `-l` → Listening connections.
- `-e` → Extended information, including inode.
- `-p` → Process ID and program name.

This command helps us identify which processes are associated with listening TCP ports.

**9. Display routing table**

```
netstat -r
```

### **5. Understanding Local Address and Foreign Address**

When we execute `netstat`, we get information about local and foreign addresses.

| Field            | Meaning                                                                 |
| ---------------- | ----------------------------------------------------------------------- |
| Local Address    | IP address and port number of our local machine.                        |
| Foreign Address  | IP address and port number of the remote device.                        |
| State            | Current state of the TCP connection.                                    |
| PID/Program Name | Process ID and program associated with the connection (when displayed). |

**Example:**

```
Proto  Local Address       Foreign Address      State
tcp    192.168.1.10:5000   142.250.190.14:443   ESTABLISHED
```

- `192.168.1.10` → Local machine's IP address.
- `5000` → Local port number.
- `142.250.190.14` → Remote server's IP address.
- `443` → Remote server's port number.
- `ESTABLISHED` → TCP connection is established.

**Important:** `-e` does not display the PID. The `-p` option displays the PID and program name. The local and foreign addresses are displayed in the normal connection output.

### **6. Using netstat with grep**

Suppose we want to find which process or connection is associated with a particular IP address or port number.

We can combine `netstat` with the `grep` command.

**Syntax:**

```
netstat -putan | grep port_or_ip
```

**Example 1: Search for a particular port**

```
netstat -putan | grep 8080
```

\- Displays matching TCP/UDP network entries containing port `8080`.

**Example 2: Search for a particular IP address**

```
netstat -putan | grep 192.168.1.10
```

\- Displays matching network entries containing the specified IP address.

### **7. Understanding&#x20;**`netstat -putan`

```
netstat -putan
```

| Option | Meaning                                             |
| ------ | --------------------------------------------------- |
| `-p`   | Displays process ID and program name.               |
| `-u`   | Displays UDP connections.                           |
| `-t`   | Displays TCP connections.                           |
| `-a`   | Displays all connections and listening sockets.     |
| `-n`   | Displays IP addresses and port numbers numerically. |

\- By combining these options, we can view TCP and UDP connections, their port numbers, and associated processes.

**Note:** `grep` performs a text search on the command output. It does not specifically understand port numbers or process IDs.

## **3. Quick Revision**

| Command                        | Purpose                                                                |
| ------------------------------ | ---------------------------------------------------------------------- |
| `ping google.com`              | Checks connectivity to Google.                                         |
| `netstat`                      | Displays network connection information.                               |
| `netstat -t`                   | Displays TCP connections.                                              |
| `netstat -u`                   | Displays UDP connections.                                              |
| `netstat -l`                   | Displays listening sockets.                                            |
| `netstat -p`                   | Displays process information.                                          |
| `netstat -e`                   | Displays extended information.                                         |
| `netstat -tlep`                | Displays listening TCP sockets with extended and process information.  |
| `netstat -putan`               | Displays all TCP/UDP connections numerically with process information. |
| `netstat -putan \\| grep 8080` | Searches network entries containing port 8080.                         |

**Important distinction:**

- `ping` → Checks whether a remote device is reachable.
- `netstat` → Helps us understand network connections, ports and associated processes.

**Modern alternative:** `ss` is preferred over `netstat` on most modern Linux distributions. For example:

```
ss -tulpn
```

Displays listening TCP/UDP sockets with process information.

---

# **Linux Networking Commands – Ifconfig, Traceroute, Tracepath and MTR**

## **1.&#x20;**`ifconfig`**&#x20;– Interface Configuration**

### **1. What is ifconfig?**

- `ifconfig` stands for **Interface Configuration**.
- It is a Linux networking command used to view and configure network interfaces.
- Basically, it provides information about the network interfaces available on our Linux machine.
- Network interfaces are broadly of two types:
  1. Physical Network Interfaces.
  2. Virtual Network Interfaces.

### **2. Types of Network Interfaces**

**A. Physical Network Interfaces**

- Physical network interfaces are associated with the actual network hardware (NIC – Network Interface Card) installed in our device.
- For example, an Ethernet port or a Wi-Fi adapter.
- These interfaces allow our device to communicate with other devices over a network.

**B. Virtual Network Interfaces**

- Virtual network interfaces are software-created network interfaces that do not require a separate physical NIC.
- For example, when we install Docker, it creates a virtual bridge interface called `docker0` by default (in a typical Linux Docker Engine configuration).
- This virtual bridge allows containers to communicate with each other and with external networks.

### **3. Information Displayed by ifconfig**

`ifconfig` provides various details about network interfaces, such as:

1. **IP Address:** The IP address assigned to the network interface.
2. **MAC Address:** The hardware address associated with the interface.
3. **Netmask:** Determines which portion of the IP address represents the network and which portion represents the host.
4. **Broadcast Address:** The address used to communicate with all devices on a particular IPv4 subnet.
5. **Interface Status:** Indicates whether the interface is active or inactive.
6. **Packet Statistics:** Displays information about transmitted and received packets.

### **4. Commands**

```
ifconfig
```

Displays information about active network interfaces.

```
ifconfig -a
```

Displays information about all network interfaces, including inactive ones.

## **2.&#x20;**`traceroute`**&#x20;– Trace the Network Path**

### **1. What is traceroute?**

- `traceroute` is a networking command used to identify the network path taken by packets from a source device to a destination device.
- It helps us understand which routers or network hops our packets pass through while travelling towards the destination.
- For example, when we send packets from our local machine to Google, `traceroute` helps us identify the intermediate routers through which the packets travel.

### **2. Why Do We Use traceroute?**

Suppose we are unable to access a particular website.

We can use `traceroute` to:

1. Identify the intermediate routers between our device and the destination.
2. Understand how many network hops are involved.
3. Identify where delays are occurring along the route.
4. Investigate possible packet loss or network connectivity issues.

**Example:**

```
traceroute google.com
```

\- Displays the network path from our machine to Google's server.

### **3. Important Points**

- `traceroute` works by manipulating the TTL (Time To Live) value of outgoing packets.
- Each router decreases the TTL value by 1.
- When the TTL reaches zero, the router may send an ICMP Time Exceeded message back to the source.
- By increasing the TTL gradually, `traceroute` identifies intermediate network hops.
- Depending on the implementation and options, it can use UDP, ICMP or TCP probes.
- On Linux, some probing methods may require elevated privileges or specific capabilities.

## **4.&#x20;**`tracepath`**&#x20;– Trace Network Path**

### **1. What is tracepath?**

- `tracepath` is a Linux networking command used to identify the network path between a source device and a destination.
- Its primary objective is similar to `traceroute`.
- It helps identify intermediate network hops and can also discover Path MTU (Maximum Transmission Unit) information.
- Unlike traditional `traceroute` implementations, `tracepath` generally does not require root privileges.

**Example:**

```
tracepath google.com
```

### **2. Important Points**

- `tracepath` uses UDP probes and ICMP responses to discover network hops.
- It generally works without root privileges.
- It can help identify Path MTU-related issues.
- Its main objective is similar to `traceroute`, but their implementations and features differ.

## **5.&#x20;**`mtr`**&#x20;– My Traceroute**

### **1. What is MTR?**

- `mtr` stands for **My Traceroute**.
- It combines the functionality of `ping` and `traceroute` into a single networking utility.
- It continuously sends probes to the destination and displays information about intermediate network hops.
- It helps us monitor network connectivity and investigate latency and packet loss along the route.

### **2. Why Do We Use MTR?**

Suppose we want to check connectivity to Google.

- `ping` tells us whether the destination is responding and displays latency.
- `traceroute` tells us which intermediate routers our packets pass through.
- `mtr` combines both capabilities and continuously monitors the route.

**Example:**

```
mtr google.com
```

\- Displays intermediate network hops and continuously updates network statistics.

### **3. Important Information Displayed by MTR**

| Information | Meaning                                               |
| ----------- | ----------------------------------------------------- |
| Host        | IP address or hostname of the network hop.            |
| Loss%       | Percentage of probes that did not receive a response. |
| Snt         | Number of probes sent.                                |
| Last        | Latency of the most recent response.                  |
| Avg         | Average latency.                                      |
| Best        | Lowest recorded latency.                              |
| Wrst        | Highest recorded latency.                             |
| StDev       | Standard deviation of latency.                        |

**Important:** Packet loss shown at an intermediate router does not always mean that router is dropping forwarded traffic. Some routers limit or deprioritize responses to diagnostic probes.

## **6. Comparison – traceroute, tracepath and MTR**

| Feature                | traceroute             | tracepath              | MTR                                        |
| ---------------------- | ---------------------- | ---------------------- | ------------------------------------------ |
| Main Purpose           | Trace network path     | Trace network path     | Continuously monitor network path          |
| Shows Network Hops     | Yes                    | Yes                    | Yes                                        |
| Latency Information    | Yes                    | Yes                    | Yes                                        |
| Continuous Monitoring  | No, by default         | No, by default         | Yes                                        |
| Packet Loss Statistics | Limited                | Limited                | Yes                                        |
| Root Privileges        | Depends on method      | Generally not required | Depends on method and permissions          |
| Additional Feature     | Multiple probe methods | Path MTU discovery     | Combines ping and traceroute functionality |

## **7. Quick Revision**

| Command      | Purpose                                                               |
| ------------ | --------------------------------------------------------------------- |
| `ifconfig`   | Displays and configures network interfaces.                           |
| `ip addr`    | Modern alternative to ifconfig for IP information.                    |
| `traceroute` | Identifies the network path from source to destination.               |
| `tracepath`  | Traces network hops and discovers Path MTU.                           |
| `mtr`        | Combines ping and traceroute functionality for continuous monitoring. |

**Remember these basic concepts:**

- `ifconfig` → Network interface information.
- `traceroute` → Which routers does my packet pass through?
- `tracepath` → Network path + Path MTU information.
- `mtr` → Network path + continuous latency and packet-loss monitoring.

---

# **Linux Networking Commands – nslookup, Telnet, Hostname, IP, iwconfig, whois, ARP and ifplugstatus**

## **1.&#x20;**`nslookup`**&#x20;– Name Server Lookup**

### **1. What is nslookup?**

- `nslookup` stands for **Name Server Lookup**.
- It is a networking command used to query DNS (Domain Name System) servers and retrieve DNS records associated with a domain name.
- Its most common use is to resolve a domain name into an IP address.
- For example, when we execute `nslookup google.com`, it queries a DNS server to find the IP address associated with `google.com`.

**Example:**

```
nslookup google.com
```

### **2. Understanding nslookup Output**

A typical output looks like this:

```
Server:         192.168.1.1
Address:        192.168.1.1#53

Non-authoritative answer:
Name:   google.com
Address: 142.250.190.14
```

**Explanation:**

- `Server` – Displays the DNS server that answered our query (our local device dns mainly).
- `Address` – Displays the IP address of that DNS server.
- `#53` – Indicates the DNS port number (53).
- `Name` – Displays the queried domain name.
- `Address` under the answer – Displays the IP address associated with the domain.

### **3. Important DNS Records**

DNS does not map different website ports to different IP addresses. Instead, DNS stores different types of records.

| DNS Record | Purpose                                           |
| ---------- | ------------------------------------------------- |
| `A`        | Maps a domain name to an IPv4 address.            |
| `AAAA`     | Maps a domain name to an IPv6 address.            |
| `MX`       | Specifies mail servers for a domain.              |
| `NS`       | Specifies authoritative DNS servers for a domain. |
| `CNAME`    | Creates an alias for another domain name.         |
| `TXT`      | Stores text information associated with a domain. |


### **4. Query Specific DNS Records**

```
nslookup -type=A google.com
```

Displays IPv4 records.

```
nslookup -type=AAAA google.com
```

Displays IPv6 records.

```
nslookup -type=MX google.com
```

Displays mail server records.

```
nslookup -type=NS google.com
```

Displays name server records.

## **2.&#x20;**`telnet`**&#x20;– Test TCP Connectivity**

### **1. What is Telnet?**

- `telnet` stands for **Teletype Network**.
- It is a networking protocol and command-line utility used for remote terminal access over a TCP connection.
- Telnet traditionally uses TCP port `23`.
- It can also be used to check whether a particular TCP port on a remote server is reachable.

### **2. Practical Application of Telnet**

Suppose we want to check whether our device can connect to Google's web server using HTTP on port `80`.

- First, we can use `nslookup google.com` to resolve the domain name into an IP address.
- Now, suppose we want to check whether Google's server is accepting TCP connections on port `80`.
- We can use the `telnet` command to attempt a TCP connection to that particular port.

### **3. Basic Syntax**

```
telnet hostname_or_ip port_number
```

**Example 1:**

```
telnet google.com 80
```

- Attempts to establish a TCP connection with Google's server on port `80`.
- If the connection is successful, it indicates that the TCP connection to that destination port was established.

**Example 2:**

```
telnet google.com 443
```

\- Attempts to establish a TCP connection to port `443`.

### **4. Important Points**

- Telnet uses TCP port `23` by default for remote terminal access.
- When we specify another port, such as `80` or `443`, we are using Telnet as a TCP connectivity-testing client.
- Telnet does not tell us which IP address is assigned to a particular port.
- It resolves the hostname (if necessary) and attempts a TCP connection to the specified destination port.
- Telnet is insecure for remote administration because it transmits data, including credentials, without encryption.
- SSH is preferred for secure remote access.

**Remember:**

- `nslookup` → Resolves domain names into IP addresses.
- `telnet` → Tests whether a TCP connection can be established to a particular port.

## **3.&#x20;**`hostname`**&#x20;– Display System Hostname**

### **1. What is hostname?**

- `hostname` command is used to display or configure the hostname of a Linux machine.
- A hostname is a name assigned to a device or server for identification within a network.
- Instead of identifying every server only by its IP address, we can assign hostnames to make identification and management easier.
- For example, in a large infrastructure environment such as AWS, servers and other machines can have hostnames to help administrators identify them.

### **2. Basic Syntax**

```
hostname
```

\- Displays the hostname of the current Linux machine.

**Example:**

```
ubuntu-server
```

## **4.&#x20;**`ip`**&#x20;– Network Configuration and Management**

### **1. What is ip?**

- `ip` is a Linux networking command used to view and manage network interfaces, IP addresses, routing tables and network-related configurations.
- It is part of the **iproute2** utility package.
- It is the modern and more feature-rich alternative to older tools such as `ifconfig` and `route`.
- It provides information about IP addresses assigned to network interfaces on our device.

### **2. Basic Syntax**

```
ip [options] object command
```

### **3. Important Points**

- `ip addr` → IP address information.
- `ip link` → Network interface information.
- `ip route` → Routing table information.
- `ip neigh` → Neighbour and ARP-related information.

## **5.&#x20;**`iwconfig`**&#x20;– Wireless Interface Configuration**

### **1. What is iwconfig?**

- `iwconfig` is a Linux networking command used to view and configure wireless network interfaces.
- It provides information about Wi-Fi interfaces and their wireless-specific parameters.
- It is associated with the older Wireless Extensions interface.

### **2. Basic Syntax**

```
iwconfig
```

\- Displays wireless configuration information for available wireless interfaces.

### **3. Information Displayed by iwconfig**

It can display:

1. Wireless interface name.
2. Wireless mode (Managed, Master, etc.).
3. ESSID (Wireless Network Name).
4. Access Point MAC address.
5. Frequency and channel.
6. Signal quality.
7. Bit rate.

**Example:**

```
iwconfig wlan0
```

\- Displays wireless configuration information for the `wlan0` interface.

### **4. Important Clarification**

- `iwconfig` does not generally show all devices connected to our Wi-Fi network.
- It shows wireless configuration and connection information about our own wireless interface.
- If we want to inspect stations connected to a wireless access point that we administer, tools such as `iw` can provide station information.

**Modern alternative:**

```
iw dev
```

\- Displays wireless devices and their interfaces.

```
iw dev wlan0 link
```

\- Displays the current wireless link information for `wlan0`.

**Remember:** `iwconfig` is for wireless interface information, not for listing every device connected to our Wi-Fi network.

## **6.&#x20;**`whois`**&#x20;– Domain Registration Information**

### **1. What is whois?**

- `whois` is a command-line utility used to retrieve registration-related information about domain names and IP address ranges.
- It queries WHOIS services to obtain publicly available registration information.
- It helps us find information such as:
  1. Domain registrar.
  2. Domain registration date.
  3. Domain expiration date, when available.
  4. Registrant or organization information, when publicly available.
  5. Name servers associated with the domain.

### **2. Basic Syntax**

```
whois domain_name
```

**Example:**

```
whois google.com
```

\- Displays available WHOIS registration information for `google.com`.

### **3. Important Points**

- WHOIS information can help us investigate domain ownership and registration details.
- Some registrant information may be hidden due to privacy protection.
- Not all WHOIS servers provide every registration detail.
- Modern domain registration systems also use RDAP (Registration Data Access Protocol), which is increasingly replacing traditional WHOIS services.

## **7.&#x20;**`arp`**&#x20;– Address Resolution Protocol**

### **1. What is ARP?**

- ARP stands for **Address Resolution Protocol**.
- It is used in IPv4 networks to resolve an IP address into its corresponding MAC address on a local network.
- When a device wants to communicate with another device on the same local network, it needs the destination device's MAC address.
- ARP helps our device discover that MAC address.

### **2. Practical Example**

Suppose we have two devices connected to the same LAN:

- Device A: `192.168.1.10`
- Device B: `192.168.1.20`

Now, suppose Device A wants to communicate with Device B.

1. Device A knows the IP address of Device B.
2. However, it needs Device B's MAC address to send the Ethernet frame.
3. Device A sends an ARP Request asking which device owns `192.168.1.20`.
4. Device B responds with its MAC address.
5. Device A stores this mapping in its ARP cache.

### **3. Basic Syntax**

```
arp
```

\- Displays the ARP table maintained by the system.

**Example:**

```
arp -a
```

\- Displays available ARP table entries.

### **4. Important Points**

- ARP resolves IPv4 addresses into MAC addresses on the local network.
- It maintains IP-to-MAC mappings in an ARP cache.
- ARP is used for local IPv4 communication.
- When the destination is outside our local network, our device generally resolves the MAC address of its default gateway rather than the remote destination's MAC address.
- ARP does not perform IPv6 address resolution; IPv6 uses Neighbor Discovery Protocol (NDP).

**Modern alternative:**

```
ip neigh
```

\- Displays neighbour table entries, including IPv4 ARP and IPv6 neighbour information.

## **8.&#x20;**`ifplugstatus`**&#x20;– Check Network Interface Connection Status**

### **1. What is ifplugstatus?**

- `ifplugstatus` is a Linux command used to check whether a network interface has a physical network connection (link) or not.
- It is commonly used to check Ethernet cable connectivity.
- It helps determine whether a network interface detects a connected network cable or carrier signal.
- It is particularly useful for troubleshooting physical network connectivity.

### **2. Basic Syntax**

```
ifplugstatus
```

\- Displays the connection status of available network interfaces.

**Example:**

```
ifplugstatus eth0
```

\- Checks the connection status of the `eth0` network interface.

### **3. Possible Output**

| Status               | Meaning                                 |
| -------------------- | --------------------------------------- |
| `link beat detected` | Physical network link is detected.      |
| `unplugged`          | No physical network link is detected.   |
| `unknown`            | Connection status cannot be determined. |

### **4. Important Points**

- It is useful for checking Ethernet cable connectivity.
- It helps identify whether a physical network interface detects a link.
- It does not guarantee that the interface has a valid IP address or Internet connectivity.
- It is primarily intended for physical network interfaces; virtual interfaces such as Docker bridges generally do not have a physical cable connection to detect.
- The command may require installing the `ifplugd` package, depending on the Linux distribution.

**Modern alternative:**

```
ip link
```

- Displays network interface states.
- Look for `LOWER_UP` to identify whether the physical link layer is operational, where applicable.

## **9. Quick Revision – All Commands**

| Command        | Full Form / Meaning              | Primary Purpose                                           |
| -------------- | -------------------------------- | --------------------------------------------------------- |
| `nslookup`     | Name Server Lookup               | Resolves domain names and queries DNS records.            |
| `telnet`       | Teletype Network                 | Remote terminal access and TCP port connectivity testing. |
| `hostname`     | Hostname                         | Displays the machine's hostname.                          |
| `ip`           | IP utility                       | Manages IP addresses, interfaces and routing.             |
| `iwconfig`     | Wireless Interface Configuration | Displays and configures wireless interfaces.              |
| `whois`        | WHOIS lookup                     | Retrieves domain and IP registration information.         |
| `arp`          | Address Resolution Protocol      | Displays IPv4-to-MAC address mappings.                    |
| `ifplugstatus` | Interface Plug Status            | Checks physical network link connectivity.                |

## **10. Important Differences to Remember**

| If you want to...                                | Use                    |
| ------------------------------------------------ | ---------------------- |
| Find the IP address of a domain                  | `nslookup`             |
| Check whether a particular TCP port is reachable | `telnet`               |
| Find your machine's hostname                     | `hostname`             |
| View your machine's IP addresses                 | `ip addr`              |
| View physical and virtual network interfaces     | `ip link`              |
| View wireless interface information              | `iwconfig`             |
| Find domain registration information             | `whois`                |
| View IP-to-MAC address mappings                  | `arp -a` or `ip neigh` |
| Check whether an Ethernet cable is connected     | `ifplugstatus`         |

**A few important CCNA/Linux concepts:**

1. DNS resolves domain names into IP addresses; it does not map HTTP/HTTPS ports to separate IP addresses.
2. Telnet can test TCP connectivity, but SSH should be used for secure remote administration.
3. `ip` is the modern replacement for older commands such as `ifconfig` and `route`.
4. ARP resolves IPv4 addresses into MAC addresses on the local network.
5. Physical link connectivity, IP connectivity and application connectivity are three different things.

These distinctions are especially important when troubleshooting networking problems in Linux and data-center environments.

---

## 1. Remote Server Address Format

Whenever we need to access a remote Linux server, we specify its address using the following format:

**username@public_ip_address**

EG: ec2-user@192.168.1.1

I've organized your explanation into professional Linux notes, correcting a few technical details while preserving your intended concepts.

````
---

## 1. cURL (Client URL)

### 1.1 What is cURL?

`curl` is a command-line tool used to send HTTP requests to API endpoints and communicate with web servers.

- It is commonly used to interact with REST APIs.
- It can send different HTTP methods such as GET, POST, PUT and DELETE.
- It displays the HTTP response received from the server in the terminal.
- It can also be used with protocols other than HTTP, such as FTP.

### 1.2 Basic Syntax

```bash
curl -X METHOD URL
````

Here:

- `curl` → Command used to send a request.
- `-X` → Specifies the HTTP request method.
- `METHOD` → GET, POST, PUT, DELETE, etc.
- `URL` → API endpoint to which the request is sent.

### **1.3 Default GET Request**

If we execute:

```
curl https://example.com/api/users
```

- By default, curl sends a GET request.
- The request is sent to the specified URL/API endpoint.
- The HTTP response returned by the server is displayed in the terminal.

### **1.4 Different HTTP Request Methods**

```
curl -X GET https://example.com/api/users
```

```
curl -X POST https://example.com/api/users
```

```
curl -X PUT https://example.com/api/users/1
```

```
curl -X DELETE https://example.com/api/users/1
```

### **1.5 Important Points**

- `-X` is used to explicitly specify the HTTP method.
- If we do not specify `-X`, curl uses GET by default for a normal HTTP URL request.
- The URL identifies the API endpoint.
- The server processes the request and sends an HTTP response.
- curl displays the response body in the terminal by default.

## **2. wget (Web Get)**

### **2.1 What is wget?**

`wget` is a command-line utility used to download files and other resources from the internet.

- It downloads files directly to our local device.
- It requires a URL specifying the resource to download.
- It does not automatically install the downloaded software.
- It supports protocols such as HTTP, HTTPS and FTP.

Example:

```
wget https://example.com/file.zip
```

This downloads `file.zip` to the current working directory.

### **2.2 Important Points**

- wget downloads files from a specified URL.
- Downloading means saving a file to our device.
- Downloading does not mean installing or configuring the software.
- We may need to install or extract the downloaded file separately, depending on its format.

## **3. Difference Between wget and yum**

```
Yum is package manager and wget is file downloader
```

Both commands can download files, but their purposes are different.

| Feature               | wget                                       | yum                       |
| --------------------- | ------------------------------------------ | ------------------------- |
| Purpose               | Downloads files                            | Manages software packages |
| Input                 | URL                                        | Package name              |
| Download              | Yes                                        | Yes, when needed          |
| Installation          | Does not install automatically             | Installs packages         |
| Dependency Management | No automatic package dependency management | Yes                       |
| Example               | `wget URL`                                 | `yum install nginx`       |

---


# Linux Commands: iptables, watch, nmap and route

## 1. iptables (Firewall Management)

### 1.1 What is iptables?

`iptables` is a Linux command-line utility used to manage firewall rules and control network traffic.

It helps us control incoming and outgoing network traffic based on predefined rules.

### 1.2 What Can We Do Using iptables?

Using iptables, we can:

1. **Accept Traffic:** Allow incoming or outgoing network packets.
2. **Drop Traffic:** Silently discard network packets without sending a response.
3. **Reject Traffic:** Block network packets and send a rejection response.
4. **Filter Traffic:** Filter network packets based on:
   - Source IP address.
   - Destination IP address.
   - Source port number.
   - Destination port number.
   - Network protocol (TCP, UDP, ICMP, etc.).

5. **Manage Firewall Rules:**
   - Add new firewall rules.
   - Update or modify existing rules.
   - Delete firewall rules.
   - View existing firewall rules.

### 1.3 Examples of iptables

**1. Allow SSH Traffic (Port 22)**

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

This allows incoming TCP traffic destined for port 22.

**2. Block HTTP Traffic (Port 80)**

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
```

This drops incoming TCP traffic destined for port 80.

**3. Allow Traffic From a Particular IP Address**

```bash
sudo iptables -A INPUT -s 192.168.1.100 -j ACCEPT
```

This allows incoming packets from the specified source IP address.

**4. Display Existing Firewall Rules**

```bash
sudo iptables -L -n -v
```

Displays firewall rules in numerical format along with packet and byte counters.

**5. Delete a Firewall Rule**

```bash
sudo iptables -D INPUT -p tcp --dport 80 -j DROP
```

Deletes the matching rule from the INPUT chain.

### 1.4 Important Points

- `iptables` is mainly used for network security and traffic filtering.
- It helps protect a Linux system by controlling which network packets are allowed or blocked.
- Firewall rules are evaluated according to their order in the chain.
- The default policies and existing rules also affect whether traffic is accepted or blocked.

**Main Objective:** To manage firewall rules and control network traffic for security purposes.

---

## 2. watch Command (Continuous Monitoring)

### 2.1 What is watch?

`watch` is a Linux command used to execute a particular command repeatedly and display its output at regular intervals.

It is useful when we want to continuously monitor something and observe how its output changes dynamically.

### 2.2 Basic Syntax

```bash
watch COMMAND
```

By default, the watch command executes the specified command every 2 seconds.

### 2.3 Examples of watch

**1. Monitor RAM Usage**

```bash
watch free -h
```

- `free` displays memory usage information.
- `-h` displays memory values in human-readable format (MB, GB, etc.).
- `watch` refreshes the output every 2 seconds by default.

This allows us to continuously monitor RAM usage.

**2. Change the Refresh Interval**

```bash
watch -n 5 free -h
```

Here:

- `-n` specifies the refresh interval.
- `5` means the command will execute every 5 seconds.
- `free -h` displays RAM usage.

Therefore, the RAM status will be refreshed every 5 seconds.

**3. Monitor Disk Usage**

```bash
watch -n 2 df -h
```

Displays updated disk usage information every 2 seconds.

### 2.4 Important Points

- Default refresh interval: 2 seconds.
- `-n` is used to specify a custom refresh interval.
- It repeatedly executes the given command.
- It is useful for monitoring RAM, disk usage, processes and other system information.

**Main Objective:** To continuously monitor command output and observe changes over time.

---

## 3. nmap (Network Mapper)

### 3.1 What is nmap?

Nmap stands for Network Mapper.

It is a network scanning tool used to discover devices, identify open ports and determine which services are running on a network.

It is widely used for network administration, troubleshooting and security auditing.

### 3.2 What Can We Do Using nmap?

Using nmap, we can:

1. **Discover Network Devices:**
   - Identify devices that are reachable on a network.
   - Discover active hosts within a specified network range.

2. **Identify Open Ports:**
   - Find which ports are open on a target device.
   - Identify which TCP or UDP ports are accessible.

3. **Identify Running Services:**
   - Determine which services are running on open ports.
   - Identify services such as SSH, HTTP, HTTPS and FTP.

4. **Service Version Detection:**
   - Identify the software and version associated with network services.

5. **Operating System Detection:**
   - Attempt to identify the operating system of a target device using network fingerprinting techniques.

### 3.3 Examples of nmap

**1. Scan a Particular IP Address**

```bash
nmap 192.168.1.100
```

Scans the target IP address and reports discovered open ports.

**2. Scan a Website**

```bash
nmap example.com
```

Scans the resolved IP address of the specified domain.

**3. Scan a Particular Port**

```bash
nmap -p 80 192.168.1.100
```

Scans port 80 on the target device.

**4. Detect Running Services and Versions**

```bash
nmap -sV 192.168.1.100
```

Attempts to identify services and their versions on discovered open ports.

**5. Detect Operating System**

```bash
sudo nmap -O 192.168.1.100
```

Attempts to identify the target device's operating system.

**6. Discover Devices on a Network**

```bash
nmap -sn 192.168.1.0/24
```

Performs host discovery across the specified network range without performing a port scan.

### 3.4 Important Points

- Nmap stands for Network Mapper.
- It is used for network discovery and security auditing.
- It helps identify open ports and running services.
- It can attempt to detect the operating system of a target device.
- It helps network administrators identify potentially exposed services and investigate security vulnerabilities.

**Main Objective:** To discover network devices, identify open ports and examine running services.

**Important:** Only scan networks and devices that you own or have explicit permission to test.

---

## 4. route Command (Routing Table Management)

### 4.1 What is route?

`route` is a Linux command used to view and manage the IP routing table.

The routing table contains information about how network packets should be forwarded towards their destinations.

It helps the system determine the next hop or network interface through which packets should be sent.

### 4.2 What Can We Do Using route?

Using the route command, we can:

1. Display the existing routing table.
2. Add new routing entries.
3. Delete existing routing entries.
4. Modify routing configurations.

### 4.3 Examples of route

**1. Display the Routing Table**

```bash
route
```

Displays the system's routing table.

**2. Display the Routing Table in Numerical Format**

```bash
route -n
```

- `-n` displays IP addresses and gateways in numerical format.
- It avoids resolving IP addresses into hostnames.
- It makes the routing table easier and faster to read.

**3. Display Routing Information Using ip**

```bash
ip route
```

This is the modern and recommended command for displaying the Linux routing table.

**4. Add a Static Route**

```bash
sudo route add -net 192.168.2.0 netmask 255.255.255.0 gw 192.168.1.1
```

Adds a route to the specified network through the given gateway.

**5. Delete a Route**

```bash
sudo route del -net 192.168.2.0 netmask 255.255.255.0
```

Deletes the specified routing entry.

### 4.4 Important Points

- The route command is used to view and manage routing table entries.
- `route -n` displays routing information in numerical format.
- The routing table helps determine where packets should be forwarded.
- The modern Linux alternative is `ip route`.

**Main Objective:** To view and manage routing table entries and control how packets are routed towards their destinations.

---

````
# AWK Command – Complete Notes
(Linux Commands | Text Processing | CSV & TSV Files)

## 1. What is AWK?

AWK is a Linux command-line utility used for processing and analyzing structured text data.

- AWK is commonly used with CSV (Comma-Separated Values) and TSV (Tab-Separated Values) files.
- It helps us print data in a formatted manner.
- It allows us to extract specific information from a file.
- We can perform operations such as:
  - Printing a particular roll number.
  - Printing a particular column.
  - Printing lines containing a specific word.
  - Counting the occurrences of a particular word.
  - Filtering records based on specific conditions.
  - Performing calculations on data.

**In simple words:** AWK reads a file, checks specified conditions, and performs corresponding actions on the matching lines or records.

## 2. Basic Syntax

```bash
awk 'condition { action }' file_location
````

- **Condition:** Specifies which lines or records should be selected.
- **Action:** Specifies what operation should be performed when the condition matches.
- **File Location:** Specifies the location of the file on which AWK should operate.

## **3. How Does AWK Work?**

AWK processes a file record by record (usually line by line).

1. AWK reads the first line of the file.
2. It checks whether the specified condition matches.
3. If the condition matches, it performs the corresponding action.
4. It moves to the next line and repeats the process.
5. This continues until the entire file has been processed.

**Important:** If no condition is specified, AWK executes the specified action for every record.

## **4. BEGIN, Condition-Action and END**

An AWK program can be divided into three main sections:

### **A. BEGIN Block**

- BEGIN is executed before AWK starts processing the input file.
- It is generally used to perform initialization tasks.
- We can print starting messages or initialize variables here.

**Example:**

```
awk 'BEGIN {print "I am the Beginning"}' day5/file2
```

### **B. Condition-Action Block**

- This block is executed while AWK processes the input file.
- AWK checks the specified condition for each record.
- Whenever a condition matches, the corresponding action is performed.
- We can use multiple condition-action blocks in a single AWK command.

**Example:**

```
awk '$2>60 {print $0}' day5/file2
```

This command prints all records where the second field contains a numeric value greater than 60.

### **C. END Block**

- END is executed after AWK finishes processing the entire input file.
- It is generally used for final operations.
- We can print completion messages or display calculated results here.

**Example:**

```
awk 'END {print "Search Ended"}' day5/file2
```

### **Execution Order**

```
BEGIN Block
     |
     v
Read the input file
     |
     v
Check Condition
     |
     v
Perform Corresponding Action
     |
     v
Repeat for Every Record
     |
     v
END Block
```

**Important Points:**

- BEGIN executes before file processing.
- Condition-Action executes during file processing.
- END executes after file processing.
- We can use multiple condition-action blocks.
- BEGIN and END can also contain conditions and actions.

## **5. Performing Multiple Actions**

If we want to perform multiple actions under a single condition, we can separate those actions using a semicolon (`;`).

**Example:**

```
awk 'NR>=2 && NR<=10 {print $0; print NR}' day5/file3
```

This command:

- Checks whether the record number is between 2 and 10.
- Prints the entire record using `$0`.
- Prints the record number using `NR`.

## **6. Important AWK Built-in Variables**

| Variable | Description                                              |
| -------- | -------------------------------------------------------- |
| `$0`     | Represents the entire current record (line).             |
| `$1`     | Represents the first field (column).                     |
| `$2`     | Represents the second field (column).                    |
| `$3`     | Represents the third field (column).                     |
| `NR`     | Represents the current record number across input files. |
| `NF`     | Represents the number of fields in the current record.   |
| `FS`     | Specifies the input field separator.                     |
| `OFS`    | Specifies the output field separator.                    |

**Note:** By default, AWK separates fields using whitespace (spaces and tabs). It does not automatically recognize commas as CSV separators.

## **7. Practical AWK Examples**

### **Example 1: Print Records Between a Specific Range**

```
awk 'NR>=2 && NR<=10 {print $0; print NR}' day5/file3
```

- `NR>=2 && NR<=10` checks whether the record number is between 2 and 10.
- `print $0` prints the entire record.
- `print NR` prints the record number.

### **Example 2: Print Records Based on a Condition**

```
awk '$1>5 {print $0}' day5/file3
```

- `$1` represents the first field.
- `$1>5` checks whether the first field is numerically greater than 5.
- `print $0` prints the entire matching record.

### **Example 3: Using BEGIN, Condition-Action and END Together**

```
awk 'BEGIN {print "I am the starting"} $2>60 {print $0} END {print "Search Ended"}' day5/file2
```

**Execution:**

1. BEGIN prints `I am the starting`.
2. AWK processes the file record by record.
3. It checks whether the second field is greater than 60.
4. If the condition matches, it prints the entire record.
5. After processing the complete file, END prints `Search Ended`.

### **Example 4: Counting Occurrences of a Particular Word**

```
awk 'BEGIN {print "I am the Beginning"} /INFO/ {count++; print "count++"} END {print count}' day5/file1
```

- `/INFO/` searches for records containing the word `INFO`.
- `count++` increments the count whenever a matching record is found.
- `print "count++"` prints the text `count++` for every matching record.
- `END` prints the final value of the count.

**Important:** This example counts matching records (lines), not every occurrence of `INFO` if the word appears multiple times on the same line.

## **8. Important Technical Clarifications**

1. AWK is not restricted to CSV and TSV files. It can process ordinary text files, logs, and other structured or unstructured text.
2. By default, AWK uses whitespace as the field separator.
3. For CSV files, we can specify a comma as the field separator using `-F ','`.
4. For TSV files, we can specify a tab as the field separator using `-F '\t'`.
5. `NR` represents the record number, whereas `NF` represents the number of fields in the current record.
6. AWK processes records sequentially and performs actions whenever their conditions match.

**Remember:** AWK = Read + Search + Match Condition + Perform Action + Display Output.

```
```

````
# SED Command – Complete Notes
(Linux Commands | Text Processing)

## 1. What is SED?

SED stands for Stream Editor.

SED is a Linux command-line utility used for searching, extracting, modifying, replacing and manipulating text in files.

- SED is commonly used to extract required text from files.
- It can work with both structured and unstructured text data.
- Unlike AWK, SED is not primarily designed for processing column-based structured data.
- SED processes input sequentially, usually line by line.

## 2. Difference Between AWK and SED

Both AWK and SED are text-processing utilities and can perform several similar operations.

However, their fundamental differences are:

| AWK | SED |
|---|---|
| Primarily designed for structured, field-based data processing. | Primarily designed for stream-based text editing. |
| Works with fields and records. | Works mainly with lines and text patterns. |
| Useful for extracting particular columns. | Useful for searching, replacing and deleting text. |
| Supports conditions, calculations and variables. | Supports text manipulation through editing commands. |

**Important:** Both AWK and SED can process structured as well as unstructured text files. Neither is restricted to a particular file format.

## 3. Basic Syntax of SED

```bash
sed -n -e 'expression' file_location
````

- `sed` → Stream Editor.
- `-n` → Suppresses automatic printing.
- `-e` → Specifies a SED expression.
- `expression` → Specifies the operation to perform.
- `file_location` → Location of the input file.

## **4. How Does SED Work?**

SED processes a file line by line.

By default, SED automatically prints every line after processing it.

For example, suppose we have a file containing five lines.

- SED reads line 1 and prints it.
- SED reads line 2 and prints it.
- SED reads line 3 and prints it.
- This continues until the entire file is processed.

### **Problem with Default Printing**

Suppose we execute:

```
sed -e 's/Arman/abc/g' day5/file2
```

- SED searches for `Arman`.
- Wherever it finds `Arman`, it replaces it with `abc`.
- By default, it prints every processed line.

**Important:** SED does not automatically print matching lines twice. It prints each processed line once, with the modifications applied.

### **Solution: -n Option**

To suppress unnecessary automatic printing, we use `-n`.

```
sed -n -e 's/Arman/abc/g' day5/file2
```

Now, automatic printing is disabled.

Only lines explicitly selected for printing using the `p` command will be displayed.

## **5. Important SED Options**

| Option | Purpose                              |
| ------ | ------------------------------------ |
| `-n`   | Suppresses automatic printing.       |
| `-e`   | Specifies a SED expression.          |
| `-i`   | Modifies the original file directly. |

## **6. Printing Specific Lines Using SED**

If we want to print a particular range of lines, we can specify the starting and ending line numbers.

### **Syntax**

```
sed -n -e 'X,Yp' file_location
```

- `X` → Starting line number.
- `Y` → Ending line number.
- `p` → Prints the selected lines.
- `-n` → Suppresses automatic printing.

### **Example: Print Lines 3 to 5**

```
sed -n -e '3,5p' day5/file2
```

This command prints only lines 3, 4 and 5.

## **7. Important SED Commands**

| Expression | Purpose                                    |
| ---------- | ------------------------------------------ |
| `p`        | Prints the selected line.                  |
| `d`        | Deletes the selected line from the output. |
| `s`        | Performs substitution (replacement).       |
| `=`        | Prints the current line number.            |

## **8. Practical Examples**

### **Example 1: Print a Particular Line**

```
sed -n '3p' day5/file2
```

Prints only line number 3.

### **Example 2: Print a Range of Lines**

```
sed -n '3,5p' day5/file2
```

Prints lines 3 to 5.

### **Example 3: Replace a Particular Word**

```
sed 's/Arman/abc/' day5/file2
```

Replaces the first occurrence of `Arman` in each line with `abc`.

### **Example 4: Replace All Occurrences**

```
sed 's/Arman/abc/g' day5/file2
```

- `s` → Substitution.
- `Arman` → Search pattern.
- `abc` → Replacement text.
- `g` → Replaces all occurrences in each line.

### **Example 5: Print Line Numbers Where a Word Exists**

```
sed -n '/Arman/=' day5/file2
```

Prints the line numbers containing `Arman`.

### **Example 6: Case-Insensitive Search**

```
sed -n '/Arman/Ip' day5/file2
```

Searches for `Arman` without considering uppercase or lowercase differences and prints matching lines.

**Remember:** `I` is a GNU SED extension for case-insensitive matching.

## **9. Quick Revision**

| Concept | Meaning                             |
| ------- | ----------------------------------- |
| SED     | Stream Editor                       |
| `-n`    | Suppresses automatic printing       |
| `-e`    | Specifies an expression             |
| `p`     | Prints selected lines               |
| `d`     | Deletes selected lines from output  |
| `s`     | Substitution                        |
| `g`     | Global replacement within each line |
| `=`     | Prints line number                  |
| `I`     | Case-insensitive matching (GNU SED) |

**Remember:** SED = Search + Extract + Replace + Edit Text.

````

**Correction to your last command:** You wrote:

```bash
sed -n -e '3,5 p s/Arman/abc/g' day5/file2
````

If your intention is to print lines 3–5 and replace `Arman` with `abc` in those lines, use:

```
sed -n -e '3,5{s/Arman/abc/g; p}' day5/file2
```

This performs both operations only on lines 3–5.

````
# GREP Command – Complete Notes
(Linux Commands | Text Searching)

## 1. What is GREP?

GREP stands for **Global Regular Expression Print**.

GREP is a Linux command-line utility used to search for a particular word, pattern or string inside a file and print the lines in which the match is found.

- GREP searches for a specified word or pattern in a file.
- It prints the complete line wherever the specified word or pattern matches.
- It processes the file line by line.
- It can perform case-sensitive and case-insensitive searches.
- It can count the number of matching lines.
- It supports regular expressions for advanced pattern matching.

**In simple words:** We provide GREP with a word, and it searches the file line by line and prints all the lines containing that word.

## 2. Basic Syntax

```bash
grep [options] 'search_pattern' file_location
````

- `grep` → Command used for searching.
- `options` → Specifies additional search behaviour.
- `search_pattern` → Word or pattern we want to search.
- `file_location` → Location of the file.

## **3. How Does GREP Work?**

GREP searches the input file line by line.

1. GREP reads the first line.
2. It checks whether the specified word or pattern exists.
3. If a match is found, it prints the complete line.
4. If no match is found, it moves to the next line without printing it.
5. This process continues until the entire file is searched.

## **4. Important GREP Options**

### **A.&#x20;**`-i`**&#x20;– Case-Insensitive Search**

By default, GREP performs a case-sensitive search.

If we want to ignore uppercase and lowercase differences, we use `-i`.

**Example:**

```
grep -i 'Arman' day5/file2
```

This matches:

- Arman
- arman
- ARMAN
- ArMaN

### **B.&#x20;**`-c`**&#x20;– Count Matching Lines**

If we want to count how many lines contain the specified word, we use `-c`.

**Example:**

```
grep -c 'Arman' day5/file2
```

This prints the number of lines containing `Arman`, rather than printing the matching lines.

**Important:** `-c` counts matching lines, not the total number of occurrences of the word.

### **C.&#x20;**`-n`**&#x20;– Display Line Numbers**

If we want to display the line numbers along with matching lines, we use `-n`.

**Example:**

```
grep -n 'Arman' day5/file2
```

This prints the matching lines along with their line numbers.

### **D.&#x20;**`-v`**&#x20;– Invert Match**

If we want to print all lines that do NOT contain the specified word, we use `-v`.

**Example:**

```
grep -v 'Arman' day5/file2
```

This prints all lines except those containing `Arman`.

### **E.&#x20;**`-w`**&#x20;– Match Whole Words**

If we want to search for an exact whole word instead of matching it as part of another word, we use `-w`.

**Example:**

```
grep -w 'Arman' day5/file2
```

This matches `Arman` as a complete word, not as part of another word such as `ArmanKhan`.

### **F.&#x20;**`-o`**&#x20;– Print Only Matching Text**

If we want to print only the matching word instead of the complete line, we use `-o`.

**Example:**

```
grep -o 'Arman' day5/file2
```

This prints only the matching occurrences of `Arman`.

## **5. Quick Revision**

| Option | Purpose                       |
| ------ | ----------------------------- |
| `-i`   | Case-insensitive search       |
| `-c`   | Count matching lines          |
| `-n`   | Display matching line numbers |
| `-v`   | Print non-matching lines      |
| `-w`   | Match whole words             |
| `-o`   | Print only matching text      |

## **6. Important Difference: GREP vs SED vs AWK**

| Command | Primary Purpose                                                   |
| ------- | ----------------------------------------------------------------- |
| GREP    | Search and find matching lines.                                   |
| SED     | Search, replace and edit text streams.                            |
| AWK     | Process structured data, extract fields and perform calculations. |

**Remember:**

- GREP → Find.
- SED → Edit.
- AWK → Analyze and Extract.

```

**One important distinction:** `grep -c` counts matching lines, whereas `grep -o 'Arman' file | wc -l` counts individual occurrences of `Arman`.
```

