# Lesson 01 — 10 Essential Commands

**Series:** Bash Zero to Hero  
**Duration:** ~12 minutes  
**Level:** Beginner

---

## Overview

These 10 commands cover 80% of everything you do in terminal. Learn them once — use them forever.

| Command | What it does |
|---------|-------------|
| `pwd` | Where am I right now? |
| `ls` | What's in this directory? |
| `cd` | Move around the filesystem |
| `mkdir` | Create a new folder |
| `touch` | Create an empty file |
| `cp` | Copy files or directories |
| `mv` | Move or rename files |
| `rm` | Delete files or directories |
| `cat` | Print file contents |
| `clear` | Clean your terminal |

---

## Commands

### `pwd` — Print Working Directory

```bash
pwd
# /Users/vadym

cd Documents
pwd
# /Users/vadym/Documents
```

Use this any time you feel lost. It shows your exact location in the filesystem.

---

### `ls` — List Directory Contents

```bash
ls                  # basic list
ls -l               # detailed view (permissions, size, date)
ls -la              # include hidden files (starting with .)
ls -lh              # human-readable file sizes (KB, MB)
```

> **Tip:** Use `ls -la` as your default — it shows everything.

---

### `cd` — Change Directory

```bash
cd Documents        # go into folder
cd ..               # go one level up
cd ../..            # go two levels up
cd ~                # go home from anywhere
cd -                # go back to previous directory
cd /var/log         # go to absolute path
```

> **Tip:** `cd -` is underrated — it toggles between your last two directories like a Back button.

---

### `mkdir` — Make Directory

```bash
mkdir projects
mkdir -p projects/bash/scripts   # create entire path at once
```

> **Flag `-p`:** Creates all parent directories automatically. Without it, `mkdir` fails if a parent doesn't exist.

---

### `touch` — Create File

```bash
touch notes.txt
touch script.sh
touch file1.txt file2.txt file3.txt   # create multiple at once
```

---

### `cp` — Copy

```bash
cp notes.txt backup.txt              # copy file
cp notes.txt ~/Documents/            # copy to directory
cp -r projects/ projects_backup/     # copy entire directory
```

> **Flag `-r`:** Required when copying directories. Without it, `cp` refuses to copy a folder.

---

### `mv` — Move and Rename

```bash
mv notes.txt Documents/              # move to different location
mv old_name.txt new_name.txt         # rename in same directory
mv *.log /var/archive/               # move multiple files
```

> Same command for both moving and renaming — just change the destination.

---

### `rm` — Remove

```bash
rm notes.txt                         # delete file
rm file1.txt file2.txt               # delete multiple
rm -r old_project/                   # delete directory
rm -i important.txt                  # ask before deleting
```

> **WARNING:** No trash bin in terminal. Deletion is permanent. Never run `rm -rf /`.

---

### `cat` — Read File

```bash
cat notes.txt
cat /etc/hosts
cat file1.txt file2.txt              # print both files
```

Best for short files. For long files use `less` (covered in Lesson 04).

---

### `clear` — Clean Screen

```bash
clear
# Shortcuts:
# Cmd+K  (Mac)
# Ctrl+L (Linux)
```

---

## Bonus: `history`

```bash
history                  # show all past commands
history | grep ssh       # find ssh commands
history | grep docker    # find docker commands
```

Use the `↑` arrow key to scroll through recent commands.

---

## Cheat Sheet

```
pwd       → where am I?
ls -la    → list all files including hidden
cd ~      → go home
cd -      → go back to previous directory
mkdir -p  → create full path at once
touch     → create empty file
cp -r     → copy directory
mv        → move or rename
rm -i     → safe delete (asks before each)
cat       → read file contents
clear     → clean the screen
```

---

## Practice

Open your terminal and run each command. You can't break anything as long as you avoid `rm -rf` on important directories.

```bash
pwd
ls -la
cd ~
mkdir -p practice/bash
touch practice/bash/notes.txt
ls practice/bash/
cat practice/bash/notes.txt
```

---

## Next Lesson

[Lesson 02 — Navigation →](lesson-02-navigation.md)
