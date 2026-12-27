# 🧯 Troubleshooting — Fix Common Linux Problems

Don't panic! Almost every Linux error is the computer saying **"I didn't understand"** or **"I'm not allowed"** — and both have simple fixes. Find your problem below, follow the steps, and compare with the **Expected** line.

> 💡 **Before anything:** read the error **slowly**, out loud if you can. The first word or line is usually the real clue.

### 1. `command not found`
**What it means:** The shell searched the folders in your `PATH` and found no program with that name — usually a typo or something not installed yet.
**How to fix:**
1. Check spelling and case (`ls`, not `LS`); for a script in this folder run `./script.sh`, not `script.sh`.
2. If it's a real program, install it: `sudo apt update && sudo apt install tree` (swap `tree` for your program).
**Expected:** the program runs or installs cleanly. "Unable to locate package" means the name is wrong.

### 2. `Permission denied` (reading, editing, or opening a file)
**What it means:** Your user doesn't have permission for that file or folder.
**How to fix:**
1. Look at the owner and permissions: `ls -l path/to/file`.
2. If it's **your own file** you need to run: `chmod +x path/to/file`. If it's a **system file** you need to read or edit: `sudo cat /path/to/file` or `sudo nano /path/to/file`.
3. Never "fix" system files with `chmod -R 777` — that opens them to everyone.
**Expected:** the command works. "Operation not permitted" usually means you forgot `sudo`.

### 3. `Permission denied` when running a script you wrote
**What it means:** The script lacks the `x` (execute) permission, or you didn't tell the shell it's in the current folder.
**How to fix:**
1. Confirm the script is here: `ls` should show `myscript.sh`; run it as `./myscript.sh` (a bare `myscript.sh` only searches `PATH`).
2. Make it executable, then run it: `chmod +x myscript.sh && ./myscript.sh`.
3. If you see `bash^M` or `\r` errors, fix Windows line endings: `sed -i 's/\r$//' myscript.sh`.
**Expected:** the script runs. Quick test: `printf '#!/bin/bash\necho hi\n' > hi.sh && chmod +x hi.sh && ./hi.sh` prints `hi`.

### 4. `No such file or directory`
**What it means:** The path you named doesn't exist — wrong folder, wrong spelling, or a tiny typo.
**How to fix:**
1. Check where you are (`pwd`) and list the room (`ls -la`), then match the exact name shown.
2. Quote names with spaces: `cat "my notes.txt"`; check each folder in the path step by step, e.g. `ls Documents`.
3. If a script fails with this error, check its first line is `#!/bin/bash` and strip Windows line endings: `sed -i 's/\r$//' script.sh`.
**Expected:** `ls` shows the file and your command works with the exact name.

### 5. Stuck inside `nano`, `vim`, `man`, or `less`
**What it means:** You're inside a full-screen program, and normal typing won't leave it — each one has its own exit keys.
**How to fix:**
1. **nano:** `Ctrl+O`, then `Enter` saves; `Ctrl+X` exits (press `N` to discard changes). **vim:** press `Esc`, type `:q!` + `Enter` to quit without saving, or `:wq` + `Enter` to save and quit.
2. **man** or **less:** press `q`. **top:** press `q`.
**Expected:** you're back at your normal prompt (like `ana@pc:~$`). If not, press `Esc` and retry the exit key.

### 6. Screen flooded with text and won't stop
**What it means:** A command is printing faster than you can read it — for example `ping` without `-c`, or `cat` on a huge file.
**How to fix:**
1. Press `Ctrl+C` to stop the running command; you should see a fresh prompt. (`Ctrl+C` only stops the command — it never shuts down the computer.)
2. If the screen still looks garbled, type `reset` and press `Enter` (or `stty sane`).
3. Next time limit the output: `ping -c 4 google.com`, `head -n 20 bigfile.txt`, or `ls -R | less`.
**Expected:** output stops, the screen is clean, and your prompt is back.

### 7. I can't type anything in the terminal
**What it means:** Either the terminal lost focus, a program is busy, or scrolling was paused with `Ctrl+S`.
**How to fix:**
1. Click inside the terminal and press `Enter`; if nothing appears, press `Ctrl+Q` (undoes `Ctrl+S`), then `Ctrl+C`.
2. Type `reset` and press `Enter` to repair the display. Still frozen? Open a new terminal tab or close and reopen the terminal — your files are safe.
**Expected:** letters appear as you type and you see a fresh prompt.

### 8. My prompt ends with `#` instead of `$`
**What it means:** You're logged in as **root** (the parent account). `#` means full power with no safety net.
**How to fix:**
1. Confirm with `whoami` — if it prints `root`, type `exit` to leave the root shell.
2. If you opened WSL as root, close it and launch Ubuntu normally from the Start Menu. On a cloud server, `exit` back to your normal SSH login.
**Expected:** the prompt ends in `$` and `whoami` shows your normal user name. Be extra careful with `rm` and `chmod` while you see `#`.

