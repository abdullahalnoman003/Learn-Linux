# 📝 Module 12 — Text Editors Labs

> **How to use these labs:** Work in a scratch folder: `mkdir -p ~/editor-labs && cd ~/editor-labs`.
> Try every step **yourself first**, then check the solution. No wrong keystrokes — only unsaved ones!

**Difficulty key:** ⭐ beginner · ⭐⭐ a bit more thinking

## Lab 01 — Create and edit a file in nano ⭐

**Objective:** Create `todo.txt` in `nano`, save it, reopen it, and append a fourth task.
**Steps:** 1. Enter `~/editor-labs`. 2. `nano todo.txt`, type three tasks (one per line); save with
`Ctrl+O`, `Enter`, exit with `Ctrl+X`. 3. Reopen, add a fourth task at the end, save, exit, `cat` it.

**Expected output (abridged):**
```text
$ cat todo.txt
Buy groceries
...
Done: build a script
```

**Hint:** `Ctrl+O` writes the buffer and asks for a filename — press `Enter` to accept `todo.txt`.
**Check your work:** `wc -l todo.txt` prints `4 todo.txt`, and `cat todo.txt` shows all four lines.

<details><summary>Show solution</summary>

```bash
mkdir -p ~/editor-labs && cd ~/editor-labs
nano todo.txt          # type three tasks; Ctrl+O, Enter, Ctrl+X
nano todo.txt          # go to end, add fourth task; Ctrl+O, Enter, Ctrl+X
cat todo.txt && wc -l todo.txt
```

</details>

## Lab 02 — Search & replace in nano ⭐

**Objective:** Use nano's Find & Replace to fix a misspelled word everywhere.
**Steps:** 1. Create `recipe.txt` in nano with the text below (keep the typo `chiken`); save, exit.
2. Reopen, press `Ctrl+\`, replace every `chiken` with `chicken`; save, exit, verify.

```text
chiken curry
2 onions
1 cup rice
chiken stock
```

**Expected output (abridged):** `grep -c chicken recipe.txt` prints `2`.

**Hint:** In the replace prompt: search term `Enter`, replacement `Enter`, then `A` to replace all.
**Check your work:** `grep -c chicken recipe.txt` prints `2`; `grep chiken recipe.txt` finds nothing.

<details><summary>Show solution</summary>

```bash
nano recipe.txt        # type the four lines; Ctrl+O, Enter, Ctrl+X
nano recipe.txt        # Ctrl+\ -> chiken <Enter> -> chicken <Enter> -> A
                       # Ctrl+O, Enter, Ctrl+X
grep -c chicken recipe.txt      # 2
grep chiken recipe.txt || echo "no typos left"
```

</details>

## Lab 03 — vim survival clone ⭐⭐

**Objective:** Recreate a target file entirely inside `vim` using normal and insert modes.
**Steps:** 1. Run `vim poem.txt`, press `i`, type four lines: `Roses are red`, `Violets are blue`,
`This line is wrong`, `Linux is for you`. 2. Press `Esc`. 3. Delete line 3 with `dd`.
4. Open a line **above** with `O` (capital), type `Penguins are cool too`, save and quit.

**Expected output — final file (`cat poem.txt`):**
```text
Roses are red
Violets are blue
Penguins are cool too
Linux is for you
```

**Hint:** `gg` = top, `jj` = down two lines, `dd` = delete line, `O` = new line above (insert),
`u` = undo, `:wq` = save and quit. **Check your work:** `cat poem.txt` matches the file above.

<details><summary>Show solution</summary>

```text
vim poem.txt
i
Roses are red<Enter>
Violets are blue<Enter>
This line is wrong<Enter>
Linux is for you<Enter>
<Esc>ggjjddO
Penguins are cool too<Esc>:wq<Enter>
```

</details>

## Lab 04 — Edit a script and a config copy, then run it ⭐

**Objective:** Edit a Bash script with nano, make it executable, run it, and edit a config copy safely.
**Steps:** 1. Copy `/etc/hostname` to `~/editor-labs/hostname.copy` (never edit the original).
2. In nano append `# edited by me` to the copy, save, exit. 3. Create `hello.sh` in nano with the
shebang, `echo "Hello from $(hostname)"`, and `echo "User: $(whoami)"`. 4. `chmod +x hello.sh`; run it.
5. `diff /etc/hostname hostname.copy`.

**Expected output (abridged):**
```text
$ ./hello.sh
Hello from my-ubuntu
User: student
```

**Hint:** Copying first means editing the copy needs no `sudo`; `chmod +x` makes the script runnable.
**Check your work:** `./hello.sh` prints both lines; `diff /etc/hostname hostname.copy` shows only your added comment line.

<details><summary>Show solution</summary>

```bash
cd ~/editor-labs
cp /etc/hostname hostname.copy
nano hostname.copy     # append: # edited by me  (Ctrl+O, Enter, Ctrl+X)
nano hello.sh          # type the 3 script lines below (Ctrl+O, Enter, Ctrl+X)
```

```bash
#!/bin/bash
echo "Hello from $(hostname)"
echo "User: $(whoami)"
```

```bash
chmod +x hello.sh && ./hello.sh
diff /etc/hostname hostname.copy
```

</details>

## Lab 05 — "Escape the editor" speed drill ⭐⭐

**Objective:** Build muscle memory for escaping `vim` and `nano`, including the "don't save" cases.
**Steps:** 1. Run `vim drill.txt`, press random keys (`dd`, `i`, letters), quit **without saving**;
confirm the file doesn't exist. 2. Run it again, type `keep me`, save and quit. 3. Reopen, change text,
discard — confirm it still says `keep me`. 4. Do the same discard test in `nano`. 5. Speed rep: open
vim, type `ok`, save and quit in under 15 seconds.

**Expected output (abridged):** `cat drill.txt` prints `keep me`.

**Hint:** vim: `Esc`, `:q!`, `Enter` (discard) or `Esc`, `:wq`, `Enter` (save). Nano: `Ctrl+X`, `N`
(discard) or `Ctrl+X`, `Y`, `Enter` (save).
**Check your work:** After every discard step `cat drill.txt` is unchanged; after saving it contains
exactly what you typed.

<details><summary>Show solution</summary>

```text
# 1. Escape without creating the file
vim drill.txt
dd i hello<Esc> :q! <Enter>
ls drill.txt              # No such file or directory
# 2. Save a real file
vim drill.txt
i keep me<Esc> :wq <Enter>
cat drill.txt             # keep me
# 3. Change, then discard in vim
vim drill.txt
i this change will vanish<Esc> :q! <Enter>
cat drill.txt             # still: keep me
# 4. Change, then discard in nano
nano drill.txt            # type extra text, then: Ctrl+X, N
cat drill.txt             # still: keep me
# 5. Speed rep
vim drill.txt
i ok<Esc> :wq <Enter>
```

</details>

## 🎯 Finished?

Back to [Module 12](../README.md) or continue to [Module 13 — Boot and Disks](../../13-Boot-and-Disks/README.md).
