
# Vim Editor – Important Commands and Shortcuts
(Linux Commands | Vim Editor)

## 1. Important Instructions
- All the commands discussed below are executed in **Normal Mode**.
- If you are in Insert Mode, press `Esc` to return to Normal Mode.
- Normal Mode is the default mode used for navigation and editing operations in Vim.

## 2. Navigating Through a File

### A. Go to the Top of the File
- Press `gg` to move the cursor to the first line of the file.

### B. Go to the Bottom of the File
- Press `Shift + G` (`G`) to move the cursor to the last line of the file.

## 3. Searching for a Word

### A. Forward Search (Top to Bottom)
- Use `/word` to search for a particular word.
- Vim searches forward from the current cursor position.

**Example:**
```vim
/hello
```

### B. Backward Search (Bottom to Top)
- Use `?word` to search backward from the current cursor position.

**Example:**
```vim
?hello
```

## 4. Find and Replace

### Syntax
```vim
:%s/oldword/newword/g
```

- `%` – Performs the operation throughout the entire file.
- `s` – Substitution command.
- `oldword` – Word that needs to be replaced.
- `newword` – New word that replaces the old word.
- `g` – Replaces all occurrences in each line.

**Important Difference:**

1. With `g`:
   - All occurrences of the old word in every line will be replaced.

2. Without `g`:
   - Only the first occurrence in each line will be replaced.

**Example:**
```vim
:%s/hello/hi/g
```

## 5. Undo and Redo

### A. Undo
- Press `u` to undo the previous operation.

### B. Redo
- Press `Ctrl + R` to redo an operation that was previously undone.

## 6. Insert a New Line

### A. Open a New Line Below the Current Line
- Press `o` to create a new line below the current line.
- Vim automatically switches to Insert Mode.

### B. Open a New Line Above the Current Line
- Press `O` (Shift + O) to create a new line above the current line.
- Vim automatically switches to Insert Mode.

## 7. Replace a Single Character

- Move the cursor to the character you want to replace.
- Press `r`.
- Enter the new character.

**Example:**
- Suppose the existing character is `a`.
- Move the cursor to `a`.
- Press `r` followed by `b`.
- The character `a` will be replaced with `b`.

## 8. Delete a Line

### A. Delete a Single Line
- Move the cursor to the line you want to delete.
- Press `dd`.

### B. Delete Multiple Lines
- Use the following syntax:

```vim
10dd
```

- Deletes 10 lines starting from the current line, including the current line.

**Example:**
- Move the cursor to the line from where you want to start deleting.
- Press `10dd`.
- The current line and the next 9 lines will be deleted.

## 9. Cut and Paste

### A. Cut a Line
- Move the cursor to the line you want to cut.
- Press `dd`.
- The entire line will be deleted and stored in Vim's register.

### B. Paste a Line
- Move the cursor to the location where you want to paste the line.
- Press `p`.
- The deleted line will be pasted below the current line.

**Important:**
- `dd` – Cuts a complete line.
- `p` – Pastes the content below the cursor (for line-wise content).

## 10. Copy and Paste (Yank and Put)

### A. Copy Text
- Select the text you want to copy.
- Press `y` to copy (yank) the selected text.

### B. Paste Text
- Move the cursor to the desired location.
- Press `p` to paste the copied text.

**Important:**
- `y` – Copies the selected text.
- `p` – Pastes the copied text.

## 11. Select an Entire Line

### A. Select the Current Line
- Press `Shift + V` (`V`) to select the entire current line.
- This activates Visual Line Mode.

### B. Select Multiple Lines
- Press `V` to select the current line.
- Use the Down Arrow to extend the selection to the lines below.
- Press `y` to copy the selected lines.

## 12. Display Line Numbers

### Command
```vim
:set nu
```

- Displays line numbers for every line in the file.
- These line numbers are temporary.
- Once you exit Vim, the numbering setting will not persist unless it is configured in the Vim configuration file.

### Hide Line Numbers
```vim
:set nonu
```

- Removes the displayed line numbers.

---

## 13. Quick Revision – Vim Commands

| Command | Function |
|---|---|
| `Esc` | Switch to Normal Mode |
| `gg` | Go to the top of the file |
| `G` | Go to the bottom of the file |
| `/word` | Search forward |
| `?word` | Search backward |
| `:%s/old/new/g` | Replace all occurrences in the file |
| `u` | Undo |
| `Ctrl + R` | Redo |
| `o` | Open a new line below |
| `O` | Open a new line above |
| `r` | Replace a single character |
| `dd` | Delete (cut) a line |
| `10dd` | Delete 10 lines |
| `yy` | Copy (yank) a line |
| `p` | Paste below |
| `V` | Select an entire line |
| `y` | Copy selected text |
| `:set nu` | Display line numbers |
| `:set nonu` | Hide line numbers |

---


# Linux Piping (|) – Complete Notes
(Linux Commands | Input and Output Handling)

## 1. What is Piping?

Piping is used to send the output of one command as the input of another command.

**Syntax:**
```bash
command1 | command2
```

- `command1` executes first.
- Whatever output is generated by `command1` becomes the input of `command2`.
- This allows us to combine multiple commands and perform operations step by step.

### Example:
```bash
ps -ef | grep dbus
```

**Explanation:**
- `ps -ef` displays all running processes on the system.
- `grep dbus` searches for lines containing the word `dbus`.
- `|` sends the output of `ps -ef` as input to `grep dbus`.
- As a result, we can see the processes matching `dbus`.

## 2. What is Output Redirection (>)?

The greater than sign (`>`) is used to redirect the output of a command into a file.

**Syntax:**
```bash
command1 > file1
```

- `command1` executes.
- Whatever output is generated by the command is redirected into `file1`.
- If the file does not exist, it will be created.
- If the file already exists, its previous content will be overwritten.

### Example:
```bash
ls -l > output.txt
```

**Explanation:**
- `ls -l` displays the contents of the current directory in long-listing format.
- `>` redirects this output into `output.txt`.
- Instead of displaying the output on the terminal, it is stored in the file.

**Important Points:**
- `>` is used for redirecting output to files, not directories.
- It overwrites the existing content of a file.
- `>>` is used to append new data to an existing file without deleting its previous content.

## 3. Fundamental Difference Between Piping (|) and Redirection (>)

| Piping (`|`) | Redirection (`>`) |
|---|---|
| Sends output of one command as input to another command. | Sends command output into a file. |
| Mainly connects commands. | Redirects output to a file. |
| Multiple pipes can be chained. | Output is redirected to the specified file. |
| Example: `cmd1 \| cmd2` | Example: `cmd1 > file.txt` |

## 4. Practical Examples of Piping

### A. Display Processes of a Particular Process Name

```bash
ps -ef | grep dbus
```

**Explanation:**
- `ps -ef` displays all running processes.
- `grep dbus` filters the output and displays matching lines.
- `|` passes the output of the first command to the second command.

### B. Count Files and Directories in a Folder

```bash
ls -l | wc -l
```

**Explanation:**
- `ls -l` displays the contents of a directory in long-listing format.
- Each listed entry generally occupies one line.
- `wc -l` counts the number of lines.
- `|` passes the output of `ls -l` to `wc -l`.

### C. Sort Data from Multiple Files and Store It in a New File

```bash
cat file1 file2 file3 | sort > newfile
```

**Explanation:**
- `cat file1 file2 file3` combines and displays the contents of all three files.
- `|` passes the combined output to the `sort` command.
- `sort` sorts the data.
- `>` redirects the sorted output into `newfile`.
- If `newfile` already exists, its previous content will be overwritten.