### 9. I typed a command and nothing happens
**What it means:** The program is waiting for input or a password, it's a long task (`ping` without `-c`), or your prompt shows `>` because a quote isn't closed.
**How to fix:**
1. Wait a few seconds, then press `Ctrl+C` to cancel and get your prompt back.
2. If the prompt starts with `>`, press `Ctrl+C` and retype the command with matching `"` or `'` quotes.
3. If it asks for a password, type it and press `Enter` — nothing shows on screen, and that's normal.
**Expected:** your normal prompt (`ana@pc:~$`) returns, with no `>`.

### 10. I accidentally deleted a file!
**What it means:** `rm` deletes immediately — the Linux shell has **no recycle bin**.
**How to fix:**
1. Stop typing commands in that folder so nothing gets overwritten. Files deleted from a GUI file manager may be in `~/.local/share/Trash/files` — restore with `cp ~/.local/share/Trash/files/name ~/`.
2. Restore from your backup, VM snapshot, or cloud copy. Without a backup, don't install random recovery tools on a disk with important data — ask an expert.
3. Habit for next time: `rm -i file` asks first, and `cp file file.bak` protects you before big changes.
**Expected:** the file is back from the trash or backup. Going forward, back up before deleting.

### 11. `sudo: user is not in the sudoers file`
**What it means:** Your account isn't allowed to use `sudo` (not in the `sudo` group on Ubuntu).
**How to fix:**
1. Log in as an existing administrator (or root) and run: `sudo usermod -aG sudo yourusername`.
2. Verify with `groups yourusername` (look for `sudo`), then log out and back in or reboot. No admin account at all? Use the system owner or your cloud provider's recovery console — this can't be bypassed.
**Expected:** `sudo whoami` prints `root`.

### 12. Wrong password, or no characters appear while typing (WSL / terminal)
**What it means:** Linux hides passwords while you type (not even stars appear) — that's normal. "Sorry, try again" means the password is wrong or Caps Lock is on.
**How to fix:**
1. Turn off Caps Lock, click the terminal, type the password slowly, and press `Enter` (nothing will show).
2. To change it: `passwd` (asks for the current password, then the new one twice). Forgot your WSL password? In PowerShell run `wsl -u root passwd yourusername`.
3. If WSL won't respond, run `wsl --shutdown` in PowerShell, reopen Ubuntu, and try again.
**Expected:** you see your prompt or `password updated successfully`.

### 13. `apt` error: "Could not get lock /var/lib/dpkg/lock-frontend"
**What it means:** Another package operation (often automatic updates) is already using apt — only one can run at a time.
**How to fix:**
1. Wait 1–2 minutes and retry `sudo apt update`; check what's running with `ps aux | grep -i apt` and let it finish.
2. If a previous apt was killed and nothing is running, repair with `sudo dpkg --configure -a`, or reboot (`sudo reboot`) and retry.
3. Never delete lock files as a first move — that can corrupt the package database.
**Expected:** `sudo apt update` finishes with "Reading package lists... Done" instead of the lock error.

### 14. Can't connect with SSH: "Connection refused" or timeout
**What it means:** "Connection refused" = the server is reachable but SSH isn't running there. A timeout = traffic isn't reaching the server at all.
**How to fix:**
1. On the **server** check SSH: `sudo systemctl status ssh`. Missing? `sudo apt update && sudo apt install openssh-server`, then `sudo systemctl enable --now ssh` and confirm `ss -tuln | grep :22`.
2. Find the server's real address with `ip addr` (look for `192.168.x.x` or `10.x.x.x`). On your computer test `ping -c 4 SERVER_IP`, then `ssh -v user@SERVER_IP`.
3. On a cloud VM, make sure the provider firewall/security group allows port 22 and you're using the public IP.
**Expected:** `ssh user@SERVER_IP` asks for a password or logs in, and `ss -tuln` shows `:22` listening.

### 15. SSH says `Permission denied (publickey)`
**What it means:** The server rejected your key or user name — it only accepts logins that match its configuration.
**How to fix:**
1. See which key is tried: `ssh -v youruser@SERVER_IP`.
2. On the **server** (via its console), confirm your public key is in `~/.ssh/authorized_keys` for the right user, then tighten permissions: `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`.
3. On your **computer**, fix key permissions and point SSH at the right key: `chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519`, then `ssh -i ~/.ssh/id_ed25519 user@SERVER_IP`.
**Expected:** you're logged in, or `-v` shows exactly which key or permission step failed.

### 16. I enabled the firewall and locked myself out
**What it means:** The firewall (`ufw`) is blocking your SSH connection on port 22.
**How to fix:**
1. If an SSH session is still open, don't close it! Run `sudo ufw allow OpenSSH` then `sudo ufw status`.
2. Locked out completely? Use your cloud provider's web console / recovery shell, or local recovery mode, then allow SSH or temporarily run `sudo ufw disable`.
3. Prevention: always run `sudo ufw allow OpenSSH` **before** `sudo ufw enable`.
**Expected:** `sudo ufw status` lists `OpenSSH ALLOW` and a new SSH connection succeeds.

