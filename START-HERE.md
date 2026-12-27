# 🐣 Start Here — Linux Explained Like You're 5

Welcome! 👋 If you have **never** opened a terminal, never typed a command, and are not even
sure what "Linux" is — you are in exactly the right place.

This page explains the whole computer in **plain, silly, simple words**. No jargon without a
translation. By the end of this page you'll know what Linux is, how this repository works, and
how to stay safe while you play.

> 💡 **Big secret:** Linux is just a computer system that runs most of the internet. You don't
> have to be a genius to use it. You only need to be curious and careful.

---

## 🧸 Linux explained with toys

Imagine your computer is a **giant toy box**. That's it. Everything inside is just a toy or a
helper. Here is who lives inside the box:

| Linux thing | What it really is | Toy-box picture 🧸 |
|-------------|-------------------|--------------------|
| **Computer** | The physical machine (screen, keyboard, chips) | The **toy box** itself |
| **Operating System (OS)** | The whole team that runs the machine | The **manager** of the toy box |
| **Kernel** | The core program that talks to the hardware | The **engine + translator** — talks to chips so nobody else has to |
| **Shell** | A program that reads your typed words and runs them | The **translator** who turns your words into actions |
| **Terminal** | The window where you type commands | A **walkie-talkie window** to talk to the shell |
| **Files** | Stored pieces of data (text, photos, programs) | **Toys** inside the box |
| **Folders (directories)** | Boxes that hold files or other folders | **Rooms** where toys live |
| **Users** | Separate accounts with their own stuff | **Family members** — each with their own room |
| **root** | The all-powerful account (UID 0) | The **parent** who can open every room |
| **Permissions** | Rules about who may read, write, or run a file | A sign: **"who can touch my toy?"** |
| **Processes** | Programs that are currently running | **Kids playing** with toys right now |
| **Services (daemons)** | Background programs that keep doing a job | **Robots** quietly doing chores (printing, Wi-Fi, updates) |
| **Network** | Computers talking to each other | **Postal mail** between houses |
| **IP address** | A number that identifies a computer on a network | Your home's **address** so mail can find you |
| **DNS** | Turns names like `google.com` into IP addresses | The **phone book** that turns a name into a number |
| **Firewall** | A filter that allows or blocks network traffic | A **security guard** at the door with a guest list |

> 💡 **Remember it like this:** the **terminal** is the walkie-talkie, the **shell** is the
> translator, the **kernel** is the engine, and **you** are the family member giving instructions.
> That's the whole picture. Everything else is details. 🌟

### 🍎 A tiny real example

Say you type this in the terminal:

```bash
ls
```

1. The **terminal** sends your words to the **shell** (translator).
2. The shell knows a small program called `ls` means "list what's in this room".
3. It asks the **kernel** to read the room, and prints the names of your folders and files.
4. Like opening a toy-box room and reading the labels out loud. 🗂️

---

## 🚀 How to use this repository

This repo is a **school you can walk through at your own speed**. Each numbered folder is one
module. Every module follows the same friendly pattern.

| Step | What to do | Why it helps |
|:----:|------------|--------------|
| 1️⃣ | **Read a little** — one small section at a time | Your brain needs bites, not the whole sandwich |
| 2️⃣ | **Type every command yourself** | Typing builds muscle memory; copy-paste builds nothing |
| 3️⃣ | **Do the labs** — every module has a `labs/` folder with answers, e.g. [Module 04 labs](04-Shell-and-Bash/labs/) | Real practice is where the magic happens |
| 4️⃣ | **Check the quiz answers** honestly | It shows what you actually know vs. recognize |
| 5️⃣ | **Keep this page's helpers open** | [Cheat Sheet](CHEATSHEET.md), [Glossary](GLOSSARY.md), [Troubleshooting](TROUBLESHOOTING.md) |

### 🗺️ The route