## 5. Sorting and Removing Duplicate Entries (sort and uniq)


### C. Print Unique Names in Alphabetical Order

**Command:**
```bash
cat names.txt | sort | uniq
```

**Explanation:**

1. `cat names.txt` – Reads and displays all names from the file.
2. `sort` – Arranges all names in alphabetical order.
3. `uniq` – Removes consecutive duplicate names.
4. `|` – Passes the output of one command as input to the next command.

**Why do we use sort before uniq?**

- `uniq` only removes consecutive duplicate lines.
- `sort` brings identical names together.
- After sorting, all duplicate names become consecutive.
- Therefore, `uniq` can remove all duplicate entries.

**Example:**

Input:
```text
Rahul
Arman
Zaid
Rahul
Arman
Karan
Zaid
```

Command:
```bash
cat names.txt | sort | uniq
```

Output:
```text
Arman
Karan
Rahul
Zaid
```

**Alternative Short Command:**
```bash
sort -u names.txt
```

- `-u` stands for unique.
- It sorts the data and removes duplicate lines in one command.

## 6. Display Specific Lines Using head and tail

### C. Print Lines X to Y in a file


**Command:**
```bash
cat sortedfile | head -n 10 | tail -n 5
```

**Explanation:**

1. `cat sortedfile` – Reads and displays the complete file.
2. `head -n 10` – Takes the first 10 lines from the output.
3. `tail -n 5` – Takes the last 5 lines from those 10 lines.
4. As a result, lines 6 to 10 are displayed.


**Example:**

To display lines 5 to 15:
```bash
cat filename | head -n 15 | tail -n 11
```

**Alternative Command:**
```bash
sed -n '5,15p' filename
```

- Displays lines 5 to 15 directly without using multiple pipes.


## 8. Final Quick Revision

1. **Piping (`|`)** – Used to pass the output of one command as input to another command.
2. **Redirection (`>`)** – Used to redirect command output into a file.
3. **Multiple Pipes** – Multiple commands can be connected using multiple pipes.

---


# Linux Wildcards and Pattern Matching – Complete Notes

## 1. Asterisk (*) Wildcard

- Asterisk (`*`) represents zero or more characters.
- It means that anything can be present at that position, including no character at all.

### Example 1: Find All .txt Files

```bash
ls *.txt
```

**Explanation:**
- `*` means the filename can contain anything.
- `.txt` specifies that the file must have the `.txt` extension.
- It displays all files ending with `.txt`, regardless of their filenames.

### Example 2: Find Files Containing a Numerical Value

```bash
ls *[0-9]*
```

**Explanation:**
- `[0-9]` matches any single digit from 0 to 9.
- The first `*` allows anything before the digit.
- The second `*` allows anything after the digit.
- It displays filenames containing at least one numerical digit.

**Important:**
- A filename starting with a number will also match.
- A filename ending with a number will also match.
- A filename containing numbers anywhere in between will also match.

### Example 3: Find Files Containing an Alphabetical Character

```bash
ls *[a-z]*
```

**Explanation:**
- `[a-z]` matches any lowercase alphabetical character.
- `*` allows any number of characters before and after it.
- It displays filenames containing at least one lowercase alphabetic character.

**Important:**
- `[a-z]` is case-sensitive and matches lowercase letters.
- `[A-Z]` matches uppercase letters.

### Example 4: Find Files Containing an Underscore (_)

```bash
ls *_*
```

**Explanation:**
- The first `*` allows anything before the underscore.
- `_` specifies that the filename must contain an underscore.
- The second `*` allows anything after the underscore.
- It displays all filenames containing at least one underscore.

## 3. Question Mark (?) Wildcard

- Question mark (`?`) is used to match exactly one character.

### Example 1: Find Files with a Specific Ending

```bash
ls ?123
```

**Explanation:**
- `?` represents exactly one character.
- `123` represents the last three characters.
- It displays filenames containing exactly four characters, where the last three characters are `123`.

**Example:**

Matching filenames:
```text
A123
B123
X123
```

Non-matching filenames:
```text
123
AB123
A1234
```

### Example 2: Find Files with a Specific Starting Name and Length

```bash
ls test??
```

**Explanation:**
- `test` specifies the first four characters.
- `??` represents exactly two additional characters.
- It displays filenames that start with `test` and contain exactly six characters.

**Example:**

Matching filenames:
```text
test01
testAB
test12
```

Non-matching filenames:
```text
test
test123
testing
```

## 4. Curly Braces ({}) – Brace Expansion

- They help us generate multiple filenames or strings using a single command.
- We can specify multiple options or a numerical range.

### Example 1: Generate File Names from 1 to 100

```bash
ls file{1..100}
```

**Explanation:**
- `{1..100}` generates a sequence from 1 to 100.
- It expands into:
  - `file1`
  - `file2`
  - `file3`
  - ...
  - `file100`
- `ls` attempts to list all the generated filenames.

### Example 2: Generate Specific File Names

```bash
ls file{1,2,3}
```

**Explanation:**
- It expands into:
  - `file1`
  - `file2`
  - `file3`
- It allows us to specify multiple options in a single command.

**Important:**
- Brace expansion generates possible strings or filenames.
- It does not check whether those files actually exist.
- `ls` displays the files that exist and reports errors for missing ones.

## 5. Square Brackets ([]) – Character Matching

- Square brackets `[]` are used to match one character from a specified set or range of characters.
- They are useful when we want to match multiple possible characters at a particular position.

### Example 1: Find Files Starting with A, B, or C

```bash
ls [abc]*
```

**Explanation:**
- `[abc]` means the first character must be either `a`, `b`, or `c`.
- `*` means anything can come after that character.
- It displays all files starting with `a`, `b`, or `c`.

**Example:**

Matching filenames:
```text
apple.txt
book.txt
car.pdf
```

Non-matching filenames:
```text
dog.txt
hello.txt
```

### Example 2: Match Any Numerical Digit

```bash
ls *[0-9]*
```

**Explanation:**
- `[0-9]` matches any one digit from 0 to 9.
- `*` allows any number of characters before and after the digit.
- It displays filenames containing at least one numerical digit.

### Example 3: Match Any Lowercase Alphabetical Character

```bash
ls *[a-z]*
```

**Explanation:**
- `[a-z]` matches any lowercase alphabetic character.
- It displays filenames containing at least one lowercase letter.

**Important:**
- `[a-z]` matches lowercase characters.
- `[A-Z]` matches uppercase characters.
- `[0-9]` matches numerical digits.

## 6. Excluding Files Using grep -v

Sometimes we want to display all filenames except those containing a particular character or word.

For this, we can use `grep -v`.

### Example: Exclude Files Containing the Character A

```bash
ls | grep -v "A"
```

**Explanation:**
- `ls` displays the filenames.
- `|` passes the output to `grep`.
- `grep -v` displays lines that do not match the given pattern.
- `"A"` specifies the character we want to exclude.
- As a result, filenames containing uppercase `A` are excluded.

**Important:**
- `-v` stands for invert match.
- It displays non-matching lines.
- `grep` is case-sensitive by default.
- To exclude both uppercase and lowercase A, use:

```bash
ls | grep -vi "a"
```

## 7. grep – Pattern Matching Using Regular Expressions

### A. Caret (^) – Match the Beginning of a Line

- Caret (`^`) is used to match a pattern at the beginning of a line.
- It checks whether a line starts with the specified character or word.

**Example:**

```bash
grep "^R" file
```

**Explanation:**
- `^` specifies the beginning of a line.
- `R` specifies the character that must appear at the beginning.
- It displays all lines starting with uppercase `R`.

