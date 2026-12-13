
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