| Module | What you'll learn | What to open |
|:------:|-------------------|--------------|
| 00 | Getting Started — set up Linux, open a terminal | [Module 00](00-Getting-Started/README.md) |
| 01 | Linux Fundamentals — move around, get help | [Module 01](01-Linux-Fundamentals/README.md) |
| 02 | Files & Directories — copy, move, delete, links | [Module 02](02-Files-and-Directories/README.md) |
| 03 | Users & Permissions — who can touch what | [Module 03](03-Users-Permissions/README.md) |
| 04 | Shell & Bash — write tiny programs | [Module 04](04-Shell-and-Bash/README.md) |
| 05 | Processes & Systemd — running programs & services | [Module 05](05-Processes-Systemd/README.md) |
| 06 | Text Processing — `grep`, `sed`, `awk` | [Module 06](06-Text-Processing/README.md) |
| 07 | Networking — IP, DNS, SSH, firewalls | [Module 07](07-Networking/README.md) |
| 08 | Automation — `cron` and timers | [Module 08](08-Automation/README.md) |
| 09 | Security — lock the doors | [Module 09](09-Security/README.md) |
| 10 | Advanced — Vim, containers, performance | [Module 10](10-Advanced/README.md) |
| 11 | 🎁 Bonus: Package Management — `apt`, `dpkg` | [Module 11](11-Package-Management/README.md) |
| 12 | 🎁 Bonus: Text Editors — `nano` and `vim` | [Module 12](12-Text-Editors/README.md) |
| 13 | 🎁 Bonus: Boot and Disks — startup, partitions, mounts | [Module 13](13-Boot-and-Disks/README.md) |
| 14 | 🎁 Bonus: Monitoring & Troubleshooting | [Module 14](14-Monitoring-and-Troubleshooting/README.md) |
| 🛠️ | Final Projects — prove your skills | [projects](projects/README.md) |

> 💡 **Read in order.** Each module builds on the one before it. If a lesson feels hard, that is
> normal — slow down, re-read, and do the lab a second time.

---

## 🛡️ 5 safety rules (please read!)

Linux does **exactly** what you tell it to. There is usually **no trash can** and **no "Are you sure?"**.
Follow these five rules and you'll be safe forever.

1. **Read before you press Enter.** After typing a command, pause for one second and read it out
   loud. Press `Ctrl+C` to cancel a line before running it.
2. **Never copy-paste `sudo` commands blindly.** `sudo` means "do this as the parent". Only run
   one if you understand what it does. Never run `sudo` on a command a stranger sent you.
3. **Never run `rm -rf /` or `rm -rf ~` or `rm -rf *`.** `rm` deletes forever. No recycle bin.
   When unsure, list the files first with `ls`, then delete one at a time.
4. **Practice in WSL or a virtual machine.** On Windows, install Linux with `wsl --install` (see
   [Module 00](00-Getting-Started/README.md)). A VM can be reset if you break it. Also keep a
   **second terminal open** when changing SSH settings so you can undo a mistake.
5. **Back up before big changes.** Before editing a config file, copy it:
   ```bash
   cp config.conf config.conf.bak
   ```
   When a command might be scary, copy the whole folder to a safe place first.

> ⚠️ **Golden rule:** if a command makes your stomach feel funny, **don't run it**. Come back
> after you've checked the [Glossary](GLOSSARY.md) or asked a question.

---

## 📅 8-week study plan (30–60 minutes a day)

You don't need to rush. Five to seven short sessions a week beats one giant cram session.
Here is a gentle 8-week map. Use it as a guide, not a race.

| Week | Focus | What to do each day |
|:----:|-------|---------------------|
| **1** | 🚀 Getting started | [Module 00](00-Getting-Started/README.md) + start [Module 01](01-Linux-Fundamentals/README.md). Install Linux, open the terminal, try `pwd`, `ls`, `cd`. |
| **2** | 📁 Files & folders | [Module 02](02-Files-and-Directories/README.md). Practice `mkdir`, `cp`, `mv`, `rm` in a scratch folder. |
| **3** | 🔐 Users & permissions | [Module 03](03-Users-Permissions/README.md). Learn `whoami`, `chmod`, and when to use `sudo`. |
| **4** | ⚙️ Shell & Bash | [Module 04](04-Shell-and-Bash/README.md) + [labs](04-Shell-and-Bash/labs/). Write your first scripts. |
| **5** | 🔄 Processes & text | [Module 05](05-Processes-Systemd/README.md) + [Module 06](06-Text-Processing/README.md). Try `ps`, `systemctl`, `grep`, `awk`. |
| **6** | 🌐 Networking | [Module 07](07-Networking/README.md). Check your IP, test `ping`, connect with `ssh`. |
| **7** | ⏰ Automation & security | [Module 08](08-Automation/README.md) + [Module 09](09-Security/README.md). Schedule a backup, lock down SSH. |
| **8** | 🧠 Advanced & projects | [Module 10](10-Advanced/README.md) + [projects](projects/README.md). Pick one project and finish it. |

