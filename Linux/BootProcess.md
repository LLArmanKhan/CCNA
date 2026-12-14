
# Linux Boot Process – Complete Notes
(Linux Fundamentals | System Booting)

## 1. What is Boot Process?  

- Boot Process is a sequence of steps that takes place when we turn ON a computer or server.
- Its main purpose is to load the Operating System into memory and make the system ready to use.

![Linux Boot Process](b0002_image.png)

## 2. BIOS (Basic Input/Output System)

- BIOS is firmware stored in the motherboard's non-volatile memory.
- It is the first firmware program that starts executing when a traditional BIOS-based machine is powered ON.
- Its main purpose is to initialize hardware and find a bootable device.

### Functions of BIOS

#### A. POST (Power-On Self-Test)

- BIOS performs POST to check whether the essential hardware components are working properly or not.
- It checks components such as RAM, CPU and other essential hardware.
- If a critical hardware error occurs, the system may stop booting and display an error.

#### B. Locate Bootable Devices

- BIOS checks available bootable devices according to the configured boot order.

**Examples:**
- Hard Disk
- SSD
- USB / Pen Drive
- CD/DVD

#### C. Hand Over Control

- Once BIOS finds a bootable device, it reads the first sector of that device.
- In a traditional BIOS + MBR boot process, this sector is called the MBR (Master Boot Record).
- BIOS loads the MBR boot code into memory and transfers control to it.

## 3. MBR (Master Boot Record)

- MBR is the first 512 bytes of a disk in the traditional BIOS/MBR partitioning scheme.
- It contains three main sections:

![MBR Structure](b0003_image.png)

### Functions of MBR

1. **Boot Code:**
   - Contains the initial machine-code instructions that start the bootloader.

2. **Partition Table:**
   - Stores information about disk partitions, including their starting and ending locations.
   - For example, it identifies where different partitions are located on the disk.

3. **Boot Signature:**
   - Contains the magic value `0x55AA`, which BIOS checks to identify a valid boot sector.

**Important:**
- MBR is not the complete GRUB bootloader.
- Its boot code is very small and typically loads the next part of GRUB.
- The traditional MBR layout contains 446 bytes of boot code, 64 bytes of partition entries and 2 bytes of boot signature.

## 4. GRUB (Grand Unified Bootloader)

- GRUB is a bootloader used to load the Linux kernel into RAM.
- It also loads the corresponding initramfs image into RAM.
- GRUB provides a menu where users can select different operating systems or available Linux kernel versions.

### Functions of GRUB

#### A. GRUB Configuration File

- GRUB has a configuration file that contains information about available operating systems and kernel entries.
- In Amazon Linux and many other RHEL-based systems, its configuration is generally located at:

```bash
/boot/grub2/grub.cfg
```

**This file contains information such as:**
- Available kernel entries.
- Default kernel selection.
- Boot parameters.

#### B. Kernel Selection

- When multiple kernel versions are installed, GRUB can provide an option to select a particular kernel.
- Generally, the default boot entry is configured separately.
- Older kernel versions can remain installed even after a kernel update, allowing us to boot an older version if required.

#### C. Load Kernel and initramfs

Once a kernel is selected:

- GRUB loads the corresponding kernel image into RAM.
- It also loads the corresponding initramfs image into RAM.
- After loading these files, GRUB transfers control to the kernel.

**Important:**
- GRUB loads the kernel and initramfs.
- It does not mount the actual root filesystem.

## 5. initrd and initramfs

Before understanding initramfs, first understand a problem.

- Our actual Linux root filesystem contains all the important OS files, directories, libraries and configurations.
- This root filesystem is stored on a disk or storage device.
- To access that disk, the kernel may require certain drivers, such as storage controller or filesystem drivers.
- But initially, the kernel might not have all the required drivers available.

**So, how will the kernel access the actual root filesystem?**

Here comes initramfs.

### What is initramfs?

- initramfs (Initial RAM Filesystem) provides a temporary initial filesystem in RAM.
- It contains the necessary drivers, tools and scripts required to access the actual root filesystem.
- It helps the kernel identify and access the storage device where the actual root filesystem is located.

