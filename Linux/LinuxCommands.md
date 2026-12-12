## **Linux Commands – Quick Revision (Lecture 01)**

- [root@ip-172-31-2-113 ec2-user]$ --> non-root user 
- [root@ip-172-31-2-113 ec2-user]# --> root user

**1.** `cat > filename` 

- Creates a file.
- Write content inside it.
- Press `Ctrl + D` to save input and exit.

**2.** `cat filename`

- Displays (prints) the file content.

**3.** `cat >> filename`

- Appends new content at the end of an existing file.
- Press `Ctrl + D` to finish.

**4.** `cat file1 file2 file3 > file4`

- Combines data of file1, file2 and file3 into file4.
- Order: First file1, then file2, then file3.
- Existing content of file4 gets overwritten.

**5.** `touch filename`

- Creates a single empty file.
- If file exists, updates its timestamps.

**6.** `touch file1 file2 file3`

- Creates multiple empty files simultaneously.

**7.** `stat filename`

- Displays file details and three timestamps:
  - Access Time (atime)
  - Modify Time (mtime)
  - Change Time (ctime)

**8.** `touch -a filename`

- Updates Access Time.

**9.** `touch -m filename`

- Updates Modify Time.

**10.** `touch filename`

- Updates Access Time and Modify Time; Change Time is also updated by the filesystem.

**11.** `vi filename`

- Opens a file in Vi editor.
- Creates a new file buffer if the file doesn't exist.

  - **`i` (Insert Mode)**
    - Inserts new content.
    - Edits existing content.

  - **`Esc`**
    - Returns to Command Mode.

  - **`:w`**
    - Saves the file.

  - **`:q`**
    - Exits the editor.

  - **`:q!`**
    - Forcefully exits without saving changes.

  - **`:wq`**
    - Saves and exits.

  - **`:x`**
    - Saves (if modified) and exits.

  - **`:wq!`**
    - Forcefully saves and exits (if permissions allow).

---------------------------------------------------------------------------------------


# Linux Commands – Quick Revision (Lecture 02)

**1.** `mkdir directory1`

- Creates a single directory.

**2.** `mkdir directory1/directory2`

- Creates a directory inside another directory (parent directory must already exist).

**3.** `mkdir -p directory1/directory2`

- Creates parent and child directories together, even if the parent directory does not exist.

**4.** `ls`

- Displays non-hidden files and directories.

**5.** `ls -a`

- Displays all hidden and non-hidden files and directories (including `.` and `..`).

**6.** `ls -l`

- Displays non-hidden files and directories with detailed information.
- `d` – Directory.
- `-` – Regular file.

**7.** `ls -al`

- Displays all hidden and non-hidden files and directories with detailed information.

**8.** `cd directory1`

- Changes the current working directory to directory1.

**9.** `cd ..`

- Moves one directory level backward (to the parent directory).

**10.** `cd ../..`

- Moves two directory levels backward.

**11.** `pwd`

- Displays the absolute path of the current working directory.

**12. Linux Paths**

- `/` – Represents the root directory.
- `/home/ec2-user` – Absolute path starting from root.
- `/` between directory names acts as a separator.

**13. Creating Hidden Files**

- `touch .filename` – Creates a hidden file.
- `cat > .filename` – Creates a hidden file and adds content.
- `vi .filename` – Opens or creates a hidden file (created when saved).

**14. Creating Hidden Directories**

- `mkdir .directory1` – Creates a hidden directory.

**15.** `cp file1 file2`

- Copies content of file1 into file2.
- If file2 already exists, its previous content gets overwritten.

**16.** `mv filename destination`

- Moves a file or directory to another location.

**17.** `mv oldname newname`

- Renames a file or directory in the current location.

**18.** `rm -r directoryname`

- Deletes a directory, whether empty or non-empty.
- Automatically deletes all files and subdirectories inside it recursively.

**19.** `rm -rf directoryname`

- Forcefully deletes files and directories recursively without confirmation prompts.
- Use carefully because deleted data can be difficult to recover.

**20.** `rmdir directoryname`

- Deletes only empty directories.
- Cannot delete a directory containing files or subdirectories.

**21.** `rmdir -p directory1/directory2/directory3`

- Deletes multiple empty directories, starting from the last directory in the path.
- First deletes `directory3`.
- Then checks whether `directory2` is empty; if empty, deletes it.
- Finally checks whether `directory1` is empty; if empty, deletes it too.
- Stops if any parent directory is non-empty.

**22.** `history`

- Displays previously executed commands in chronological order from shell history.

## Important Difference – `rm -r` vs `rm -rf` vs `rmdir -p`

| Command | Function |
|---|---|
| `rm -r` | Deletes empty or non-empty directories and their contents. |
| `rm -rf` | Forcefully deletes directories and contents without confirmation prompts. |
| `rmdir -p` | Deletes specified directories and their parent directories only if they are empty. |

**Technical Note:** `rmdir -p` does not recursively delete files or subdirectories. It removes directories from the end of the given path, moving towards the parent, as long as each directory is empty.

