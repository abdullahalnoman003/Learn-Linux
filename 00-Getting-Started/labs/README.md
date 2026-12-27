# 🧪 Module 00 Labs — Getting Started

These labs match [Module 00 — Getting Started](../README.md). Do them in order, in your Linux terminal
(Ubuntu app on WSL, a VM, or a cloud server).

> 🛟 **Safety:** These labs only read information and create one tiny file in your home folder. Nothing
> here can hurt your computer.
>
> 💡 **How to use a lab:** read the steps, **type** the commands yourself (don't copy-paste yet), and
> look at the output. Then open the solution to compare.

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Say hello!](#lab-01--say-hello) | `echo`, `whoami`, `date` | ⭐ |
| [02 — Meet your machine](#lab-02--meet-your-machine) | system info commands | ⭐ |
| [03 — Explore safely](#lab-03--explore-safely) | `pwd`, `cd`, `ls` | ⭐ |
| [04 — Help detective](#lab-04--help-detective) | `man`, `--help`, `whatis` | ⭐ |
| [05 — Your first file](#lab-05--your-first-file) | `mkdir`, redirection, `cat` | ⭐ |

---

## Lab 01 — Say hello!

**Goal:** Make the terminal print three facts about you.

**Steps:**

1. Print a greeting with `echo "Hello, Linux!"`.
2. Ask Linux who you are with `whoami`.
3. Ask what time it is with `date`.

**Expected output (yours will be different):**

```text
Hello, Linux!
noman
Sat Aug 31 10:15:00 UTC 2026
```

**Hint:** Put quotes around text that has spaces or commas.

<details><summary>Show solution</summary>

```bash
echo "Hello, Linux!"
whoami
date
```

</details>

**Check yourself:** Did you see your own username and today's date? ✅

---

## Lab 02 — Meet your machine

**Goal:** Find out what Linux you are running.

**Steps:**

1. Run `uname -a`.
2. Run `cat /etc/os-release`.
3. Run `hostname`.

**Expected output (abridged):**

```text
Linux mypc 5.15.0-... x86_64 GNU/Linux
PRETTY_NAME="Ubuntu 22.04.4 LTS"
mypc
```

**Hint:** `uname` = "Unix name"; `-a` = **a**ll information.

<details><summary>Show solution</summary>

```bash
uname -a
cat /etc/os-release
hostname
```

</details>

**Check yourself:** Can you say which Ubuntu version your computer is running? ✅

---

## Lab 03 — Explore safely

**Goal:** Walk around the Linux filesystem without changing anything.

**Steps:**

1. Print where you are: `pwd`.
2. Go to the root of the whole system: `cd /`.
3. Look around: `ls`.
4. Go to the config folder: `cd /etc`, then list it with `ls`.
5. Go back home: `cd ~`.
6. Jump back to the previous folder with `cd -`.

**Hint:** `~` always means your home folder. `cd -` is like a "back" button.

<details><summary>Show solution</summary>

```bash
pwd
cd /
ls
cd /etc
ls
cd ~
cd -
pwd
```

</details>

**Check yourself:** Did `cd -` take you back to `/etc`? ✅

---

## Lab 04 — Help detective

**Goal:** Learn to find help without memorizing anything.

**Steps:**

1. Show a one-line description: `whatis date`.
2. Show quick help: `date --help`.
3. Open the manual: `man ls` — scroll with <kbd>↓</kbd> or <kbd>Space</kbd>, then press <kbd>q</kbd> to quit.
4. Inside `man ls`, search for "human": type `/human` then press Enter.

**Expected answer you should find:** `-h` shows human-readable sizes.

<details><summary>Show solution</summary>

```bash
whatis date
date --help
man ls      # inside: /human  then  q
```

</details>

**Check yourself:** You quit `man` and found the `-h` flag. ✅

---

## Lab 05 — Your first file

**Goal:** Create a folder and make a file without an editor.

**Steps:**

1. Make a practice folder: `mkdir ~/linux-practice`.
2. Go into it: `cd ~/linux-practice`.
3. Write a message into a file: `echo "I love Linux" > hello.txt`.
4. Show the file's contents: `cat hello.txt`.
5. List the folder: `ls`.

**Expected output:**

```text
I love Linux
hello.txt
```

**Hint:** `>` means "put the output into this file". It replaces anything already there.

<details><summary>Show solution</summary>

```bash
mkdir ~/linux-practice
cd ~/linux-practice
echo "I love Linux" > hello.txt
cat hello.txt
ls
```

</details>

**Check yourself:** Running `cat hello.txt` prints `I love Linux`. ✅

---

🎉 **Finished all five?** Move on to [Module 01 — Linux Fundamentals](../../01-Linux-Fundamentals/README.md).
