# 🩺 Module 14 — Monitoring and Troubleshooting Labs

> **How to use these labs:** Work in `mkdir -p ~/monitor-labs && cd ~/monitor-labs`. Everything is safe:
> read stats, analyze logs, vacuum old journal entries, and debug a script you create. If `systemctl`
> says "not booted with systemd" (some containers), note it and continue.

**Difficulty key:** ⭐ beginner · ⭐⭐ a bit more thinking

## Lab 01 — Build a system health dashboard ⭐

**Objective:** Write a Bash script that prints a snapshot of system health.
**Steps:** 1. Create `health.sh` printing: date/time, `uptime` + `nproc`, `free -h`, `df -h /`, and the
top 5 processes by memory. 2. `chmod +x health.sh`, run it twice; notice what changed.

**Expected output (abridged):** `===== Health snapshot 2026-12-25 10:42:17 =====`, `Cores  : 4`, then the `free -h`, `df -h /`, and `ps aux` sections.

**Hint:** Use `echo "--- section ---"` headers; `ps aux --sort=-%mem | head -6` = header + 5 rows.
**Check your work:** `./health.sh` runs without errors and prints all five sections.

<details><summary>Show solution</summary>

```bash
mkdir -p ~/monitor-labs && cd ~/monitor-labs
nano health.sh
```

```bash
#!/bin/bash
echo "===== Health snapshot $(date '+%F %T') ====="
echo "Uptime : $(uptime)"
echo "Cores  : $(nproc)"
echo "--- Memory ---"
free -h
echo "--- Disk (/) ---"
df -h /
echo "--- Top 5 by memory ---"
ps aux --sort=-%mem | head -6
```

```bash
chmod +x health.sh
./health.sh
```

</details>

## Lab 02 — Find the top 5 memory-hungry processes ⭐

**Objective:** Read memory usage accurately and identify processes without guessing.
**Steps:** 1. Run `ps aux --sort=-%mem | head -6` and
`ps -eo pid,user,%mem,rss,comm --sort=-%mem | head -6`. 2. Pick a PID and run `ps -fp <PID>`.
3. Check `free -h` — look at `available`, not `free`.

**Expected output (abridged):** a header row then e.g. `1234 mysql 12.3 987654 mysqld`.

**Hint:** `RSS` = resident memory in KB; `%MEM` = share of RAM; `--sort=-%mem` = descending.
**Check your work:** name the top process, its PID, its owner, and its approximate RAM use.

<details><summary>Show solution</summary>

```bash
ps aux --sort=-%mem | head -6
ps -eo pid,user,%mem,rss,comm --sort=-%mem | head -6
ps -fp <PID>        # replace <PID> with a PID from the list
free -h
```

</details>

## Lab 03 — Find the biggest logs & vacuum the journal safely ⭐⭐

**Objective:** Find what fills `/var/log` and reclaim journal space without deleting active logs.
**Steps:** 1. Check `journalctl --disk-usage` and list the five biggest items:
`sudo du -sh /var/log/* | sort -h | tail -5`. 2. Vacuum to the last 7 days:
`sudo journalctl --vacuum-time=7d`. 3. Re-check disk usage and confirm new lines:
`journalctl -n 3 --no-pager`.

**Expected output (abridged):** `Archived and active journals take up 152.4M in the file system.`

**Hint:** `--vacuum-time=7d` removes only *archived* journal files older than 7 days — always safe.
**Check your work:** `journalctl --disk-usage` succeeds and `journalctl -n 3 --no-pager` shows recent lines.

<details><summary>Show solution</summary>

```bash
journalctl --disk-usage
sudo du -sh /var/log/* 2>/dev/null | sort -h | tail -5
sudo journalctl --vacuum-time=7d
journalctl --disk-usage
journalctl -n 3 --no-pager
```

</details>

## Lab 04 — Debug a failing script & check failed units ⭐⭐

**Objective:** Reproduce, trace with `bash -x`, fix one thing, verify, and check systemd failed units.
**Steps:** 1. Create `broken.sh` below, `chmod +x broken.sh`. 2. Run `./broken.sh Alice`; read the
exact error. 3. Trace it with `bash -x ./broken.sh Alice`. 4. Fix one line, re-run, confirm it prints
`Hello, Alice!` and exits `0` (`echo $?`). 5. Run `systemctl --failed` (read-only).

```bash
#!/bin/bash
set -euo pipefail
name="$1"
echo "Hello, ${nmae}!"
```

**Expected output (abridged):** `./broken.sh: line 4: nmae: unbound variable` (after the fix: `Hello, Alice!`).

**Hint:** The trace shows `name` is set but `${nmae}` is undefined. Fix the typo to `${name}`.
If `systemctl` says systemd isn't running, that's expected in some environments — just note it.
**Check your work:** `./broken.sh Alice` prints `Hello, Alice!` and `echo $?` prints `0`.

<details><summary>Show solution</summary>

```bash
cd ~/monitor-labs
nano broken.sh       # type the 4 lines above; Ctrl+O, Enter, Ctrl+X
chmod +x broken.sh
./broken.sh Alice              # line 4: nmae: unbound variable
bash -x ./broken.sh Alice      # trace reveals the bad variable
sed -i 's/nmae/name/' broken.sh
./broken.sh Alice              # Hello, Alice!
echo $?                        # 0
systemctl --failed || true
```

</details>

## Lab 05 — Network & DNS triage + log analysis ⭐⭐

**Objective:** Diagnose connectivity layer by layer, then summarize errors in a log with `grep` + `awk`.
**Steps:** 1. Show addresses/route: `ip -br addr`, `ip route`. 2. Test raw IP `ping -c 2 8.8.8.8`.
3. Test DNS `ping -c 2 example.com`, then `cat /etc/resolv.conf` (or `resolvectl status | head -20`).
4. Check `sudo ss -tulnp | head -10`. 5. Create `app.log` below; count `ERROR` lines per service.

```text
2026-12-25 10:01:02 ERROR auth: invalid token
2026-12-25 10:02:11 ERROR db: connection timeout
2026-12-25 10:02:14 ERROR auth: invalid token
2026-12-25 10:04:01 ERROR db: connection refused
```

**Expected output (abridged):** `auth: 2` and `db: 2` (order may vary).

**Hint:** The service is field 4 (`auth:`, `db:`). If `ping` is blocked on a cloud VM, use
`curl -I https://example.com` instead.
**Check your work:** you can say whether the issue is IP, routing, or DNS, and `awk` lists `auth: 2`
and `db: 2`.

<details><summary>Show solution</summary>

```bash
cd ~/monitor-labs
ip -br addr
ip route
ping -c 2 8.8.8.8
ping -c 2 example.com || curl -I https://example.com
cat /etc/resolv.conf
resolvectl status 2>/dev/null | head -20
sudo ss -tulnp | head -10

cat > app.log <<'EOF'
2026-12-25 10:01:02 ERROR auth: invalid token
2026-12-25 10:02:11 ERROR db: connection timeout
2026-12-25 10:02:14 ERROR auth: invalid token
2026-12-25 10:04:01 ERROR db: connection refused
EOF
grep ERROR app.log | awk '{count[$4]++} END {for (s in count) print s, count[s]}'
```

</details>

## 🎯 Finished?

Back to [Module 14](../README.md) or move on to the [Final Projects](../../projects/README.md).
