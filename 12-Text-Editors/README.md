# 📝 Module 12 — Text Editors

> **Goal:** Confidently create and edit files in the terminal with **`nano`**, and know enough **`vim`** to survive on any Linux machine.

**Prev ← [Module 11 — Package Management](../11-Package-Management/README.md)**

A **bonus module** filling a gap almost every beginner hits: how do you *edit a file* on a server
with no mouse and no graphical editor? Every config file, script, and note in Linux is plain text.
This module gives you the skill to change them without fear.

---

## ✅ You'll learn

- Open, create, edit, search, and save files with **`nano`**
- What the `^` symbol means in nano's menu (hint: `Ctrl`)
- Essential shortcuts: save, exit, search, cut/paste, line numbers
- **`vim` survival mode**: modes, typing, saving, quitting — no panic
- Edit a Bash script, make it executable, and run it
- Edit system config files safely with `sudo`

---

## 🧒 Explain it like I'm 5

Think of a text editor as a **notebook for your computer**.

- **`nano`** is a simple pencil-and-paper notebook. Open it, write, press `Ctrl+O` to save and
  `Ctrl+X` to close. Everything on screen makes sense.
- **`vim`** is a power-tool notebook with **modes**: **normal mode** is the steering wheel (move and
  give commands), **insert mode** is the pen (type). It starts in normal mode; press `i` to pick up
  the pen, `Esc` to put it back down.

You'll love nano for quick edits. But one day you'll SSH into a server that only has `vim` (or `vi`)
— so we teach just enough vim to survive.

---

## ✏️ `nano` — the friendly editor

### Open or create a file

```bash
nano notes.txt          # open notes.txt, or create it if it doesn't exist
nano -l notes.txt       # same, with line numbers shown
```

```text
  GNU nano 7.2                notes.txt

  (your cursor blinks here)

  ^G Help   ^O Write Out   ^W Where Is   ^K Cut   ^T Execute   ^C Location
  ^X Exit   ^R Read File   ^\ Replace    ^U Paste ^J Justify   ^/ Go To Line
```

> 💡 **`^` means Ctrl**: `^O` = `Ctrl+O`, `^X` = `Ctrl+X`. The menu is always at the bottom.

### Type, save, exit

1. Just start typing — no special mode needed.
2. **`Ctrl+O`** — "Write Out" (save). Nano shows the filename; press **`Enter`** to confirm.
3. **`Ctrl+X`** — exit. If unsaved, it asks `Save modified buffer?` → **`Y`**, then **`Enter`**.

### Search, cut, paste & helpers

