# 📖 Plain-English Linux Glossary

New words can feel like a different language. This page turns **60+ Linux terms** into one
simple sentence each, with a tiny real-world picture to help it stick.

> 💡 **How to use this page:** don't memorize it. Come back whenever a word in a lesson feels
> fuzzy. Search this page with `Ctrl+F` for the word, read the row, and move on. You can also
> skim the [Cheat Sheet](CHEATSHEET.md) or the [Start Here](START-HERE.md) page.

---

## 🔤 Glossary A–Z

| Term | What it means (simple) | Real-world analogy |
|------|-------------------------|--------------------|
| **absolute path** | A full address that starts from `/`, like `/home/ana/notes.txt`. | Your full home address, starting with the country. |
| **alias** | A short nickname you create for a longer command. | Calling your little brother "Bud" instead of "Alexander". |
| **apt** | The package manager on Ubuntu/Debian that installs, updates, and removes software. | The app store for a Linux machine. |
| **archive** | One file that bundles many files and folders together. | A moving box packed with lots of toys. |
| **argument** | An extra word you give a command to tell it what to act on. | Telling the dog "fetch" (command) "the ball" (argument). |
| **awk** | A text tool that picks columns and patterns out of lines of text. | A sorting machine that picks only the red blocks off a conveyor belt. |
| **bash** | The default shell on most Linux systems; it reads your commands. | The translator stationed at the walkie-talkie. |
| **binary** | A compiled program, or the two-digit language (0s and 1s) computers read. | A finished toy, ready to play with — not the blueprint. |
| **boot** | The process of starting the computer and loading the OS. | Waking up and getting out of bed in the morning. |
| **cat** | A command that prints a whole file's contents to the screen. | Pouring a whole box of blocks onto the floor at once. |
| **cd** | "Change directory" — the command that moves you to another folder. | Walking from one room to another. |
| **chmod** | The command that changes who can read, write, or run a file. | Changing the lock on a toy box. |
| **chown** | The command that changes which user owns a file. | Writing a new name on a toy's ownership label. |
| **CLI** | "Command Line Interface" — controlling the computer by typing text. | Giving spoken instructions instead of pointing at pictures. |
| **command** | A word you type (like `ls` or `pwd`) that makes the computer do something. | A single sentence you say to a helper. |
| **cron** | A built-in scheduler that runs commands at set times. | Your alarm clock that says "feed the fish at 8am". |
| **curl** | A command that fetches a URL and prints the response (e.g. to test a website). | A fishing net you throw at a web address to see what comes back. |
| **daemon** | A background program that waits to do a job (often ends in `d`). | The fridge: quiet, always on, ready when you open it. |
| **df** | A command that shows how much free space each disk has. | Checking how much room is left in the toy box. |
| **directory** | Another name for a folder. | A room that holds toys. |
| **distro** | A "distribution" — a packaged flavor of Linux like Ubuntu or Debian. | Different recipe books for the same cake. |
| **DNS** | "Domain Name System" — turns names like `google.com` into IP addresses. | The phone book that looks up a name and gives a number. |
| **echo** | A command that prints text back to the screen. | Shouting into a canyon and hearing your voice return. |
| **environment variable** | A named value the shell keeps for programs, like `HOME` or `PATH`. | A sticky note on the fridge everyone can read. |
| **exit code** | A number a command returns: `0` means success, non-zero means error. | A thumbs-up 👍 or thumbs-down 👎 after a task. |
| **export** | A command that marks a shell variable to be shared with child programs. | Putting a note on the front door so visitors can see it too. |
| **filesystem** | The way files and folders are organized on a disk. | The floor plan and room labels of the toy box. |
| **find** | A command that searches folders for files by name, size, or time. | A treasure hunt that checks every room for a certain toy. |
| **firewall** | A tool that allows or blocks network traffic. | A security guard at the door with a guest list. |
| **glob** | A wildcard pattern like `*.txt` that the shell expands to matching files. | Saying "bring me all the blue toys" instead of naming each one. |
| **grep** | A command that searches text for lines matching a pattern. | A highlighter that finds the word you're looking for. |
| **GUI** | "Graphical User Interface" — windows, icons, and a mouse pointer. | Reading a picture book instead of a text-only book. |
| **hard link** | A second name for the same file data on disk. | Two doors leading into the exact same room. |
| **home directory** | Your personal folder, usually `/home/yourname`, written `~`. | Your own bedroom where your stuff lives. |
| **hostname** | The name of a computer on a network. | The name on your mailbox. |
| **inode** | A hidden record that stores a file's details (owner, size, permissions, disk location). | The label on a locker that says what's inside, separate from its name tag. |
| **IP address** | A number that identifies a computer on a network, like `192.168.1.20`. | Your home address so mail can find you. |
| **journalctl** | A command to read the system's logs collected by systemd. | The diary the house keeps about everything that happened. |
| **kernel** | The core of the OS that talks directly to the hardware. | The engine and translator under the hood. |
| **less** | A command that shows a file one page at a time (`q` to quit). | Reading a book page by page instead of dumping it on the floor. |
| **link** | A way to point to a file from another place (see hard link and symlink). | A sign with an arrow pointing to a room. |
| **ls** | A command that lists the files and folders in a directory. | Opening a room and reading the labels out loud. |
| **man page** | The built-in manual that explains how to use a command. | The instruction leaflet inside a new toy box. |
| **mount** | Attaching a disk or USB drive to a folder so you can use it. | Plugging a new room onto the hallway. |
| **nano** | A simple text editor that runs in the terminal, with its shortcuts listed on screen. | A friendly notebook with cheat notes printed at the bottom of every page. |
| **package** | A bundle of software ready to install with a package manager. | A kit with the toy and all its batteries included. |
| **PATH** | A list of folders where the shell looks for commands by name. | The list of places you check first when someone says "get the ball". |
| **permission** | A rule saying whether a user can read, write, or run a file. | The sign on the door: "who can touch my toy?" |
| **PID** | "Process ID" — a number the system gives to each running program. | A name tag on each kid in a busy playground. |
| **pipe** | The `|` symbol that sends one command's output into the next command. | A water pipe carrying water from one machine to the next. |
| **process** | A program that is currently running. | A kid actively playing with a toy right now. |
| **prompt** | The text the shell shows when it's ready for your next command (like `ana@pc:~$`). | A green light that says "your turn!". |
| **ps** | A command that lists the programs running right now, with their PIDs. | A headcount of which kids are currently playing. |
| **pwd** | "Print working directory" — shows which folder you are in right now. | A "You are here" dot on a map. |
| **redirection** | Sending a command's output to a file (`>`) or reading input from a file (`<`). | Changing the pipes so water flows into a bucket instead of the sink. |
| **relative path** | A path that starts from where you are now, like `docs/notes.txt`. | "Go two rooms down the hall" instead of a full street address. |
| **repository (repo)** | A place where software packages or project files are stored and tracked. | A library shelf where the books are kept in order. |
| **rm** | A command that deletes files; there is no recycle bin. | Throwing a toy straight into the furnace. |
| **root** | The superuser account (UID 0) that can do anything on the system. | The parent who holds the key to every room. |
| **scp** | A command that copies files between computers over SSH. | A courier that carries a package to a friend's house securely. |
| **script** | A text file full of commands that run one after another. | A recipe card the cook follows step by step. |
| **sed** | A stream editor for finding and replacing text in files or output. | An automatic find-and-replace pen. |
| **service** | A program that runs in the background to do a job, managed by systemd. | A robot quietly doing chores around the house. |
| **shell** | The program that reads your commands and asks the kernel to run them. | The translator who turns your words into actions. |
| **SSH** | "Secure Shell" — logging in to another computer over a network safely. | A secret tunnel to a friend's house. |
| **stderr** | The "standard error" stream where error messages are printed. | The complaint box where problems get reported. |
| **stdin** | The "standard input" stream a program reads from, usually your keyboard. | The slot where you feed letters into a machine. |
| **stdout** | The "standard output" stream a program prints normal results to. | The tray where finished cookies come out. |
| **sudo** | "Do this as root" — runs one command with administrator power. | Borrowing the parent's key for one locked door. |
| **symlink** | A "symbolic link" — a shortcut file that points to another file or folder. | A treasure map with an arrow to where the toy really is. |
| **systemctl** | The command that starts, stops, and checks services managed by systemd. | The remote control for the chore robots. |
| **systemd** | The service manager that starts the system and controls background services. | The house manager who turns everything on at morning. |
| **tar** | A tool that packs files into an archive (and unpacks them). | A vacuum bag that squeezes your clothes into one bundle. |
| **tee** | A command that shows output on screen and saves it to a file at the same time. | A split water pipe feeding both the sink and a bucket. |
| **terminal** | The window or app where you type commands into the shell. | A walkie-talkie window for talking to the shell. |
| **ufw** | "Uncomplicated Firewall" — Ubuntu's easy tool for allowing or blocking network traffic. | A simple guest list you hand to the security guard. |
| **UID** | "User ID" — a unique number the system uses for each user (root is 0). | Your family member ID card number. |
| **user** | A person's account on the computer, with their own files and rights. | A family member with their own room. |
| **variable** | A named box in the shell that stores a value for later. | A labelled jar where you keep a secret note. |
| **vim** | A powerful text editor that runs in the terminal and uses modes and shortcuts. | A Swiss Army knife for editing — tricky at first, hard to live without later. |
| **virtual machine (VM)** | A pretend computer running inside your real computer. | A dollhouse inside your house — you can wreck it safely. |
| **wc** | A command that counts lines, words, and characters. | Counting how many words are in your essay. |
| **wildcard** | A symbol like `*` or `?` that matches many characters in file names. | A joker card that can stand for almost anything. |
| **WSL** | "Windows Subsystem for Linux" — runs a real Linux system inside Windows. | A guest house in your backyard where Linux lives. |
| **zip** | A command that packs files into a compressed `.zip` archive (and `unzip` unpacks it). | Squeezing your clothes into a vacuum bag to save space. |

