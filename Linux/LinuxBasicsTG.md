# 01. Introduction to Linux
 
## 1.1 History of Unix and Linux.  

To understand Linux, we should first understand where it came from.

In 1969, researchers at Bell Labs started developing an operating system called **Unix**. Unix was designed to provide a multi-user and multitasking environment.

Over time, Unix became popular among universities and developers. One particularly influential release was **Unix Version 6 (V6), released in 1975**. Its source code was made available to universities under licensing arrangements, which helped developers understand how an operating system worked internally.

As Unix became popular, different organizations started developing their own Unix-based or Unix-inspired operating systems.

Some important examples are:

- **IBM AIX:** Developed by IBM.
- **Sun Solaris:** Developed by Sun Microsystems.
- **Mac OS:** Apple's modern macOS has a Unix foundation, with roots in BSD.
- **Linux:** Developed by Linus Torvalds, inspired by Unix's design and concepts.

These systems are often discussed as Unix variants or Unix-like operating systems. However, not all of them are technically certified UNIX systems.

### How did Linux originate?

In 1991, Linus Torvalds developed the Linux kernel. He was inspired by Unix and wanted to create a Unix-like operating system kernel.

Linux became popular because it was released under an open-source license, allowing developers to study, modify and distribute its source code according to the license terms.

Different developers and organizations started using the Linux kernel and combining it with other software to create complete operating systems.

This is how different Linux distributions came into existence.

---

## 1.2 What is Linux?

**Linux is technically a kernel, not a complete operating system by itself.**

A kernel is the core component of an operating system. It acts as an interface between software and computer hardware.

However, to make a complete operating system, we need several other components along with the kernel.

For example:

- Kernel
- System libraries
- GNU utilities
- Shell
- System services
- Package management tools
- Other applications

Many traditional Linux operating systems combine the Linux kernel with GNU software and other components. Such systems are commonly called GNU/Linux systems.

### What is a Linux Distribution?

A Linux distribution (distro) is a complete operating system built around the Linux kernel along with other required software and tools.

Different organizations take the Linux kernel and combine it with their preferred software, configurations, package managers and desktop environments.

Some popular Linux distributions are:

1. Red Hat Enterprise Linux (RHEL)
2. Ubuntu
3. Fedora
4. Debian
5. CentOS Stream

For example:

- Ubuntu is commonly used for desktops, servers and cloud environments.
- RHEL is widely used in enterprise environments.
- Fedora provides newer technologies and features.
- Debian is known for its stability and community-driven development.
- Kali Linux is designed for penetration testing and security auditing.

**Important:** Linux is the kernel, whereas Ubuntu, Fedora, Debian and RHEL are Linux distributions.

---

# 02. User Interfaces – GUI and CLI

We can interact with an operating system in two major ways.

## 2.1 Graphical User Interface (GUI)

GUI stands for Graphical User Interface.

It allows users to interact with a computer using graphical elements such as:

- Windows
- Icons
- Menus
- Buttons
- Mouse
- Desktop environment

For example, when we use Windows on a laptop, we can create a new folder by right-clicking on the desktop, selecting New Folder and entering a folder name.

All these interactions are examples of GUI.

## 2.2 Command Line Interface (CLI)

CLI stands for Command Line Interface.

Instead of interacting with graphical elements, we provide instructions to the computer by typing commands in a terminal.

For example:

```bash
mkdir myfolder
```

This command creates a new directory named `myfolder`.

Linux administrators and DevOps engineers frequently use CLI because it is efficient for automation, server administration and remote management.

### GUI vs CLI

| GUI | CLI |
|---|---|
| Graphical interaction | Text-based interaction |
| Uses mouse and keyboard | Primarily uses keyboard |
| Uses icons, menus and buttons | Uses commands |
| Can consume more system resources | Usually has lower interface overhead |
| Easy for beginners | Requires command knowledge |

**Important:** Windows supports both GUI and CLI. Similarly, Linux also supports both GUI and CLI.

Linux servers are frequently operated through CLI because they often do not require a graphical desktop environment.

---

# 03. Linux Architecture

Before understanding Linux architecture, we should understand how a user communicates with computer hardware.

A computer contains hardware components such as:

- CPU
- RAM
- SSD/HDD
- Network Interface Card
- Keyboard
- Mouse

A user cannot directly control these hardware components. The operating system provides an interface through which software can request hardware resources.

## 3.1 Windows Architecture