-----------------------------------------------------------------------------------------

# **Linux Commands – Quick Revision (Lecture 03)**

## **1. `head` (Display Beginning of File)**

- Used to display the first 10 lines of a file by default.
- We can also specify how many starting lines we want to display.

## **2. `tail` (Display End of File)**

- Used to display the last 10 lines of a file by default.
- We can also specify how many ending lines we want to display.

## **3. `more` (View File Page by Page)**

- Used to display a file one screen/page at a time.
- Allows us to read large files without displaying the entire content at once.
- Press `Space` to move to the next page.
- Press `q` to quit.

## **4. `less` (View and Navigate File Content)**

- Used to view large files without loading the entire content onto the terminal at once.
- Allows us to move both forward and backward through the file.
- Supports searching within the file.
- Press `q` to quit.

**Important Difference:**

- `more` – Mainly used to move forward page by page.
- `less` – Allows both forward and backward navigation, along with searching.

## **5. `hostname` (Display Hostname)**

- Used to display the hostname of the Linux system.
- A hostname is a name assigned to a system/server to identify it on a network.
- In cloud environments like AWS EC2, each server has a hostname.

## **6. `ifconfig` (Interface Configuration)**

- Used to display network interface information of the Linux system.
- Provides details about the network interfaces available on the server.

**Major information displayed by `ifconfig`:**

- IP Address – IPv4 address assigned to the network interface.
- Netmask – Defines the network portion of the IP address.
- Broadcast Address – Address used for broadcasting within a subnet.
- MAC Address – Physical address of the network interface.
- MTU – Maximum Transmission Unit.
- RX Packets – Number of packets received.
- TX Packets – Number of packets transmitted.
- RX Errors / TX Errors – Network transmission or reception errors.
- Interface Status – Indicates whether the interface is active or inactive.

## **7. `hostname -i` (Display Host IP Address)**

- Used to resolve and display the IP address associated with the system's hostname.

**Important Note:**

- `hostname -i` may return a loopback or unexpected address depending on hostname resolution configuration.
- To display assigned IP addresses more reliably, use `hostname -I` (capital I).

## **8. `cat /etc/os-release` (Display OS Information)**

- Used to display information about the Linux operating system.
- The `/etc/os-release` file stores identification information about the installed operating system.

### **Using Wildcard (`*`) to Match Filenames**

- If we don't know the complete filename, we can use the wildcard (`*`) symbol.
- `*` means zero or more characters.
- The shell matches filenames based on the pattern before executing the command.

## **9. `yum` (Yellowdog Updater Modified)**

- `yum` is a package manager used in Linux distributions such as Amazon Linux 2, RHEL and CentOS.
- It is used to install, remove and update software packages.
- A package is a collection of files and metadata required to install software.

**Different Operations of yum:**

**A. Install a Package**

- `yum install package_name`
- Installs the specified software package.

**B. Remove a Package**

- `yum remove package_name`
- Removes the specified software package.

**C. Update a Package**

- `yum update package_name`
- Updates the specified package to an available newer version.

**D. Update All Packages**

- `yum update`
- Updates all installed packages for which updates are available.

### **Using `-y` Option with yum**

- `-y` automatically answers Yes to confirmation prompts.
- It avoids repeatedly asking for user confirmation during package operations.

**Examples:**

- `yum install -y package_name`
  - Installs the package and automatically confirms prompts.
- `yum remove -y package_name`
  - Removes the package without asking for confirmation.
- `yum update -y package_name`
  - Updates the package and automatically confirms prompts.

## **10. `service` (Manage Services)**

- Used to start, stop and check the status of services running on a Linux system.
- A service is a background process that provides a particular functionality.
- Installing a package does not necessarily mean its service is running.

**Different Operations:**

**A. Start a Service**

- `service service_name start`
- Starts the specified service.

**B. Stop a Service**

- `service service_name stop`
- Stops the specified service.

**C. Check Service Status**

- `service service_name status`
- Displays whether the service is running or stopped.

## **11. `chkconfig` (Configure Automatic Service Startup)**

- Used in traditional SysV-based Linux systems to configure whether a service starts automatically during system boot.
- Helps automate service startup whenever the server restarts.

**Examples:**

- `chkconfig service_name on`
  - Enables automatic startup of the service during the configured runlevels.
- `chkconfig service_name off`
  - Disables automatic startup of the service.

## **12. `yum list installed` (List Installed Packages)**

- Used to display the list of software packages installed on the Linux system.
- Displays package names, versions and repository-related information.

## **13. `which` (Locate Executable)**

- Used to check whether a particular package exists in the server or not.
- Used to find the location of an executable command.
- Searches for the executable in directories specified by the `PATH` environment variable.

## **14. `whoami` (Who Am I?)**

- Used to display the username of the currently effective user.
- Helps identify which user is currently executing commands.

## **15. `echo` (Display Message)**

- Used to display text or messages on the current terminal.
- Prints the specified message to standard output (usually the terminal).

## **16. `wall` (Write to All)**