### How does initramfs work?

1. GRUB loads the initramfs image into RAM along with the kernel.
2. The kernel starts executing and unpacks the initramfs image.
3. The kernel uses this temporary filesystem to access the required drivers and tools.
4. The initial userspace scripts help identify and prepare the actual root filesystem.
5. The actual root filesystem is mounted.
6. The system switches from the temporary filesystem to the actual root filesystem.

### Important:

- **initrd** = Initial RAM Disk.
- **initramfs** = Initial RAM Filesystem.
- Both serve a similar purpose, but they use different underlying mechanisms.
- Modern Linux distributions generally use initramfs.

## 6. Kernel

- The kernel is the core component of the Linux Operating System.
- It manages hardware and software resources.
- Once GRUB loads the kernel into RAM and transfers control to it, the kernel starts executing.

### Functions of Kernel During Boot Process

1. Kernel initializes hardware and essential system components.
2. It initializes memory management, process management and device drivers.
3. It unpacks and uses the initramfs environment.
4. With the help of initramfs, it accesses and mounts the actual root filesystem.
5. After preparing the real root filesystem, it starts the first userspace process, generally systemd.

**Important:**
- Kernel itself is not necessarily running in read-only mode.
- The temporary and actual root filesystem mounting modes depend on the boot configuration.

## 7. systemd

- systemd is the first userspace process started by the kernel in most modern Linux distributions.
- Its Process ID (PID) is `1`.
- Its main responsibility is to initialize the system and start the required services.

### Functions of systemd

1. Starts essential system services.
2. Manages background processes and services.
3. Handles dependencies between services.
4. Brings the system to its configured target, such as multi-user or graphical mode.

**Examples of Services:**
- SSH service
- Network service
- Logging service
- Other configured system services

### Command to Check Whether systemd is Running

```bash
ps -p 1 -o comm=
```

**Output:**

```text
systemd
```

## 8. Complete Linux Boot Process – Revision

Let's connect everything together.

### 1. BIOS

- CPU begins executing firmware instructions after power-on.
- BIOS performs POST and searches for a bootable device.

### 2. MBR

- In legacy BIOS/MBR booting, BIOS loads the MBR boot code into memory and transfers control to it.

### 3. GRUB

- The bootloader loads the selected Linux kernel and its corresponding initramfs image into RAM.

### 4. Kernel

- Kernel takes control, initializes hardware and starts the initial userspace environment.

### 5. initramfs

- Provides temporary filesystem, drivers and tools to access and mount the actual root filesystem.

### 6. systemd

- Kernel starts systemd (PID 1), which starts the required services and brings the server to its configured state.

**Boot Completed**

Linux server is ready to use.

## 9. Important Technical Points

There are three things from your lecture that you should remember:

### 1. BIOS vs UEFI

- BIOS is the traditional firmware method.
- Modern servers commonly use UEFI, which follows a different boot mechanism.
- UEFI generally loads a bootloader from the EFI System Partition instead of executing MBR boot code.

### 2. MBR

- MBR means Master Boot Record, not Master Boot Loader.
- Its boot code is only 446 bytes.
- It is not the entire GRUB bootloader.

### 3. Kernel and initramfs

- GRUB loads both into RAM.
- Kernel starts executing first, then uses the initramfs environment to locate and mount the actual root filesystem.

---

## 10. Quick Revision – Linux Boot Process

| Component | Main Function |
|---|---|
| BIOS | Performs POST and identifies a bootable device |
| MBR | Contains initial boot code and partition information |
| GRUB | Loads the selected kernel and initramfs |
| initramfs | Provides temporary filesystem, drivers and tools |
| Kernel | Initializes hardware and manages system resources |
| systemd | Starts services and initializes the system (PID 1) |

**Boot Sequence (Legacy BIOS/MBR):**

```text
Power ON
    |
    v
BIOS
    |
    v
POST
    |
    v
Bootable Device
    |
    v
MBR
    |
    v
GRUB
    |
    v
Kernel + initramfs
    |
    v
Actual Root Filesystem
    |
    v
systemd (PID 1)
    |
    v
System Services
    |
    v
Linux System Ready
```