### B. Dollar ($) – Match the End of a Line

- Dollar sign (`$`) is used to match a pattern at the end of a line.
- It checks whether a line ends with the specified character or word.

**Example:**

```bash
grep "\.com$" file
```

**Explanation:**
- `\.` matches a literal dot.
- `com` specifies the required ending.
- `$` specifies the end of a line.
- It displays all lines ending with `.com`.

**Important:**
- In regular expressions, `.` normally represents any single character.
- Therefore, `\.` is used when we specifically want to match an actual dot.

### C. Exclude Lines Starting with R

```bash
grep -v "^R" file
```

**Explanation:**
- `^R` matches lines starting with uppercase `R`.
- `-v` inverts the match.
- Therefore, it displays all lines that do not start with uppercase `R`.

## 9. Quick Revision – Wildcards and grep

| Symbol / Command | Purpose |
|---|---|
| `*` | Matches zero or more characters |
| `?` | Matches exactly one character |
| `{1..100}` | Generates a numerical sequence |
| `{a,b,c}` | Generates multiple specified options |
| `[abc]` | Matches a, b, or c |
| `[a-z]` | Matches a lowercase letter |
| `[A-Z]` | Matches an uppercase letter |
| `[0-9]` | Matches a numerical digit |
| `*_*` | Matches filenames containing an underscore |
| `grep -v` | Displays non-matching lines |
| `^` | Matches the beginning of a line |
| `$` | Matches the end of a line |
| `\.` | Matches a literal dot |

---


# Linux Standard Input, Standard Output and Standard Error
(Linux Commands | Input and Output Streams | File Descriptors)

## 1. Introduction

In Linux, every process generally works with three standard data streams:

1. Standard Input (stdin)
2. Standard Output (stdout)
3. Standard Error (stderr)

These three standard streams are used to manage how data enters a process and how its output or errors are displayed.

Each standard stream has a unique File Descriptor (FD) value.

| Standard Stream | File Descriptor | Purpose |
|---|---:|---|
| Standard Input (stdin) | 0 | Takes input for a process |
| Standard Output (stdout) | 1 | Displays normal output |
| Standard Error (stderr) | 2 | Displays error messages |

## 2. Understanding the Three Standard Streams

### A. Standard Input (stdin)

- Standard Input is used to provide data to a process.
- Its File Descriptor value is `0`.
- By default, the keyboard is used as the standard input.
- Whatever data we enter through the keyboard can be received by the executing process.

**Example:**

```bash
cat
```

- When we execute `cat` without specifying a filename, it reads input from the keyboard.
- Whatever we type is displayed back on the terminal.
- Press `Ctrl + D` to indicate the end of input.

**Important:**
- Standard Input does not always have to come from the keyboard.
- It can also receive input from files or other commands using input redirection and piping.

### B. Standard Output (stdout)

- Standard Output is used to display the normal output generated by a process.
- Its File Descriptor value is `1`.
- By default, standard output is displayed on the terminal.

**Example:**

```bash
ls
```

- `ls` displays the files and directories present in the current directory.
- This normal output is sent through standard output (stdout).
- By default, it appears on the terminal.

### C. Standard Error (stderr)

- Standard Error is used to display error messages generated by a process.
- Its File Descriptor value is `2`.
- By default, error messages are also displayed on the terminal.

**Example:**

```bash
cd /root
```

- Suppose we are logged in as a normal user.
- If we do not have permission to access `/root`, the command will generate a permission error.
- This error message is sent through standard error (stderr).
- The error is displayed on the terminal.

**Important:**
- Standard Output and Standard Error are two separate streams.
- Both are displayed on the terminal by default.
- However, they can be redirected independently.

## 3. Understanding File Descriptors Through a Diagram

The three standard streams work as follows:

1. **stdin (0):**
   - Takes input from the keyboard by default.
   - Sends that input to the process.

2. **stdout (1):**
   - Receives normal output from the process.
   - Sends it to the terminal by default.

3. **stderr (2):**
   - Receives error messages from the process.
   - Sends them to the terminal by default.

**File Descriptor Values:**

```text
0 = Standard Input
1 = Standard Output
2 = Standard Error
```

## 4. Redirecting Standard Output (stdout)

We can redirect standard output into a file instead of displaying it on the terminal.

There are two commonly used operators:

### A. Greater Than (>) – Overwrite

- `>` is used to redirect standard output into a file.
- If the file does not exist, it will be created.
- If the file already exists, its previous content will be overwritten.

**Example:**

```bash
ls > file.txt
```

**Explanation:**

- `ls` generates the list of files and directories.
- `>` redirects the standard output of `ls` into `file.txt`.
- Instead of displaying the output on the terminal, it is stored in the file.
- If `file.txt` already contains data, that data will be overwritten.

### B. Double Greater Than (>>) – Append

- `>>` is used to append standard output into an existing file.
- It does not remove the previous content of the file.
- New data is added at the end of the file.
- If the file does not exist, it will be created.

**Example:**

```bash
ls >> file.txt
```

**Explanation:**

- `ls` generates the output.
- `>>` redirects the output into `file.txt`.
- Existing content remains unchanged.
- New output is added at the end of the file.

## 5. Why Does > Not Redirect Error Messages?

This is a very important concept.

By default, the greater than sign (`>`) redirects only Standard Output (stdout), not Standard Error (stderr).

### Example:

```bash
cd /root > error.txt
```

**Explanation:**

- Suppose we are logged in as a normal user.
- We execute `cd /root`.
- If we do not have permission to access `/root`, the command generates an error.
- We use `>` to redirect the output into `error.txt`.
- However, `>` redirects only standard output (FD 1).
- The error message belongs to standard error (FD 2).
- Therefore, the error message will still appear on the terminal.
- `error.txt` will remain empty if no standard output is generated.

**Important:**

```text
>  = Redirects Standard Output (FD 1)
```

It does not redirect Standard Error (FD 2) by default.

## 6. Redirecting Standard Error (stderr)

If we want to redirect error messages into a file, we use `2>`.

### Syntax:

```bash
command 2> file.txt
```

- `2` represents the File Descriptor of Standard Error.
- `>` redirects the output.
- Therefore, `2>` redirects Standard Error into the specified file.

### Example:

```bash
cd /root 2> error.txt
```

**Explanation:**

- `cd /root` attempts to access the `/root` directory.
- If permission is denied, an error message is generated.
- `2>` redirects that error message into `error.txt`.
- The error message will be stored in the file instead of being displayed on the terminal.

**Important:**

```text
2> = Redirects Standard Error (FD 2)
```

## 7. Redirecting Both Standard Output and Standard Error

Sometimes we want to redirect both normal output and error messages into the same file.

For this, we can use `&>` in Bash.

### Syntax:

```bash
command &> file.txt
```

### Example:

```bash
cd /root &> file.txt
```

**Explanation:**

- `cd /root` attempts to access the `/root` directory.
- `&>` redirects both Standard Output (FD 1) and Standard Error (FD 2) into `file.txt`.
- Both normal output and error messages will be stored in the same file.
- If the file already exists, its previous content will be overwritten.

**Important:**

```text
&> = Redirects Both stdout (FD 1) and stderr (FD 2)
```

### Append Both Output and Error

If we want to append both standard output and standard error instead of overwriting the file, we can use:

```bash
command &>> file.txt
```

- `&>>` appends both standard output and standard error to the file.

## 8. Quick Revision – Redirection Operators