- Stands for Write to All.
- Used to broadcast a message to users who are currently logged in to the Linux system.
- The message is displayed on their terminals if their terminals permit messages.

**Working:**

- Suppose a company has one Linux server and five employees.
- Employee 1, 2 and 3 are logged in.
- Employee 4 and 5 are not logged in.
- When the administrator executes `wall`, the message is broadcast to the logged-in users whose terminals allow messages.
- Users who are not logged in will not see the message.
- `wall` does not store messages for offline users.

## **17. `echo > filename` (Empty a File)**

- Used to remove all existing content from a file.
- The `>` redirection operator overwrites the file.
- If the file does not exist, it creates a new empty file.

## **18. `grep "content to search" location`**

- grep is used to search for a particular word or pattern inside a file.
- It displays the lines where the searched word is found.
- If the word appears multiple times, all matching lines are displayed.
- By default, grep does not highlight the word in every terminal. Use `--color=auto` to highlight matching text.

**Syntax:**

`grep "word" filename`

**Useful Options:**

- `grep -i "linux" file1` – Case-insensitive search (Linux, LINUX, linux).
- `grep -n "Linux" file1` – Displays matching lines along with line numbers.
- `grep -in "Linux" file1` – Case-insensitive search with line numbers.

## **19. `sort location`**

- sort is used to arrange the lines of a file in alphabetical order.
- By default, it sorts lines in ascending order.
- It displays the sorted output in the terminal; it does not modify the original file.

**Syntax:**

`sort filename`

**Useful Options:**

- `sort -r file1` – Sorts in reverse order.
- `sort -n file1` – Sorts numerically instead of alphabetically.
- `sort -u file1` – Sorts and removes duplicate lines from the output.

**To save sorted output into another file:**

`sort file1 > sorted_file`

**Important Note:** `sort file1` does not change the original file. To save the sorted content, use output redirection (`>`).

## **20. `tree`**

- Prints the hierarchical structure of the directories.

**Example:**

```text
.
├── dir1
│   ├── dir2
│   │   └── dir3
│   └── file1
├── file2
├── file3
└── file4

```

---

## **Quick Revision – Lecture 03**

| Command | Purpose |
|---|---|
| `head filename` | Displays first 10 lines |
| `tail filename` | Displays last 10 lines |
| `more filename` | Displays content page by page |
| `less filename` | Displays content with forward/backward navigation |
| `hostname` | Displays hostname |
| `ifconfig` | Displays network interface details |
| `hostname -i` | Resolves hostname to IP address |
| `hostname -I` | Displays assigned IP addresses |
| `cat /etc/os-release` | Displays OS information |
| `cat /etc/os-rel*` | Uses wildcard to match the filename |
| `yum install package_name` | Installs a package |
| `yum remove package_name` | Removes a package |
| `yum update package_name` | Updates a package |
| `yum install -y package_name` | Installs without confirmation prompts |
| `service name start` | Starts a service |
| `service name stop` | Stops a service |
| `service name status` | Checks service status |
| `chkconfig name on` | Enables automatic startup (legacy systems) |
| `chkconfig name off` | Disables automatic startup (legacy systems) |
| `yum list installed` | Lists installed packages |
| `which command` | Finds executable location in PATH |
| `whoami` | Displays current effective username |
| `echo message` | Prints a message on the terminal |
| `wall message` | Broadcasts a message to logged-in users |
| `echo > filename` | Empties a file or creates an empty file |

---


# Linux Commands – Lecture 04

## 1. `useradd username` – Create a New User

- `useradd` command is used to create a new user account in a Linux system.
- Normally, only the `root` user or a user with superuser privileges (`sudo`) can create users.
- On systems configured with the `USERGROUPS_ENAB` setting, a primary group with the same name as the user is also created automatically.
- Initially, that group contains the newly created user. Later, other users can also be added to that group.

## 2. `groupadd groupname` – Create a New Group

- `groupadd` command is used to create a new group in a Linux system.
- A group allows us to manage multiple users together and assign permissions collectively.
- For example, the root user has administrative privileges. If the root user wants to grant certain privileges or permissions to multiple users, instead of assigning them individually, the root user can:
  1. Create a group.
  2. Add the required users to that group.
  3. Assign the required permissions to that group.

- This makes it easier to manage permissions for multiple users collectively.

## 3. `gpasswd` – Add Users to a Group

- `gpasswd` command is used to manage group membership.
- We can use it to add a single user or set multiple group members.

**A. Add a Single User**

**Syntax:**

```bash
gpasswd -a username groupname
```

**B. Set Multiple Group Members**

**Syntax:**

```bash
gpasswd -M user1,user2 groupname
```

**Important Note:** `-M` replaces the existing supplementary member list of that group. It does not simply append users. Use `-a` when you want to add a user without replacing existing members.

## 4. `/etc/passwd` – User Information File

- `/etc/passwd` is a system file that stores basic information about user accounts.
- It contains information such as:
  - Username
  - User ID (UID)
  - Primary Group ID (GID)
  - Home directory
  - Default login shell
- It does not normally store actual user passwords. Password hashes are stored in `/etc/shadow`.

