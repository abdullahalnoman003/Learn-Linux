# ⏰ Module 08 — Automation

> **Goal:** Let the system do routine work for you with `cron`, systemd timers, and scheduled scripts.

---

## ✅ You'll learn

- Schedule recurring jobs with `cron` and `crontab`
- Understand the cron time format
- Use systemd **timers** (the modern alternative)
- Combine scripts + scheduling into real automations

---

## 🧒 Explain it like I'm 5

Automation is like having a **little robot helper with an alarm clock**.

- You write a **script** (Module 04) = a recipe of what to do.
- You give the robot an **alarm clock** = a schedule (when to do it).
- Every time the alarm rings, the robot follows the recipe **without you remembering**.
- **`cron`** is the classic alarm clock; **systemd timers** are the newer, smarter alarm clock
  (it writes a diary in `journalctl` and can catch up on missed alarms after a reboot).

Example: every night at 2:30 AM the robot packs your Documents folder into a zip-style backup. You sleep. 😴

---

## ⏱️ `cron` — schedules jobs

`cron` is a service that runs commands at scheduled times. Each user can have their own schedule called
a **crontab**.

```bash
crontab -e          # edit your cron jobs (opens the editor)
crontab -l          # list your cron jobs
crontab -r          # remove all your cron jobs
```

### The cron time format

A cron line has **5 time fields** then the command:

```
*   *   *   *   *   command
│   │   │   │   │
│   │   │   │   └── day of week (0-6, Sunday=0)
│   │   │   └────── month (1-12)
│   │   └────────── day of month (1-31)
│   └────────────── hour (0-23)
└────────────────── minute (0-59)
```

- `*` = every
- `*/5` = every 5
- `1-5` = range 1 to 5
- `1,15` = specific values 1 and 15

| Example | Meaning |
|---------|---------|
| `* * * * *` | every minute |
| `*/5 * * * *` | every 5 minutes |
| `0 * * * *` | every hour at minute 0 |
| `30 2 * * *` | every day at 02:30 |
| `0 9 * * 1` | every Monday at 09:00 |
| `0 0 1 * *` | first day of every month at midnight |

### Example crontab

```
# Backup every night at 2:30am
30 2 * * * /home/alice/scripts/backup.sh

# Send a reminder every weekday at 9am
0 9 * * 1-5 /home/alice/scripts/remind.sh
```

> 💡 Always use **absolute paths** in cron jobs — cron doesn't use your normal PATH or environment.

---

## 🔔 `cron` in practice

Write a tiny script, then schedule it:

```bash
# 1. create a script (written into your home folder)
cat > "$HOME/hello.sh" <<'EOF'
#!/bin/bash
echo "$(date) — reminder: drink water" >> "$HOME/reminders.log"
EOF
chmod +x "$HOME/hello.sh"

# 2. print its absolute path and copy the output
echo "$HOME/hello.sh"

# 3. schedule it every minute (for testing)
crontab -e
# add this line (replace /home/YOURNAME with the path printed above):
* * * * * /home/YOURNAME/hello.sh

# 4. check that reminders.log grows (Ctrl+C to stop)
tail -f ~/reminders.log
```

> 🛟 **Why `$HOME` inside the script?** Cron runs your job with a minimal environment but it *does* set
> `HOME` to your home folder, so the script can find your files reliably.

---

## 🕰️ systemd timers — the modern alternative

`cron` is classic, but modern systems prefer **systemd timers**. They give better logging and even
support "run on boot if missed" behavior. A timer needs **two** unit files.

`myjob.timer`:

```ini
[Unit]
Description=Run my job daily

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

`myjob.service`:

```ini
[Unit]
Description=My periodic job

[Service]
Type=oneshot
ExecStart=/home/alice/scripts/job.sh
```

Enable it:

```bash
sudo cp myjob.timer myjob.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now myjob.timer
systemctl list-timers          # see all active timers
systemctl status myjob.timer
```

Common `OnCalendar` values:

```ini
OnCalendar=daily            # once a day
OnCalendar=hourly
OnCalendar=Mon..Fri 09:00   # weekdays at 9am
OnCalendar=*-*-1 00:00      # 1st of every month
```

---

## 🛠️ Automation ideas

- 🗃️ Nightly backups of important folders (`tar` + `rsync`)
- 🧹 Cleanup of old log/temp files older than 30 days
- 📊 Daily system resource report (`df -h`, `free -h`) emailed or logged
- 🔄 Auto-restart a crashed service
- 🌐 Periodic website uptime check

---

## 🧯 Common mistakes & fixes

- **`crontab -e` opens a strange editor** — by default it may be `nano` or `vim`. If it's vim, press `i` to type, `Esc`, then `:wq` + Enter (see [Module 12 — Text Editors](../12-Text-Editors/README.md)). To force nano: `EDITOR=nano crontab -e`.
- **`crontab -r` deleted all jobs with no question** — `-r` removes everything. Be careful; use `crontab -e` to edit instead.
- **Cron job never runs** — check: (1) absolute paths to scripts/commands, (2) `chmod +x script.sh`, (3) a **trailing newline** at the end of the file, (4) system timezone: `timedatectl`.
- **No output / didn't notice errors** — redirect logs: `30 2 * * * /home/you/backup.sh >> /home/you/backup.log 2>&1`.
- **WSL: cron isn't running** — WSL often doesn't start cron automatically. Start it with `sudo service cron start` (and check `sudo service cron status`). Re-start after reboots.
- **`%` in a cron command** — `%` is special in crontab; escape it as `\%`.
- **systemd timer doesn't fire** — the `.service` and `.timer` must share the same name (e.g. `myjob.timer` + `myjob.service`), and you must run `sudo systemctl daemon-reload` after editing.
- **`crontab -e` changes aren't showing in `crontab -l`** — save and exit the editor fully first.

---

## 🏗️ Labs

Practice cron scheduling and systemd timers with safe, easy labs:

👉 **[Module 08 Labs](labs/README.md)**

---

## ✏️ Try it yourself

1. Create a crontab entry that appends the current time to a file every minute. Test it, then remove it.
   *Tip:* to check quickly, run `crontab -l` and `tail -f ~/cron-test.log`.
2. Write a backup script that `tar`s a folder into a dated archive, and schedule it daily.
3. Create a systemd timer that runs a script every hour.
4. Use `systemctl list-timers` to see your scheduled work.

---

## 🎯 Check your understanding

1. Write a cron expression for "every 15 minutes".
2. What does `0 0 * * *` mean?
3. Why use absolute paths in cron jobs?
4. Name one advantage of systemd timers over cron.
5. What does `crontab -l` do?

<details><summary>Click for answers</summary>

1. `*/15 * * * *`.
2. Every day at midnight (00:00).
3. Cron runs with a minimal environment/PATH, so relative paths often fail.
4. Better logging (`journalctl`), `Persistent=true` (run missed jobs after reboot), and tighter
   integration with systemd.
5. Lists your current cron jobs.

</details>

---

**Next → [Module 09 — Security & Hardening](../09-Security/README.md)**