### 17. The internet doesn't work (or names like google.com fail)
**What it means:** The link is down, your IP is missing, or DNS (the phone book) can't turn names into numbers.
**How to fix:**
1. Check your IP: `ip addr` (you need an address like `192.168.1.20`). Then test raw internet: `ping -c 4 8.8.8.8`. If this works but `ping -c 4 google.com` fails, it's a **DNS** problem — go to step 3.
2. If pinging `8.8.8.8` fails too: check the cable/Wi-Fi or VM network adapter, and bring the link up with `sudo ip link set eth0 up` (use your interface name).
3. Fix DNS: check `resolvectl status`, then `sudo systemctl restart systemd-resolved`. On WSL run `wsl --shutdown` in PowerShell and reopen Ubuntu.
**Expected:** both `ping -c 4 8.8.8.8` and `ping -c 4 google.com` succeed. (Some servers block ping — that alone doesn't mean the network is broken.)

### 18. Installing a package fails
**What it means:** The catalog is stale, the package name is wrong, or a previous install was interrupted.
**How to fix:**
1. Refresh the catalog (`sudo apt update`), find the exact name (`apt search KEYWORD`, `apt show PACKAGENAME`).
2. Repair interrupted installs: `sudo dpkg --configure -a`, then `sudo apt --fix-broken install`.
3. Read the error: "Unable to locate package" = wrong name; "unmet dependencies" = run step 2; "Could not get lock" = problem 13. Avoid random PPAs or `.deb` files from unknown sites.
**Expected:** `sudo apt install PACKAGENAME` finishes with "Setting up ..." and the program works.

### 19. Disk is full ("No space left on device")
**What it means:** Your storage is used up, so nothing new can be written.
**How to fix:**
1. See which disk is full: `df -h` (check the `Use%` column). Find big folders in your home: `du -sh ~/* 2>/dev/null | sort -h | tail`.
2. Clean safely: `sudo apt clean`, `sudo apt autoremove`, plus old downloads or trash you recognize. Shrink logs: `sudo journalctl --vacuum-time=7d`.
3. Check `df -h` again. Don't delete files in `/` or `/usr` by hand.
**Expected:** `df -h` shows free space again and your install or save succeeds.

### 20. The clock or timezone is wrong
**What it means:** The timezone is set wrong, the clock isn't syncing over the network, or (on WSL) the clock drifted after sleep.
**How to fix:**
1. Check settings: `timedatectl` (look at "Time zone" and "System clock synchronized").
2. Set your zone: `sudo timedatectl set-timezone Region/City` (find yours with `timedatectl list-timezones | grep -i london`), then enable sync: `sudo timedatectl set-ntp true`.
3. On WSL: run `wsl --shutdown` in PowerShell and reopen Ubuntu — it resyncs from Windows.
**Expected:** `timedatectl` shows the right timezone and the clock matches your watch ("System clock synchronized: yes").

### 21. WSL won't start, is slow, or looks broken
**What it means:** The WSL service is stuck, an update is missing, or Windows virtualization is disabled.
**How to fix:**
1. In **PowerShell**: `wsl --list --verbose`, then restart the service with `wsl --shutdown` and reopen Ubuntu.
2. Update WSL: `wsl --update`; check `wsl --status`. Install fresh from an **Administrator** PowerShell: `wsl --install` (add `-d Ubuntu` to pick Ubuntu).
3. If it mentions virtualization, enable "Virtual Machine Platform" and virtualization in your BIOS/UEFI, then reboot.
**Expected:** Ubuntu opens to a `$` prompt in `/home/yourname`, and `wsl --list --verbose` shows it `Running` while open.

## 🧯 When all else fails

1. **Read the error slowly.** The first line names the real problem — "command not found" and "Permission denied" are most beginner errors.
2. **Read the manual.** Run `man command` (press `q` to quit) or `command --help`.
3. **Check the basics.** Run `pwd`, `ls`, and check the exact spelling of every name and path, one step at a time.
4. **Search the exact error** with your distro name and version (e.g. "Ubuntu 24.04 ...").
5. **Ask a good question** with three things: **what you typed**, **what you expected**, and **what actually happened** (paste the exact error), plus whether you use WSL, a VM, or real hardware.
6. **Undo recent changes.** Restore the backup (`cp file.bak file`), revert the config edit, or remove the last package you added.
7. **Last resort: reset the sandbox.** Restore a VM snapshot or reset WSL — that's exactly why we practice there. On real hardware, back up files and ask for help before reinstalling.

> 💡 **You've got this!** Every expert has broken their system and typed the wrong path — that's how skills are built. Head back to [START-HERE.md](START-HERE.md), keep the [Cheat Sheet](CHEATSHEET.md) and [Glossary](GLOSSARY.md) nearby, and try again. 🐧💪