## 5. `/etc/group` – Group Information File

- `/etc/group` stores basic information about groups available on the Linux system.
- It contains:
  - Group name
  - Group password placeholder
  - Group ID (GID)
  - Supplementary group members

## 6. `ln -s filename softlinkname` – Create a Soft Link

- A soft link, also known as a symbolic link, works like a shortcut to an actual file or directory.
- It points to the path of the original file or directory.
- We can access the original data through the soft link without navigating to its actual location.

**Important Points:**

- A soft link has its own inode.
- If the original target is deleted or moved, the soft link may become a broken link.

## 7. `ln filename hardlinkname` – Create a Hard Link

- A hard link is another name for the same file data.
- When we create a hard link, no new copy of the file data is created.
- Both the original filename and the hard link refer to the same inode.
- Any changes made through one name are visible through the other name because both refer to the same underlying data.

**Example:**

Suppose we have:

- Original file: `file1`
- Hard link: `hardlink1`

Both names refer to the same file data.

If we delete `file1`, the data is not deleted as long as `hardlink1` still exists. We can continue accessing the data through `hardlink1`.

**Important Points:**

- A hard link shares the same inode as the original file.
- No separate copy of the file data is created.
- Changes made through either name are reflected through the other.
- Deleting one filename does not delete the data while another hard link still exists.
- Hard links generally cannot be created for directories.
- Hard links cannot cross filesystem boundaries.

### Soft Link vs Hard Link

| Feature | Soft Link | Hard Link |
|---|---|---|
| Meaning | Shortcut to a path | Another name for the same file |
| Inode | Different inode | Same inode |
| Directory support | Yes | Normally no |
| Cross-filesystem | Yes | No |
| Original deleted | Link becomes broken | Data remains if another hard link exists |

## 8. `tar` – Archive Multiple Files

- Suppose we have hundreds of files related to one project and want to send them together.
- Instead of sending every file separately, we can use the `tar` command.
- `tar` combines multiple files and directories into a single archive file.
- This makes it easier to transfer and store multiple files together.
- By default, `tar` creates an archive; it does not compress the data.

**A. Create a TAR Archive**

**Syntax:**

```bash
tar -cvf backup.tar directory_or_file
```

**Example:**

```bash
tar -cvf backup.tar mydirectory/
```

- Creates an archive named `backup.tar`.
- Adds all files and directories inside `mydirectory/`.

**Meaning of Options:**

- `c` – Create a new archive.
- `v` – Verbose; displays the files being processed.
- `f` – Specifies the archive filename.

**B. Extract a TAR Archive**

**Syntax:**

```bash
tar -xvf backup.tar
```

**Example:**

```bash
tar -xvf backup.tar
```

- Extracts the files and directories from `backup.tar` into the current directory.

**Meaning of Options:**

- `x` – Extract files from an archive.
- `v` – Verbose; displays the files being extracted.
- `f` – Specifies the archive filename.

## 9. `gzip` and `gunzip` – Compress and Decompress Files

**A. `gzip filename` – Compress a File**

- `gzip` is used to compress files and reduce their storage size.
- By default, it replaces the original file with a compressed `.gz` file.

**B. `gunzip filename` – Decompress a File**

- `gunzip` is used to decompress a `.gz` file and restore its original contents.

## 10. `wget url` – Download Files from the Internet

- `wget` is a command-line utility used to download files from the internet.
- It requires a URL pointing to the file we want to download.
- It downloads the file to our system but does not install software packages.
- Saves it in the current working directory by default.

## 11. `yum` vs `wget`

Both commands can be used to obtain files from the internet, but their purposes are different.

**A. `yum` – Package Manager**

- `yum` is a package manager used on systems such as Amazon Linux 2, RHEL, and CentOS.
- It can search configured repositories, download packages, install them, and resolve dependencies.
- Usually, if we know the package name, we can install it directly without manually finding its download URL.

**Syntax:**

```bash
yum install package_name
```

**Example:**

```bash
sudo yum install httpd
```

- Downloads the `httpd` package from a configured repository.
- Installs the package.
- Handles required dependencies.

**B. `wget` – Download Utility**

- `wget` downloads a file using its URL.
- It does not automatically install the downloaded package or configure it.

**Example:**

```bash
wget https://example.com/package.rpm
```

- Downloads the RPM file.
- You need a separate installation command if you want to install that package.

### Difference Between `yum` and `wget`

| Feature | `yum` | `wget` |
|---|---|---|
| Main purpose | Package management | File downloading |
| Requires | Package name (usually) | File URL |
| Downloads files | Yes | Yes |
| Installs packages | Yes | No |
| Dependency management | Yes | No |
| Repository support | Yes | No |

**Important Note:** `yum` is not limited to internet downloads. It uses configured repositories and may also use locally available package caches. Also, `wget` can download any accessible file, not just software packages.

---

## Quick Revision – Lecture 04

