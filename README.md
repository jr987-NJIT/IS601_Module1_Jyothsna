# Linux & Git Cheat Sheet

This repository demonstrates 15 essential Linux and Git commands.  
Each command is documented on a separate branch, then merged back to `main`.  
The goal is to practice branching, merging, and editing files using Git and Vim.

## 01) ls — List files and directories
**Purpose:** Displays the contents of the current or specified directory.  
**Why useful:** It’s the most common way to see what files or folders exist.

**Flags:**
- `-l` → long format (permissions, owner, size, date modified)
- `-a` → show hidden files (files starting with `.`)
- `-h` → human-readable file sizes

**Examples:**
```bash
ls
ls -la
ls -lh /Applications
```

## 02) cd — Change directory
**Purpose:** Moves you from your current directory to another one.  
**Why useful:** Lets you navigate the filesystem.

**Examples:**
```bash
cd ~        # go to home directory
cd ..       # go up one level
cd -        # go back to the previous directory
```

## 03) pwd — Print working directory
**Purpose:** Displays the full absolute path of the current directory.  
**Why useful:** Confirms exactly where you are in the filesystem.

**Example:**
```bash
pwd
```

## 04) mkdir — Make directory
**Purpose:** Creates one or more new directories.  
**Why useful:** Needed when organizing projects or creating folders.

**Flags:**
- `-p` → create parent directories if they don’t exist

**Examples:**
```bash
mkdir project
mkdir -p src/utils
```

## 05) touch — Create empty file
**Purpose:** Creates a new empty file or updates the timestamp of an existing one.  
**Why useful:** Handy for quickly making test files.

**Example:**
```bash
touch notes.txt
```

## 06) cp — Copy files and directories
**Purpose:** Makes a copy of files or folders.  
**Why useful:** Prevents accidental loss and allows duplication.

**Flags:**
- `-r` → copy directories recursively

**Examples:**
```bash
cp file1.txt file2.txt
cp -r src src_backup
```

## 07) mv — Move or rename
**Purpose:** Moves files to another location or renames them.  
**Why useful:** Lets you reorganize your project or rename items.

**Examples:**
```bash
mv old.txt new.txt
mv file.txt docs/
```

## 08) rm — Remove files
**Purpose:** Deletes files or directories.  
** Warning:** Use carefully, deletes permanently.

**Flags:**
- `-i` → interactive (confirm before delete)
- `-r` → recursive (delete directories and contents)

**Examples:**
```bash
rm -i file.txt
rm -rf build/
```

## 09) grep — Search inside files
**Purpose:** Searches text inside files using patterns.  
**Why useful:** Quickly finds matches in logs or code.

**Flags:**
- `-n` → show line numbers
- `-R` → search recursively through directories

**Examples:**
```bash
grep -n "main" README.md
grep -R "init" .
```

## 10) find — Locate files
**Purpose:** Searches for files or directories in a directory tree.  
**Why useful:** Helps find files when you don’t know their exact location.

**Examples:**
```bash
find . -name "*.md"
find /usr -type f -size +10M
```

## 11) git init — Initialize repository
**Purpose:** Creates a new Git repository in the current directory.  
**Why useful:** First step in using Git to track changes.

**Example:**
```bash
git init -b main
```

## 12) git status — Show working state
**Purpose:** Displays what has changed in your project and what is staged.  
**Why useful:** Keeps track of changes before committing.

**Example:**
```bash
git status -sb
```

## 13) git add — Stage changes
**Purpose:** Prepares changes to be committed.  
**Why useful:** Selectively chooses which edits will be saved.

**Examples:**
```bash
git add README.md
git add .
```

## 14) git commit — Save snapshot
**Purpose:** Records a snapshot of the staged changes into history.  
**Why useful:** Creates permanent checkpoints you can revert to.

**Example:**
```bash
git commit -m "docs: add new command section"
```

## 15) git log — View history
**Purpose:** Shows the commit history of the repository.  
**Why useful:** Lets you review what changed and when.

**Flags:**
- `--oneline` → compact history
- `--graph` → ASCII branch tree
- `--decorate` → show refs (branches/tags)

**Examples:**
```bash
git log --oneline
git log --oneline --graph --decorate --all
```

