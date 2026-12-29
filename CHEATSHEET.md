# 🧾 Linux Cheat Sheet — One Page to Rule Them All

Your quick-reference best friend. Every command here works on **Ubuntu/Debian** and is safe for
beginners. Replace the example names (`file`, `folder`, `user`, `host`) with your own.

> 💡 **Read this first:** commands in `code` are things you type. Lines starting with `#` are
> comments for humans — the shell ignores them. To cancel a half-typed command, press `Ctrl+C`.
> New word? See the [Glossary](GLOSSARY.md). Stuck? See [Troubleshooting](TROUBLESHOOTING.md).

---

## 🧭 Where am I? Moving around

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `pwd` | "Where am I?" — shows your current room. | `pwd` → `/home/ana` |
| `ls` | Lists items in the current room. | `ls` |
| `ls -l` | Lists items with owner, size, and permissions. | `ls -l` |
| `ls -a` | Lists everything, including hidden files (starting with `.`). | `ls -a` |
| `cd folder` | Walk into a room. | `cd Documents` |
| `cd ..` | Step back to the parent room. | `cd ..` |
| `cd ~` | Jump home to your own room. | `cd ~` |
| `cd -` | Go back to the room you were just in. | `cd -` |
| `cd /` | Go to the very top of the tree (root). | `cd /` |

## 👀 Looking at files

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `ls -lh` | List with human-friendly sizes (`K`, `M`, `G`). | `ls -lh` |
| `file name` | Guess what kind of file something is. | `file notes.txt` |
| `stat name` | Show full details (size, times, permissions). | `stat notes.txt` |
| `find . -name "*.txt"` | Search for files by name starting here. | `find . -name "*.txt"` |

---

## 🛠️ Creating, copying, moving, deleting

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `mkdir folder` | Make a new room (folder). | `mkdir practice` |
| `mkdir -p a/b/c` | Make nested folders, including parents. | `mkdir -p practice/notes` |
| `touch file` | Create an empty file (or update its timestamp). | `touch practice/hello.txt` |
| `cp file copy` | Make a copy of a file. | `cp hello.txt hello.bak` |
| `cp -r folder copy` | Copy a whole folder and everything inside. | `cp -r practice practice-backup` |
| `mv old new` | Move or rename a file or folder. | `mv hello.txt hello-old.txt` |
| `rm file` | Delete a file — **forever, no recycle bin!** | `rm hello-old.txt` |
| `rm -i file` | Delete, but ask you first. | `rm -i hello.txt` |
| `rmdir folder` | Remove an **empty** folder. | `rmdir empty-folder` |
| `rm -r folder` | Delete a folder and everything in it (careful!). | `rm -ri practice-backup` |
| `ln -s target link` | Create a shortcut (symlink) pointing to a target. | `ln -s practice/hello.txt hello-link` |

> ⚠️ **Deletion tip:** before any `rm`, run `ls` on the exact path and read it twice. Use
> `rm -i` or `rm -ri` when you want a confirmation prompt. **Never** run `rm -rf` on `/`, `~`, or
> a path with `*` unless you truly mean "delete everything here".

## 📄 Reading files

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `cat file` | Print the whole file to the screen (best for short files). | `cat hello.txt` |
| `less file` | Page through a file calmly; press `q` to quit. | `less /etc/os-release` |
| `head -n 5 file` | Show the first 5 lines. | `head -n 5 file.txt` |
| `tail -n 5 file` | Show the last 5 lines. | `tail -n 5 file.txt` |
| `tail -f file` | Follow a file as it grows (logs). Press `Ctrl+C` to stop. | `tail -f /var/log/syslog` |
| `nl file` | Show the file with line numbers. | `nl file.txt` |
| `wc -l file` | Count lines in a file. | `wc -l file.txt` |
| `sort file` | Print lines in alphabetical order. | `sort names.txt` |
| `uniq file` | Remove **adjacent** duplicate lines (sort first). | `sort names.txt \| uniq` |

---

## 🔐 Permissions

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `ls -l` | Show permissions, owner, and group. | `ls -l script.sh` |
| `chmod +x file` | Let anyone run this file (needed for scripts). | `chmod +x myscript.sh` |
| `chmod 644 file` | Owner reads/writes; everyone else reads. | `chmod 644 notes.txt` |
| `chmod 755 script.sh` | Owner reads/writes/runs; others read/run. | `chmod 755 myscript.sh` |
| `chmod 600 secret.txt` | Only the owner can read and write. | `chmod 600 secret.txt` |
| `chmod -R ...` | Change permissions inside a whole folder (see warning below). | `chmod -R u+rwX practice` |
| `chown user file` | Give a file a new owner (needs `sudo`). | `sudo chown ana notes.txt` |