---

## 🔍 How to read `ls -l`

The `ls -l` command shows a "long" list — lots of letters and numbers that look scary at first.
They're not! Let's look at one line:

```text
-rw-r--r--  1 alice  devs   1234  Dec 25 10:00  notes.txt
│└─┬─┘└┬─┘  │  │      │      │     │            │
│  │   │    │  │      │      │     │            └─ 7. File name
│  │   │    │  │      │      │     └────────────── 6. Last modified time
│  │   │    │  │      │      └──────────────────── 5. Size in bytes (1234 ≈ 1.2 KB)
│  │   │    │  │      └─────────────────────────── 4. Group owner
│  │   │    │  └────────────────────────────────── 3. User owner
│  │   │    └───────────────────────────────────── 2. Hard-link count
│  │   └────────────────────────────────────────── 1b. Group + others permissions
│  └─────────────────────────────────────────────── 1a. Owner permissions
└────────────────────────────────────────────────── 1. File type: - file, d folder, l symlink
```

### 🗝️ Decoding the permission letters

| Symbol | Meaning | Toy-box version |
|:------:|---------|-----------------|
| `r` | **read** | You may look at the toy. 👀 |
| `w` | **write** | You may change or delete it. ✏️ |
| `x` | **execute** | You may run it if it's a program. ▶️ |
| `-` | not allowed | The door is locked. 🔒 |

The nine letters come in **three groups of three**: **owner** (`rw-`), **group** (`r--`), and
**others** (`r--`). So `-rw-r--r--` means: "a regular file; the owner can read and write; everyone
else can only read."

| Example | Plain English |
|---------|---------------|
| `-rw-r--r--` | Owner can read/write; everyone else can read. |
| `-rwxr-xr-x` | Owner can read/write/run; everyone else can read/run. |
| `drwx------` | A folder only its owner can open or change. |
| `lrwxrwxrwx` | A symlink (the permissions don't really matter on links). |

> 💡 **Quick reminder:** `chmod 644 file` gives `-rw-r--r--`, `chmod 755 file` gives `-rwxr-xr-x`,
> and `chmod +x script.sh` makes a script runnable. See the [Cheat Sheet](CHEATSHEET.md) for more,
> or the [Troubleshooting guide](TROUBLESHOOTING.md) if a permission error bites you. 🐧
