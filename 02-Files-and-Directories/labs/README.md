# 🧪 Module 02 Labs — Files & Directories

These labs match [Module 02 — Files & Directories](../README.md). Everything happens inside
`~/linux-practice/lab02`, so you can experiment safely.

```bash
mkdir -p ~/linux-practice/lab02
cd ~/linux-practice/lab02
```

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Build a mini tree](#lab-01--build-a-mini-tree) | `mkdir`, `touch`, `cp`, `mv`, `rm` | ⭐ |
| [02 — Redirection station](#lab-02--redirection-station) | `>`, `>>`, `2>`, `wc` | ⭐ |
| [03 — Link detective](#lab-03--link-detective) | hard links vs symlinks | ⭐⭐ |
| [04 — Archive master](#lab-04--archive-master) | `tar`, extract, compare | ⭐ |
| [05 — Find & inspect](#lab-05--find--inspect) | `find`, `du`, `df`, `file` | ⭐⭐ |

---

## Lab 01 — Build a mini tree

**Goal:** Create a small folder structure and move things around.

**Steps:**

1. Create folders: `mkdir -p art/music`.
2. Create three files inside `art`: `touch art/song1.txt art/song2.txt art/notes.md`.
3. Copy `art/notes.md` to the current folder: `cp art/notes.md .`.
4. Rename the copy: `mv notes.md todo.md`.
5. Delete `art/song2.txt`: `rm art/song2.txt`.
6. Show the tree: `ls -R`.

**Hint:** `.` means "here". `rm` deletes immediately — list before you delete!

<details><summary>Show solution</summary>

```bash
mkdir -p art/music
touch art/song1.txt art/song2.txt art/notes.md
cp art/notes.md .
mv notes.md todo.md
rm art/song2.txt
ls -R
```

**Expected tree:**

```text
.:
art/  todo.md

./art:
music/  notes.md  song1.txt

./art/music:
```

</details>

**Check yourself:** `todo.md` exists in the current folder and `song2.txt` is gone. ✅

---

## Lab 02 — Redirection station

**Goal:** Save command output to files, append to them, and capture errors.

**Steps:**

1. Write a header: `echo "Shopping list" > list.txt`.
2. Append two items: `echo "apples" >> list.txt` and `echo "bread" >> list.txt`.
3. Display it: `cat list.txt`.
4. Count the lines: `wc -l list.txt` (should be 3).
5. Send an error somewhere else: `ls /no-such-folder 2> error.log`, then `cat error.log`.

**Hint:** `>` replaces, `>>` adds, `2>` redirects error messages (called "stderr").

<details><summary>Show solution</summary>

```bash
echo "Shopping list" > list.txt
echo "apples" >> list.txt
echo "bread" >> list.txt
cat list.txt
wc -l list.txt
ls /no-such-folder 2> error.log
cat error.log
```

</details>

**Check yourself:** `list.txt` has 3 lines and `error.log` contains the "No such file" message. ✅

---

## Lab 03 — Link detective

**Goal:** See the difference between a hard link and a symlink.

**Steps:**

1. Create a file: `echo "original data" > original.txt`.
2. Make a hard link: `ln original.txt hard.txt`.
3. Make a symlink: `ln -s original.txt soft.txt`.
4. List with details to see the link: `ls -l`.
5. Edit the original: `echo "new line" >> original.txt`.
6. View both links: `cat hard.txt soft.txt`.
7. Delete the original: `rm original.txt`.
8. View both links again: `cat hard.txt` works; `cat soft.txt` fails.

**Hint:** A symlink is a **shortcut to a name**; a hard link is **another name for the same data**.

<details><summary>Show solution</summary>

```bash
echo "original data" > original.txt
ln original.txt hard.txt
ln -s original.txt soft.txt
ls -l                          # soft.txt -> original.txt
echo "new line" >> original.txt
cat hard.txt soft.txt          # both show all data
rm original.txt
cat hard.txt                   # works: original data + new line
cat soft.txt                   # error: No such file or directory
```

</details>

**Check yourself:** After deleting the original, the hard link worked and the symlink was broken. ✅

---

## Lab 04 — Archive master

**Goal:** Pack a folder into a `.tar.gz` file, extract it elsewhere, and prove nothing was lost.

**Steps:**

1. Make a source folder with files:
   ```bash
   mkdir -p backup
   echo "hello" > backup/a.txt
   echo "world" > backup/b.txt
   ```
2. Archive it: `tar -czvf backup.tar.gz backup/`.
3. Make an extract folder: `mkdir unpacked`.
4. Extract there: `tar -xzvf backup.tar.gz -C unpacked`.
5. Compare: `ls unpacked/backup/` and `cat unpacked/backup/a.txt`.

**Hint:** `c` create, `z` gzip, `v` verbose, `f` file. `-C` means "change to this folder".

<details><summary>Show solution</summary>

```bash
mkdir -p backup
echo "hello" > backup/a.txt
echo "world" > backup/b.txt
tar -czvf backup.tar.gz backup/
mkdir unpacked
tar -xzvf backup.tar.gz -C unpacked
ls unpacked/backup/
cat unpacked/backup/a.txt
```

</details>

**Check yourself:** `unpacked/backup/` contains `a.txt` and `b.txt`, and `a.txt` says `hello`. ✅

---

## Lab 05 — Find & inspect

**Goal:** Discover files, sizes, and types.

**Steps:**

1. Find all `.txt` files under the lab folder: `find . -type f -name "*.txt"`.
2. Show the size of each item here: `du -sh *`.
3. Show the size of everything in your home: `du -sh ~`.
4. Check free disk space: `df -h /`.
5. Find out what type of file `backup.tar.gz` is: `file backup.tar.gz`.

**Hint:** `find .` starts in the current folder. `-type f` means only regular files.

<details><summary>Show solution</summary>

```bash
find . -type f -name "*.txt"
du -sh *
du -sh ~
df -h /
file backup.tar.gz
```

</details>

**Check yourself:** `file` says `gzip compressed data` (a gzipped tar archive). ✅

---

🎉 **All done!** Continue with [Module 03 — Users, Groups & Permissions](../../03-Users-Permissions/README.md).