## 👥 Users & `sudo`

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `whoami` | Show which user you are right now. | `whoami` → `ana` |
| `id` | Show your UID, groups, and numeric IDs. | `id` |
| `sudo command` | Run one command as the parent/administrator. | `sudo apt update` |
| `groups` | Show which groups you belong to. | `groups` |
| `sudo adduser bob` | Create a new user (it asks questions). | `sudo adduser bob` |
| `sudo usermod -aG sudo bob` | Add `bob` to the `sudo` group (admin power). | `sudo usermod -aG sudo bob` |
| `sudo passwd bob` | Set or change a user's password. | `sudo passwd bob` |
| `exit` | Leave the current shell or log out. | `exit` |

> 💡 **`sudo` safety:** only use `sudo` when a command needs admin power (installing packages,
> editing system files). If you're not sure, run the command **without** `sudo` first. Never run a
> `sudo` command you don't understand.

## 📦 Packages with `apt`

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `sudo apt update` | Refresh the app-store catalog (doesn't install anything). | `sudo apt update` |
| `sudo apt upgrade` | Install newer versions of installed software. | `sudo apt upgrade` |
| `sudo apt install pkg` | Install a package. | `sudo apt install htop` |
| `apt search word` | Search for packages by name or description. | `apt search image editor` |
| `apt show pkg` | Show details about a package before installing. | `apt show htop` |
| `sudo apt remove pkg` | Uninstall a package (keeps its settings). | `sudo apt remove htop` |
| `sudo apt purge pkg` | Uninstall and also delete its settings. | `sudo apt purge htop` |
| `sudo apt autoremove` | Clean out unneeded leftovers. | `sudo apt autoremove` |
| `sudo apt clean` | Empty the downloaded package cache. | `sudo apt clean` |

> 💡 Run `sudo apt update` **before** installing something new. If apt says a lock is held, just
> wait a minute — see [Troubleshooting](TROUBLESHOOTING.md).

## ⚙️ Processes & services

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `ps aux` | List all running processes. | `ps aux` |
| `ps aux \| grep firefox` | Find a process by name. | `ps aux \| grep ssh` |
| `top` | Live view of processes and resource use (`q` to quit). | `top` |
| `kill PID` | Politely ask a process to stop. | `kill 12345` |
| `kill -9 PID` | Force a stubborn process to stop. | `kill -9 12345` |
| `jobs` | List background jobs in this terminal. | `jobs` |
| `fg` | Bring a background job back to the front. | `fg` |
| `systemctl status ssh` | Check whether a service is running. | `systemctl status ssh` |
| `sudo systemctl start ssh` | Start a service now. | `sudo systemctl start ssh` |
| `sudo systemctl stop ssh` | Stop a service now. | `sudo systemctl stop ssh` |
| `sudo systemctl restart ssh` | Stop and start again (picks up config changes). | `sudo systemctl restart ssh` |
| `sudo systemctl enable ssh` | Make a service start automatically at boot. | `sudo systemctl enable ssh` |
| `journalctl -u ssh` | Read a service's logs (press `q` to quit). | `journalctl -u ssh -n 50` |

---

## ✂️ Text search & processing

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `grep word file` | Show lines containing a word. | `grep error app.log` |
| `grep -i word file` | Same, but ignore uppercase/lowercase. | `grep -i error app.log` |
| `grep -n word file` | Show matching lines with line numbers. | `grep -n error app.log` |
| `grep -r word folder` | Search inside every file in a folder. | `grep -r TODO practice` |
| `sed 's/old/new/g' file` | Replace text and print the result (file unchanged). | `sed 's/cat/dog/g' pets.txt` |
| `sed -i 's/old/new/g' file` | Replace text **in the file itself** — back it up first! | `cp pets.txt pets.bak && sed -i 's/cat/dog/g' pets.txt` |
| `awk '{print $1}' file` | Print the first column (word) of each line. | `awk '{print $1}' names.txt` |
| `echo "hi" > file` | Write text to a file (replaces it). | `echo "hello" > hello.txt` |
| `echo "more" >> file` | Append text to a file. | `echo "more" >> hello.txt` |
| `cmd \| sort` | Send one command's output into another. | `cat pets.txt \| sort` |
| `cmd 2> errors.log` | Save only error messages to a file. | `ls missing 2> errors.log` |

## 🌐 Networking & SSH

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `ip addr` | Show your network cards and IP addresses. | `ip addr` |
| `ping -c 4 8.8.8.8` | Test internet by IP (stops after 4 tries). | `ping -c 4 8.8.8.8` |
| `ping -c 4 google.com` | Test internet **and** DNS (name → number). | `ping -c 4 google.com` |
| `ss -tuln` | Show which ports are listening. | `ss -tuln` |
| `ssh user@host` | Log in to another computer securely. | `ssh ana@192.168.1.20` |
| `scp file user@host:~/` | Copy a file to a remote computer. | `scp notes.txt ana@192.168.1.20:~/` |
| `sudo ufw status` | Check the firewall status. | `sudo ufw status` |
| `sudo ufw allow OpenSSH` | Let SSH connections in through the firewall. | `sudo ufw allow OpenSSH` |

> ⚠️ **Firewall warning:** before enabling a firewall on a remote server, allow SSH first:
> `sudo ufw allow OpenSSH && sudo ufw enable`. Otherwise you can lock yourself out!

---

## 🗜️ Archives & disks

| Command | What it does (simple) | Safe example |
|---------|------------------------|--------------|
| `tar -czf out.tar.gz folder` | Pack a folder into a compressed archive. | `tar -czf backup.tar.gz practice` |
| `tar -tzf out.tar.gz` | List what's inside an archive (safe, changes nothing). | `tar -tzf backup.tar.gz` |
| `tar -xzf out.tar.gz` | Unpack an archive here. | `tar -xzf backup.tar.gz` |
| `df -h` | Show free space on each disk. | `df -h` |
| `lsblk` | Show all disks and their partitions. | `lsblk` |

> 💡 **Tar made easy:** remember **c** = create, **x** = extract, **t** = take a look. Always add
> **z** for `.tar.gz` and **f** to name the file: `tar -czf`, `tar -xzf`, `tar -tzf`.

## 🆘 Help & shortcuts

| Command / Key | What it does (simple) | Example |
|---------------|------------------------|---------|
| `man command` | Open the official manual (`q` to quit, `/word` to search). | `man ls` |
| `command --help` | Short built-in help (`--help` works for most commands). | `ls --help` |
| `history` | Show commands you typed before. | `history` |
| `clear` | Wipe the screen clean. | `clear` |
| `apropos word` | Search man pages by keyword. | `apropos copy` |

### ⌨️ Keyboard shortcuts worth memorizing

| Keys | What it does (simple) |
|------|------------------------|
| `Tab` | Auto-complete a name or show all matches. Press it all the time! |
| `↑` / `↓` | Scroll through previous commands. |
| `Ctrl+C` | Cancel the command that's running right now. |
| `Ctrl+D` | Send "end of input" (logs out of a shell, ends `cat`). |
| `Ctrl+Z` | Pause the current job (resume with `fg`, or `bg`). |
| `Ctrl+L` | Clear the screen (like `clear`). |
| `Ctrl+R` | Search your command history as you type. |
| `Ctrl+A` / `Ctrl+E` | Jump to the start / end of the line you're typing. |
| `Ctrl+U` / `Ctrl+W` | Erase to the start of the line / erase one word. |
| `q` | Quit inside `man`, `less`, or `top`. |
| `nano`: `Ctrl+O`, `Ctrl+X` | Save, then exit in the nano editor. |
| `vim`: `Esc`, `:wq` / `:q!` | Save and quit / quit without saving in vim. |

---

## ☢️ Scariest commands — double-check before Enter

These commands are useful but can **destroy data** in a blink. No recycle bin exists. Pause,
read the full command, and confirm the path before pressing Enter.

| Command | Why it's scary | Safer habit |
|---------|----------------|-------------|
| `rm -rf path` | Deletes a whole tree, silently and forever. | Run `ls path` first; use `rm -ri` to confirm each file. Never use `/`, `~`, or `*` as the path. |
| `dd if=... of=...` | Writes raw data and can overwrite an entire disk instantly. | Triple-check `of=`; use `lsblk` to identify disks; prefer image tools. |
| `mkfs /dev/sdX` | Formats a partition, erasing everything on it. | Confirm the device with `lsblk` and back up first. |
| `chmod -R ...` | Recursively changes permissions across a whole tree. | Scope it to a folder you own, like `chmod -R u+rwX practice`. |
| `chown -R ...` | Recursively changes ownership of a whole tree. | Scope it to a folder you own, like `sudo chown -R ana:ana practice`. |

> 💡 **The pause test:** if a command contains `sudo`, `rm -rf`, `dd`, `mkfs`, or `-R`, read it
> one more time and ask: "Which exact files will this touch?" If you can't answer, don't run it.
> Need help? See [Troubleshooting](TROUBLESHOOTING.md) or the [Glossary](GLOSSARY.md). 🐧