In a typical Windows desktop environment, the interaction can be represented as:

```text
        USER
          |
          v
         GUI
          |
          v
   Application / Shell
          |
          v
    Windows OS
          |
          v
       HARDWARE
```

Let's understand this with an example.

Suppose a user wants to open a software application.

1. The user clicks on the application's icon using the mouse.
2. The graphical interface processes the interaction.
3. The application requests the operating system to perform the required operations.
4. The Windows operating system manages the necessary resources.
5. The CPU executes instructions, and RAM provides memory for the running application.

The operating system manages communication between applications and hardware.

**Technical clarification:** GUI is not necessarily a layer that passes every action through a separate shell. Windows has graphical components, applications, command interpreters such as PowerShell and CMD, and a kernel. Applications communicate with the operating system through APIs and system calls.

## 3.2 Linux Architecture

Linux architecture can be represented as:

```text
          USER
            |
            v
          SHELL
            |
            v
          KERNEL
            |
            v
         HARDWARE
```

Let's understand each component.

### 1. User

The user is the person who provides instructions to the computer.

For example, a user can enter:

```bash
mkdir myfolder
```

### 2. Shell

The shell is a command interpreter that acts as an interface between the user and the operating system.

It accepts commands, interprets them and executes the appropriate programs.

Examples of Linux shells:

- Bash
- Zsh
- Fish
- Dash

For example, when we execute:

```bash
ls
```

The shell interprets the command and runs the corresponding program.

### 3. Kernel

The kernel is the core component of Linux.

It manages communication between software and hardware.

Its responsibilities include:

- Process management
- Memory management
- CPU scheduling
- Device management
- File system management
- Network management
- Resource allocation

For example, when we execute a program, the kernel manages the CPU time and memory resources required by that program.

### 4. Hardware

Hardware refers to the physical components of a computer.

Examples:

- CPU
- RAM
- SSD
- Network Card
- Keyboard
- Mouse

The kernel manages access to these hardware resources through device drivers and other kernel mechanisms.

### How does Linux execute a command?

Suppose we execute:

```bash
python3 app.py
```

The process works approximately like this:

1. The user enters the command in the terminal.
2. The shell interprets the command.
3. The shell locates and launches the Python interpreter.
4. The operating system creates and manages the process through kernel services.
5. The kernel schedules CPU time and provides memory resources.
6. The CPU executes the instructions.
7. The program produces output, which is displayed in the terminal.

## 3.3 Why is Linux often considered faster?

One reason Linux is frequently used in server environments is that it can operate without a heavy graphical desktop environment.

A Linux server can run using only a command-line interface, reducing the resources consumed by the graphical environment.

However, Linux is not automatically faster than Windows in every situation.

Actual performance depends on:

- Hardware specifications
- Operating system configuration
- Running applications
- Background services
- Kernel and software optimization
- Desktop environment

The main advantage is that Linux gives administrators flexibility to install and run only the components they actually need.

---

# 04. Windows vs Linux – Terminology

Both operating systems provide similar functionalities, but some commonly used terms are different.

| Windows terminology | Linux terminology |
|---|---|
| Folder | Directory |
| Administrator | Root user (superuser) |
| Software / Application | Software / Application / Package |
| C: Drive | Root filesystem `/` |
| Command Prompt | Terminal / Shell |
| User Account | User Account |

### Important clarification

A package is not exactly the same thing as software.

A package is a software distribution unit that may contain an application, libraries, configuration files and other required components.

Similarly, the Windows Administrator account and Linux root user are both associated with administrative privileges, but their permission models are not identical.

---

# 05. Linux Users and Groups

Linux is a multi-user operating system. This means multiple users can have separate accounts and access the same computer system.

Every Linux user has certain identifying information.

### 1. Username

Every user has a unique username within the system.

Example:

```text
arman
```

### 2. User ID (UID)

Linux internally identifies users using a numerical identifier called UID.

Every user account has a UID.

### 3. Primary Group

Every user has a primary group.

A group allows Linux to manage permissions for multiple users together.

### 4. Supplementary Groups

A user can also belong to multiple supplementary groups.

These groups provide additional permissions to access specific files, directories and resources.

### Example

Suppose we have three users:

```text
User 1: Arman
User 2: Rahul
User 3: Aman
```

We can create a group called:

```text
developers
```

All three users can be members of this group.

Now we can assign permissions to the developers group so that its members can access specific project files.