| Operator | Purpose |
|---|---|
| `>` | Redirect Standard Output (overwrite) |
| `>>` | Redirect Standard Output (append) |
| `2>` | Redirect Standard Error (overwrite) |
| `2>>` | Redirect Standard Error (append) |
| `&>` | Redirect both stdout and stderr (overwrite) |
| `&>>` | Redirect both stdout and stderr (append) |

## 9. Final Quick Revision

### Remember These File Descriptor Values

```text
0 = stdin  (Standard Input)
1 = stdout (Standard Output)
2 = stderr (Standard Error)
```

### Remember These Redirection Operators

```text
>    = Output Overwrite
>>   = Output Append
2>   = Error Overwrite
2>>  = Error Append
&>   = Output + Error Overwrite
&>>  = Output + Error Append
```
---


# Linux Environment Variables – Complete Notes
(Linux Commands | Shell Variables | Environment Configuration)

## 1. What are Environment Variables?

- Linux operates in an environment where different programs, scripts, and processes execute.
- These programs sometimes require specific values or configurations to execute properly.
- Environment Variables are used to store these values so that programs and processes can access them when required.
- For example, if a script requires a particular path, username, or configuration value, we can store that information in an environment variable.

**Basic Format:**

```bash
VARIABLE_NAME=value
```

**Example:**

```bash
NAME=Arman
```

- `NAME` is the variable name.
- `Arman` is the value stored inside the variable.

**Important:**
- Variable names are case-sensitive in Linux.
- By convention, environment variable names are commonly written in uppercase.
- There are two important concepts: Shell Variables and Environment Variables.

## 2. Types of Variables in Linux

Variables can be understood based on their scope and availability.

### A. Shell Variable (Local to Current Shell)

- A shell variable is created using a simple variable assignment.
- It is available only in the current shell session.
- It is not automatically passed to child processes as an environment variable.
- When the terminal session is closed, the variable is lost.

**Example:**

```bash
NAME=Arman
```

**Explanation:**
- This creates a shell variable named `NAME`.
- Its value is `Arman`.
- It can be accessed within the current shell.
- It is not automatically available as an environment variable to child processes.

### B. Environment Variable (Exported Variable)

- An environment variable is a variable that is exported into the environment of the shell.
- It can be accessed by child processes and programs launched from that shell.
- We use the `export` command to convert a shell variable into an environment variable.

**Syntax:**

```bash
export VARIABLE_NAME=value
```

**Example:**

```bash
export NAME=Arman
```

**Explanation:**
- `export` marks the variable for inclusion in the environment of subsequently executed child processes.
- The variable is available to programs and scripts launched from the current shell.
- However, it is still temporary unless we save it in a startup configuration file.

**Important Difference:**

| Shell Variable | Environment Variable |
|---|---|
| Created using `VAR=value` | Created using `export VAR=value` |
| Available in the current shell | Available in the current shell and inherited by child processes |
| Not automatically passed to child processes | Passed to child processes |
| Temporary by default | Temporary by default |

## 3. Checking Environment Variables

We have different commands to view environment variables.

### A. printenv

- `printenv` is used to display environment variables.
- If we execute it without any argument, it displays all environment variables.

**Example:**

```bash
printenv
```

- Displays all available environment variables.

### B. env

- `env` is also used to display the current environment variables.

**Example:**

```bash
env
```

- Displays the environment variables available in the current environment.

### C. Display a Particular Environment Variable

**Syntax:**

```bash
printenv VARIABLE_NAME
```

**Example:**

```bash
printenv HOME
```

- Displays the value of the `HOME` environment variable.

### D. Using echo Command

We can also display the value of a particular variable using the `echo` command.

**Syntax:**

```bash
echo $VARIABLE_NAME
```

**Example:**

```bash
echo $HOME
```

**Explanation:**
- `echo` is used to display text or variable values.
- `$` indicates that we want to access the value stored inside a variable.
- `HOME` is the environment variable name.
- The command displays the value stored in `HOME`.

**Important:**
- `$` is used to reference a variable's value.
- We can use `echo` with both shell variables and environment variables.

## 4. Creating and Deleting Environment Variables

### A. Create a Shell Variable

```bash
NAME=Arman
```

- Creates a shell variable.
- It is available only in the current shell.
- It is not automatically inherited by child processes.

### B. Create an Environment Variable

```bash
export NAME=Arman
```

- Creates an environment variable.
- It is available to child processes.
- It remains available within the current shell session.

### C. Delete a Variable

We use the `unset` command to delete a variable.

**Syntax:**

```bash
unset VARIABLE_NAME
```

**Example:**

```bash
unset NAME
```

- Deletes the variable named `NAME` from the current shell.
- If it was an exported variable, it is also removed from the current shell's environment.
- It does not automatically remove a variable definition saved in a startup configuration file.

## 5. Making Environment Variables Permanent (User Level)

By default, variables created using `export` are temporary.

For example:

```bash
export NAME=Arman
```

- This variable will remain available in the current shell session.
- Once the terminal session is closed, the variable will not automatically exist in a new session.

If we want an environment variable to be available automatically whenever a particular user starts a new Bash login session, we can save it in that user's startup configuration file.

### A. .bash_profile

- `.bash_profile` is a hidden configuration file present in a user's home directory.
- It is commonly used to configure user-specific environment variables and startup settings for Bash login shells.
- We can define permanent environment variables inside this file using the `export` command.

**File Location:**

```bash
~/.bash_profile
```

- `~` represents the current user's home directory.
- `.bash_profile` is a hidden file, not a folder.

### B. Add an Environment Variable

Open the file:

```bash
nano ~/.bash_profile
```

Add the following line:

```bash
export NAME=Arman
```

Save the file.

**Explanation:**
- We have added an environment variable named `NAME`.
- Whenever the user's Bash login shell reads this file, the variable will be exported.
- It will be available automatically in new applicable login sessions.

### C. Activate the Changes Immediately

After modifying `.bash_profile`, the changes may not be available in the current terminal session automatically.

We have two options:

**Option 1: Close and Reopen the Terminal**

- Close the current terminal session.
- Open a new login shell.
- Bash reads the applicable startup configuration file.
- The environment variable becomes available.

**Option 2: Use the source Command**

```bash
source ~/.bash_profile
```

- `source` executes the configuration file in the current shell.
- The newly added environment variables become available immediately.

**Important:**
- `.bash_profile` is commonly used for Bash login shells.
- Interactive non-login Bash shells generally read `.bashrc`.
- Some distributions configure `.bash_profile` to load `.bashrc`.

## 6. Creating Global Environment Variables (System-Wide)

Sometimes we want an environment variable to be available to all users on a Linux system.

For this, we can configure system-wide startup files.

### A. /etc/profile

- `/etc/profile` is a system-wide shell configuration file.
- It is generally executed for Bash login shells.
- It can be used to configure environment variables for multiple users.
- We can define exported variables inside this file.

**File Location:**

```bash
/etc/profile
```

### B. Add a Global Environment Variable

Open the file using administrative privileges:

```bash
sudo nano /etc/profile
```

Add the following line:

```bash
export COMPANY=Linux
```

**Explanation:**
- `COMPANY` is the environment variable name.
- `Linux` is the value stored inside it.
- `export` makes it available to child processes.
- Since `/etc/profile` is a system-wide configuration file, the setting can apply to users whose login shells read this file.

### C. Activate the Changes

To apply the changes in the current shell:

```bash
source /etc/profile
```

Alternatively:
- Log out of the current session.
- Log in again.
- The system-wide profile configuration will be loaded by the applicable login shell.

**Important:**
- Modifying `/etc/profile` generally requires administrative privileges.
- It is a system-wide configuration file.
- Its settings are applied through the applicable shell startup process, not automatically to every already-running process.