| Command | Purpose |
|---|---|
| `useradd` | Create a new user |
| `groupadd` | Create a new group |
| `gpasswd -a` | Add a user to a group |
| `gpasswd -M` | Set multiple group members |
| `/etc/passwd` | Stores basic user account information |
| `/etc/group` | Stores group information |
| `ln -s` | Create a soft link |
| `ln` | Create a hard link |
| `tar -cvf` | Create a TAR archive |
| `tar -xvf` | Extract a TAR archive |
| `gzip` | Compress a file |
| `gunzip` | Decompress a `.gz` file |
| `wget` | Download a file using its URL |
| `yum install` | Download and install a package |

---


# Linux Commands – Lecture 05: File Permissions

## 1. Understanding Linux Permissions

- In Linux, every file and directory has a permission structure consisting of 10 characters.
- These 10 characters specify the file type and the permissions assigned to different users.

**Example:**

```text
-rwxrwxrwx
```

The permission structure is divided into four parts:

![alt text](b0001_image.png)

### A. First Character – File Type

The first character specifies whether the object is a regular file, directory, or symbolic link.

| Character | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |

### B. Second Part – Owner Permissions

- The next three characters represent the permissions of the file owner.
- The owner is generally the user who created the file or directory, unless ownership is changed later.

### C. Third Part – Group Permissions

- The next three characters represent the permissions assigned to the group associated with that file or directory.
- All users belonging to that group can receive these permissions.

### D. Fourth Part – Others Permissions

- The last three characters represent the permissions assigned to all other users.
- These are users who are neither the owner nor members of the file's associated group.

## 2. Understanding R, W and X Permissions

Linux has three basic permission types:

| Permission | Value | Meaning |
|---|---|---|
| `r` – Read | 4 | Read file contents |
| `w` – Write | 2 | Modify file contents |
| `x` – Execute | 1 | Execute a file |

### For Regular Files:

- **Read (`r`):** User can read the contents of the file.
- **Write (`w`):** User can modify the contents of the file.
- **Execute (`x`):** User can execute the file, provided it is executable.

### For Directories:

- **Read (`r`):** User can list the directory contents.
- **Write (`w`):** User can create, delete, and rename entries inside the directory, subject to other permissions.
- **Execute (`x`):** User can access or traverse the directory.

**Important Note:** Directory permissions work differently from file permissions. For example, having write permission on a directory does not automatically mean you can modify the contents of every file inside it.

## 3. Understanding `ls -l` Output

When we execute `ls -l`, Linux displays detailed information about files and directories.

**Example:**

```bash
ls -l
```

**Output:**

```text
-rwxr-xr-- 2 arman developers 1024 Dec 07 10:30 file1
```

Let's understand each field:

| Field | Meaning |
|---|---|
| `-rwxr-xr--` | File type and permissions |
| `2` | Hard link count |
| `arman` | Owner name |
| `developers` | Group owner |
| `1024` | File size in bytes |
| `Dec 07` | Modification date |
| `10:30` | Modification time |
| `file1` | File name |

### Important: Understanding the Link Count

- The number immediately after the permission characters represents the hard link count, not the number of symbolic links.
- A regular file normally starts with a hard link count of 1.
- A newly created directory commonly starts with a link count of 2 because of its `.` and parent-directory entry relationship.
- The directory link count can increase as subdirectories are created.

## 4. Understanding Primary Group and Supplementary Groups

In Linux, a user can belong to multiple groups.

There are two types of group memberships:

### A. Primary Group

- Every user has a primary group.
- When a user is created, a primary group can also be created with the same name, depending on the system configuration.
- When a user creates a new file or directory, its group owner is normally the user's primary group, unless special directory settings such as SGID affect group inheritance.

**Example:**

Suppose we have a user named `arman`.

- Username: `arman`
- Primary Group: `arman`

If `arman` creates a file named `file1`, then:

- Owner: `arman`
- Group Owner: `arman`

### B. Supplementary Groups

- A user can also belong to additional groups apart from their primary group.
- These additional groups are called supplementary groups.
- We can create groups separately and add multiple users to them.

**Example:**

Suppose `arman` belongs to:

- Primary Group: `arman`
- Supplementary Group: `developers`
- Supplementary Group: `tech`

By default, if `arman` creates a file, its group owner will normally be `arman`, not `developers` or `tech`.

## 5. SGID (Set Group ID) on Directories

SGID is a special permission that can be enabled on a directory.

- When SGID is enabled on a directory, files created inside that directory inherit the directory's group ownership instead of the creating user's primary group.
- New subdirectories also inherit the parent directory's group ownership.
- On Linux, new subdirectories generally inherit the SGID permission as well.

### Example Scenario:

Suppose we have a user named `arman`.

His groups are:

- Primary Group: `arman`
- Supplementary Groups: `developers`
- Supplementary Groups: `tech`

Now, `arman` creates a directory named `ABC`.

**Initially:**

- Owner: `arman`
- Group: `arman`

Now suppose we change the group owner of `ABC` to `developers` and enable SGID on it.

```bash
sudo chgrp developers ABC
chmod g+s ABC
```

Now, whenever `arman` creates a file or subdirectory inside `ABC`:

**Group Owner: `developers`**

This happens because SGID is enabled on the `ABC` directory.

### Important Points:

- SGID is enabled on a particular directory, not automatically across the entire system.
- Files and subdirectories created inside that directory inherit its group ownership.
- This is useful when multiple users work together on a shared project directory.

## 6. `chmod` – Change File and Directory Permissions

- `chmod` stands for Change Mode.
- It is used to modify the permissions of files and directories.
- We can change permissions using two methods:

  1. Numeric method (Octal method).
  2. Symbolic method.

Before understanding these methods, remember the permission values:

| Permission | Numeric Value |
|---|---|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

We calculate the permission value by adding these numbers.

| Permission | Calculation | Value |
|---|---|---|
| `rwx` | 4 + 2 + 1 | 7 |
| `rw-` | 4 + 2 | 6 |
| `r-x` | 4 + 1 | 5 |
| `r--` | 4 | 4 |
| `-wx` | 2 + 1 | 3 |
| `-w-` | 2 | 2 |
| `--x` | 1 | 1 |
| `---` | 0 | 0 |

**Important:** We always calculate permissions in the order `rwx`, using values 4, 2, and 1.

### A. Numeric Method (Octal Method)

In this method, we represent owner, group, and others permissions using three numeric values.

**Syntax:**

```bash
chmod XYZ filename
```

- `X` represents owner permissions.
- `Y` represents group permissions.
- `Z` represents others permissions.

**Example Scenario:**

Suppose we have a file with these initial permissions:

```text
-rwxr--r--
```

Now we want to change its permissions:

- Owner: Read, Write and Execute (`rwx`)
- Group: Read and Write (`rw-`)
- Others: Read and Execute (`r-x`)

Let's calculate:

| User Category | Permissions | Calculation | Value |
|---|---|---|---|
| Owner | `rwx` | 4 + 2 + 1 | 7 |
| Group | `rw-` | 4 + 2 | 6 |
| Others | `r-x` | 4 + 1 | 5 |

Therefore, the command will be:

```bash
chmod 765 file1
```

**Result:**

```text
-rwxrw-r-x
```

This gives:

- Owner: Read, Write and Execute.
- Group: Read and Write.
- Others: Read and Execute.

### B. Symbolic Method

In this method, instead of calculating numeric values, we directly specify the permissions using letters.

**We use these symbols:**

| Symbol | Represents |
|---|---|
| `u` | User (Owner) |
| `g` | Group |
| `o` | Others |
| `a` | All (User, Group and Others) |

**We use these operators:**

| Operator | Meaning |
|---|---|
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permissions |

**Examples:**

**1. Give Owner Read, Write and Execute Permissions**

```bash
chmod u=rwx file1
```

- Gives the owner `rwx` permissions.

**2. Give Group Read and Write Permissions**

```bash
chmod g=rw file1
```

- Gives the group `rw-` permissions.

**3. Give Others Read and Execute Permissions**

```bash
chmod o=rx file1
```

- Gives others `r-x` permissions.

**4. Remove Write Permission from Group**

```bash
chmod g-w file1
```

- Removes the write permission from the group.
- Other existing permissions remain unchanged.

**5. Add Write Permission to Others**

```bash
chmod o+w file1
```

- Adds the write permission to others.
- Other existing permissions remain unchanged.

**Important Note:** The `=` operator replaces the existing permissions for the specified category, whereas `+` and `-` add or remove individual permissions.

### Both Methods Can Achieve the Same Result

**Numeric Method:**

```bash
chmod 765 file1
```

**Symbolic Method:**

```bash
chmod u=rwx,g=rw,o=rx file1
```

## 7. `chown` – Change File Owner

- `chown` stands for Change Owner.
- It is used to change the owner of a file or directory.
- Normally, root privileges or `sudo` are required to change ownership.

**Syntax:**

```bash
chown new_owner filename
```

**Example:**

```bash
sudo chown rahul file1
```

- Changes the owner of `file1` to `rahul`.

**To change the owner of a directory:**

```bash
sudo chown rahul directory1
```

**To change owner and group together:**

```bash
sudo chown rahul:developers file1
```

- Owner becomes `rahul`.
- Group owner becomes `developers`.

## 8. `chgrp` – Change Group Owner

- `chgrp` stands for Change Group.
- It is used to change the group ownership of a file or directory.
- Root can change group ownership freely; a regular user can generally change it only to a group they belong to.

**Syntax:**

```bash
chgrp new_group filename
```

**Example:**

```bash
sudo chgrp developers file1
```

- Changes the group owner of `file1` to `developers`.

**To change the group owner of a directory:**

```bash
sudo chgrp developers directory1
```

---

## Quick Revision – Lecture 05

| Command / Concept | Purpose |
|---|---|
| `ls -l` | Displays file permissions and detailed information |
| `r` | Read permission |
| `w` | Write permission |
| `x` | Execute permission |
| `chmod` | Change file or directory permissions |
| `chmod 765 file1` | Set owner `rwx`, group `rw`, others `rx` |
| `chmod u=rwx file1` | Set owner permissions |
| `chmod g-w file1` | Remove group write permission |
| `chmod o+w file1` | Add others write permission |
| `chown` | Change file owner |
| `chgrp` | Change group owner |
| `chmod g+s directory` | Enable SGID on a directory |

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