| Shortcut | What it does |
|----------|--------------|
| `Ctrl+W` | Search ("Where Is") — type text, press `Enter`; repeat to find next |
| `Ctrl+K` | Cut the current line (to nano's clipboard) |
| `Ctrl+U` | Paste the cut line above the cursor |
| `Ctrl+\` | Find & replace |
| `Ctrl+_` | Go to a specific line number |
| `Ctrl+C` | Cancel current operation / show cursor position |
| `Ctrl+G` | Built-in help (nano's own manual) |

### Try it: create a note file

```bash
nano notes.txt
```

Type these three lines:

```text
Linux is fun.
The terminal is powerful.
Nano saves me from panic.
```

Press `Ctrl+O`, `Enter`, then `Ctrl+X`. Verify with `cat notes.txt` — it prints the three lines.

### Editing system config files with `sudo`

System files in `/etc` are owned by `root`, so nano needs `sudo`:

```bash
sudo cp /etc/hosts ~/hosts.backup     # back up BEFORE editing anything in /etc!
sudo nano /etc/hosts
```

> ⚠️ **Rule:** back up any `/etc` file first, change one small thing, then test. A typo in a critical
> config can stop a service — or your login — from working.

---

## 🖥️ `vim` survival — just enough to not get stuck

`vim` opens in **normal mode**, where letters are *commands*, not text. Press `i` to type.

### The commands that save your life

| Key | Mode | Action |
|-----|------|--------|
| `i` | normal → insert | Start typing before the cursor |
| `Esc` | insert → normal | Stop typing (back to commands) |
| `:w` | normal | Save (write) |
| `:q` | normal | Quit (only if no unsaved changes) |
| `:wq` *(or `:x` / `ZZ`)* | normal | Save and quit |
| `:q!` | normal | Quit **without saving** (the escape hatch) |
| `h` `j` `k` `l` | normal | Move left / down / up / right |
| `dd` | normal | Delete (cut) the current line |
| `yy` then `p` | normal | Copy current line, then paste below (`P` above) |
| `u` | normal | Undo |
| `/word` | normal | Search forward; `n` = next, `N` = previous |

```text
gg          go to top of file
G           go to end of file
:42         go to line 42
:%s/old/new/g   replace every "old" with "new" in the whole file
:set number     show line numbers   (:set nonumber to hide)
```

> 🧠 **Two moods:** want to **type**? Press `i` and look for `-- INSERT --`. Want to **save, quit,
> or move**? Press `Esc` first (the bottom must NOT say `-- INSERT --`). Stuck? `Esc` → `:q!` → `Enter`.

### Try it: vim survival drill

```bash
vim practice.txt
```

1. Press `i`, type `Hello from vim`, `Enter`, `Second line`.
2. Press `Esc`, type `:wq`, press `Enter`.
3. Confirm: `cat practice.txt` shows both lines.

---

## 🛠️ Practical example: edit a script, make it run

```bash
nano greet.sh      # 1. create the script
```

Type this content:

```bash
#!/bin/bash
name="$1"
if [ -z "$name" ]; then
    name="friend"
fi
echo "Hello, $name!"
echo "Today is $(date +%F)"
```

Save with `Ctrl+O`, `Enter`, then exit with `Ctrl+X`.

```bash
chmod +x greet.sh     # 2. mark it executable
./greet.sh            # 3. run it
./greet.sh Alice
```

Expected output:

```text
Hello, friend!
Today is 2026-12-25
Hello, Alice!
Today is 2026-12-25
```

---

## 🧯 Common mistakes & fixes

| Mistake | What you see | Fix |
|---------|--------------|-----|
| Typing in vim; letters jump around | `dd`, `hh`, `G` appear/move instead of text | You're in normal mode — press `i` first |
| Can't quit vim | `:q` says "No write since last change" | `Esc`, then `:q!` + `Enter` (discard) or `:wq` + `Enter` (save) |
| `Ctrl+C` in nano | Doesn't exit, only cancels | Use `Ctrl+X` to exit (`Ctrl+O` saves) |
| `Ctrl+S` freezes the terminal | Screen stops responding (XOFF) | Use `Ctrl+O` in nano; press `Ctrl+Q` to unfreeze |
| Forgot to save | "Save modified buffer?" prompt | Press `Y`, then `Enter` |
| Can't save `/etc/...` | `Permission denied` | Exit, reopen with `sudo nano /etc/...` |
| Saved to the wrong path | File not where expected | Check with `ls`, reopen and `Ctrl+O` to correct path |
| Script won't run | `Permission denied` | `chmod +x greet.sh`, then `./greet.sh` |
| Forgot the shebang | Odd/wrong shell behavior | `#!/bin/bash` must be the very first line |

> 🧯 **Escape drill:** vim panic = **`Esc` → `:q!` → `Enter`**. Nano panic = **`Ctrl+X` → `N`**
> (discard) or **`Ctrl+X` → `Y` → `Enter`** (save).

---

## ✏️ Try it yourself

1. Create `todo.txt` in nano with three tasks, one per line. Save and `cat` it.
2. Reopen it, search with `Ctrl+W`, delete a line with `Ctrl+K`, and save.
3. Open `vim test.txt`, type two lines, save and quit. Reopen, delete one line with `dd`, save, quit.
4. Create `hello.sh` in nano that prints `Hello, <your name>!`, make it executable, and run it.
5. Copy `/etc/hostname` to your home folder, edit the copy in nano, and `diff` it.

---

## 🏗️ Labs

Put your editor skills to the test: a nano workflow, search & replace, a vim survival clone, editing
a real script, and an "escape the editor" speed drill.

👉 **[Open the Module 12 Labs](labs/README.md)**

---

## 🎯 Check your understanding

1. What does the `^` symbol mean in nano's bottom menu?
2. Which shortcut saves a file in nano, and which one exits?
3. Why do your letters become commands when you first open `vim`?
4. How do you save and quit `vim`? How do you quit *without* saving?
5. What must be the first line of a Bash script, and how do you make the script runnable?

<details><summary>Click for answers</summary>

1. `Ctrl` — so `^O` is `Ctrl+O`, `^X` is `Ctrl+X`, and so on.
2. `Ctrl+O` saves (then `Enter` to confirm the filename); `Ctrl+X` exits (press `Y` then `Enter` to save if prompted).
3. `vim` opens in **normal mode**, where keys are navigation/editing commands. Press `i` for insert mode.
4. `Esc`, then `:wq` + `Enter` saves and quits (or `:x` / `ZZ`). `Esc`, then `:q!` + `Enter` quits discarding changes.
5. The shebang `#!/bin/bash`; make it executable with `chmod +x script.sh` and run it as `./script.sh`.

</details>

---

**Next → [Module 13 — Boot and Disks](../13-Boot-and-Disks/README.md)**