## 7. Difference Between Temporary, User-Level and Global Configuration

| Type | Location / Method | Scope | Persistence |
|---|---|---|---|
| Shell Variable | `VAR=value` | Current shell | Temporary |
| Exported Variable | `export VAR=value` | Current shell and child processes | Temporary |
| User-Level | `~/.bash_profile` | Particular user | Persistent across applicable login sessions |
| System-Wide | `/etc/profile` | Users whose login shells read it | Persistent system-wide configuration |

## 8. Important Commands – Quick Revision

| Command | Purpose |
|---|---|
| `VAR=value` | Create a shell variable |
| `export VAR=value` | Create an exported environment variable |
| `printenv` | Display environment variables |
| `env` | Display current environment |
| `printenv VAR` | Display a particular environment variable |
| `echo $VAR` | Print the value of a variable |
| `unset VAR` | Delete a variable |
| `source ~/.bash_profile` | Reload user Bash login configuration |
| `source /etc/profile` | Reload system-wide Bash profile configuration |
| `sudo nano /etc/profile` | Edit system-wide Bash profile |

## 9. Final Quick Revision

1. **Environment Variables:** Used to store values and configurations required by programs, scripts, and processes.
2. **Shell Variable:** Created using `VAR=value` and available within the current shell.
3. **Export:** Used to make a shell variable available to child processes as an environment variable.
4. **printenv / env:** Used to display environment variables.
5. **echo $VAR:** Used to display the value of a variable.
6. **unset:** Used to delete a variable.
7. **User-Level Configuration:** Use `~/.bash_profile` to configure persistent user-specific environment variables for applicable Bash login sessions.
8. **Global Configuration:** Use `/etc/profile` for system-wide Bash login environment configuration.
9. **source:** Used to execute a configuration file in the current shell and apply its changes immediately.

**Remember:**
- `VAR=value` = Shell Variable.
- `export VAR=value` = Environment Variable.
- `~/.bash_profile` = User-specific persistent configuration.
- `/etc/profile` = System-wide login shell configuration.

---

# Access Control Lists (ACL) – Complete Notes
**Linux Administration | File Permissions | User-Level Access Control**

## 1. What is ACL (Access Control List)?

Before understanding ACL, let's understand the problem it solves.

- Linux already provides commands to change file ownership and permissions:
  - `chown` – Changes the ownership of a file or directory.
  - `chmod` – Changes the file permissions.
- But what if we want to grant specific permissions to a particular user without changing the file's owner or group ownership?

**This is where ACL (Access Control List) is used.**

- ACL allows us to grant specific permissions to individual users or groups without changing the file's owner or group ownership.
- For example:
  - Suppose we have a file named `file`.
  - We want to give user `ABC` read and write permissions.
  - However, we don't want to change the file's ownership, group ownership, or the default permissions for other users.
  - We can use ACL to grant `ABC` read and write permissions specifically.

**In short:** ACL provides more granular permission control by allowing us to assign specific permissions to users and groups independently of the traditional owner-group-other permission structure.

## 2. ACL Commands

Linux provides two important commands to work with ACL:

1. `getfacl` – Used to view ACL permissions.
2. `setfacl` – Used to modify ACL permissions.

### A. getfacl Command

- `getfacl` is used to view the access control list of a particular file or directory.
- It displays information such as:
  - File owner (user).
  - Group owner.
  - Owner permissions.
  - Specific user permissions.
  - Specific group permissions.
  - Permissions for other users.

**Syntax:**
```bash
getfacl filename
```

**Example:**
```bash
getfacl file
```

### B. setfacl Command

- `setfacl` is used to modify ACL permissions.
- We can grant or modify permissions for specific users and groups without changing the file's ownership.

## 3. Granting Permissions to a Specific User

**Syntax:**
```bash
setfacl -m u:username:permissions filename
```

**Example:**
```bash
setfacl -m u:ABC:rw file
```

- `-m` – Modifies or adds an ACL entry.
- `u` – Specifies a user.
- `ABC` – Username.
- `rw` – Grants read and write permissions.
- `file` – Name of the file.

The specified user will receive read and write permissions on the file.

## 4. Granting Permissions to a Specific Group

**Syntax:**
```bash
setfacl -m g:groupname:permissions filename
```

**Example:**
```bash
setfacl -m g:developers:rwx file
```

- `-m` – Modifies or adds an ACL entry.
- `g` – Specifies a group.
- `developers` – Group name.
- `rwx` – Grants read, write and execute permissions.

The specified group will receive the assigned permissions.

## 5. Understanding the Plus (+) Sign in ls -l

When we execute:

```bash
ls -l file
```

We might get the following output:

```text
-rw-rw-r--+ 1 ec2-user ec2-user 0 Dec 14 09:25 file
```

**Important:**

- The `+` sign at the end of the permission field indicates that the file has additional ACL entries.
- It means the file has extended ACL information beyond the traditional owner-group-other permissions.

For example:

```text
-rw-rw-r--+
```

Here, `+` indicates that additional ACL entries are present.

## 6. Removing ACL Permissions

### A. Removing ACL Permission for a Specific User

**Syntax:**
```bash
setfacl -x u:username filename
```

**Example:**
```bash
setfacl -x u:ABC file
```

- `-x` – Removes a specific ACL entry.
- `u:ABC` – Specifies the user whose ACL entry needs to be removed.

**Note:** Use `-x`, not `-m`, to remove a user-specific ACL entry.

### B. Removing All Extended ACL Entries

**Syntax:**
```bash
setfacl -b filename
```

- `-b` – Removes all extended ACL entries from the file.
- It removes additional user and group ACL entries and the ACL mask.
- Traditional owner, group and other permissions remain.

## 7. Applying ACL Permissions to Multiple Files and Directories

Consider the following situation:

- We have a folder containing 100 files.
- We want to grant a specific user read and write permissions on all files inside that folder.
- We may also add more files to the folder in the future.

Applying ACL permissions individually to every file would take a lot of time.

We can use recursive ACL modification.

**Syntax:**
```bash
setfacl -Rm u:username:permissions foldername/
```

**Example:**
```bash
setfacl -Rm u:ABC:rw foldername/
```

- `-R` – Applies ACL changes recursively to the directory and its existing contents.
- `-m` – Modifies or adds ACL entries.
- `u` – Specifies a user.
- `ABC` – Username.
- `rw` – Read and write permissions.
- `foldername/` – Target directory.

**Important:** `-R` applies permissions to the directory and files/subdirectories that already exist inside it. It does not automatically apply ACL permissions to files created in that directory in the future.

### Applying ACL to Future Files (Default ACL)

If we also want newly created files and directories inside a folder to inherit ACL permissions, we can use Default ACL.

**Syntax:**
```bash
setfacl -m d:u:username:permissions foldername/
```

**Example:**
```bash
setfacl -m d:u:ABC:rw foldername/
```

- `d:` – Specifies a default ACL entry.
- Newly created files and directories inherit the default ACL, subject to normal permission and inheritance rules.

---

## 8. Quick Revision – ACL Commands

| Command | Purpose |
|---|---|
| `getfacl file` | View ACL permissions |
| `setfacl -m u:ABC:rw file` | Grant user permissions |
| `setfacl -m g:dev:rwx file` | Grant group permissions |
| `setfacl -x u:ABC file` | Remove a specific user's ACL entry |
| `setfacl -b file` | Remove all extended ACL entries |
| `setfacl -Rm u:ABC:rw folder/` | Apply ACL recursively |
| `setfacl -m d:u:ABC:rw folder/` | Set default ACL for future contents |