### File and Directory Ownership

In Linux, every file and directory has:

1. An owner (user).
2. An associated group.

Permissions determine what the owner, group members and other users can do with that file or directory.

For example:

```bash
-rw-r--r-- 1 arman developers 1024 file.txt
```

Here:

- `arman` is the owner.
- `developers` is the group.
- The permission string defines the access rights.

---

# 06. Linux Features

Linux has several important features that make it popular in servers, cloud computing, networking, embedded systems and enterprise environments.

## 6.1 Open Source

Linux is an open-source operating system ecosystem.

Its source code is available under open-source licenses, allowing developers to:

- Study the source code.
- Modify the source code.
- Distribute modified versions.
- Build customized operating systems.

Most popular Linux distributions can be downloaded and used without purchasing a traditional per-device operating system license.

However, some enterprise distributions offer paid subscriptions for support, maintenance and additional services.

### Linux vs Windows

Windows is proprietary software. Its source code is generally not publicly available for users to modify and redistribute.

Linux, on the other hand, provides much greater freedom to customize the operating system.

## 6.2 Multiple Distributions

Linux provides different distributions for different requirements.

For example:

- Ubuntu: Desktop, server and cloud workloads.
- RHEL: Enterprise environments.
- Fedora: New technologies and development.
- Debian: Stability and reliability.
- Kali Linux: Penetration testing and security auditing.

This flexibility allows organizations to choose a distribution according to their requirements.

## 6.3 Security

Security is one of the important features of Linux.

Linux uses a permission-based security model.

Each user has specific privileges, and users cannot automatically access or modify every file in the system.

For example:

- Normal users have limited privileges.
- Root users have extensive administrative privileges.
- File permissions control read, write and execute access.
- Groups allow permissions to be managed for multiple users.
- Additional security mechanisms provide process isolation and access control.

### What happens if a virus enters Linux?

It is incorrect to say that a virus can only affect one file in Linux.

A malicious program can affect other files and processes depending on the permissions and privileges it obtains.

However, Linux's user and permission model can help restrict the damage.

For example:

If a malicious program runs under a normal user account, it generally cannot modify protected system files without obtaining additional privileges.

But if malware gets root privileges, it can potentially damage the entire system.

**Conclusion:** Linux security is based on permissions, user privileges, process isolation and other security mechanisms. It does not guarantee complete protection against viruses.

## 6.4 Lightweight

Linux can be very lightweight compared with some other operating systems.

A major reason is that Linux distributions allow users to choose which components and services they want to install and run.

For example:

A graphical desktop environment requires additional RAM and CPU resources.

But a command-line-only Linux server does not need to run those graphical components.

### Example

Suppose we have a computer with 8 GB RAM.

The operating system and background services consume some portion of the available RAM.

The remaining RAM is available for applications and other processes.

If one operating system consumes 4 GB and another consumes 1 GB in a particular configuration, the second system leaves more memory available for applications.

These numbers are only illustrative. Actual RAM usage depends on the distribution, desktop environment, services and configuration.

**Conclusion:** Lightweight Linux configurations can provide better resource efficiency, particularly in servers and virtual machines.

## 6.5 Multi-user

Linux supports multiple users working on the same computer system.

For example, in a server environment, multiple users can connect remotely using SSH and perform their assigned tasks.

Each user can have:

- A separate username.
- A unique UID.
- A home directory.
- A primary group.
- Supplementary groups.
- Different permissions.

This makes Linux particularly useful in shared server environments.

Windows also supports multiple user accounts and remote multi-user access through appropriate configurations and editions.

## 6.6 Multitasking

Linux supports multitasking.

Multitasking means the operating system can manage multiple processes running at the same time.

For example, a Linux server can simultaneously:

- Run a web server.
- Execute a database service.
- Handle SSH connections.
- Process background tasks.
- Transfer network data.

The kernel schedules CPU time among processes and manages memory resources.

Windows also supports multitasking.

**Conclusion:** Linux is widely used in enterprise environments because of its flexibility, resource management, security model, automation capabilities and multi-user support.

---

# 07. Windows and Linux Filesystem Hierarchy

Now let's understand how files and directories are organized in Windows and Linux.

Both operating systems use filesystems to store and organize data, but their directory structures are different.

## 7.1 Windows Filesystem Hierarchy

When Windows is installed, it generally uses a drive-based filesystem structure.

For example:

```text
This PC
   |
   |---- C:
   |      |
   |      |---- Windows
   |      |---- Program Files
   |      |---- Users
   |      |---- ProgramData
   |
   |---- D:
   |
   |---- E:
```

### C Drive

The C: drive is generally the primary system drive where Windows is installed.

It contains important operating system files, applications and user-related data.

### D Drive and E Drive

Additional drive letters can represent other partitions, volumes or storage devices.

For example, if we divide a physical disk into multiple partitions, Windows can assign different drive letters to those volumes.

**Important:** C:, D: and E: are logical volume identifiers, not necessarily separate physical hard disks.

---

## 7.2 Linux Filesystem Hierarchy

Linux follows a completely different approach.

Instead of using separate drive letters such as C:, D: and E:, Linux organizes files under a single directory tree.

The top-level directory is called the **Root Directory**, represented by a forward slash:

```text
/
```

Every file and directory in the Linux filesystem exists under this root directory, including mounted storage devices.

When we install a Linux distribution, several standard directories are created.

### Linux Filesystem Structure

```text
/
|
|---- /root
|
|---- /home
|
|---- /boot
|
|---- /etc
|
|---- /usr
|
|---- /bin
|
|---- /sbin
|
|---- /opt
|
|---- /dev
|
|---- /var
|
|---- /tmp
|
|---- /lib
|
|---- /mnt
|
|---- /media
|
|---- /proc
|
|---- /sys
```

Let's understand the purpose of these directories one by one.

## 7.3 Important Linux Directories

### 1. `/` – Root Directory

The forward slash `/` represents the top-level directory of the Linux filesystem.

It is the starting point of the entire directory hierarchy.

All other directories and files exist somewhere under `/`.

For example:

```text
/
|---- /home
|---- /root
|---- /boot
|---- /etc
|---- /usr
```

**Remember:** `/` is the root of the filesystem. It is not the same as `/root`.

### 2. `/root` – Home Directory of Root User

The `/root` directory is the home directory of the root user.

The root user is the superuser in Linux and has extensive administrative privileges.

When the root user logs in, the default home directory is generally:

```bash
/root
```

For example:

```text
/root
   |
   |---- file1
   |---- file2
   |---- Documents
```

Files created in the root user's home directory can be stored here.

**Important:** `/root` is different from `/`.

- `/` = Root of the entire filesystem.
- `/root` = Home directory of the root user.

### 3. `/home` – Home Directories of Normal Users

The `/home` directory contains the home directories of regular users.

For example:

```text
/home
   |
   |---- arman
   |      |---- Documents
   |      |---- Downloads
   |      |---- file1
   |
   |---- rahul
   |      |---- Documents
   |      |---- file2
```

When Arman logs in, his default home directory is generally:

```bash
/home/arman
```

Similarly, Rahul's home directory is:

```bash
/home/rahul
```

Each user can store personal files and directories in their own home directory.

### 4. `/boot` – Boot Files

The `/boot` directory contains important files required during the operating system boot process.

Examples include:

- Linux kernel images.
- Initial RAM filesystem (initramfs/initrd).
- Bootloader-related files and configuration.

### How does the boot process work?

When we power on a computer:

1. The system firmware (BIOS or UEFI) starts.
2. The firmware performs hardware initialization and checks.
3. The firmware loads the configured bootloader.
4. The bootloader loads the Linux kernel and initramfs into RAM.
5. The Linux kernel initializes hardware and system components.
6. The system starts the required services and eventually provides a login interface.

The `/boot` directory contains files needed for important stages of this process.

**Important:** POST and initial hardware checks are performed by system firmware, not by the `/boot` directory itself.

### 5. `/etc` – Configuration Files

The `/etc` directory contains system-wide configuration files.

These files define how different services and system components should behave.

Examples:

```text
/etc/passwd
/etc/group
/etc/shadow
/etc/hostname
/etc/fstab
```

Some important files:

- `/etc/passwd`: Contains user account information.
- `/etc/group`: Contains group information.
- `/etc/shadow`: Stores protected password hashes and password-related information.
- `/etc/hostname`: Contains the system hostname.
- `/etc/fstab`: Defines filesystems that should be mounted according to its configuration.

For example, when we create a new user, account-related information is maintained in system account databases, including `/etc/passwd` and `/etc/shadow` on many Linux distributions.

**Remember:** `/etc` is primarily used for system-wide configuration files.