# **Linux File Archiving, Compression and Transfer Commands**

## **1.&#x20;**`tar`**&#x20;– Combine Multiple Files into a Single Archive**

- `tar` command is used to combine multiple files and directories into a single archive file.
- By default, `tar` only combines files; it does not compress them.
- However, `tar` can also compress files when used with additional options.
- For example:
  - `.tar` – Combines multiple files into a single archive without compression.
  - `.tar.gz` – Combines and compresses multiple files using gzip compression.

**Example:**

```
tar -cvf archive.tar file1.txt file2.txt
```

To create a compressed `.tar.gz` archive:

```
tar -czvf archive.tar.gz file1.txt file2.txt
```

## **2.&#x20;**`zip`**&#x20;– Combine and Compress Multiple Files**

- `zip` command is used to combine multiple files into a single ZIP archive and compress them.
- It helps reduce the overall file size, making data transfer easier and faster.
- Instead of sending multiple files individually, we can combine them into one ZIP file and send it.
- The receiver can extract or unzip the archive to access the original files.

**Example:**

```
zip archive.zip file1.txt file2.txt
```

To extract a ZIP file:

```
unzip archive.zip
```

### **Difference Between&#x20;**`tar`**&#x20;and&#x20;**`zip`

| Feature                 | tar               | zip    |
| ----------------------- | ----------------- | ------ |
| Combines multiple files | Yes               | Yes    |
| Compression by default  | No                | Yes    |
| Supports compression    | Yes, with options | Yes    |
| Common format           | `.tar`, `.tar.gz` | `.zip` |

## **3.&#x20;**`scp`**&#x20;– Secure Copy**

### **1. What is SCP?**

- `scp` stands for **Secure Copy Protocol**.
- It is used to securely transfer files and directories between two devices over a network.
- It uses SSH (Secure Shell) for secure communication.
- We can transfer files:
  1. From a local device to a remote Linux server.
  2. From a remote Linux server to a local device.
  3. Between two remote servers.

### **2. Copy Files from Local Device to Remote Server**

**Syntax:**

```
scp -i /path/to/private_key /path/to/local_file username@hostname_or_ip:/remote/destination/
```

- `scp` – Secure copy command.
- `-i` – Specifies the identity file (private key).
- `/path/to/private_key` – Location of the private key on the local device.
- `/path/to/local_file` – Location of the file that we want to transfer.
- `username` – Username of the remote server.
- `hostname_or_ip` – Hostname or IP address of the remote server.
- `/remote/destination/` – Destination location on the remote server.

**Example:**

```
scp -i ~/.ssh/mykey.pem notes.txt ubuntu@192.168.1.100:/home/ubuntu/
```

### **3. Copy Files from Remote Server to Local Device**

**Syntax:**

```
scp -i /path/to/private_key username@hostname_or_ip:/remote/file/path /local/destination/
```

- Here, the remote server's file path comes first.
- The local destination path comes second.

**Example:**

```
scp -i ~/.ssh/mykey.pem ubuntu@192.168.1.100:/home/ubuntu/notes.txt ~/Downloads/
```

- This command copies `notes.txt` from the remote server to the local device.
- The private key is stored on the local device and is used for SSH authentication.

## **4.&#x20;**`rsync`**&#x20;– Remote Synchronization**

### **1. What is rsync?**

- `rsync` is a command used to synchronize files and directories between different locations.
- It can be used to synchronize:
  1. Files and directories on the same machine.
  2. Two different Linux machines.
  3. A local device and a remote Linux server.
- It transfers only the differences between source and destination files when possible, reducing unnecessary data transfer.
- It can use SSH for secure synchronization between remote machines.

### **2. Syntax**

```
rsync -e "ssh -i /path/to/private_key" -avz /local/source/ username@hostname_or_ip:/remote/destination/
```

**Explanation:**

- `rsync` – Synchronization command.
- `-e` – Specifies the remote shell to use (SSH in this example).
- `ssh -i` – Uses SSH with a specified private key.
- `/path/to/private_key` – Location of the private key on the local device.
- `-a` – Archive mode; preserves important file attributes and copies directories recursively.
- `-v` – Verbose mode; displays detailed information about the transfer.
- `-z` – Compresses data during transfer.
- `/local/source/` – Local file or directory that we want to synchronize.
- `username@hostname_or_ip` – Remote server's username and hostname/IP.
- `/remote/destination/` – Destination location on the remote server.

**Example:**

```
rsync -e "ssh -i ~/.ssh/mykey.pem" -avz ./notes/ ubuntu@192.168.1.100:/home/ubuntu/notes/
```

- This command synchronizes the local `notes` directory with the remote server's `notes` directory.
- SSH provides secure communication using the specified private key.

### **3. Important Points**