### 🎁 Bonus weeks (optional, after week 8)

Modules **11–14** are bonus modules: they fill everyday gaps and can be done at any time. Many
learners read **11** right after Module 01 and **12** right after Module 02. Treat these four
optional weeks as your bonus track.

| Bonus week | Module | What to do |
|:----------:|:------:|------------|
| **11** | 📦 [Package Management](11-Package-Management/README.md) | Install, search, update, and safely remove software with `apt` and `dpkg`. |
| **12** | 📝 [Text Editors](12-Text-Editors/README.md) | Edit config files and scripts calmly with `nano`, and learn enough `vim` to survive anywhere. |
| **13** | 💽 [Boot and Disks](13-Boot-and-Disks/README.md) | Follow the boot process and understand partitions, filesystems, and mounts safely. |
| **14** | 📊 [Monitoring & Troubleshooting](14-Monitoring-and-Troubleshooting/README.md) | Watch system health and debug problems like a calm detective. |

> 💡 **A missed day?** Don't restart. Just do the next 15 minutes. Consistency beats intensity. 💪

---

## ✅ Progress checklist

Print this page, tick boxes in your notes app, or copy the list into a file. Tick a box only
when you can explain the topic out loud **and** you finished its lab or quiz.

**Core modules**
- [ ] 🚀 Module 00 — Getting Started ([link](00-Getting-Started/README.md))
- [ ] 🧭 Module 01 — Linux Fundamentals ([link](01-Linux-Fundamentals/README.md))
- [ ] 📁 Module 02 — Files & Directories ([link](02-Files-and-Directories/README.md))
- [ ] 🔐 Module 03 — Users & Permissions ([link](03-Users-Permissions/README.md))
- [ ] ⚙️ Module 04 — Shell & Bash Scripting ([link](04-Shell-and-Bash/README.md))
- [ ] 🔄 Module 05 — Processes & Systemd ([link](05-Processes-Systemd/README.md))
- [ ] ✂️ Module 06 — Text Processing ([link](06-Text-Processing/README.md))
- [ ] 🌐 Module 07 — Networking ([link](07-Networking/README.md))
- [ ] ⏰ Module 08 — Automation ([link](08-Automation/README.md))
- [ ] 🛡️ Module 09 — Security & Hardening ([link](09-Security/README.md))
- [ ] 🧠 Module 10 — Advanced Topics ([link](10-Advanced/README.md))

**Bonus modules (optional)**
- [ ] 📦 Module 11 — Package Management ([link](11-Package-Management/README.md))
- [ ] 📝 Module 12 — Text Editors ([link](12-Text-Editors/README.md))
- [ ] 💽 Module 13 — Boot and Disks ([link](13-Boot-and-Disks/README.md))
- [ ] 📊 Module 14 — Monitoring & Troubleshooting ([link](14-Monitoring-and-Troubleshooting/README.md))

**Final projects**
- [ ] 🛠️ Project 1 — Personal System Administrator
- [ ] 🛠️ Project 2 — Web Log Analysis Pipeline
- [ ] 🛠️ Project 3 — Deploy & Secure a Web Server
- [ ] 🛠️ Project 4 — Automated Monitoring Agent
- [ ] 🛠️ Project 5 — Containerized App
- [ ] 🛠️ Project 6 — Multi-Server Architecture ([all projects](projects/README.md))

### 🔁 How to review so it actually sticks

- **Spaced repetition:** revisit a module **1 day**, **1 week**, and **1 month** after finishing.
- **Teach it:** explain the topic to a friend (or a rubber duck 🦆) in two sentences. Gaps show up fast.
- **Redo, don't reread:** running a lab from memory beats re-reading the page three times.
- **Use `man`:** `man ls` shows the official manual for almost any command. Press `q` to quit.
- **Keep a mistakes log:** when something breaks, write down the error and the fix. That log
  becomes your personal cheat sheet.

---

## 🆘 If you get stuck

You are **not** stuck for long. Use these three helpers in this order:

1. **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** — common errors and step-by-step fixes.
2. **[GLOSSARY.md](GLOSSARY.md)** — every weird word explained simply, plus how to read `ls -l`.
3. **[CHEATSHEET.md](CHEATSHEET.md)** — the most useful commands with safe examples.

Still stuck? Ask a question and include: **what you typed**, **what you expected**, and **what
actually happened** (the exact error message). That's the fastest way to get unstuck. Happy
learning! 🐧🎉
