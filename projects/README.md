# 🛠️ Final Projects — Prove You're Expert-Level

> **Goal:** Turn everything you've learned into **six real, portfolio-ready projects**.

These projects get harder as you go. Each one combines skills from several modules, and every
project is written so a **complete beginner** can follow it step by step — even if you just finished
the course and still feel shaky.

> 🧒 **Think of it like learning to ride a bike:** the modules taught you how to balance, pedal, and
> brake. The projects are you riding around the block with nobody holding the seat.

---

<a id="how-to-use"></a>
## 🧭 How to use these projects

1. **Do them in order** if you can — each project builds habits the next one assumes. Or jump to the
   one that excites you most.
2. **Use a safe practice machine.** WSL 2, a VirtualBox/VMware VM, or a small cloud VM is perfect.
   Do not practice on a machine you cannot afford to break.
3. **Type the commands yourself.** Reading builds recognition; typing builds skill. Read a command
   before pressing Enter and ask: *what will this change?*
4. **Make one folder per project** inside `projects/`, commit your work with Git as you go, and write a
   short `README.md` for each one (see [showcase](#showcase) at the end).
5. **Take a snapshot** of your VM before a big project. If something breaks, you can go back to a
   working state in seconds.

> ⚠️ **Safety first:** These projects touch users, SSH, firewalls, and system files. Keep a second
> terminal open while changing SSH or firewall rules, never share real passwords or private keys,
> and never run a command you don't understand as `root`. When you're unsure, read the man page:
> `man <command>`.

### 🗺️ Table of contents

| # | Project | Modules | Difficulty | Time |
|:-:|---------|---------|:----------:|------|
| [1](#project-1) | 🛡️ Personal System Administrator | 01, 02, 03, 05, 08 | ⭐⭐ | ~2 hours |
| [2](#project-2) | 🌐 Web Log Analysis Pipeline | 06, 07 | ⭐⭐ | ~1.5 hours |
| [3](#project-3) | 🖥️ Deploy & Secure a Web Server | 05, 07, 09 | ⭐⭐⭐ | ~2–3 hours |
| [4](#project-4) | ⏰ Automated Monitoring Agent | 04, 06, 08, 10 | ⭐⭐⭐ | ~2–3 hours |
| [5](#project-5) | 🐳 Containerized App | 08, 10 | ⭐⭐ | ~1.5–2 hours |
| [6](#project-6) | 🛰️ Multi-Server Architecture (Advanced) | all | ⭐⭐⭐ | ~4–6 hours |

---

<a id="project-1"></a>
## 🛡️ Project 1 — Personal System Administrator

**Modules used:** 01, 02, 03, 05, 08<br>
**Difficulty:** ⭐⭐ · **Time:** ~2 hours

**What you'll build:** You'll become the administrator of your own Ubuntu machine — creating two
users with different powers, locking down their folders, and automating a dated backup of important
documents. You'll finish with a real backup archive you can restore at any time.

**🧒 Explain it like I'm 5:** Being a sysadmin is like being the caretaker of a toy library — you give
friends different keys, keep toys in labeled boxes only the right people can open, and make a dated
photocopy of the important box every night.

### 🧰 What you need

- Ubuntu 24.04 running in **WSL 2** or a **VM** (no cloud server required)
- An account with `sudo` access (your normal login user)
- A terminal and a text editor — `nano` is installed by default
- About 2 GB of free disk space for practice files and backups

### 🪜 Step-by-step plan

**Step 1 — Update the system and install a few package tools.**

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y tar gzip htop tree git
htop --version && tree --version && git --version
```

✅ **Check:** each `--version` prints a version line. `apt` may say "0 newly installed" if the tools
were already present — that's fine.

**Step 2 — Create two users: one admin (`helper`) and one normal user (`learner`).**

```bash
sudo adduser helper          # set a password; press Enter to skip optional fields
sudo adduser learner         # set a different password
sudo usermod -aG sudo helper # add helper to the sudo group
groups helper
groups learner
```

`adduser` is the friendly interactive tool. It creates the home folder `/home/<name>` and a group
with the same name.

✅ **Check:** `groups helper` includes `sudo`; `groups learner` does **not**.

**Step 3 — Give their folders sensible permissions and prove `learner` is blocked.**

```bash
# Home folders: owner can do everything, group can read/traverse, others get nothing
sudo chmod 750 /home/helper /home/learner

# Create working folders for helper
sudo -u helper mkdir -p /home/helper/Documents /home/helper/scripts /home/helper/backups
sudo -u helper chmod 700 /home/helper/Documents /home/helper/backups

# Put a test document in helper's Documents
echo "My Linux study notes" | sudo -u helper tee /home/helper/Documents/notes.txt >/dev/null

# learner tries to look inside helper's home (should fail)
sudo -u learner ls /home/helper/Documents
```

✅ **Check:** the last command prints **`Permission denied`**. That means your permissions work.
Remember: `7` = read+write+execute, `5` = read+execute, `0` = nothing — never use `chmod 777`.

**Step 4 — Write the backup script as `helper`.**

```bash
sudo -u helper nano /home/helper/scripts/backup-docs.sh
```

Paste this content, then save with `Ctrl+O`, `Enter`, and exit with `Ctrl+X`:

```bash
#!/usr/bin/env bash
# Back up /home/helper/Documents into a dated .tar.gz archive.
set -euo pipefail

HOME_DIR="/home/helper"
DEST="$HOME_DIR/backups"
LOG="$HOME_DIR/backup.log"
STAMP="$(date '+%Y-%m-%d_%H-%M-%S')"
ARCHIVE="$DEST/documents-$STAMP.tar.gz"

mkdir -p "$DEST"
tar -czf "$ARCHIVE" -C "$HOME_DIR" Documents
echo "$(date '+%F %T') created $ARCHIVE" >> "$LOG"
```

What each piece means: `set -euo pipefail` stops the script on errors; `tar -czf` creates (`c`) a
gzip-compressed (`z`) archive file (`f`); `-C "$HOME_DIR"` means "look inside `/home/helper`", so
the archive contains `Documents/...` instead of a full `/home/helper/Documents` path.

Now make it executable and run it once:

```bash
sudo -u helper chmod +x /home/helper/scripts/backup-docs.sh
sudo -u helper /home/helper/scripts/backup-docs.sh
sudo -u helper ls -lh /home/helper/backups
sudo -u helper cat /home/helper/backup.log
sudo -u helper bash -c 'tar -tzf "$(ls -1t /home/helper/backups/documents-*.tar.gz | head -n 1)"'
```

✅ **Check:** a file like `documents-2026-12-25_14-02-11.tar.gz` exists, `backup.log` has a new
line, and `tar -tzf` lists `Documents/` and `Documents/notes.txt`.

**Step 5 — Schedule it daily with `cron` (as `helper`).**

```bash
sudo crontab -u helper -e
```

Add this single line at the bottom — it means "at 02:30 every day":

```cron
30 2 * * * /home/helper/scripts/backup-docs.sh
```

Then verify the schedule and that `cron` is running:

```bash
sudo crontab -u helper -l
systemctl is-active cron 2>/dev/null || sudo service cron status
```

✅ **Check:** `crontab -l` shows your line, and the service says `active` (or `running`). On WSL
without systemd, run `sudo service cron start` if it isn't running.

> 💡 **Quick test without waiting for 02:30:** temporarily change the schedule to `* * * * *`, wait
> up to a minute, check `backup.log` for a new line, then change it back to `30 2 * * *`. Remember
> to save the file.

**Step 6 — Prove you can restore a backup from any date.**

```bash
sudo -u helper bash -c 'D=$(mktemp -d); A="$(ls -1t /home/helper/backups/documents-*.tar.gz | head -n 1)"; tar -xzf "$A" -C "$D"; ls -l "$D/Documents"; cat "$D/Documents/notes.txt"'
```

✅ **Check:** you see `notes.txt` and the text `My Linux study notes`. To restore for real, you would
extract the dated archive into `/home/helper` with `tar -xzf <archive> -C /home/helper`. If disk
space is tight, check `df -h` and list old archives with `ls -lh /home/helper/backups` — keep the
newest ones.

### ✅ Done when

- [ ] `group helper` includes `sudo`, and `helper` + `learner` both exist with home folders
- [ ] `learner` gets `Permission denied` when reading helper's home or `Documents`
- [ ] `sudo -u helper /home/helper/scripts/backup-docs.sh` creates a dated `.tar.gz`
- [ ] `crontab -u helper -l` shows the daily 02:30 job, and `cron` is active
- [ ] `backup.log` gets a new timestamped line and the archive contains `Documents/notes.txt`
- [ ] You restored `notes.txt` from an archive into a temporary folder

### 💡 Hints / common mistakes

- Use `adduser`, not `useradd`. `useradd` is low-level and won't create a home folder or password
  prompt unless you pass extra flags.
- Group changes only apply to **new** login sessions. If `helper` can't use `sudo` right away, log
  out and back in, or run `newgrp sudo`.
- `cron` runs with a tiny environment and no terminal. Use full paths in the script and crontab, and
  test the script as the same user (`sudo -u helper`) before scheduling it.
- If `cron` refuses to run the job, the script probably lacks `+x` or has Windows (CRLF) line endings.
  Fix with `sudo -u helper chmod +x ...` and `sudo apt install -y dos2unix && sudo -u helper dos2unix ...`.
- Keep permissions strict (`750`, `700`). `chmod 777` is almost never the answer — it lets anyone
  change your files.

**🚀 Stretch goal:** Add **7-day retention** safely. First preview what would be deleted:
`find /home/helper/backups -maxdepth 1 -type f -name 'documents-*.tar.gz' -mtime +7 -print`. Only
after the preview looks right, add `-delete` to the end of that command inside the script.

---

<a id="project-2"></a>
## 🌐 Project 2 — Web Log Analysis Pipeline

**Modules used:** 06, 07<br>
**Difficulty:** ⭐⭐ · **Time:** ~1.5 hours

**What you'll build:** A realistic fake web server log and a Bash text-processing pipeline that
answers four real questions: how many requests happened, who visited most, which status codes
appeared, and which pages are most popular. You'll save the whole report to a file.

**🧒 Explain it like I'm 5:** A web server keeps a diary of every visitor who knocks on the door — you
build a set of sorting trays that tells you at a glance how many knocks there were, who knocked most,
and which doors were missing.

### 🧰 What you need

- Ubuntu in **WSL 2** or a **VM** with `bash`, `awk`, `sort`, `uniq`, and `wc` (all come with Ubuntu)
- No web server or internet connection required — we generate our own log file
- A folder for the project and `nano` (or another editor)

### 🪜 Step-by-step plan

**Step 1 — Make a workspace and confirm the tools exist.**

```bash
mkdir -p ~/projects/2-log-analysis
cd ~/projects/2-log-analysis
for tool in awk sort uniq wc; do command -v "$tool"; done
```

✅ **Check:** you see four paths (for example `/usr/bin/awk`, `/usr/bin/sort`). If one is missing,
install it with `sudo apt update && sudo apt install -y gawk coreutils`.

**Step 2 — Write and run a log generator.**

```bash
nano generate-logs.sh
```

Paste this script, save it, then make it executable and run it:

```bash
#!/usr/bin/env bash
# generate-logs.sh — create a realistic fake access.log (1,000 requests)
set -euo pipefail

OUT="${1:-access.log}"
: > "$OUT"   # create/empty the output file safely

# Documentation IP ranges (RFC 5737) so we never use a real person's address
ips=(203.0.113.10 203.0.113.47 198.51.100.23 198.51.100.150 \
     192.0.2.19 192.0.2.200 203.0.113.88 198.51.100.7)
paths=(/ / /index.html /about /pricing /blog /login /api/status \
       /images/logo.png /favicon.ico)
codes=(200 200 200 200 200 200 200 201 301 404 404 500)
methods=(GET GET GET GET POST)

midnight="$(date -u -d 'today 00:00:00' +%s)"

for i in $(seq 1 1000); do
  ip="${ips[$((RANDOM % ${#ips[@]}))]}"
  path="${paths[$((RANDOM % ${#paths[@]}))]}"
  code="${codes[$((RANDOM % ${#codes[@]}))]}"
  method="${methods[$((RANDOM % ${#methods[@]}))]}"
  ts="$(date -u -d "@$((midnight + RANDOM % 86400))" '+%d/%b/%Y:%H:%M:%S +0000')"

  printf '%s - - [%s] "%s %s HTTP/1.1" %s %d "-" "Mozilla/5.0"\n' \
    "$ip" "$ts" "$method" "$path" "$code" "$((RANDOM % 5000 + 200))" >> "$OUT"
done

echo "Wrote 1,000 lines to $OUT"
```

How it works: `${#ips[@]}` is the number of items in the `ips` array, and `RANDOM % N` picks a
random index from `0` to `N-1`. The `printf` line prints one standard **combined log format** line —
exactly the shape nginx uses: IP, time, request, status code, bytes, and user agent.

```bash
chmod +x generate-logs.sh
./generate-logs.sh
wc -l access.log
head -n 3 access.log
```

✅ **Check:** `wc -l` prints `1000 access.log`. A line should look like:

```text
203.0.113.47 - - [25/Dec/2026:14:22:07 +0000] "GET /about HTTP/1.1" 200 3412 "-" "Mozilla/5.0"
```

Notice the **fields** separated by spaces:

| Field | Example | Meaning |
|-------|---------|---------|
| `$1` | `203.0.113.47` | visitor IP address |
| `$7` | `/about` | requested URL path |
| `$9` | `200` | HTTP status code (200 OK, 404 missing, 500 server error) |

**Step 3 — Test each question with a small pipeline.**

```bash
# Q1: How many requests in total?
wc -l < access.log

# Q2: Which 10 IPs made the most requests?
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -n 10

# Q3: Which HTTP status codes appear, and how often?
awk '{print $9}' access.log | sort | uniq -c | sort -rn

# Q4: Which 5 URLs were requested most?
awk '{print $7}' access.log | sort | uniq -c | sort -rn | head -n 5
```

Each pipeline reads top to bottom: `awk` pulls one column out, `sort` puts identical values next to
each other, `uniq -c` counts runs of identical lines, and `sort -rn` lists biggest counts first.

✅ **Check:** Q1 prints `1000`; Q3 lists status codes like `200`, `404`, `500` with counts that add up
to 1000; Q2 and Q4 show a `count` column followed by the IP or path.

**Step 4 — Combine everything into `analyze.sh`.**

```bash
nano analyze.sh
```

Paste this, save, then run it:

```bash
#!/usr/bin/env bash
# analyze.sh — summarize an nginx-style access log
set -euo pipefail

LOG="${1:-access.log}"
if [[ ! -f "$LOG" ]]; then
  echo "ERROR: log file not found: $LOG" >&2
  exit 1
fi

echo "=== Total requests ==="
wc -l < "$LOG"

echo
echo "=== Top 10 IP addresses ==="
awk '{print $1}' "$LOG" | sort | uniq -c | sort -rn | head -n 10

echo
echo "=== HTTP status codes ==="
awk '{print $9}' "$LOG" | sort | uniq -c | sort -rn

echo
echo "=== Top 5 requested URLs ==="
awk '{print $7}' "$LOG" | sort | uniq -c | sort -rn | head -n 5
```

```bash
chmod +x analyze.sh
./analyze.sh access.log | tee report.txt
```

`tee` shows the output on screen **and** saves a copy to `report.txt` at the same time.

✅ **Check:** the four sections are printed, `report.txt` contains the same output, and this command
prints `1000` (status lines should equal total requests):

```bash
awk '{print $9}' access.log | wc -l
```

### ✅ Done when

- [ ] `generate-logs.sh` creates a 1000-line `access.log` in combined log format
- [ ] `./analyze.sh` prints total requests, top 10 IPs, all status code counts, and top 5 URLs
- [ ] `report.txt` exists with the full saved report
- [ ] Q1 count (`1000`) matches the sum of the status-code counts
- [ ] You can explain why `sort` must come before `uniq -c`

### 💡 Hints / common mistakes

- `uniq -c` only counts **adjacent** duplicate lines. If you skip `sort` first, the same IP may be
  counted many separate times.
- Use `sort -rn` (numeric, reverse) so 1000 sorts above 900. Plain `sort -r` sorts text and can put
  `900` before `1000`.
- Field numbers depend on the log format. If you analyze a real nginx log later, run
  `head -n 1 your.log` and count the columns before trusting `$7` or `$9`.
- Avoid useless-cat habits like `cat access.log | awk ...`; give the file directly to `awk`.
- If a script fails with `$'\r': command not found`, it has Windows line endings. Fix with
  `sudo apt install -y dos2unix && dos2unix *.sh`.

**🚀 Stretch goal:** Add a section to `analyze.sh` that shows the **top 5 missing pages (404)** and the
overall error rate as a percentage:

```bash
awk '$9 == 404 {print $7}' access.log | sort | uniq -c | sort -rn | head -n 5
awk 'BEGIN { total=0; errors=0 } { total++; if ($9 >= 400) errors++ } END { printf "Errors: %.1f%%\n", (errors/total)*100 }' access.log
```

---

<a id="project-3"></a>
## 🖥️ Project 3 — Deploy & Secure a Web Server

**Modules used:** 05, 07, 09<br>
**Difficulty:** ⭐⭐⭐ · **Time:** ~2–3 hours

**What you'll build:** A public-facing Ubuntu server running your own nginx web page, protected by a
firewall that allows only SSH and web traffic, and SSH locked down to key-only login. You'll prove
the server still accepts your key **after** passwords are disabled.

**🧒 Explain it like I'm 5:** You're opening a lemonade stand on a busy street — nginx is the stand,
`ufw` is a guard who only lets people through doors 22, 80, and 443, and an SSH key is a special house
key that replaces the easy-to-guess door code.

### 🧰 What you need

- An **Ubuntu 24.04 VM you can reach over the network**:
  - **Recommended:** a free-tier cloud VM (AWS EC2, Google Cloud, Azure, DigitalOcean, etc.) with a
    public IP and Ubuntu 24.04.
  - **Or locally:** VirtualBox/VMware with **bridged networking** and port forwarding for SSH/HTTP.
- Your local machine (WSL, Linux, macOS, or Windows with OpenSSH) to run `ssh` and `ssh-keygen`
- SSH access to the server (initial key or temporary password) — note the login username: usually
  `ubuntu` on Ubuntu cloud images, sometimes `root` or a name you chose
- The cloud provider's **web console / rescue mode** available as an emergency backup

> 🚨 **SSH lockout warning — read this twice!**
> If you disable password login before proving key login works, you can lock yourself out of the
> server. **Always:**
> 1. Keep your original SSH session **open** the whole time.
> 2. Open a **second terminal** to prove the key works.
> 3. Run `sudo sshd -t` before every restart to catch syntax errors.
> 4. Restart, test a **new** key login, and only then close the original session.
> 5. Know how to use your provider's browser console/rescue mode to fix SSH if needed.

> 📝 **Note:** WSL is great as your SSH client, but a WSL machine is not publicly reachable like a
> cloud VM. Use a cloud VM or bridged VM for this project. Everywhere below, replace `SERVER_IP` with
> your real server's IP and `ubuntu` with your real login username.

### 🪜 Step-by-step plan

**Step 1 — Connect for the first time and install nginx + ufw.**

```bash
# From your local terminal
ssh ubuntu@SERVER_IP
```

Now, **inside the server session**:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y nginx ufw
nginx -v
systemctl status nginx --no-pager
```

✅ **Check:** `nginx -v` prints a version, and the service status says `active (running)`.

**Step 2 — Confirm the default page loads.**

```bash
# On the server
curl -I http://localhost
```

Expected output includes `HTTP/1.1 200 OK` and `Server: nginx/...`.

Now open `http://SERVER_IP` in your local browser. You should see the **"Welcome to nginx!"** page.

- If it times out, add an inbound rule for **TCP 80** (HTTP) in your cloud provider's firewall /
  security group. That provider firewall is a separate layer from `ufw`.
- If you're on a local VM, make sure networking is bridged or port 80 is forwarded.

**Step 3 — Replace the default page with your own `index.html`.**

```bash
# On the server
sudo tee /var/www/html/index.html >/dev/null <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Secure Server</title>
</head>
<body>
  <h1>Hello from my secured Ubuntu server! 👋</h1>
  <p>Served by nginx, protected with ufw and SSH keys.</p>
</body>
</html>
EOF

sudo chown www-data:www-data /var/www/html/index.html
sudo chmod 644 /var/www/html/index.html
curl -s http://localhost | head -n 5
```

✅ **Check:** the `curl` output starts with `<!DOCTYPE html>`, and refreshing `http://SERVER_IP` in
your browser shows **your** page.

**Step 4 — Create an SSH key on your LOCAL machine and install the public key on the server.**

Run these on your **local** machine (not the server). If you already have
`~/.ssh/id_ed25519.pub`, you can reuse it.

```bash
ssh-keygen -t ed25519 -C "your-name@example.com"
# Press Enter for the default file (~/.ssh/id_ed25519).
# A passphrase is optional but recommended.
```

The key pair has two halves: `id_ed25519` is your **private** key (never share or copy it anywhere),
and `id_ed25519.pub` is the **public** key you install on servers. Copy the public key:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@SERVER_IP
```

If `ssh-copy-id` is not available, use this manual fallback instead:

```bash
cat ~/.ssh/id_ed25519.pub | ssh ubuntu@SERVER_IP \
  'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```

> 💡 **Cloud VM with a provider key pair (e.g. `mykey.pem`)?** Your first login probably used that
> key, so tell SSH to use it while adding your new public key, for example:
> `cat ~/.ssh/id_ed25519.pub | ssh -i ~/.ssh/mykey.pem ubuntu@SERVER_IP 'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'`.
> Keep using the new key for the tests below, and edit the username/port to match your provider.

Now open a **second local terminal** (leave the original SSH session open) and prove key-only login
works **before** you change any SSH settings:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no \
    ubuntu@SERVER_IP 'echo KEY_LOGIN_OK; whoami'
```

✅ **Check:** it prints `KEY_LOGIN_OK` and your username without asking for the server password. If it
asks for a passphrase for your key, that's fine — that's unlocking your local key, not the server
password. Do **not** continue until this works.

**Step 5 — Disable password login safely (keep that original session open!).**

First inspect what the server currently thinks:

```bash
# Still on the server
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|permitrootlogin)'
sudo grep -RniE '^\s*(PasswordAuthentication|KbdInteractiveAuthentication|PermitRootLogin)' \
  /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

> 💡 **Why a file named `00-hardening.conf`?** SSH reads its config top to bottom and **the first
> value it sees wins**. Ubuntu includes `/etc/ssh/sshd_config.d/*.conf` at the top, and cloud images
> often ship `50-cloud-init.conf` with `PasswordAuthentication yes`. A file starting with `00-`
> sorts before `50-` and wins. Always confirm with `sudo sshd -T`.

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf >/dev/null <<'EOF'
# Key-only SSH hardening
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
EOF

# Validate syntax FIRST; silence means success
sudo sshd -t

# Check the effective (winning) settings
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|permitrootlogin)'

# Ubuntu's service is called "ssh" (not sshd)
sudo systemctl restart ssh
sudo systemctl status ssh --no-pager
```

Expected effective settings: `passwordauthentication no`, `kbdinteractiveauthentication no`,
`pubkeyauthentication yes`, `permitrootlogin no`.

Now test from your **second local terminal** (original session still open!):

```bash
# Should still succeed with your key
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no \
    ubuntu@SERVER_IP 'echo KEY_STILL_WORKS'

# Should fail with a password-only attempt: "Permission denied (publickey)."
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password ubuntu@SERVER_IP
```

✅ **Check:** the first prints `KEY_STILL_WORKS`; the second prints
`Permission denied (publickey).` and **never asks for a password**. If it still asks for a password,
do not close your original session — find which config file sets `PasswordAuthentication yes` with
`sudo grep -Rn PasswordAuthentication /etc/ssh/`, fix it, run `sudo sshd -t`, restart `ssh`, and test again.

**Step 6 — Turn on the firewall and allow only 22, 80, and 443.**

```bash
# On the server (original session still open)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp      # SSH — do this BEFORE enabling ufw!
sudo ufw allow 80/tcp      # HTTP
sudo ufw allow 443/tcp     # HTTPS (ready for future TLS)
sudo ufw enable            # type "y" when asked
sudo ufw status verbose
```

Also mirror these rules in your cloud provider's security group/firewall: allow TCP 22 (ideally only
from your own IP), 80, and 443 — nothing else.

✅ **Check:** `ufw status verbose` says `Status: active`, `Default: deny (incoming)`, and lists only
`22/tcp`, `80/tcp`, `443/tcp` as `ALLOW IN`. Then test a **fresh** SSH login from your second terminal
and reload `http://SERVER_IP` in your browser. Both must still work.

**Step 7 — Do a final audit and celebrate.**

```bash
# On the server
sudo ufw status verbose
sudo ss -tulnp | grep -E ':(22|80|443)\b'
sudo sshd -T | grep -Ei '^(passwordauthentication|pubkeyauthentication)'
sudo journalctl -u ssh -n 10 --no-pager
```

✅ **Check:** `ss` shows SSH listening on 22 and nginx on 80 (443 will start listening once HTTPS is
configured), `PasswordAuthentication no` is active, and the journal shows your key-based login. Only
now close your original SSH session.

### ✅ Done when

- [ ] `http://SERVER_IP` loads **your** `index.html` from a browser on another machine
- [ ] `sudo ufw status verbose` is active, denies incoming by default, and allows only 22/tcp, 80/tcp, 443/tcp
- [ ] `sudo sshd -T` shows `passwordauthentication no`, `kbdinteractiveauthentication no`, and `permitrootlogin no`
- [ ] A fresh terminal logs in with your SSH key and no server password
- [ ] A password-only attempt is refused with `Permission denied (publickey).`
- [ ] `sudo sshd -t` reports no errors and `ssh` + `nginx` services are active
- [ ] Your cloud security group also allows only the ports you intend to expose

### 💡 Hints / common mistakes

- **Never close your working SSH session until a second, key-only login is proven.** If you do lock
  yourself out, use your provider's web console or rescue mode to delete/fix
  `/etc/ssh/sshd_config.d/00-hardening.conf`, then `sudo sshd -t && sudo systemctl restart ssh`.
- SSH config is **first-match-wins**. A file that sorts earlier (like `00-hardening.conf`) beats one
  that sorts later (like `50-cloud-init.conf`); `sudo sshd -T` shows the real effective config, so
  trust that output, not just what you wrote.
- Ubuntu's SSH service unit is `ssh`, not `sshd`. The `sshd` binary is still what validates config:
  `sudo sshd -t` prints nothing when the file is valid (silence means success), and
  `sudo systemctl restart ssh` applies the change.
- `ufw` only controls the server's own firewall. Your cloud provider has a separate firewall/security
  group; open 80/443 there too, and keep databases private.
- Only copy the `.pub` file. Never share or upload `~/.ssh/id_ed25519`. Use `ss`, not the older
  `netstat` (which may not be installed).

**🚀 Stretch goal:** Add real **HTTPS** on 443. Point a domain's DNS `A` record at `SERVER_IP`, then:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com   # follow the prompts; renewal is automatic
```

Confirm `https://yourdomain.com` loads with a padlock and keep 80/443 allowed.

---

<a id="project-4"></a>
## ⏰ Project 4 — Automated Monitoring Agent

**Modules used:** 04, 06, 08, 10<br>
**Difficulty:** ⭐⭐⭐ · **Time:** ~2–3 hours

**What you'll build:** A Bash monitoring script that records `uptime`, memory, disk usage, and
listening sockets, raises a warning when any filesystem passes 80% full, and saves each check to a
dated report in `/var/log/monitor/`. A **systemd timer** runs it every hour, and you'll verify the
runs with `journalctl -u`.

**🧒 Explain it like I'm 5:** It's a nurse who visits the computer every hour, checks its
temperature and pulse, writes a dated note in a notebook, and shouts "red flag!" if the disk shelf is
more than 80% full.

### 🧰 What you need

- Ubuntu 24.04 in a **VM or cloud instance** with **systemd** running (recommended)
- `sudo` access
- Tools that come with Ubuntu: `bash`, `awk`, `df`, `free`, `ss`, `uptime`, `systemctl`, `journalctl`
- No email server or cloud account needed

> ℹ️ **WSL note:** WSL works only if systemd is enabled (recent WSL 2 supports it via `[boot]` →
> `systemd=true` in `/etc/wsl.conf`, followed by `wsl --shutdown`). If that sounds fiddly, use a VM.

### 🪜 Step-by-step plan

**Step 1 — Confirm systemd and the tools are available.**

```bash
sudo apt update
sudo apt install -y procps iproute2
ps -p 1 -o comm=          # should print: systemd
for c in df free awk ss uptime systemctl journalctl; do command -v "$c"; done
```

✅ **Check:** PID 1 says `systemd` and all six tool paths are printed. If PID 1 is `init` or `bash`,
you're likely in plain WSL without systemd — switch to a VM before continuing.

**Step 2 — Create the log folder with safe permissions.**

```bash
sudo install -d -m 750 -o root -g root /var/log/monitor
ls -ld /var/log/monitor   # expect: drwxr-x--- ... root root ... /var/log/monitor
```

**Step 3 — Write the monitoring script.**

```bash
sudo tee /usr/local/bin/monitor.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
# monitor.sh — record system health and warn about high disk usage.
set -euo pipefail

LOG_DIR="/var/log/monitor"
# Default limit is 80%. You can override it for safe testing:
#   sudo THRESHOLD=1 /usr/local/bin/monitor.sh
THRESHOLD="${THRESHOLD:-80}"
REPORT="$LOG_DIR/$(date '+%Y-%m-%d').log"

mkdir -p "$LOG_DIR"

# Check real filesystems (skip virtual ones), using POSIX format so lines don't wrap
alerts="$(df -P -x tmpfs -x devtmpfs -x squashfs -x overlay 2>/dev/null \
  | awk -v limit="$THRESHOLD" '
      NR > 1 {
        usage = $5
        gsub(/%/, "", usage)
        if (usage + 0 > limit) print $1 " on " $6 " is " usage "% full"
      }')"

{
  echo "============================================================"
  echo "Host: $(hostname) | Time: $(date '+%F %T %Z')"
  echo "---- uptime ----"
  uptime
  echo "---- memory (free -h) ----"
  free -h
  echo "---- disk (df -h) ----"
  df -h
  echo "---- listening sockets (ss -tulnp) ----"
  ss -tulnp
  if [[ -n "$alerts" ]]; then
    echo "!!!! WARNING: disk usage over ${THRESHOLD}% !!!!"
    printf '%s\n' "$alerts"
  else
    echo "OK: all checked filesystems are at or below ${THRESHOLD}%."
  fi
  echo
} | tee -a "$REPORT"
EOF

sudo chmod 755 /usr/local/bin/monitor.sh
sudo bash -n /usr/local/bin/monitor.sh   # syntax check: no output means OK
```

How it works: the `awk` line reads `df` columns — `$5` is `Use%` and `$6` is the mount point — strips
the `%`, and prints any filesystem above your limit. The final `{ ... } | tee -a "$REPORT"` block
sends the report to your screen **and** appends it to today's dated log file (which is also how the
output reaches the systemd journal).

**Step 4 — Test the script, including a safe warning test.**

```bash
sudo /usr/local/bin/monitor.sh
sudo ls -l /var/log/monitor
sudo tail -n 25 "/var/log/monitor/$(date +%F).log"
```

✅ **Check:** the output has all four sections (`uptime`, `free -h`, `df -h`, `ss -tulnp`) and ends
with either `OK: all checked filesystems...` or a warning.

Now trigger the warning **without filling your disk** by lowering the threshold:

```bash
sudo THRESHOLD=1 /usr/local/bin/monitor.sh | grep -A5 'WARNING'
```

✅ **Check:** you see `WARNING: disk usage over 1%` followed by your filesystem line(s). The scheduled
job uses the default `80` because no override is passed. (If your root disk is genuinely over 80%,
you can verify with `df -h /` — the normal run should warn too.)

**Step 5 — Create the systemd service.**

```bash
sudo tee /etc/systemd/system/monitor.service >/dev/null <<'EOF'
[Unit]
Description=Hourly system health check (monitor.sh)
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/monitor.sh
User=root
Nice=10
EOF
```

**Step 6 — Create the hourly timer.**

```bash
sudo tee /etc/systemd/system/monitor.timer >/dev/null <<'EOF'
[Unit]
Description=Run monitor.service every hour

[Timer]
OnCalendar=hourly
Persistent=true
RandomizedDelaySec=30

[Install]
WantedBy=timers.target
EOF
```

`OnCalendar=hourly` means the top of every hour. `Persistent=true` catches up on a missed run after
downtime, and `RandomizedDelaySec=30` adds a small random delay so many machines don't stampede at
once. The `.timer` unit is the alarm clock; the `.service` unit is the job it wakes up.

**Step 7 — Enable the timer and verify it.**

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now monitor.timer
systemctl list-timers --all | grep monitor
systemctl status monitor.timer --no-pager
```

✅ **Check:** `list-timers` shows `monitor.timer` with a `NEXT` time at the top of an hour
(`LEFT` less than 1 hour). Now run the service once by hand and read the journal:

```bash
sudo systemctl start monitor.service
systemctl status monitor.service --no-pager
sudo journalctl -u monitor.service -n 40 --no-pager
```

✅ **Check:** the journal contains your latest health report, and the service shows
`status=0/SUCCESS`. For `Type=oneshot` services, `inactive (dead)` **after** finishing is normal — it
only means the one-shot run completed.

**Step 8 — Prove the timer itself fires (temporary fast test).**

```bash
# Temporarily switch to every minute
sudo sed -i 's/^OnCalendar=hourly/OnCalendar=minutely/' /etc/systemd/system/monitor.timer
sudo systemctl daemon-reload
sudo systemctl restart monitor.timer

# Wait 1–2 minutes, then check the journal and the report file
sudo journalctl -u monitor.service --since '2 minutes ago' --no-pager
sudo tail -n 30 "/var/log/monitor/$(date +%F).log"
```

✅ **Check:** after 1–2 minutes there is a fresh run in the journal **and** a new block in today's log.
Immediately switch it back to hourly so it doesn't keep running every minute:

```bash
sudo sed -i 's/^OnCalendar=minutely/OnCalendar=hourly/' /etc/systemd/system/monitor.timer
sudo systemctl daemon-reload
sudo systemctl restart monitor.timer
systemctl list-timers --all | grep monitor
```

Now leave the machine running so the hourly timer builds up reports. Wait a week (or a day, for a
shorter demo), then show history with:

```bash
sudo ls -lh /var/log/monitor/
sudo bash -c "grep -H 'WARNING' /var/log/monitor/*.log"
sudo journalctl -u monitor.service --since '7 days ago' --no-pager | tail -n 40
```

### ✅ Done when

- [ ] `/var/log/monitor/YYYY-MM-DD.log` exists and new blocks are appended each run
- [ ] Every block contains `uptime`, `free -h`, `df -h`, and `ss -tulnp`
- [ ] `THRESHOLD=1` test logs a warning; normal runs warn only above 80%
- [ ] `monitor.timer` is enabled and `systemctl list-timers` shows it with a next run time
- [ ] `journalctl -u monitor.service` shows successful runs, including one triggered by the timer
- [ ] The service finishes with `status=0/SUCCESS` and `bash -n` reports no syntax errors
- [ ] After running for a while (a full week is ideal), logs show hourly blocks and at least one alert
- [ ] You can show a full week of hourly reports with at least one disk warning

### 💡 Hints / common mistakes

- **systemd does not read your shell startup files.** Use absolute paths in `ExecStart` and put
  environment settings in the unit (`Environment=...`), not in `.bashrc`. For `Type=oneshot`, showing
  `inactive (dead)` after a run is fine if the result is `status=0/SUCCESS`; read
  `sudo journalctl -u monitor.service` (the service unit), not just the timer.
- Plain `df` includes virtual filesystems (tmpfs, snap squashfs loops) that can show 100% full and are
  not real disks. Use `df -P -x tmpfs -x devtmpfs -x squashfs`, and check a real mount with `df -h /`.
- Quote your heredoc delimiter (`<<'EOF'`) when creating scripts. Without quotes, `$REPORT` and `$(...)`
  are expanded **now** by the shell creating the file, and your script ends up empty or broken.
- On WSL, timers won't fire unless systemd is enabled and WSL is shut down/restarted; a VM is less
  surprising. Also, `/var/log/monitor` is root-owned, so run the script with `sudo` or via systemd,
  and use `sudo` for `ls`, `grep`, and `journalctl` when reading the protected logs.
- Never fill a real disk to 100% just to test an alert. Use the `THRESHOLD=1` override instead, and
  remember that the scheduled service uses the default `80` unless you add `Environment=THRESHOLD=...`
  to the unit.

**🚀 Stretch goal:** Keep `/var/log/monitor/` from growing forever. Create a logrotate rule:

```bash
sudo tee /etc/logrotate.d/monitor >/dev/null <<'EOF'
/var/log/monitor/*.log {
    weekly
    rotate 8
    compress
    missingok
    notifempty
}
EOF
sudo logrotate --debug /etc/logrotate.d/monitor
```

---

<a id="project-5"></a>
## 🐳 Project 5 — Containerized App

**Modules used:** 08, 10<br>
**Difficulty:** ⭐⭐ · **Time:** ~1.5–2 hours

**What you'll build:** A tiny static website packaged into a Docker image using a `Dockerfile`,
running as a container on host port `8080`. Then you'll start a second container (a Redis database),
put both on the same private Docker network, and prove they can talk to each other.

**🧒 Explain it like I'm 5:** A container is a **lunchbox** that holds your app and everything it
needs to run, so it works the same on any table (computer). You pack one lunchbox with a website and
put a second lunchbox (a little database) next to it — then you pass a note between them to prove
they're connected.

### 🧰 What you need

- Ubuntu 24.04 in a **VM** or **WSL 2** (with Docker installed — Step 1)
- Internet access to download container images
- `sudo` access (for installing Docker)
- Port `8080` free on your machine
- Optional: Docker Desktop on Windows with WSL integration enabled (then skip the install step)

### 🪜 Step-by-step plan

**Step 1 — Install Docker and prove it works.**

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
newgrp docker
docker --version
docker run --rm hello-world
```

✅ **Check:** you see `Hello from Docker!` in the output. `newgrp docker` applies the new group in your
current shell; if it doesn't help, log out and back in (or run `sudo docker ...`).

> 💡 **WSL without systemd:** if `systemctl` says systemd isn't running, try `sudo service docker start`,
> or use Docker Desktop's WSL integration. A VM is the smoothest experience for this project.

**Step 2 — Create the project folder and your web page.**

```bash
mkdir -p ~/projects/5-containerized-app
cd ~/projects/5-containerized-app

cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Containerized App</title>
  <style>
    body { font-family: system-ui, sans-serif; background: #0b2440; color: #f5f7fa;
           display: grid; place-items: center; min-height: 100vh; margin: 0; }
    main { background: #12355b; padding: 2rem 3rem; border-radius: 16px; text-align: center; }
    code { background: #0b2440; padding: .2rem .45rem; border-radius: 6px; }
  </style>
</head>
<body>
  <main>
    <h1>🐳 Hello from my containerized app!</h1>
    <p>Served by <code>nginx</code> inside Docker, mapped from host port
       <code>8080</code> to container port <code>80</code>.</p>
  </main>
</body>
</html>
EOF

ls -l index.html
```

**Step 3 — Write the `Dockerfile` (the recipe for your lunchbox).**

```bash
cat > Dockerfile <<'EOF'
# Official nginx image, Alpine edition (small and fast)
FROM nginx:stable-alpine

# Tiny network tool so we can test the link to the database container
RUN apk add --no-cache netcat-openbsd

# Copy our page over nginx's default start page
COPY index.html /usr/share/nginx/html/index.html
EOF

cat Dockerfile
```

Each line: `FROM` chooses the starting image, `RUN` installs one package inside the image during the
build, and `COPY` puts your file where nginx looks for it.

**Step 4 — Create a private network, build the image, and start the web container.**

```bash
docker network create appnet
docker build -t my-static-site:1.0 .
docker run -d --name web --network appnet -p 8080:80 my-static-site:1.0
docker ps
curl -I http://localhost:8080
```

- `-d` runs in the background, `--name web` names the container.
- `-p 8080:80` means "host port 8080 → container port 80".
- The `.` at the end of `docker build` means "use this folder's `Dockerfile`".

✅ **Check:** `docker ps` shows `web` with `0.0.0.0:8080->80/tcp`, and `curl -I` returns
`HTTP/1.1 200 OK` with `Server: nginx/...`. Open `http://localhost:8080` in your browser and see your
page. On a cloud VM, do **not** open port 8080 to the world — use an SSH tunnel from your local
machine instead:

```bash
ssh -L 8080:localhost:8080 ubuntu@SERVER_IP   # then browse http://localhost:8080 locally
```

**Step 5 — Start a second container: a Redis database on the same network.**

```bash
docker run -d --name cache --network appnet redis:7-alpine
docker ps
docker exec cache redis-cli ping
```

✅ **Check:** `docker ps` shows **both** `web` and `cache` running, and `redis-cli ping` prints
`PONG`. Redis is a small key-value database — perfect for practicing container networking.

**Step 6 — Prove the two containers can talk to each other.**

```bash
# 1) The web container resolves the database container's name using Docker DNS
docker exec web nslookup cache

# 2) Send a Redis PING from inside the web container over the private network
docker exec web sh -c "printf 'PING\r\n' | nc -w 2 -N cache 6379"
```

✅ **Check:** `nslookup` shows an address for `cache` (for example `172.x.x.x`), and the `nc` command
prints **`+PONG`**. That `+PONG` came from the Redis container listening on port 6379 — proof that
`web` can reach `cache` by name on the `appnet` network.

Why the custom network matters: containers on Docker's **default** bridge network can't reliably
find each other by name. On a user-defined network like `appnet`, Docker runs a built-in DNS server
so `cache` is a real hostname inside that network.

**Step 7 — Make it reproducible with `run.sh`.**

```bash
cat > run.sh <<'EOF'
#!/usr/bin/env bash
# run.sh — build and start the web + cache containers from scratch.
set -euo pipefail

# Build the image from the Dockerfile in this folder
docker build -t my-static-site:1.0 .

# Create the network if it doesn't exist yet (ignore "already exists")
docker network create appnet 2>/dev/null || true

# Remove old copies of OUR containers if they exist, so this script can be re-run
docker rm -f web cache >/dev/null 2>&1 || true

# Start both containers on the same user-defined network
docker run -d --name web --network appnet -p 8080:80 my-static-site:1.0
docker run -d --name cache --network appnet redis:7-alpine

echo "Web ready at http://localhost:8080"
docker ps --filter name=web --filter name=cache
EOF

chmod +x run.sh
./run.sh
curl -I http://localhost:8080
docker exec web sh -c "printf 'PING\r\n' | nc -w 2 -N cache 6379"
```

✅ **Check:** `run.sh` finishes without errors, `curl -I` still returns 200, and the Redis check still
prints `+PONG`. Because `run.sh` contains every command needed, anyone who clones your folder can start
the stack with `./run.sh` (or with the equivalent `docker build` / `docker run` commands in your
README). Test it from a fresh copy of the folder to simulate a new machine.

### ✅ Done when

- [ ] `docker --version` works and `docker run --rm hello-world` succeeds
- [ ] `Dockerfile` exists and `docker build -t my-static-site:1.0 .` completes
- [ ] `docker ps` shows `web` publishing `8080->80`, and your page loads at `http://localhost:8080`
- [ ] `cache` (Redis) is running on the same `appnet` network
- [ ] From inside `web`, `nc` to `cache:6379` returns `+PONG` and `nslookup cache` resolves
- [ ] `run.sh` starts both containers from scratch with one command
- [ ] A copy of the project folder on another machine (or after cleanup) runs with the documented commands
- [ ] You can explain what `-p 8080:80` and `--network appnet` do

### 💡 Hints / common mistakes

- `permission denied while trying to connect to the Docker daemon` means your shell hasn't picked up
  the `docker` group yet. Run `newgrp docker`, log out and back in, or prefix commands with `sudo`.
- If `docker build` or `docker run` fails because a name is already in use, inspect with
  `docker ps -a` and `docker network ls`. Clean up only your own lab resources:
  `docker rm -f web cache` and `docker network rm appnet`, then rerun `./run.sh`.
- `Bind for 0.0.0.0:8080 failed: port is already allocated` means another program uses 8080. Find it
  with `sudo ss -tulnp | grep 8080`, stop that program, or map a different host port like `-p 8081:80`.
- The web container can only reach the database by name (`cache`) because both joined `appnet`.
  Forgetting `--network appnet` gives `bad address 'cache'` or a name resolution failure.
- If `nc` prints nothing, check the container is running (`docker ps`), check both are on the same
  network (`docker network inspect appnet`), and look at logs with `docker logs cache` / `docker logs web`.
- On a cloud VM, `http://localhost:8080` in your **local** browser means your laptop, not the server.
  Use the SSH tunnel from Step 4 instead of exposing port 8080 publicly.

**🚀 Stretch goal:** Start the whole stack with **Docker Compose**. Create `compose.yaml`:

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"
  cache:
    image: redis:7-alpine
```

Install Compose if needed (`sudo apt install -y docker-compose-v2`), stop the manual containers with
`docker rm -f web cache`, then run `docker compose up -d --build` and `docker compose ps`. Open the
page and confirm the containers can still talk by name (`docker compose exec web ...`).

---

<a id="project-6"></a>
## 🛰️ Project 6 — Multi-Server Architecture (Advanced)

**Modules used:** all<br>
**Difficulty:** ⭐⭐⭐ · **Time:** ~4–6 hours (spread over a few sessions)

**What you'll build:** A miniature production stack on **two servers**: Server A runs a public nginx
website and Server B runs a private MariaDB database. Server A's script queries Server B, and the
result is published on the website — while the database is reachable **only** from Server A. One
Bash script configures both servers from scratch over SSH.

**🧒 Explain it like I'm 5:** Instead of one toy shop doing everything, you build two shops: a
**front counter** (web server) that customers can visit, and a **locked back storeroom** (database
server) that only the front counter's worker may enter. You write one instruction sheet (`deploy.sh`)
so you can rebuild both shops the same way every time.

### 🧰 What you need

- **Two Ubuntu 24.04 servers** that can reach each other on a private network:
  - **Cloud path (recommended):** two small cloud VMs (free tier is fine) in the **same VPC/private
    network**. You get stable private IPs and a real firewall (security group) for free.
  - **Local path (free, no cloud):** two VirtualBox/VMware Ubuntu VMs on a VirtualBox **NAT Network**
    (`10.0.0.0/24`) with private IPs such as `10.0.0.10` (web) and `10.0.0.11` (db). Add NAT port
    forwarding for SSH: host `2222` → web `22`, host `2223` → db `22` (and optionally host `8080` →
    web `80` so you can open the site from your PC).
- **A control machine** to run `deploy.sh`: your WSL/Linux/macOS terminal, or an optional **third VM**
  (the "admin" server). It needs `bash`, `ssh`, `scp`, and `openssl`.
- **SSH key access** from the control machine to both servers (the same `~/.ssh/id_ed25519` from
  Project 3 works — `ssh-copy-id` it to both servers).
- Cloud provider firewall/security group configured **before** you start:
  - Server A (web): allow TCP 22 from your admin IP, TCP 80 from the internet, TCP 443 if you plan HTTPS.
  - Server B (db): allow TCP 22 from your admin IP only, TCP 3306 **only from Server A's private IP**.
    Never open 3306 to `0.0.0.0/0`. Even better: give Server B **no public IP** and reach it through
    Server A as an SSH jump host (see the hints).
- **No Ansible required** — this guide uses plain Bash + SSH. Ansible is a stretch goal.

> 🧠 **Topology at a glance:**
> ```
>  [Your control machine / optional 3rd VM]
>        | SSH                    | SSH (admin)
>        v                        v
>  [Server A — web]  --3306-->  [Server B — database]
>   private 10.0.0.10            private 10.0.0.11
>   public HTTP :80              MariaDB listens on private IP only
>   public visitors              ufw allows 3306 ONLY from 10.0.0.10
> ```
> Replace `10.0.0.10` / `10.0.0.11` with **your** private IPs. On the local path, SSH through the
> forwarded ports (`127.0.0.1:2222` and `127.0.0.1:2223`) while the servers still talk to each other
> using their private `10.0.0.x` addresses.

> ⚠️ **SSH/firewall safety:** Keep an SSH session open on each server while running the scripts. Both
> setup scripts allow port 22 **before** enabling `ufw`, so you should not lock yourself out — but
> always verify you can open a new SSH connection before closing an old one.

### 🪜 Step-by-step plan

**Step 1 — Prepare the two servers and test SSH from the control machine.**

Make a folder on your control machine:

```bash
mkdir -p ~/projects/6-multi-server/scripts
cd ~/projects/6-multi-server
```

Install your public key on both servers (adjust hosts/ports to your lab):

```bash
# Cloud example (direct SSH to each server)
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@WEB_PUBLIC_IP
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@DB_PUBLIC_IP

# Local VirtualBox example (through NAT port forwarding)
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 ubuntu@127.0.0.1
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2223 ubuntu@127.0.0.1

# Prove key login works and note each server's private IP
ssh ubuntu@WEB_PUBLIC_IP 'hostname; hostname -I'
ssh ubuntu@DB_PUBLIC_IP  'hostname; hostname -I'
```

✅ **Check:** both SSH commands log in without a password and `hostname -I` shows the private IPs
(for example `10.0.0.10` and `10.0.0.11`). Write those two private IPs down — you'll paste them into
`deploy.sh`. If you're using cloud VMs, keep the security group rules from "What you need" ready.

> 💡 **If Server B has no public IP:** you can't reach it directly from your laptop. Either SSH to
> Server B *through* Server A (`ssh -J ubuntu@WEB_PUBLIC_IP ubuntu@10.0.0.11`) or add a `ProxyJump`
> block to `~/.ssh/config` and use that alias as `DB_SSH`. If you're just starting out, giving both
> cloud VMs a public IP temporarily (with port 3306 closed to the world) is simpler for the lab.

Allow the servers to reach each other on the private network. On cloud VMs, the security group on
Server B must allow **TCP 3306 from Server A's private IP or security group** (the `ufw` inside Server
B will add a second lock). On local VirtualBox, both VMs on the same NAT Network can reach each other.

**Step 2 — Write the database server script (`scripts/db-setup.sh`).**

```bash
nano scripts/db-setup.sh
```

Paste this, save, and exit:

```bash
#!/usr/bin/env bash
# Runs on Server B (database) as root.
# Needs: WEB_PRIVATE_IP, DB_PRIVATE_IP, DB_PASSWORD
set -euo pipefail

: "${WEB_PRIVATE_IP:?Set WEB_PRIVATE_IP to the private IP of Server A}"
: "${DB_PRIVATE_IP:?Set DB_PRIVATE_IP to the private IP of Server B}"
: "${DB_PASSWORD:?Set DB_PASSWORD}"

export DEBIAN_FRONTEND=noninteractive
apt-get update -y
apt-get install -y mariadb-server ufw

# Listen ONLY on Server B's private IP (not 0.0.0.0)
sed -i "s/^bind-address.*/bind-address = ${DB_PRIVATE_IP}/" \
  /etc/mysql/mariadb.conf.d/50-server.cnf

# Firewall: allow admin SSH, and MariaDB ONLY from Server A's private IP
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow from "$WEB_PRIVATE_IP" to any port 3306 proto tcp
ufw --force enable

systemctl enable --now mariadb
systemctl restart mariadb

# Create the database, a limited user for Server A, and one seed row
mysql <<SQL
CREATE DATABASE IF NOT EXISTS appdb;
CREATE USER IF NOT EXISTS 'appuser'@'${WEB_PRIVATE_IP}' IDENTIFIED BY '${DB_PASSWORD}';
ALTER USER 'appuser'@'${WEB_PRIVATE_IP}' IDENTIFIED BY '${DB_PASSWORD}';
GRANT SELECT ON appdb.* TO 'appuser'@'${WEB_PRIVATE_IP}';
FLUSH PRIVILEGES;
USE appdb;
CREATE TABLE IF NOT EXISTS visits (
  id INT AUTO_INCREMENT PRIMARY KEY,
  message VARCHAR(100) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO visits (message)
SELECT 'hello from the database server' FROM DUAL
WHERE NOT EXISTS (SELECT 1 FROM visits);
SQL
```

What's happening: `bind-address` keeps MariaDB off the public interface; `ufw` only lets Server A's
private IP touch port 3306; and `appuser` is a **read-only** account created for Server A's IP address
only. The `INSERT ... WHERE NOT EXISTS` makes reruns safe.

**Step 3 — Write the web server script (`scripts/web-setup.sh`).**

```bash
nano scripts/web-setup.sh
```

Paste this, save, and exit:

```bash
#!/usr/bin/env bash
# Runs on Server A (web) as root.
# Needs: DB_PRIVATE_IP, DB_PASSWORD
set -euo pipefail

: "${DB_PRIVATE_IP:?Set DB_PRIVATE_IP to the private IP of Server B}"
: "${DB_PASSWORD:?Set DB_PASSWORD}"

export DEBIAN_FRONTEND=noninteractive
apt-get update -y
apt-get install -y nginx mariadb-client ufw cron

# Firewall: admin SSH + public HTTP. No database port is opened here.
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow 80/tcp
ufw --force enable

# Connection details for the status script (root-only)
printf 'DB_HOST=%s\nDB_PASSWORD=%s\n' "$DB_PRIVATE_IP" "$DB_PASSWORD" > /etc/db-status.env
chmod 600 /etc/db-status.env

# Small script: ask Server B for the latest row and publish the answer
cat > /usr/local/bin/db-status.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail

source /etc/db-status.env
OUT="/var/www/html/db-status.txt"

if result="$(mariadb --connect-timeout=5 -h "$DB_HOST" -u appuser -p"$DB_PASSWORD" \
      -N -B appdb -e 'SELECT message FROM visits ORDER BY id DESC LIMIT 1;' 2>/dev/null)"; then
  msg="OK: $result"
else
  msg="ERROR: database unreachable"
fi

printf '%s\n' "$msg" | tee "$OUT"
chmod 644 "$OUT"
SCRIPT
chmod 750 /usr/local/bin/db-status.sh

# Simple public landing page linking to the database status
cat > /var/www/html/index.html <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Multi-Server Demo</title></head>
<body>
  <h1>Server A (web) is alive 🎉</h1>
  <p>This page is served by nginx. Database status:
     <a href="/db-status.txt">/db-status.txt</a></p>
</body>
</html>
HTML
chown www-data:www-data /var/www/html/index.html
chmod 644 /var/www/html/index.html

# Refresh db-status.txt every minute using cron
cat > /etc/cron.d/db-status <<'CRON'
SHELL=/bin/bash
* * * * * root /usr/local/bin/db-status.sh >/dev/null 2>&1
CRON
chmod 644 /etc/cron.d/db-status

systemctl enable --now nginx
systemctl enable --now cron
/usr/local/bin/db-status.sh
```

**Step 4 — Write the one-command control script (`deploy.sh`).**

```bash
nano deploy.sh
```

Paste this, then **edit the six values at the top** to match your lab:

```bash
#!/usr/bin/env bash
# deploy.sh — configure Server B (db) and Server A (web) from scratch over SSH.
# Run this from your control machine.
set -euo pipefail

# ---------------------------------------------------------------------
# 1) EDIT THESE VALUES FOR YOUR LAB
# ---------------------------------------------------------------------
WEB_SSH="ubuntu@WEB_PUBLIC_IP"   # cloud: public IP; local VM: ubuntu@127.0.0.1
DB_SSH="ubuntu@DB_PUBLIC_IP"     # cloud: public IP or jump-host alias; local VM: ubuntu@127.0.0.1
WEB_PORT=22                      # use 2222 for local VM port forwarding
DB_PORT=22                       # use 2223 for local VM port forwarding
WEB_PRIVATE_IP="10.0.0.10"       # Server A's private IP inside the lab network
DB_PRIVATE_IP="10.0.0.11"        # Server B's private IP inside the lab network

# Throwaway lab password (hex = safe characters, no quotes/spaces)
DB_PASSWORD="${DB_PASSWORD:-$(openssl rand -hex 16)}"
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"

echo "==> Copying setup scripts to both servers"
scp -P "$DB_PORT"  "$SCRIPT_DIR/scripts/db-setup.sh"  "$DB_SSH:/tmp/db-setup.sh"
scp -P "$WEB_PORT" "$SCRIPT_DIR/scripts/web-setup.sh" "$WEB_SSH:/tmp/web-setup.sh"

echo "==> Configuring Server B (database) on $DB_PRIVATE_IP"
ssh -t -p "$DB_PORT" "$DB_SSH" \
  "sudo WEB_PRIVATE_IP='$WEB_PRIVATE_IP' DB_PRIVATE_IP='$DB_PRIVATE_IP' DB_PASSWORD='$DB_PASSWORD' bash /tmp/db-setup.sh"

echo "==> Configuring Server A (web) on $WEB_PRIVATE_IP"
ssh -t -p "$WEB_PORT" "$WEB_SSH" \
  "sudo DB_PRIVATE_IP='$DB_PRIVATE_IP' DB_PASSWORD='$DB_PASSWORD' bash /tmp/web-setup.sh"

echo "==> Deployment finished!"
echo "Open http://<Server-A-public-IP>/ and http://<Server-A-public-IP>/db-status.txt"
```

**Example values for a local VirtualBox NAT Network** (replace the block at the top):

```bash
WEB_SSH="ubuntu@127.0.0.1"
DB_SSH="ubuntu@127.0.0.1"
WEB_PORT=2222
DB_PORT=2223
WEB_PRIVATE_IP="10.0.0.10"
DB_PRIVATE_IP="10.0.0.11"
```

Why the two sets of addresses? Your **control machine** reaches the local VMs through forwarded ports
on `127.0.0.1`, while the VMs talk to **each other** over their private `10.0.0.x` addresses. Cloud VMs
usually use the public IP for SSH from your control machine and private IPs for server-to-server
traffic. Both scripts are sent with `scp` and then run with `sudo` over SSH.

**Step 5 — Syntax-check and run the one-command deploy.**

```bash
chmod +x deploy.sh scripts/db-setup.sh scripts/web-setup.sh
bash -n deploy.sh && bash -n scripts/db-setup.sh && bash -n scripts/web-setup.sh
./deploy.sh
```

> ⚠️ **Keep an SSH session open to each server** if you can, and test a fresh `ssh` login after the
> deploy finishes. Both scripts add `ufw allow 22/tcp` **before** `ufw --force enable`, so SSH should
> stay available. Cloud security groups must also allow port 22 from your IP.

✅ **Check:** the script finishes with `Deployment finished!`. You'll see a final line from Server A
like `OK: hello from the database server`. This may take a few minutes while `apt` installs packages
on both servers; if `sudo` asks for a password, type it at the prompt.

**Step 6 — Verify the website and the web → database link.**

From your control machine (use your real web public IP, or `http://127.0.0.1:8080` for the local VM
port-forward setup):

```bash
curl -s http://WEB_PUBLIC_IP/ | head -n 8
curl -s http://WEB_PUBLIC_IP/db-status.txt
```

✅ **Check:** the first command shows your `<h1>Server A (web) is alive 🎉</h1>` page, and the second
prints:

```text
OK: hello from the database server
```

Now prove the link is live, not a one-time copy:

```bash
# On Server B: change the message in the database
sudo mariadb appdb -e "UPDATE visits SET message='updated from Server B' ORDER BY id DESC LIMIT 1;"

# On Server A: trigger the script immediately (cron would also refresh it within a minute)
sudo /usr/local/bin/db-status.sh

# From your control machine: check the public result again
curl -s http://WEB_PUBLIC_IP/db-status.txt
```

✅ **Check:** the page now returns `OK: updated from Server B`. That proves nginx served a file that
Server A generated by querying Server B's database — the full chain works.

**Step 7 — Prove the database is private and only Server A can reach it.**

Run these **on Server B**:

```bash
sudo ss -tlnp | grep 3306
sudo ufw status verbose
```

✅ **Check:** `ss` shows MariaDB listening on `10.0.0.11:3306` (your Server B private IP), **not** on
`0.0.0.0:3306`. `ufw status` shows `3306/tcp ALLOW IN` with source `<WEB_PRIVATE_IP>` only, plus
`22/tcp` for SSH.

Run this **on Server A** to confirm it can reach the database port:

```bash
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/10.0.0.11/3306' && echo "Server A can reach the database ✅"
```

And from a machine **outside** the private network (your control machine, using Server B's public IP
if it has one) the database port must **not** work:

```bash
# Replace DB_PUBLIC_IP with Server B's real public IP
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/DB_PUBLIC_IP/3306' 2>/dev/null \
  && echo "OPEN — fix your cloud security group!" || echo "BLOCKED from outside ✅"
```

✅ **Check:** Server A's test succeeds and the outside test prints `BLOCKED from outside ✅` (a timeout
or refusal both count as blocked). On cloud VMs, make sure the provider security group also allows
3306 **only** from Server A's private IP — `ufw` inside the VM is a second lock, not the only one.

**Step 8 — Prove the stack is reproducible from scratch.**

The real test: create **fresh** Ubuntu VMs (or revert your VM snapshots), update the IP values in
`deploy.sh`, and run `./deploy.sh` again. Nothing should need to be typed by hand on either server.
Re-running against existing servers is also safe: packages, nginx files, cron, and the database user
are created or updated idempotently.

✅ **Check:** the single command `./deploy.sh` brings a fresh pair of servers all the way to
`OK: hello from the database server`.

### ✅ Done when

- [ ] `./deploy.sh` runs from your control machine against both servers and finishes with exit code 0
- [ ] `http://<Server-A-public-IP>/` loads your landing page, and `/db-status.txt` shows `OK: hello from the database server`
- [ ] Updating the message in MariaDB on Server B appears on Server A's `/db-status.txt` within a minute
- [ ] MariaDB on Server B listens only on its private IP, and `ufw` allows 3306 only from Server A's private IP
- [ ] Server A reaches Server B on 3306, while 3306 is blocked/timed out from outside
- [ ] The cloud security group (if used) also restricts 3306 to Server A's private IP / security group
- [ ] A fresh pair of servers is fully configured by running the same one script again
- [ ] No password, private key, or cloud credential is committed to Git (the deploy script generates its throwaway DB password at runtime)

### 💡 Hints / common mistakes

- **`ERROR: database unreachable`** is usually networking, not SQL. Check, in order: the private IPs
  in `deploy.sh` match `hostname -I` on each VM; `sudo ss -tlnp | grep 3306` on Server B shows the
  private IP; `sudo ufw status` on Server B allows 3306 from Server A's IP; cloud security groups allow
  3306 from Server A; and Server A's own firewall (`sudo ufw status`) is not blocking outgoing traffic
  (`default allow outgoing`). Check `sudo journalctl -u mariadb -n 30 --no-pager` on Server B.
- **Keep server-to-server addresses separate from control-machine addresses.** `WEB_SSH`/`DB_SSH` are
  how *you* reach the servers (public IPs, a jump-host alias, or `127.0.0.1` with forwarded ports),
  while `WEB_PRIVATE_IP`/`DB_PRIVATE_IP` are the `10.0.0.x` addresses the servers use to talk to each
  other. SSH uses lowercase `-p`, SCP uses uppercase `-P`; the script handles both. If `sudo` asks for
  a password, run `./deploy.sh` interactively — the script uses `ssh -t` so the prompt works.
- **Server B has no public IP?** You can still reach it through Server A as a jump host, for example
  `ssh -J ubuntu@WEB_PUBLIC_IP ubuntu@10.0.0.11`, or add a `ProxyJump` entry in `~/.ssh/config` and use
  those host aliases for `WEB_SSH` / `DB_SSH`. This is the most realistic setup.
- **Never expose 3306 to `0.0.0.0/0`.** If you do it by accident during testing, remove that security
  group rule immediately. Also restrict admin SSH (port 22) to your own IP in the cloud firewall when
  possible. Keep the database password out of Git; the script generates a random hex password with
  `openssl rand -hex 16`.

**🚀 Stretch goal:** Put the setup into **Ansible**. Create `inventory.ini`:

```ini
[web]
web ansible_host=10.0.0.10 ansible_user=ubuntu

[db]
db ansible_host=10.0.0.11 ansible_user=ubuntu
```

Then run ad-hoc Ansible commands first (`ansible all -m ping`, `ansible db -m apt -a "name=ufw state=present" -b`)
and gradually move the steps from `scripts/db-setup.sh` and `scripts/web-setup.sh` into a single
`playbook.yml` run with `ansible-playbook -i inventory.ini playbook.yml --ask-become-pass`.

---

<a id="showcase"></a>
## 📁 How to showcase your work

Treat each finished project like a tiny open-source repo. Suggested layout (put these folders under
`projects/` in your fork of the course):

```text
projects/
├── README.md
├── 1-personal-sysadmin/
│   ├── README.md
│   ├── backup-docs.sh
│   └── screenshots/backup-log.png
├── 2-log-analysis/
│   ├── README.md
│   ├── generate-logs.sh
│   ├── analyze.sh
│   └── report.txt
├── 3-web-server/
│   ├── README.md
│   ├── index.html
│   └── screenshots/secure-server.png
├── 4-monitoring-agent/
│   ├── README.md
│   ├── monitor.sh
│   └── screenshots/timer-journal.png
├── 5-containerized-app/
│   ├── README.md
│   ├── Dockerfile
│   ├── index.html
│   └── run.sh
└── 6-multi-server/
    ├── README.md
    ├── deploy.sh
    └── scripts/
        ├── db-setup.sh
        └── web-setup.sh
```

**Write a clear project `README.md`** using this template:

````markdown
# Project N — Title

## What it does
One or two plain-English sentences about the problem it solves.

## Requirements
- Ubuntu 24.04 (VM / WSL / cloud)
- Packages: nginx, ufw, ...

## How to run
```bash
./run.sh   # or the exact commands needed
```

## What I learned
- One line per skill you practiced.

## Sample output / screenshots
Paste a short text output block and add 1–2 terminal/browser screenshots.
````

**What to include as proof:**

- **Screenshots or sample output:** readable terminal text or screenshots. For Project 3 show the
  browser page, `sudo ufw status verbose`, and `sudo sshd -T | grep -i passwordauthentication`. For
  Project 4 show `systemctl list-timers` and a `journalctl -u monitor.service` snippet. For Project 6
  show the topology diagram, `/db-status.txt`, and `ufw status` on Server B.
- **A short "What I learned / What broke" section:** mistakes you fixed are gold — they show real
  understanding.
- **No secrets:** remove passwords, private keys (`id_ed25519`), cloud credentials, and any personal
  data. Lab/private IPs like `10.0.0.x` and documentation IPs are fine; redact your real public IP if
  you prefer.

**Commit and open a pull request:**

```bash
# Run from the root of your fork/clone of Basic-Linux
git checkout -b project-3-web-server
git add projects/3-web-server/
git status
git commit -m "Add Project 3: deployed and secured nginx web server"
git push -u origin project-3-web-server
```

Then open the repository on GitHub and click **Compare & pull request**. Describe what you built,
how you tested it, and what you learned. See [CONTRIBUTING.md](../CONTRIBUTING.md) for the full
guidelines.

> 🎉 **Community challenge:** make a pull request with your finished Project 3 or Project 5 and it may
> be featured here as a reference implementation for other learners.

---

**You've reached the end of the path. 🐧 You are now a confident, hands-on Linux user — keep building, keep breaking, keep learning!**
