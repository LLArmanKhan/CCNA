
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
| `nano ~/.bash_profile` | Edit user-specific Bash profile |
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