### 6. `/usr` – User Applications and Utilities

The `/usr` directory contains many user-space programs, libraries, documentation and shared resources.

It is an important part of the Linux filesystem.

For example:

```text
/usr
   |
   |---- /bin
   |---- /sbin
   |---- /lib
   |---- /share
   |---- /local
```

When we install software using a distribution's package manager, its files may be installed in different locations, including:

- `/usr/bin`
- `/usr/sbin`
- `/usr/lib`
- `/usr/share`

The exact installation location depends on the package and distribution.

**Remember:** `/usr` is not exclusively for externally installed packages. It also contains many programs and resources supplied by the operating system.

### 7. `/bin` – Essential User Commands

The `/bin` directory traditionally contains essential executable commands required by users and the system.

Examples include:

```bash
ls
cp
mv
cat
mkdir
```

These commands allow users to perform common filesystem and system operations.

Traditionally, `/bin` contains essential commands available to both normal users and the root user, subject to their permissions.

**Important:** `/bin` does not mean commands that everyone can execute without restrictions. Actual command execution depends on file permissions and user privileges.

On many modern Linux distributions, `/bin` is a symbolic link to `/usr/bin`.

### 8. `/sbin` – System Administration Commands

The `/sbin` directory traditionally contains essential system administration utilities.

Examples include:

```bash
fsck
reboot
shutdown
```

These commands are commonly used for system maintenance and administration.

Traditionally, `/sbin` contains utilities mainly used by system administrators.

However, it is incorrect to say that every command in `/sbin` can only be executed by the root user.

Actual execution depends on permissions and the privileges required by the operation.

On many modern Linux distributions, `/sbin` is a symbolic link to `/usr/sbin`.

### Difference Between `/bin` and `/sbin`

| `/bin` | `/sbin` |
|---|---|
| Traditionally contains essential general-purpose commands | Traditionally contains essential system administration commands |
| Examples: `ls`, `cat`, `cp` | Examples: `fsck`, `reboot`, `shutdown` |
| Used for common operations | Used mainly for system administration |

**Modern Linux note:** Many distributions use a merged `/usr` structure, where `/bin` and `/sbin` point to their corresponding `/usr` directories.

### 9. `/opt` – Optional Software Packages

The `/opt` directory is used for installing optional or additional application software.

Some third-party software vendors install their applications here.

For example:

```text
/opt
   |
   |---- application1
   |---- application2
```

It provides a separate location for optional software packages.

Unlike `/usr`, which contains a large amount of standard user-space software, `/opt` is commonly used for additional self-contained application installations.

### 10. `/dev` – Device Files

The `/dev` directory contains special files called device files or device nodes.

These files provide an interface through which user-space programs can interact with hardware devices and certain kernel-managed devices.

For example:

```text
/dev
   |
   |---- /dev/sda
   |---- /dev/sdb
   |---- /dev/null
   |---- /dev/tty
   |---- /dev/nvme0n1
```

Some examples:

- `/dev/sda`: A disk device, commonly a SATA/SCSI-style block device.
- `/dev/nvme0n1`: An NVMe storage device.
- `/dev/null`: A special device that discards written data.
- `/dev/tty`: Represents a terminal device.

In cloud environments such as AWS EC2, storage devices can also appear under `/dev`.

For example, an EBS volume may be exposed to a Linux instance as an NVMe device such as `/dev/nvme1n1`, depending on the instance type and virtualization platform.

**Important:** `/dev` does not simply store information about connected devices. It contains device interfaces through which the operating system and applications interact with those devices.

### 11. `/var` – Variable Data

The `/var` directory contains data that changes frequently while the system is running.

Examples:

- Log files.
- Cache data.
- Mail-related data.
- Application and service data.

A very important subdirectory is:

```bash
/var/log
```

It contains system and application log files.

### 12. `/tmp` – Temporary Files

The `/tmp` directory is used to store temporary files created by applications and processes.

For example, an application may create temporary files while performing an operation.

These files are not generally intended for permanent storage.

Depending on the distribution and configuration, temporary files may be automatically deleted during reboot or through periodic cleanup.

### 13. `/lib` – Essential Shared Libraries

The `/lib` directory traditionally contains essential shared libraries and kernel-related modules needed by system programs and the boot process.

Modern distributions may place these files under `/usr/lib`, with `/lib` being a symbolic link.

### 14. `/mnt` – Temporary Mount Point

