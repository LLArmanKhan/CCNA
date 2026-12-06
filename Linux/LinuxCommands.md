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