- `rsync` can synchronize files locally as well as over a network.
- It is efficient because it avoids transferring unchanged data unnecessarily.
- The `-a` option preserves important file attributes.
- The `-z` option compresses data during transfer.
- A trailing `/` in the source directory path means copying the contents of that directory rather than the directory itself.

## **5. Quick Revision**

| Command | Purpose                                                 |
| ------- | ------------------------------------------------------- |
| `tar`   | Combines multiple files into a single archive.          |
| `zip`   | Combines and compresses multiple files.                 |
| `unzip` | Extracts ZIP archives.                                  |
| `scp`   | Securely copies files between local and remote devices. |
| `rsync` | Synchronizes files and directories efficiently.         |

**Important difference to remember:**

- `tar` → Archive files.
- `zip` → Archive + Compress files.
- `scp` → Securely transfer files.
- `rsync` → Synchronize files and directories.

---

# **Linux Networking Commands – Ping, Netstat and Ifconfig**

## **1.&#x20;**`ping`**&#x20;– Check Network Connectivity**

### **1. What is ping?**

- `ping` command is used to check network connectivity between two devices over a network.
- It helps us determine whether a remote server or device is reachable from our local machine.
- It works by sending ICMP Echo Request packets to the destination and waiting for ICMP Echo Reply packets.
- For example, if we want to check whether a website's server is reachable from our machine, we can use the `ping` command.
- If we receive replies, it indicates that the destination is responding to our connectivity requests.

### **2. Syntax**

```
ping hostname_or_ip
```

**Example:**

```
ping google.com
```

- This command sends ICMP Echo Request packets to Google's server and waits for replies.
- If replies are received, it indicates that the destination is reachable through the network.

### **3. Important Points**

- `ping` is commonly used for basic network troubleshooting.
- It helps identify connectivity issues between devices.
- It also displays the Round Trip Time (RTT), which indicates how long packets take to travel to the destination and back.
- A failed ping does not always mean the server is down. The destination may be configured to block ICMP requests.

## **2.&#x20;**`netstat`**&#x20;– Network Statistics**

### **1. What is netstat?**

- `netstat` stands for **Network Statistics**.
- It is a Linux networking command used to display information about network connections and network-related statistics.
- It helps us view:
  1. Active TCP connections.
  2. UDP connections.
  3. Listening sockets and ports.
  4. Routing tables.
  5. Network interface statistics.
- It is useful for monitoring network connections and troubleshooting network-related issues.

### **2. Important netstat Options**

| Option | Description                                                 |
| ------ | ----------------------------------------------------------- |
| `-a`   | Displays all connections and listening ports.               |
| `-t`   | Displays TCP connections.                                   |
| `-u`   | Displays UDP connections.                                   |
| `-n`   | Displays IP addresses and port numbers in numerical format. |
| `-l`   | Displays listening sockets.                                 |
| `-p`   | Displays PID and program name (where permitted).            |
| `-r`   | Displays the routing table.                                 |
| `-i`   | Displays network interface statistics.                      |

### **3. Examples**

```
netstat -a
```

Displays all connections and listening ports.

```
netstat -t
```

Displays TCP connections.

```
netstat -u
```

Displays UDP connections.

```
netstat -tuln
```

Displays listening TCP and UDP ports in numerical format.

```
netstat -r
```

Displays the routing table.

```
netstat -i
```

Displays network interface statistics.

**Important:** `netstat` is an older networking utility. On many modern Linux distributions, the `ss` command is preferred as its replacement.

## **3.&#x20;**`ifconfig`**&#x20;– Interface Configuration**

### **1. What is ifconfig?**

- `ifconfig` stands for **Interface Configuration**.
- It is a Linux networking command-line utility used to view and configure network interfaces.
- Basically, `ifconfig` helps us check the following information about network interfaces on our Linux machine:
  1. IP Address.
  2. MAC Address.
  3. Subnet Mask.
  4. Network Interface Status.
- It can also be used to configure network interfaces, such as enabling or disabling an interface and changing certain network settings.

### **2. Syntax**

```
ifconfig
```

\- Displays information about currently active network interfaces.

```
ifconfig -a
```

\- Displays information about all network interfaces, including inactive interfaces.

### **3. Important Points**

- `ifconfig` is part of the older `net-tools` package.
- Modern Linux distributions generally prefer the `ip` command for network interface configuration and management.

**Modern alternative:**

```
ip addr
```

Displays IP addresses and information about network interfaces.

```
ip link
```

Displays network interface information and status.

## **4. Quick Revision**

| Command    | Purpose                                                       |
| ---------- | ------------------------------------------------------------- |
| `ping`     | Checks connectivity between two devices.                      |
| `netstat`  | Displays network connections, listening ports and statistics. |
| `ifconfig` | Displays and configures network interfaces.                   |
| `ss`       | Modern alternative to `netstat` for socket information.       |
| `ip addr`  | Displays IP addresses and network interface information.      |

**Important differences to remember:**

- `ping` → Checks network reachability.
- `netstat` → Checks network connections and listening ports.
- `ifconfig` → Checks and configures network interfaces.

---

