# 🧪 Module 05 Labs — Processes & Systemd

These labs match [Module 05 — Processes & Systemd](../README.md). They use safe commands: `sleep`
and `ps` won't hurt anything, and services are only *inspected* unless you choose the sudo step.

```bash
mkdir -p ~/linux-practice/lab05
```

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Process peek](#lab-01--process-peek) | `ps`, `pgrep`, `top` | ⭐ |
| [02 — Background jobs](#lab-02--background-jobs) | `&`, `jobs`, `fg`, `bg`, `kill` | ⭐⭐ |
| [03 — Service inspector](#lab-03--service-inspector) | `systemctl status/list-units` | ⭐ |
| [04 — Log detective](#lab-04--log-detective) | `journalctl`, `/var/log` | ⭐⭐ |
| [05 — System health snapshot](#lab-05--system-health-snapshot) | `free`, `uptime`, `df` | ⭐ |

---

## Lab 01 — Process peek

**Goal:** Spot running processes and understand the columns.

**Steps:**

1. Show your terminal's processes: `ps`.
2. Show **all** processes: `ps aux | head -20` (head keeps it short).
3. Find your shell's process: `pgrep -a bash`.
4. Find the `PID` and `%CPU` columns in `ps aux`.
5. Open a live view with `top`. Press <kbd>q</kbd> to quit. (If `htop` is installed, try it too.)

**Hint:** `ps aux` is long; pipe it to `less` (`ps aux | less`) and press <kbd>q</kbd> to scroll.

<details><summary>Show solution</summary>

```bash
ps
ps aux | head -20
pgrep -a bash
top       # look at the top rows, press q to quit
```

**Columns to know:** `USER` owner, `PID` process ID, `%CPU`, `%MEM`, `STAT` state, `COMMAND`.

</details>

**Check yourself:** You found a PID from `pgrep -a bash`. ✅

---

## Lab 02 — Background jobs

**Goal:** Run a job in the background, pause it, resume it, and stop it.

**Steps:**

1. Start a background sleeper: `sleep 100 &`. Notice the `[1] <PID>` output.
2. List jobs: `jobs`.
3. Bring it to the foreground: `fg`.
4. Pause it with <kbd>Ctrl</kbd>+<kbd>Z</kbd>.
5. Resume it in the background: `bg`.
6. Find it: `ps aux | grep "[s]leep 100"`.
7. Kill it by PID: `kill <PID>` (replace `<PID>` with the number from step 6).
8. Confirm it's gone: `jobs`.

**Hint:** `[s]leep` in the grep pattern is a trick so grep doesn't match itself!

<details><summary>Show solution</summary>

```bash
sleep 100 &
jobs
fg                     # then press Ctrl+Z to pause
bg
ps aux | grep "[s]leep 100"
kill <PID>             # use the PID shown in the previous command
jobs                   # should be empty / "Terminated"
```

</details>

**Check yourself:** `jobs` no longer lists the sleep job. ✅

---

## Lab 03 — Service inspector

**Goal:** Look at systemd services without changing anything.

**Steps:**

1. Check the SSH service: `systemctl status ssh` (if "not found", try `systemctl status sshd` — on Ubuntu it's usually `ssh`).
2. Check cron: `systemctl status cron`.
3. List running services: `systemctl list-units --type=service --state=running` (press <kbd>q</kbd> to exit).
4. Ask "is it active?" with a simple answer: `systemctl is-active ssh`.
5. **Optional (with sudo):** restart SSH and confirm it's still active:
   ```bash
   sudo systemctl restart ssh
   systemctl is-active ssh
   ```

**Hint:** The `status` screen is paged — <kbd>q</kbd> quits. The line `Active: active (running)` is what you want.

<details><summary>Show solution</summary>

```bash
systemctl status ssh || systemctl status sshd
systemctl status cron
systemctl list-units --type=service --state=running
systemctl is-active ssh
# optional:
sudo systemctl restart ssh
systemctl is-active ssh
```

</details>

**Check yourself:** `systemctl is-active ssh` prints `active`. ✅

---

## Lab 04 — Log detective

**Goal:** Find today's errors and a service's recent log lines.

**Steps:**

1. Read the last 20 log lines: `journalctl -n 20 --no-pager`.
2. Show only error-level messages from this boot: `journalctl -p err -b --no-pager | tail -20`.
3. On Ubuntu/Debian the SSH log unit is usually `ssh`; show its last 10 entries: `journalctl -u ssh -n 10 --no-pager` (or `sudo` if permission is denied; try `ssh` and `sshd`).
4. Follow logs live for a few seconds: `journalctl -f`, then press <kbd>Ctrl</kbd>+<kbd>C</kbd>.
5. Look at the old-style log folder: `ls -la /var/log | head -20`.

**Hint:** `--no-pager` prints everything straight to the screen instead of opening `less`.

<details><summary>Show solution</summary>

```bash
journalctl -n 20 --no-pager
journalctl -p err -b --no-pager | tail -20
journalctl -u ssh -n 10 --no-pager
journalctl -f            # then Ctrl+C
ls -la /var/log | head -20
```

</details>

**Check yourself:** You found at least one log line from a service. ✅

---

## Lab 05 — System health snapshot

**Goal:** Answer "how is my machine doing?" in four commands.

**Steps:**

1. How long has it been running, and what is the load average? `uptime`.
2. How much memory is free? `free -h`.
3. How much disk space is left? `df -h`.
4. What Linux/kernel is this? `uname -a` and `cat /etc/os-release`.

**Expected example:**

```text
 10:15:00 up 2 days,  3:42,  1 user,  load average: 0.10, 0.08, 0.05
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       1.2Gi       1.1Gi       100Mi       1.5Gi       2.3Gi
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        30G   12G   17G  42% /
```

<details><summary>Show solution</summary>

```bash
uptime
free -h
df -h
uname -a
cat /etc/os-release
```

</details>

**Check yourself:** You can say your uptime, free RAM, and how full `/` is. ✅

---

🎉 **Great work!** Continue with [Module 06 — Text Processing](../../06-Text-Processing/README.md).
