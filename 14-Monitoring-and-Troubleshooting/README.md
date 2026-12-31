# 🩺 Module 14 — Monitoring and Troubleshooting

> **Goal:** Observe your system's health with confidence and debug common problems step by step — like a calm, systematic detective.

**Prev ← [Module 13 — Boot and Disks](../13-Boot-and-Disks/README.md)**

A **bonus module** and the capstone of your day-to-day Linux skills. Installing things is easy; the
real superpower is answering *"Why is this slow / full / broken?"* without panicking or making it worse.

---

## ✅ You'll learn

- Read live health: CPU, load, memory, disk, inodes, I/O, open ports
- Inspect processes by CPU/memory and identify unknown ones
- Find and filter logs with `journalctl`, `dmesg`, and `/var/log/*`
- Apply a repeatable **6-step troubleshooting method**
- Work through six real scenarios: slow server, full disk, failing service, no connectivity, high
  memory, unknown process
- Know when to reach for next-level tools: `strace`, `lsof`, `ss`

---

## 🧒 Explain it like I'm 5

Imagine your computer is a person and you're their doctor.

- **Monitoring** is checking their **temperature, pulse, and breathing** — `top`, `free -h`, `df -h`,
  `uptime`, `ss`. Nothing is wrong yet; you're just watching the numbers.
- **Logs** are the **diary** the computer writes: *"at 10:03 I tried to start nginx, it failed because
  the config had a typo."* `journalctl` reads that diary.
- **Troubleshooting** is being a **detective**: 1) listen to the exact complaint (error message),
  2) check the obvious (disk full? service running?), 3) read the diary (logs), 4) change **one**
  thing, 5) check if it helped, 6) write down what you did.

Don't change five things at once — you'll never know which one fixed it. Clues first, action later.

---

## 📊 Monitoring — the health dashboard

```bash
uptime                       # how long up + load average (1, 5, 15 min)
free -h                      # memory and swap in human units
df -h                        # disk space per mount
df -i                        # inode usage (running out = can't create files!)
top                          # live process/resource viewer (press q to quit)
ps aux --sort=-%mem | head   # top 10 processes by memory
ps aux --sort=-%cpu | head   # top 10 processes by CPU
ss -tulnp                    # TCP/UDP listening sockets + owning processes
```

Sample output:

```text
$ uptime
 10:42:17 up 3 days,  2:11,  1 user,  load average: 0.15, 0.28, 0.20

$ free -h
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       2.1Gi       3.2Gi       112Mi       2.4Gi       5.2Gi
Swap:          2.0Gi       0.0Bi       2.0Gi

$ ss -tulnp
tcp   LISTEN 0.0.0.0:22  0.0.0.0:*  users:(("sshd",pid=812,...))
```

**Reading the numbers:**

- **Load average** = tasks wanting CPU/disk. Rule of thumb: consistently **above your core count**
  (`nproc`) means something is saturated. 3.0 on 1 core = overloaded; 3.0 on 8 cores = fine.
- **`free`**: look at **`available`**, not `free`. Linux uses spare RAM for cache and returns it.
- **`df -i`**: you can have plenty of disk space but **100% inode use** (millions of tiny files) —
  then new files can't be created. `ss -tulnp` letters: TCP, UDP, listening, numeric, process.

Extra tools (optional):

```bash
sudo apt install sysstat htop lsof   # iostat, sar, vmstat, htop, lsof
htop                                 # friendlier top (F10 or q to quit)
iostat -xz 1 5                       # per-disk I/O stats, 5 samples
vmstat 1 5                           # CPU/mem/io summary each second
```

```text
$ vmstat 1 5
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 3250180 123456 987654  0    0     4    12  120  260  1  0 99  0  0
```

Identity & logins:

```bash
uname -a              # kernel version and architecture
cat /etc/os-release   # distro name and version
nproc                 # number of CPU cores (context for load average)
last | head           # recent logins and reboots
who                   # who is logged in right now
```

---

## 📓 Logs — the computer's diary

Modern Ubuntu/Debian logs go through **systemd-journald** (`journalctl`); some classic text logs
still live in `/var/log/`.

```bash
journalctl -p err -b --no-pager        # errors from this boot
journalctl -u ssh -n 50 --no-pager     # last 50 lines for one service
journalctl -u nginx -f                 # follow a service live (Ctrl+C stops)
journalctl --since "1 hour ago" --no-pager | tail -50
sudo dmesg -T | tail -30               # kernel messages (hardware, OOM)
sudo dmesg -T | grep -i error
sudo tail -n 50 /var/log/syslog        # classic Ubuntu/Debian system log
sudo tail -n 30 /var/log/auth.log      # logins, sudo, SSH attempts
```

> 💡 `journalctl` opens in `less` (`Space` pages down, `q` quits). Add `--no-pager` to print
> directly, or pipe to `tail`/`grep`. `journalctl -k` shows kernel messages like `dmesg`.

---

## 🕵️ The 6-step troubleshooting method

1. **Read the exact error.** Copy it verbatim. "It doesn't work" is not an error message. Reproduce
   it cleanly and note the time (`date`).
2. **Check assumptions.** Cable? Disk full? Service running? Right user/directory? `ip addr`,
   `df -h`, `systemctl status <svc>`.
3. **Read the logs.** `journalctl -u <svc> -n 50`, `journalctl -p err -b`, `/var/log/syslog`, `dmesg`.
4. **Change ONE thing.** Fix the most likely cause, then stop.
5. **Verify.** Re-run the failing command, check the log again — did the error change or vanish?
6. **Document.** Note cause + fix in a file or ticket; next time it takes 30 seconds.