**Remember:**
- `-m` = Modify/Add ACL entry.
- `-x` = Remove a specific ACL entry.
- `-b` = Remove all extended ACL entries.
- `-R` = Recursive operation.
- `d:` = Default ACL.
- `u:` = User ACL.
- `g:` = Group ACL.
- `+` in `ls -l` = Extended ACL entries are present.

---

# systemd & Inter-Process Communication (IPC) – Complete Notes
**Linux Administration | Service Management | Process Management**

# PART 1: systemd and systemctl

## 1. What is systemd?

- `systemd` is the system and service manager used by many modern Linux distributions.
- It is responsible for managing system services and other system resources.
- It performs various operations such as:
  - Starting services.
  - Stopping services.
  - Restarting services.
  - Managing services during system boot.
  - Managing sockets, timers, and other system units.

**In short:** `systemd` is the service manager of Linux that manages services and other system components.

## 2. What is systemctl?

- `systemctl` is the command-line utility used to interact with `systemd`.
- Whenever we execute a `systemctl` command, it communicates with `systemd`.
- `systemd` then performs the requested operation.

For example:
- If we want to start a service, we use `systemctl start`.
- If we want to stop a service, we use `systemctl stop`.
- If we want to check a service's status, we use `systemctl status`.

**In short:**
- `systemd` = Service Manager.
- `systemctl` = Command-line tool used to communicate with systemd.

## 3. systemctl Command Syntax

**Syntax:**
```bash
systemctl options serviceName
```

Here:
- `systemctl` – Command used to interact with systemd.
- `options` – Operation we want to perform.
- `serviceName` – Name of the service.

For example, `httpd` is the Apache HTTP Server service name on many Linux distributions.

## 4. Starting and Stopping Services

### A. Start a Service

**Command:**
```bash
systemctl start httpd
```

- Starts the `httpd` service.
- If the service is already running, it generally remains running.

### B. Stop a Service

**Command:**
```bash
systemctl stop httpd
```

- Stops the currently running `httpd` service.

### C. Check Service Status

**Command:**
```bash
systemctl status httpd
```

- Displays the current status of the service.
- It provides information such as:
  - Whether the service is active or inactive.
  - Whether the service is running.
  - Main process ID (PID).
  - Recent service logs.

### D. Restart a Service

**Command:**
```bash
systemctl restart httpd
```

- Restarts the service.
- If the service is already running, it stops and starts it again.
- If the service is stopped, it starts it.

**Important:** Restarting a service may temporarily interrupt its operation.

## 5. Enable and Disable Services

### A. Enable a Service

**Command:**
```bash
systemctl enable httpd
```

- Enables the service to start automatically during system boot.
- Whenever the system starts, systemd will attempt to start this service according to its configured dependencies and conditions.

**Important:** `enable` does not immediately start the service. It configures automatic startup for future boots.

### B. Enable and Start a Service Immediately

**Command:**
```bash
systemctl enable --now httpd
```

- `enable` – Configures the service to start automatically during boot.
- `--now` – Also starts the service immediately.

This command performs both operations together.

### C. Check Whether a Service Is Enabled

**Command:**
```bash
systemctl is-enabled httpd
```

Possible outputs include:
- `enabled` – Configured for automatic startup.
- `disabled` – Not configured for automatic startup.
- `static` – Cannot be enabled directly because it has no install section; it may be started through dependencies or manually.
- `masked` – Prevented from being started.

**Note:** The correct command is `is-enabled`, not `is-enable`.

### D. Disable a Service

**Command:**
```bash
systemctl disable httpd
```

- Disables automatic startup during system boot.
- It does not necessarily stop a currently running service.
- The service can still be started manually using:

```bash
systemctl start httpd
```

**Remember:** Disable means the service will not automatically start at boot, but manual starting is still possible.

## 6. Mask and Unmask Services

### A. What is Masking?

- Sometimes we want to prevent a service from starting completely.
- Even if someone tries to start it manually, the service should not start.
- In such situations, we use `mask`.

**Command:**
```bash
systemctl mask httpd
```

- Masks the service by linking its unit file to `/dev/null`.
- Prevents the service from being started through systemd.
- Also prevents automatic startup.

**Important:** Masking does not automatically stop a service that is already running.

If the service is already running, we should stop it separately:

```bash
systemctl stop httpd
systemctl mask httpd
```

After masking, attempting to start it will fail:

```bash
systemctl start httpd
```

### B. What is Unmasking?

- If we want to remove the restriction created by masking, we use `unmask`.
- After unmasking, we can start the service normally.

**Command:**
```bash
systemctl unmask httpd
```

Now we can start the service:

```bash
systemctl start httpd
```

**Remember:** Unmasking does not automatically start the service or enable it at boot.

## 7. Quick Revision – systemctl Commands

| Command | Purpose |
|---|---|
| `systemctl start httpd` | Start service |
| `systemctl stop httpd` | Stop service |
| `systemctl status httpd` | Check service status |
| `systemctl restart httpd` | Restart service |
| `systemctl enable httpd` | Enable automatic startup |
| `systemctl enable --now httpd` | Enable and start immediately |
| `systemctl is-enabled httpd` | Check boot enablement |
| `systemctl disable httpd` | Disable automatic startup |
| `systemctl mask httpd` | Prevent service from starting |
| `systemctl unmask httpd` | Remove masking restriction |

### Important Difference: Disable vs Mask

| Disable | Mask |
|---|---|
| Prevents automatic startup at boot. | Prevents systemd from starting the service. |
| Manual startup is allowed. | Manual startup through systemd is blocked. |
| Service can still run. | Service cannot be started while masked. |
| Command: `disable` | Command: `mask` |

---

# PART 2: Inter-Process Communication (IPC)

## 8. What is a Process?

- In Linux, programs and tasks are executed through processes.
- A process is an instance of a running program.
- Whenever a program executes, the operating system creates a process to manage its execution.

**Examples:**
- A web server running on Linux.
- A database server running on Linux.
- A process collecting system logs.
- A process updating data in a file.

Each running process has its own virtual address space and resources.

## 9. Why Do We Need IPC?

Consider the following situation:

- We have two processes: `P1` and `P2`.
- Sometimes, one process needs information or data from another process.
- For example:
  - `P1` = Web Server.
  - `P2` = Database Server.
- The web server needs data stored in the database.

**The Problem:**

- Every process has its own virtual address space.
- One process generally cannot directly access another process's private memory.
- Therefore, processes need a mechanism to exchange information safely.

**Solution: IPC (Inter-Process Communication).**

## 10. What is IPC?

- IPC stands for Inter-Process Communication.
- It is a mechanism that allows two or more processes to exchange data and coordinate with each other.
- Linux provides different IPC mechanisms.
- These mechanisms allow processes to communicate even though they have separate address spaces.

**In short:** IPC allows different processes to communicate and exchange information with each other.

## 11. Major IPC Mechanisms

Linux provides several IPC mechanisms, including:

1. Pipes.
2. Sockets.
3. Shared Memory.
4. Message Queues.
5. Semaphores.
6. Signals.

Let's understand two important mechanisms: Pipes and Sockets.

## 12. IPC Using Pipes

### A. What is a Pipe?

- A pipe is an IPC mechanism that allows processes to exchange data through a communication channel.
- The kernel manages the pipe.
- One process writes data into the pipe, and another process reads data from it.

### B. How Does Pipe Communication Work?

Consider two processes:

- `P1` = Process that needs data.
- `P2` = Process that provides data.

Working:

1. The kernel provides a pipe as a communication channel.
2. `P2` writes data into the pipe.
3. The kernel manages the data inside the pipe.
4. `P1` reads the data from the pipe.

**Flow:**

```text
P2 (Writer)
     |
     | Writes Data
     v
+----------------+
|      PIPE      |
|  Kernel Buffer |
+----------------+
     |
     | Reads Data
     v
P1 (Reader)
```

### C. Types of Pipes

There are two major types:

**1. Anonymous Pipes**
- Generally used between related processes.
- Usually provide one-way communication.
- Example: Parent and child processes.

**2. Named Pipes (FIFO)**
- Can be used for communication between unrelated processes.
- Have a name in the filesystem.
- Can be created using the `mkfifo` command.

**Example:**
```bash
mkfifo mypipe
```

---

## 13. IPC Using Sockets

### A. What is a Socket?

- A socket is an IPC communication endpoint.
- It allows processes to exchange data.
- Sockets can support communication between processes on the same machine or across different machines over a network.

### B. How Does Socket Communication Work?

Consider two processes:

- `P1` = Web Server.
- `P2` = Database Server.

Working:

1. Both processes create or use their respective sockets.
2. One process waits for incoming connections (server side).
3. The other process initiates a connection (client side).
4. A connection is established when using a connection-oriented protocol such as TCP.
5. The client sends data through its socket.
6. The receiving process gets the data through its socket.
7. The receiving process can send a response through the same connection.

**Flow:**

```text
+------------------+         +------------------+
|   P2 (Client)    |         |   P1 (Server)    |
|                  |         |                  |
| Client Socket    |         | Server Socket    |
+--------+---------+         +---------+--------+
         |                             |
         |       TCP Connection        |
         +-----------------------------+
                     |
                Data Exchange
```

**Important:**
- A socket is not necessarily associated with a TCP port.
- TCP and UDP sockets use port numbers for network communication.
- Unix Domain Sockets can communicate locally without using IP addresses or TCP/UDP ports.
- Sockets are not limited to TCP; they can also use UDP and other communication types.

## 14. Pipes vs Sockets

| Feature | Pipes | Sockets |
|---|---|---|
| Communication | Between processes | Between processes |
| Network communication | Not normally used for network communication | Supported |
| Data exchange | Read and write | Send and receive |
| Kernel involvement | Yes | Yes |
| Types | Anonymous and Named | Unix Domain, TCP, UDP, etc. |
| Communication | Usually local | Local or network-based |

## 15. Checking Socket Information Using systemctl

Since systemd also manages socket units, we can use `systemctl` to view socket information.

### A. List All Socket Units

**Command:**
```bash
systemctl list-sockets
```

- Displays socket units managed by systemd.
- Shows information such as:
  - Listening address or socket path.
  - Associated service.
  - Socket unit name.

**Important:** This command displays systemd-managed socket units, not every socket currently present in the Linux kernel.

### B. Understanding Socket Types

Sockets can use different communication types:

**1. Stream Sockets**
- Provide a reliable, connection-oriented byte stream.
- Commonly use TCP for network communication.
- Data is delivered in order when the connection operates normally.

**2. Datagram Sockets**
- Provide message-based communication.
- Commonly use UDP for network communication.
- Do not require a connection to be established before sending each datagram.

**3. Other Socket Types**
- `SOCK_SEQPACKET` – Connection-oriented communication that preserves message boundaries.
- `SOCK_RAW` – Allows access to lower-level network protocols.

### C. Show Socket Unit Type Information

To display the available unit types supported by systemd:

```bash
systemctl show --property=UnitTypes
```

To inspect a particular socket unit:

```bash
systemctl status name.socket
```

**Note:** `systemctl show --property=UnitTypes` displays systemd unit types. It is not a command for listing stream and datagram socket types.

---

# 16. Quick Revision – Important Concepts

| Concept | Meaning |
|---|---|
| systemd | Linux system and service manager |
| systemctl | Command-line tool to interact with systemd |
| Process | Instance of a running program |
| IPC | Inter-Process Communication |
| Pipe | Communication channel between processes |
| Socket | Communication endpoint between processes |
| Stream Socket | Connection-oriented, byte-stream communication |
| Datagram Socket | Message-based communication |
| TCP | Reliable, connection-oriented transport protocol |
| UDP | Connectionless transport protocol |

**Remember:**
- `systemd` manages services and other system units.
- `systemctl` communicates with systemd.
- Every process has its own virtual address space.
- IPC allows processes to exchange data.
- Pipes and sockets are two important IPC mechanisms.
- Pipes are generally used for local process communication.
- Sockets support both local and network communication.
- systemd socket units can activate associated services when connections or data arrive.

---

# Jobs, Foreground & Background, Nice Value and nohup – Complete Notes
**Linux Administration | Process Management | Job Control**

# PART 1: Jobs in Linux

## 1. What are Jobs?

- A job is a task or command sequence that is managed by the shell.
- Whenever we execute a command in the shell, it can be treated as a job.
- Every job is assigned a unique Job ID by the shell.
- A single job can contain multiple processes.

**Example:**
- Suppose we execute a command that starts multiple processes.
- Those processes can work together as part of a single job.
- The shell manages that job as one unit for job control.

**Important Difference: Jobs vs Processes**

| Jobs | Processes |
|---|---|
| Managed by the shell. | Managed by the operating system/kernel. |
| Have a Job ID. | Have a Process ID (PID). |
| One job can contain multiple processes. | Each process has its own PID. |
| Used for shell job control. | Used for process management. |

**Remember:** Jobs and processes are two different concepts. A job is a shell-level concept, whereas a process is an operating-system-level concept.

# PART 2: Foreground and Background Jobs

## 2. What is a Foreground Job?

- When we execute a command in the foreground, the shell waits for that command or job to finish.
- The job occupies the terminal's foreground.
- We generally cannot enter another command in the same terminal until the foreground job finishes or is suspended.

**Example:**
```bash
ping google.com
```

- The `ping` command runs in the foreground.
- The terminal remains occupied while it is running.
- We can stop it using `Ctrl + C`.

## 3. What is a Background Job?

- When we execute a command in the background, the job continues running without occupying the terminal's foreground.
- We can execute other commands in the same terminal while the background job continues its work.

**Syntax:**
```bash
command &
```

**Example:**
```bash
ping google.com &
```

- `&` – Runs the command in the background.
- The shell immediately returns the prompt.
- The background job continues running.

## 4. Checking Running Jobs

We can use the `jobs` command to see the jobs managed by the current shell.

**Command:**
```bash
jobs
```

**Example Output:**
```text
[1]+  Running    ping google.com &
[2]-  Stopped    nano file.txt
```

Explanation:

- `[1]` – Job ID 1.
- `[2]` – Job ID 2.
- `Running` – Job is running in the background.
- `Stopped` – Job is currently suspended.
- `+` – Current job.
- `-` – Previous job.

**Important:** The `jobs` command shows jobs belonging to the current shell, not all system processes.

## 5. Moving Jobs Between Foreground and Background

Sometimes, we may have a job running in the foreground and want to move it to the background.

### A. Moving a Foreground Job to the Background

**Step 1:**

Press:
```text
Ctrl + Z
```

- Suspends the currently running foreground job.
- The job does not terminate; it becomes stopped.

**Step 2:**

Execute:
```bash
bg %jobID
```

**Example:**
```bash
bg %1
```

- `bg` – Resumes a stopped job in the background.
- `%1` – Specifies Job ID 1.

### B. Moving a Background Job to the Foreground

**Command:**
```bash
fg %jobID
```

**Example:**
```bash
fg %1
```

