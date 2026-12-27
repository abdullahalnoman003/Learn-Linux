# 🧪 Module 01 Labs — Linux Fundamentals

These labs match [Module 01 — Linux Fundamentals](../README.md). Work inside a practice folder so you
can experiment freely.

> 🛟 **Safety:** These labs only create files inside `~/linux-practice`. You can always delete that folder
> later with `rm -rf ~/linux-practice` — but only after checking you're in the right place!

First make a home for your practice:

```bash
mkdir -p ~/linux-practice/lab01
cd ~/linux-practice/lab01
```

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Navigate like a local](#lab-01--navigate-like-a-local) | `pwd`, `cd`, `ls` | ⭐ |
| [02 — Wildcard wizard](#lab-02--wildcard-wizard) | `*`, `?`, `[ ]` | ⭐ |
| [03 — Pipes and chains](#lab-03--pipes-and-chains) | `|`, `&&`, `||`, `;` | ⭐⭐ |
| [04 — Environment explorer](#lab-04--environment-explorer) | variables & `export` | ⭐ |
| [05 — Help detective](#lab-05--help-detective) | `man`, `--help`, `type` | ⭐ |

---

## Lab 01 — Navigate like a local

**Goal:** Visit three places and return home using only one command each time.

**Steps:**

1. Show your current location with `pwd`.
2. Go to `/etc` and list its contents.
3. Go up one level to `/` with `cd ..`.
4. Go home with `cd ~`.
5. Go back to the previous folder with `cd -`.

**Expected:** `pwd` should print `/home/<yourname>` when you're home.

**Hint:** `cd..` (no space) fails — there must be a space between `cd` and `..`.

<details><summary>Show solution</summary>

```bash
pwd
cd /etc
ls
cd ..
pwd          # should be /
cd ~
pwd          # /home/<yourname>
cd -
pwd          # /etc
```

</details>

**Check yourself:** You visited `/etc`, `/`, home, and returned to `/etc`. ✅

---

## Lab 02 — Wildcard wizard

**Goal:** Create six files and use wildcards to list subsets of them.

**Steps:**

1. Create files: `touch file1.txt file2.txt file10.txt photo1.jpg photo2.jpg notes.md`.
2. List only the text files: `ls *.txt`.
3. List files whose name is `file` + one character + `.*`: `ls file?.*`.
4. List `file1.*` and `file2.*` with brackets: `ls file[12].*`.
5. List everything starting with "photo": `ls photo*`.

**Expected:**

```text
file1.txt  file10.txt  file2.txt
file1.txt  file2.txt
file1.txt  file2.txt
photo1.jpg  photo2.jpg
```

**Hint:** `*` = any number of characters, `?` = exactly one character, `[12]` = one of 1 or 2.

<details><summary>Show solution</summary>

```bash
touch file1.txt file2.txt file10.txt photo1.jpg photo2.jpg notes.md
ls *.txt
ls file?.*
ls file[12].*
ls photo*
```

</details>

**Check yourself:** `ls file?.*` did **not** include `file10.txt`. ✅

---

## Lab 03 — Pipes and chains

**Goal:** Connect commands and test success/failure logic.

**Steps:**

1. Count how many files are in `/etc`: `ls /etc | wc -l`.
2. Count how many files are in this lab folder: `ls | wc -l`.
3. Print "yes" only if `/etc/hostname` exists:
   ```bash
   [ -f /etc/hostname ] && echo "hostname exists"
   ```
4. Try a command that fails, then print a fallback: `ls /no-such-folder || echo "not found"`.
5. Run two `echo` commands separated by `;` and notice both always run.

**Hint:** `|` sends the first command's output into the second. `&&` means "and only if it worked".

<details><summary>Show solution</summary>

```bash
ls /etc | wc -l
ls | wc -l
[ -f /etc/hostname ] && echo "hostname exists"
ls /no-such-folder || echo "not found"
echo first ; echo second
```

</details>

**Check yourself:** You saw a number from `wc -l` and `not found` from the failing command. ✅

---

## Lab 04 — Environment explorer

**Goal:** Read built-in variables and create your own.

**Steps:**

1. Print `$HOME`, `$USER`, and `$SHELL`.
2. Create a variable: `TOY="robot"`.
3. Print it: `echo $TOY`.
4. Make it available to programs with `export TOY`.
5. Check that a child shell sees it: `bash -c 'echo $TOY'`.

**Expected:** your home path, your username, `/bin/bash`, `robot`, `robot`.

<details><summary>Show solution</summary>

```bash
echo $HOME
echo $USER
echo $SHELL
TOY="robot"
echo $TOY
export TOY
bash -c 'echo $TOY'
```

</details>

**Check yourself:** The child `bash` printed `robot` only after `export`. ✅

---

## Lab 05 — Help detective

**Goal:** Answer questions using only the manual and help flags.

1. Find one-line descriptions for `cp` and `mv`: `whatis cp mv`.
2. Find the flag that makes `ls` show hidden files: search `man ls` for "all".
3. Find the flag that makes `grep` ignore case: `grep --help | grep -i ignore`.
4. Find where `ls` lives: `type ls`.

**Hint:** Inside `man`, press `/` to search and `q` to quit.

<details><summary>Show solution</summary>

```bash
whatis cp mv
man ls          # type /all  then q
grep --help | grep -i ignore
type ls
```

**Answers:** `ls -a` shows hidden files; `grep -i` ignores case; `ls` is usually `/usr/bin/ls` (or `/bin/ls`).

</details>

**Check yourself:** You found `-a` and `-i` by yourself. ✅

---

🎉 **Great work!** Continue with [Module 02 — Files & Directories](../../02-Files-and-Directories/README.md).