> 🧰 **Next-level tools:** `strace -p <PID>` (system calls — why is it blocked?),
> `lsof -p <PID>` (open files/sockets), `lsof +D /path` (what's using a folder),
> `ss -tpn` (established connections with processes).

---

## 🧪 Scenario walkthroughs

**1. "The server is slow"** — check `uptime` (load vs `nproc`), `top` or
`ps aux --sort=-%cpu | head`, `free -h` (swapping?), `vmstat 1 5` (high `wa` = disk I/O wait),
`iostat -xz 1 5` (saturated disk?). High load + one CPU-hungry process = start there.

**2. "Disk is full"** — `df -h` finds the full filesystem; `df -i` checks inodes. Then locate the
culprit and clean safely:

```bash
sudo du -xh --max-depth=1 / | sort -h | tail
sudo du -sh /var/log/* | sort -h | tail
sudo journalctl --vacuum-time=7d     # keep 7 days of journal
sudo apt autoremove -y && sudo apt clean
```

Find the culprit with `du` **before** deleting anything. Never `rm -rf /var/log/*` blindly.

**3. "Service won't start"** — `systemctl status nginx` shows state + recent lines (`q` to exit);
`journalctl -u nginx -n 50 --no-pager` shows the full story; `systemctl --failed` lists all failed
units. For nginx specifically, `sudo nginx -t` tests the config. Common causes: config typo, port in
use (`ss -tulnp | grep :80`), missing file, permission error.

**4. "Can't connect to a website"** — test layer by layer:

```bash
ip addr                            # do I have an IP?
ip route                           # is there a default gateway?
ping -c 2 8.8.8.8                  # does raw internet work (no DNS)?
ping -c 2 example.com              # does DNS resolve names?
cat /etc/resolv.conf               # which DNS server is configured?
curl -I https://example.com        # does HTTPS respond with headers?
ss -tulnp                          # if *hosting*: is the port listening?
```

IP works but names fail → **DNS problem**. Neither works → interface/route/firewall. `curl` fails but
`ping` works → application/TLS/port problem.

**5. "Memory is nearly full"** — `free -h` (look at `available`), `ps aux --sort=-%mem | head`, and
`sudo dmesg -T | grep -iE 'oom|killed process'` to see if the OOM killer fired. Restart the offending
service; don't blindly `kill -9` random processes.

**6. "What is this process?"** — identify before killing:

```bash
ps -fp 1234                                    # PID, user, start time, command
sudo cat /proc/1234/cmdline | tr '\0' ' '; echo
systemctl status 1234 | head                   # if owned by a systemd service
sudo lsof -p 1234 | head                       # files it has open
```

---

## 🧯 Common mistakes & fixes

| Mistake | Why it's a problem | Do this instead |
|---------|--------------------|-----------------|
| Changing several things at once | Can't tell what fixed it | One change, verify, repeat |
| Trusting the `free` column alone | Ignores reclaimable cache | Read `available` in `free -h` |
| Panicking at load > 1 | Load depends on core count | Compare with `nproc`; watch the trend |
| Deleting files in `/var/log` | Breaks logging/services | `journalctl --vacuum-*`, `apt clean` |
| Killing processes blindly | Might kill a critical service | Identify via `ps -fp`, `/proc/<pid>`, `systemctl` |
| Ignoring inode exhaustion | "No space left" despite free space | Check `df -i` |
| Forgetting `sudo` for logs | `Permission denied` | Prefix with `sudo`; `-n 50 --no-pager` |
| Case-sensitive log search | Misses "Error"/"ERROR" | Use `grep -i` |
| Fixing without documenting | The same bug returns | Write down cause + fix |

---

## ✏️ Try it yourself

1. Run `uptime`, `nproc`, and `free -h`. Is your load average below your core count?
2. Run `ps aux --sort=-%mem | head` — who are the top two memory users?
3. Run `sudo du -sh /var/log/* | sort -h | tail -5` — biggest log source?
4. Run `journalctl -p err -b --no-pager | tail -20` — any errors this boot?
5. Check `ip addr`, `ip route`, then `ping -c 2 8.8.8.8` and `ping -c 2 example.com`.

---

## 🏗️ Labs

Put on your detective hat: build a health dashboard, hunt memory hogs, clean logs safely, debug a
failing script, and triage a network/DNS problem.

👉 **[Open the Module 14 Labs](labs/README.md)**

- ⭐ System health dashboard · ⭐ Top 5 memory processes
- ⭐⭐ Largest logs & safe journal vacuum · ⭐⭐ Debug a failing script + failed units
- ⭐⭐ Network & DNS troubleshooting triage

---

## 🎯 Check your understanding

1. What does a load average of 4.0 mean on a 2-core machine? On an 8-core machine?
2. Which command shows uptime and load average?
3. How do you see the last 50 log lines for a service called `ssh`?
4. `ping 8.8.8.8` works but `ping example.com` fails. What layer is the problem likely in?
5. What are the 6 steps of troubleshooting, and why change only one thing at a time?

<details><summary>Click for answers</summary>

1. On 2 cores: 4.0 is double capacity — overloaded. On 8 cores: 4.0 is half capacity — fairly normal.
2. `uptime` (also shows users and 1/5/15-minute load averages).
3. `journalctl -u ssh -n 50 --no-pager` (prepend `sudo` if permission is denied).
4. DNS name resolution — raw IP works but names don't resolve (check `/etc/resolv.conf`, `resolvectl status`).
5. Read the exact error → check assumptions → read logs → change one thing → verify → document. One change at a time tells you which change actually fixed it.

</details>

---

**Next → [Final Projects 🛠️](../projects/README.md) — put it all together!**
