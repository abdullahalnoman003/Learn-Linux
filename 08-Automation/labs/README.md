# 🧪 Module 08 Labs — Automation

These labs match [Module 08 — Automation](../README.md). You'll schedule harmless "hello" jobs and
then remove them so your system stays clean.

```bash
mkdir -p ~/linux-practice/lab08
```

> 🐧 **WSL users:** cron often isn't started automatically. Check with `sudo service cron status` and
> start it with `sudo service cron start` if needed.

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Cron decoder](#lab-01--cron-decoder) | reading cron schedules | ⭐ |
| [02 — First cron job](#lab-02--first-cron-job) | `crontab -e`, logs | ⭐⭐ |
| [03 — Backup robot](#lab-03--backup-robot) | script + schedule + cleanup | ⭐⭐ |
| [04 — Systemd timer](#lab-04--systemd-timer) | `.timer` + `.service` | ⭐⭐⭐ |

---

## Lab 01 — Cron decoder

**Goal:** Translate five cron expressions into plain English.

| # | Expression | What does it mean? |
|---|------------|--------------------|
| 1 | `*/10 * * * *` | ? |
| 2 | `0 3 * * *` | ? |
| 3 | `15 14 1 * *` | ? |
| 4 | `0 22 * * 1-5` | ? |
| 5 | `30 6 * * 0` | ? |

<details><summary>Show answers</summary>

1. Every 10 minutes (`*/10` in the minute field).
2. Every day at **03:00** (3 AM).
3. At **14:15 on the 1st day of every month**.
4. At **22:00 (10 PM), Monday through Friday**.
5. At **06:30 on Sunday** (`0` = Sunday).

</details>

**Check yourself:** You can explain the five fields: minute, hour, day-of-month, month, day-of-week. ✅

---

## Lab 02 — First cron job

**Goal:** Make cron write a line to a log every minute, confirm it works, then remove it.

**Steps:**

1. Create a tiny script:
   ```bash
   cat > ~/linux-practice/lab08/hello-cron.sh <<'EOF'
   #!/bin/bash
   echo "$(date) — hello from cron" >> "$HOME/linux-practice/lab08/cron.log"
   EOF
   chmod +x ~/linux-practice/lab08/hello-cron.sh
   ```
2. Find your absolute path (copy the output):
   ```bash
   echo "$HOME/linux-practice/lab08/hello-cron.sh"
   ```
3. Open your crontab in nano:
   ```bash
   EDITOR=nano crontab -e
   ```
   Add this line (replace `/home/YOURNAME` with your real path from step 2):
   ```text
   * * * * * /home/YOURNAME/linux-practice/lab08/hello-cron.sh >> /home/YOURNAME/linux-practice/lab08/cron-errors.log 2>&1
   ```
   Save with <kbd>Ctrl</kbd>+<kbd>O</kbd>, <kbd>Enter</kbd>, exit with <kbd>Ctrl</kbd>+<kbd>X</kbd>.
4. Verify the entry: `crontab -l`.
5. Wait up to one minute, then check the log: `cat ~/linux-practice/lab08/cron.log`.
6. Remove the job with `EDITOR=nano crontab -e` (delete the line, save & exit). If this is your only
   cron job and you're sure, `crontab -r` removes all of them. Confirm `crontab -l`.

**Hint:** If nothing appears after 2 minutes, check `cron-errors.log` and make sure the script is executable
and contains absolute paths. On WSL, ensure cron is running (`sudo service cron start`).

<details><summary>Show solution</summary>

```bash
cat > ~/linux-practice/lab08/hello-cron.sh <<'EOF'
#!/bin/bash
echo "$(date) — hello from cron" >> "$HOME/linux-practice/lab08/cron.log"
EOF
chmod +x ~/linux-practice/lab08/hello-cron.sh
echo "$HOME/linux-practice/lab08/hello-cron.sh"   # copy this path
EDITOR=nano crontab -e                             # add the * * * * * line, save & exit
crontab -l
sleep 65
cat ~/linux-practice/lab08/cron.log
EDITOR=nano crontab -e                             # delete the line, save & exit
crontab -l
```

</details>

**Check yourself:** `cron.log` has at least one dated "hello from cron" line, and the crontab is clean again. ✅

---

## Lab 03 — Backup robot

**Goal:** Write a realistic backup script and test it by hand before scheduling it.

**Steps:**

1. Create something to back up:
   ```bash
   mkdir -p ~/linux-practice/lab08/notes
   echo "Linux note 1" > ~/linux-practice/lab08/notes/one.txt
   echo "Linux note 2" > ~/linux-practice/lab08/notes/two.txt
   ```
2. Create the backup script:
   ```bash
   cat > ~/linux-practice/lab08/backup.sh <<'EOF'
   #!/bin/bash
   set -e
   SRC="$HOME/linux-practice/lab08/notes"
   DEST="$HOME/linux-practice/lab08/backups"
   mkdir -p "$DEST"
   STAMP=$(date +%Y-%m-%d_%H-%M-%S)
   tar -czf "$DEST/notes-$STAMP.tar.gz" -C "$HOME/linux-practice/lab08" notes
   echo "$(date) — backup created: notes-$STAMP.tar.gz"
   EOF
   chmod +x ~/linux-practice/lab08/backup.sh
   ```
3. Run it manually: `~/linux-practice/lab08/backup.sh`.
4. List backups: `ls -lh ~/linux-practice/lab08/backups/`.
5. **Optional schedule:** add a line to `EDITOR=nano crontab -e` to run it every day at 02:30:
   ```text
   30 2 * * * /home/YOURNAME/linux-practice/lab08/backup.sh >> /home/YOURNAME/linux-practice/lab08/backup.log 2>&1
   ```
   Remove it after you've checked `crontab -l` (keep your system tidy).

**Hint:** `set -e` stops the script if any command fails. `-C dir` tells `tar` where to run from.

<details><summary>Show solution</summary>

```bash
mkdir -p ~/linux-practice/lab08/notes
echo "Linux note 1" > ~/linux-practice/lab08/notes/one.txt
echo "Linux note 2" > ~/linux-practice/lab08/notes/two.txt

cat > ~/linux-practice/lab08/backup.sh <<'EOF'
#!/bin/bash
set -e
SRC="$HOME/linux-practice/lab08/notes"
DEST="$HOME/linux-practice/lab08/backups"
mkdir -p "$DEST"
STAMP=$(date +%Y-%m-%d_%H-%M-%S)
tar -czf "$DEST/notes-$STAMP.tar.gz" -C "$HOME/linux-practice/lab08" notes
echo "$(date) — backup created: notes-$STAMP.tar.gz"
EOF
chmod +x ~/linux-practice/lab08/backup.sh
~/linux-practice/lab08/backup.sh
ls -lh ~/linux-practice/lab08/backups/
# inspect contents:
tar -tzf ~/linux-practice/lab08/backups/notes-*.tar.gz
```

</details>

**Check yourself:** A `notes-<date>.tar.gz` file exists and contains `notes/one.txt` and `notes/two.txt`. ✅

---

## Lab 04 — Systemd timer

**Goal:** Run a job every minute using a `.timer` and `.service` pair. *(Advanced — needs systemd; skip on WSL if `ps -p 1 -o comm=` isn't `systemd`.)*

**Steps:**

1. Check that systemd is PID 1: `ps -p 1 -o comm=` should print `systemd`.
2. Create the job script:
   ```bash
   cat > ~/linux-practice/lab08/timer-job.sh <<'EOF'
   #!/bin/bash
   echo "$(date) — systemd timer ran" >> "$HOME/linux-practice/lab08/timer.log"
   EOF
   chmod +x ~/linux-practice/lab08/timer-job.sh
   ```
3. Create the service (the *what*):
   ```bash
   sudo tee /etc/systemd/system/hello-timer.service > /dev/null <<EOF
   [Unit]
   Description=Hello timer job

   [Service]
   Type=oneshot
   ExecStart=$HOME/linux-practice/lab08/timer-job.sh

   [Install]
   WantedBy=multi-user.target
   EOF
   ```
4. Create the timer (the *when*):
   ```bash
   sudo tee /etc/systemd/system/hello-timer.timer > /dev/null <<EOF
   [Unit]
   Description=Run hello-timer every minute

   [Timer]
   OnCalendar=minutely
   Persistent=true

   [Install]
   WantedBy=timers.target
   EOF
   ```
5. Load and start it:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now hello-timer.timer
   systemctl list-timers --all | grep hello
   ```
6. Wait ~1 minute, then check:
   ```bash
   cat ~/linux-practice/lab08/timer.log
   journalctl -u hello-timer.service -n 20 --no-pager
   ```
7. **Clean up:**
   ```bash
   sudo systemctl disable --now hello-timer.timer
   sudo rm /etc/systemd/system/hello-timer.timer /etc/systemd/system/hello-timer.service
   sudo systemctl daemon-reload
   ```

**Hint:** The names `hello-timer.timer` and `hello-timer.service` must match (same base name) for the
timer to trigger the service.

<details><summary>Show solution</summary>

The commands above are the complete solution. Key checks:

```bash
ps -p 1 -o comm=                       # systemd
systemctl list-timers --all | grep hello
journalctl -u hello-timer.service -n 20 --no-pager
```

If `list-timers` shows no `hello-timer`, re-run `sudo systemctl daemon-reload` and check for typos in
`ExecStart=` (must be an absolute path).

</details>

**Check yourself:** `timer.log` contains a dated line, and after cleanup `systemctl list-timers | grep hello` shows nothing. ✅

---

🎉 **Great work!** Continue with [Module 09 — Security & Hardening](../../09-Security/README.md).