The `/mnt` directory is traditionally used as a temporary mount point for filesystems.

For example, an administrator can mount another disk or filesystem under:

```bash
/mnt
```

### 15. `/media` – Removable Media

The `/media` directory is commonly used as a mount point for removable storage devices.

For example:

- USB drives.
- External storage devices.
- CDs/DVDs.

Desktop environments often automatically mount removable devices under this directory.

### 16. `/proc` – Process and Kernel Information

The `/proc` directory is a virtual filesystem that provides information about running processes and kernel-related information.

For example:

```bash
/proc/cpuinfo
/proc/meminfo
/proc/uptime
```

These files provide information about CPU, memory and system uptime.

### 17. `/sys` – Kernel and Device Information

The `/sys` directory is another virtual filesystem.

It provides information about devices, drivers and kernel subsystems.

It is commonly used by the kernel and system utilities to expose and manage device-related information.

---

# 08. Important Differences to Remember

## Root Directory vs Root User

These two terms are different.

| Term | Meaning |
|---|---|
| `/` | Top-level directory of the Linux filesystem |
| `/root` | Home directory of the root user |
| `root` user | Superuser with extensive administrative privileges |

## `/home` vs `/root`

| `/home` | `/root` |
|---|---|
| Contains home directories of regular users | Home directory of root user |
| Example: `/home/arman` | Example: `/root` |
| Each regular user generally has a separate directory | Used by the root account |

## `/usr` vs `/opt`

| `/usr` | `/opt` |
|---|---|
| Contains standard user-space programs, libraries and shared data | Contains optional/additional application software |
| Includes directories such as `/usr/bin` and `/usr/lib` | May contain vendor-specific application directories |

## `/bin` vs `/sbin`

| `/bin` | `/sbin` |
|---|---|
| Essential general-purpose commands | Essential system administration commands |
| Examples: `ls`, `cat`, `cp` | Examples: `fsck`, `reboot` |
| Traditionally used for common system operations | Traditionally used for system administration |

---

# 09. Quick Revision – Linux Fundamentals

1. Unix development started at Bell Labs in 1969.
2. Unix Version 6 was released in 1975.
3. Linux was developed by Linus Torvalds in 1991.
4. Linux is technically a kernel.
5. GNU software combined with the Linux kernel forms many complete GNU/Linux systems.
6. Ubuntu, Fedora, Debian and RHEL are Linux distributions.
7. GUI stands for Graphical User Interface.
8. CLI stands for Command Line Interface.
9. The shell interprets user commands.
10. The kernel manages CPU, RAM, processes, devices and other hardware resources.
11. Linux supports multiple users and multitasking.
12. Every Linux user has a UID and a primary group.
13. Every file and directory has an owner and an associated group.
14. `/` represents the top-level root directory.
15. `/root` is the home directory of the root user.
16. `/home` contains the home directories of regular users.
17. `/boot` contains important boot-related files.
18. `/etc` contains system-wide configuration files.
19. `/usr` contains user-space programs, libraries and shared resources.
20. `/bin` traditionally contains essential general-purpose commands.
21. `/sbin` traditionally contains system administration commands.
22. `/opt` is used for optional additional software.
23. `/dev` contains device files.
24. `/var` contains frequently changing data and logs.
25. `/tmp` contains temporary files.
26. `/proc` and `/sys` provide virtual interfaces to process and kernel/device information.

---

# 10. Final Understanding

Let's connect everything we have studied.

Unix introduced an influential operating system design. Linux was later developed as a Unix-like kernel. Developers and organizations combined the Linux kernel with GNU utilities, libraries, package managers and other software to create different Linux distributions.

When a user interacts with Linux through a terminal, the shell interprets the commands and launches the required programs. These programs request operating system services through system calls. The Linux kernel manages hardware resources such as CPU, RAM, storage and network devices.

Linux also provides a structured filesystem hierarchy. Unlike Windows, which commonly uses drive letters such as C:, D: and E:, Linux organizes its entire filesystem under a single root directory represented by `/`.

Under this root directory, we have important directories such as `/root`, `/home`, `/boot`, `/etc`, `/usr`, `/bin`, `/sbin`, `/opt` and `/dev`. Each directory has a specific responsibility in organizing the operating system.

This combination of open-source development, flexibility, security mechanisms, resource management, multi-user support and powerful command-line tools makes Linux an important operating system in modern IT infrastructure, cloud computing, networking and DevOps.
