# 📁 Module 02 — Files & Directories

> **Goal:** Manage files and directories confidently — create, copy, move, delete, link, archive, and inspect.

---

## ✅ You'll learn

- Create / copy / move / delete files & directories
- Read files with `cat`, `less`, `head`, `tail`
- Redirect input and output
- Hard links vs soft links
- Archive files with `tar` and `zip`
- Inspect disk usage and file types

---

## 🧒 Explain it like I'm 5

Linux keeps everything in **boxes and rooms** (files and folders).

- A **file** is a toy.
- A **folder (directory)** is a room that holds toys.
- **Paths** are the directions to a toy: `/home/you/toys/robot.txt`.
- `cp` makes a **copy** of a toy so two people can play.
- `mv` **moves** a toy to another room or **renames** it.
- `rm` **throws a toy away** — and on the command line there is **no trash can**, so check twice!

**Output redirection is like a funnel:** `echo hello > note.txt` pours the word "hello" into the file instead of the screen. `>>` adds more without emptying the file first.

---

## 🧱 Core file commands

```bash
touch newfile.txt        # create an empty file (or update its timestamp)
mkdir myfolder           # make a directory
mkdir -p a/b/c           # create nested directories in one go
cp source.txt dest.txt   # copy a file
cp -r folder newfolder   # copy a directory (recursive)
mv old.txt new.txt       # move or rename
rm file.txt              # remove a file
rm -r folder             # remove a directory (recursive)
rm -rf folder            # remove directory (force, recursive) — ⚠️ careful!
```

> ⚠️ **WARNING:** `rm -rf` silently deletes without confirmation and there is **no recycle bin** on the
> command line. Double-check what you type!

---

## 📖 Reading files

```bash
cat file.txt        # print the whole file
less file.txt       # page through a big file (q to quit)
head file.txt       # first 10 lines
head -n 5 file.txt  # first 5 lines
tail file.txt       # last 10 lines
tail -f log.txt     # follow a file as it grows (great for logs)
wc -l file.txt      # count lines
```

---

## 🔀 Redirection

Redirect a command's output to a file, or read a file as input.

```bash
echo "hello" > file.txt      # overwrite file.txt with "hello"
echo "world" >> file.txt     # append to file.txt
ls -la > listing.txt         # save listing to a file
cat < file.txt               # read file.txt as input
```

- `>`  — **overwrite** (create or wipe the file)
- `>>` — **append** (add to the end)
- `2>` — redirect errors
- `<`  — redirect input

---

## 🔗 Links

A **hard link** is an additional name for the *same* data on disk.

```bash
ln original.txt hardlink.txt
```

- Both names point to the exact same inode/data.
- Deleting one does **not** delete the data (the other name keeps it alive).

A **soft link (symlink)** is more like a shortcut — it points to the *path*.

```bash
ln -s /usr/bin/python3 mypython
```

```bash
# Create a file, then a symlink, then compare
echo "data" > real.txt
ln -s real.txt shortcut
ls -l          # shortcut -> real.txt (note the arrow)
cat shortcut   # data
rm real.txt
cat shortcut   # ERROR: No such file — broken link!
```

> 💡 Symlinks are used everywhere for versioned programs, e.g. `/usr/bin/python3` → `python3.11`.

---

## 🗜️ Archiving & compression

```bash
# tar (tape archive) — common on Linux
tar -cvf archive.tar folder/      # create (c), verbose (v), file (f)
tar -xvf archive.tar              # extract
tar -czvf archive.tar.gz folder/  # create + gzip-compress (z)
tar -xzvf archive.tar.gz          # extract a gzipped archive

# zip/unzip
zip -r archive.zip folder/
unzip archive.zip
```

Use `tar` with `-c` (create), `-x` (extract), `-z` (gzip), `-v` (verbose), `-f` (file).

---

## 🧭 Inspecting files & disk

```bash
file secret.bin        # what type of file is it?
du -sh folder          # disk usage (human readable) of a folder
du -sh *               # disk usage of everything in current dir
df -h                  # free disk space on all filesystems
```

---

## 🔎 `find` — search for files

When you don't know which folder a file is in, `find` searches the whole tree:

```bash
find . -name "note.txt"          # search here and below for note.txt
find ~ -name "*.sh"              # all shell scripts in your home
find /etc -type f -name "*.conf" # only files (-type f) in /etc
```

- `.` = start here · `-name` = match the filename · `-type f` = file, `-type d` = directory.

---

## 📝 Quick edit with `nano`

You'll often want to change a file's text. `nano` is the easiest terminal editor (detailed in [Module 12](../12-Text-Editors/README.md)):

```bash
nano note.txt        # open (or create) note.txt
# type your text, then:
#   Ctrl+O  → Enter  (save)
#   Ctrl+X           (exit)
```

---

## ✏️ Try it yourself

**Before you start:** make a safe playground so mistakes are cheap:

```bash
mkdir -p ~/linux-practice && cd ~/linux-practice
```

**Then try:**

1. Create a folder `practice` and a file `note.txt` inside it.
2. Copy `note.txt` to `note-copy.txt`, then rename it to `final.txt`.
3. Use `echo` to append three lines to `final.txt`, then view it with `cat`.
4. Create a symlink to `final.txt` and confirm it works.
5. Archive the `practice` folder into `practice.tar.gz` and extract it into a new folder.
6. Use `du` and `df` to check disk usage.

---

## 🧯 Common mistakes & fixes

- **`rm` doesn't use the trash.** It deletes immediately. Run `ls` first and try `rm -i` (ask before each delete).
- **`rm -rf` + a space typo** can wipe important folders. Never blindly copy-paste it, and never run `rm -rf /`.
- **`cp` on a folder fails** without `-r` ("omitting directory"). Add `-r` to copy recursively.
- **`>` wipes the file!** Use `>>` when you want to add to an existing file.
- **A symlink stopped working** after you deleted/moved the original. Use `ls -l` and look for the `->` arrow.
- **Space in filenames** — wrap them in quotes: `mv "my file.txt" new.txt`.

---

## 🏗️ Labs

Practice creating, linking, archiving, and finding files safely:

👉 **[Module 02 Labs](labs/README.md)**

---

## 🎯 Check your understanding

1. Difference between `>` and `>>`?
2. What's the difference between a hard link and a symlink?
3. Which `tar` options create a `.tar.gz` archive?
4. Why is `rm -rf` dangerous?
5. What does `tail -f` do?

<details><summary>Click for answers</summary>

1. `>` overwrites; `>>` appends.
2. A hard link = another name for the same data; a symlink = a shortcut to a path.
3. `-czvf` (create, gzip, verbose, file).
4. It forcefully deletes recursively with no confirmation and no recycle bin.
5. It keeps showing new lines as a file grows (useful for live logs).

</details>

---

**Next → [Module 03 — Users, Groups & Permissions](../03-Users-Permissions/README.md)**