- `fg` – Brings a background or stopped job into the foreground.
- `%1` – Specifies Job ID 1.

**Important:** `bg` resumes a stopped job in the background. It does not move an already-running background job anywhere.

## 6. Quick Revision – Job Control Commands

| Command | Purpose |
|---|---|
| `jobs` | List current shell jobs |
| `command &` | Start a command in the background |
| `Ctrl + Z` | Suspend foreground job |
| `bg %1` | Resume Job 1 in background |
| `fg %1` | Bring Job 1 to foreground |
| `Ctrl + C` | Interrupt foreground job |

---

# PART 3: Nice Value and Process Priority

## 7. What is Nice Value?

- Nice value is a parameter associated with a process.
- It determines the relative scheduling preference of a process for CPU time.
- Nice values range from `-20` to `+19`.

**Important Rule:**

- Lower Nice Value = Higher Scheduling Priority.
- Higher Nice Value = Lower Scheduling Priority.

| Nice Value | Priority |
|---|---|
| -20 | Highest |
| -10 | High |
| 0 | Default |
| +10 | Low |
| +19 | Lowest |

**Remember:** Nice value is associated with a process, not a job.

## 8. Understanding Process Priority

Priority does not mean that a process will necessarily execute first or receive more RAM.

It mainly affects how the CPU scheduler distributes CPU time among competing processes.

**Example:**

Suppose we have two processes:

- P1 has a Nice Value of `-10`.
- P2 has a Nice Value of `+10`.

If both processes are competing for CPU resources under comparable scheduling conditions:

- P1 has a higher scheduling preference.
- P1 generally receives a larger share of CPU time than P2.

**Important:**
- Nice value influences CPU scheduling.
- It does not directly control RAM allocation.
- It does not guarantee that a process will always execute first.
- Actual CPU scheduling also depends on other factors.

## 9. Checking Nice Value Using ps

We can use the `ps` command to check the Nice Value of a process.

**Syntax:**
```bash
ps -l -p PID
```

**Example:**
```bash
ps -l -p 1234
```

Example Output:
```text
F S UID PID PPID C PRI NI ADDR SZ WCHAN TTY TIME CMD
4 S 1000 1234 1000 0  80  0  -    -  -     pts/0 00:00:01 bash
```

Important fields:

- `PID` – Process ID.
- `PRI` – Scheduling priority shown by `ps`.
- `NI` – Nice Value.

**Remember:** The `NI` column displays the Nice Value of the process.

## 10. Changing Nice Value Using renice

If we want to change the Nice Value of an already-running process, we use the `renice` command.

**Syntax:**
```bash
sudo renice -n new_nice_value -p PID
```

**Example:**
```bash
sudo renice -n 10 -p 1234
```

Explanation:

- `renice` – Changes the Nice Value of an existing process.
- `-n 10` – Sets the new Nice Value to 10.
- `-p 1234` – Specifies the Process ID.

**Important:**
- Normal users can generally increase the Nice Value (reduce scheduling priority) of processes they own.
- Increasing scheduling priority by lowering the Nice Value generally requires root privileges or appropriate capabilities.

## 11. Setting Nice Value While Starting a Process

We can also specify the Nice Value when starting a new process using the `nice` command.

**Syntax:**
```bash
nice -n nice_value command
```

**Example:**
```bash
nice -n 10 ping google.com
```

This starts the command with a Nice Value of 10.

**Difference Between nice and renice:**

| Command | Purpose |
|---|---|
| `nice` | Sets Nice Value when starting a process |
| `renice` | Changes Nice Value of an existing process |

---

# PART 4: nohup Command

## 12. What is nohup?

- Normally, when we start a job from a terminal and close that terminal, the associated shell may send a SIGHUP (Hangup) signal to its jobs.
- This can cause the jobs to terminate.
- Sometimes, we want a process or script to continue running even after the terminal is closed.

**This is where the `nohup` command is used.**

- `nohup` stands for No Hangup.
- It runs a command with the SIGHUP signal ignored.
- Therefore, the process can continue running even after the terminal session ends, provided no other termination condition occurs.

**Important Technical Clarification:**

- Closing a terminal does not mean the Linux kernel directly sends SIGHUP to every process.
- The shell or terminal session mechanism is generally responsible for delivering SIGHUP to affected jobs.
- `nohup` makes the command ignore SIGHUP.

## 13. Running a Script Using nohup

**Syntax:**
```bash
nohup /path/to/script.sh
```

**Example:**
```bash
nohup /home/ec2-user/script.sh
```

- Runs the script while ignoring SIGHUP.
- The script can continue running after the terminal closes.
- By default, output is redirected to `nohup.out` if the standard output is connected to a terminal.

## 14. Running a Script in the Background Using nohup

If we want the script to run in the background as well, we use `&`.

**Syntax:**
```bash
nohup /path/to/script.sh &
```

**Example:**
```bash
nohup /home/ec2-user/script.sh &
```

Explanation:

- `nohup` – Makes the command ignore SIGHUP.
- Script location – Specifies the script to execute.
- `&` – Runs the command in the background.

**Important Difference:**

- `nohup` protects the command against SIGHUP.
- `&` runs the command in the background.
- Both can be used together.

## 15. Understanding nohup.out

Whenever we use `nohup` and standard output is connected to a terminal, the output is redirected to a file named:

```text
nohup.out
```

- `nohup.out` stores the standard output of the command.
- Standard error is also redirected there by default in this situation.
- It allows us to inspect the output even after closing the terminal.

**Example:**
```bash
nohup ./script.sh &
```

To view the output:
```bash
cat nohup.out
```

To monitor the output continuously:
```bash
tail -f nohup.out
```

**Important:** `nohup.out` is not necessarily created in every situation. If output is explicitly redirected elsewhere, or is not connected to a terminal, the default file may not be used.

## 16. Redirecting Logs to a Custom File

Instead of using the default `nohup.out`, we can specify our own output file.

**Example:**
```bash
nohup ./script.sh > output.log 2>&1 &
```

Explanation:

- `>` – Redirects standard output.
- `output.log` – Custom log file.
- `2>&1` – Redirects standard error to the same destination as standard output.
- `&` – Runs the command in the background.

This is particularly useful when running scripts on servers because we can maintain their output in a specific log file.

---

# 17. Quick Revision – Important Commands

| Command | Purpose |
|---|---|
| `jobs` | Display shell-managed jobs |
| `ping google.com &` | Run command in background |
| `Ctrl + Z` | Suspend foreground job |
| `bg %1` | Resume job in background |
| `fg %1` | Resume job in foreground |
| `ps -l -p PID` | Check process Nice Value |
| `nice -n 10 command` | Start process with Nice Value 10 |
| `sudo renice -n 10 -p PID` | Change existing process Nice Value |
| `nohup ./script.sh` | Run command ignoring SIGHUP |
| `nohup ./script.sh &` | Run command in background ignoring SIGHUP |
| `tail -f nohup.out` | Monitor nohup output |

## 18. Important Concepts to Remember

1. Jobs are managed by the shell, whereas processes are managed by the operating system.
2. One job can contain multiple processes.
3. Foreground jobs occupy the terminal's foreground.
4. Background jobs allow us to execute other commands in the same terminal.
5. Nice Value ranges from `-20` to `+19`.
6. Lower Nice Value means higher CPU scheduling preference.
7. `nice` sets the Nice Value when starting a process.
8. `renice` modifies the Nice Value of an existing process.
9. `nohup` makes a command ignore the SIGHUP signal.
10. `&` runs a command in the background.
11. `nohup.out` stores redirected command output by default when applicable.

---

