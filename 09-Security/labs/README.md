# 🧪 Module 09 Labs — Security & Hardening

These labs match [Module 09 — Security & Hardening](../README.md). They are **audit-first**: look and
learn before changing anything.

> ⚠️ **Safety first**
> - Do **not** disable SSH password login on a cloud server until you've proved key login works in a
>   *second* open terminal.
> - When using `ufw`, always allow SSH **before** enabling it.
> - Never run commands from the internet blindly. Read them, understand them, then run them.

```bash
mkdir -p ~/linux-practice/lab09
```

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Update routine](#lab-01--update-routine) | `apt update/upgrade/autoremove` | ⭐ |
| [02 — Firewall plan](#lab-02--firewall-plan) | `ufw` safe setup | ⭐⭐ |
| [03 — SSH config audit](#lab-03--ssh-config-audit) | reading `sshd_config` | ⭐⭐ |
| [04 — Log detective](#lab-04--log-detective) | failed logins, `last` | ⭐⭐ |
| [05 — Permission audit](#lab-05--permission-audit) | setuid, home perms | ⭐⭐ |

---

## Lab 01 — Update routine

**Goal:** Run the safe update routine and see what it does.

**Steps:**

1. Refresh package lists: `sudo apt update`.
2. See how many upgrades are available: `apt list --upgradable 2>/dev/null | head -20`.
3. Install them: `sudo apt upgrade` (press `Y` + Enter if asked).
4. Clean unneeded packages: `sudo apt autoremove --purge`.
5. Check if automatic updates are installed: `dpkg -l unattended-upgrades | tail -1`.
   - If missing, install: `sudo apt install unattended-upgrades`.
6. Record the date so you remember: `date`.

**Hint:** `apt update` only checks the catalog; `apt upgrade` installs. They are different steps!

<details><summary>Show solution</summary>

```bash
sudo apt update
apt list --upgradable 2>/dev/null | head -20
sudo apt upgrade
sudo apt autoremove --purge
dpkg -l unattended-upgrades | tail -1
date
```

</details>

**Check yourself:** No errors, and `apt update` finished with "All packages are up to date" or a list. ✅

---

## Lab 02 — Firewall plan

**Goal:** Inspect the firewall and (optionally) enable a safe default-deny configuration.

**Steps:**

1. Check current status: `sudo ufw status verbose`.
2. If it's **inactive**, plan the safe order:
   1. `sudo ufw default deny incoming`
   2. `sudo ufw default allow outgoing`
   3. `sudo ufw allow ssh` ← **always before enable!**
   4. `sudo ufw enable`
   5. `sudo ufw status numbered`
3. If you're on a **cloud VM**, also check your provider's firewall/security group in the dashboard; open
   port 22 (SSH) there if you need remote access.
4. (Optional) Add web ports: `sudo ufw allow 80/tcp` and `sudo ufw allow 443/tcp`.
5. **If you run this on WSL**, ufw may report inactive or warn about iptables — that's expected; you can
   just note the status.

**Hint:** `sudo ufw status numbered` shows rule numbers; `sudo ufw delete <number>` removes one.

<details><summary>Show solution</summary>

```bash
sudo ufw status verbose
# optional safe enable (read the warning above first!):
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw enable
sudo ufw status numbered
# optional:
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

**Never do:** `sudo ufw enable` before `sudo ufw allow ssh` on a machine you reach over SSH.

</details>

**Check yourself:** `sudo ufw status` shows `Status: active` (or you understand why you chose not to enable it) and rule 22/SSH is allowed. ✅

---

## Lab 03 — SSH config audit

**Goal:** Read the current SSH settings and check them for typos **without breaking anything**.

**Steps:**

1. Find the main SSH daemon settings:
   ```bash
   grep -E '^\s*(Port|PermitRootLogin|PasswordAuthentication|PubkeyAuthentication)' /etc/ssh/sshd_config
   ```
   (If SSH server isn't installed, `sudo apt install openssh-server` first.)
2. Check for override files in `/etc/ssh/sshd_config.d/` (on Ubuntu 22.04+ these override the main file):
   ```bash
   sudo ls -la /etc/ssh/sshd_config.d/ 2>/dev/null
   sudo grep -R -E 'PermitRootLogin|PasswordAuthentication|PubkeyAuthentication' /etc/ssh/sshd_config.d/ 2>/dev/null
   ```
3. Check syntax safely: `sudo sshd -t` (no output = valid).
4. **Write (don't apply yet)** your recommended settings in a notes file:
   `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`.
5. If you are on a cloud VM and already have a **working** SSH key login, follow the Module 09 guide to
   apply them (keep a second SSH session open while restarting SSH). If you're on WSL/local, skip applying.

**Hint:** `sudo sshd -t` checks config syntax; add `-T` to print the effective (final) config:
`sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|pubkeyauthentication'`.

<details><summary>Show solution</summary>

```bash
grep -E '^\s*(Port|PermitRootLogin|PasswordAuthentication|PubkeyAuthentication)' /etc/ssh/sshd_config
sudo ls -la /etc/ssh/sshd_config.d/ 2>/dev/null
sudo grep -R -E 'PermitRootLogin|PasswordAuthentication|PubkeyAuthentication' /etc/ssh/sshd_config.d/ 2>/dev/null
sudo sshd -t
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|pubkeyauthentication'
```

</details>

**Check yourself:** `sudo sshd -t` printed nothing (valid config) and you can say what SSH currently allows. ✅

---

## Lab 04 — Log detective

**Goal:** Find failed login attempts and recent logins.

**Steps:**

1. See who logged in recently: `last -a | head -10`.
2. Check failed login attempts:
   ```bash
   sudo grep "Failed password" /var/log/auth.log 2>/dev/null | tail -10
   ```
   If the file doesn't exist (cloud/minimal systems), use the journal:
   ```bash
   sudo journalctl -u ssh --since "1 day ago" --no-pager | grep -i "failed" | tail -10
   ```
3. Count the most common failing IP addresses (if you saw failures):
   ```bash
   sudo grep "Failed password" /var/log/auth.log 2>/dev/null | grep -oE 'from [0-9.]+' | sort | uniq -c | sort -rn | head
   ```
4. See accounts with passwords and shells: `cat /etc/passwd | grep -v nologin | grep -v false`.

**Hint:** No failures? That's good news — bots may not have found you yet, or you have no public server.

<details><summary>Show solution</summary>

```bash
last -a | head -10
sudo grep "Failed password" /var/log/auth.log 2>/dev/null | tail -10
sudo journalctl -u ssh --since "1 day ago" --no-pager | grep -i failed | tail -10
sudo grep "Failed password" /var/log/auth.log 2>/dev/null | grep -oE 'from [0-9.]+' | sort | uniq -c | sort -rn | head
grep -vE 'nologin|false' /etc/passwd
```

</details>

**Check yourself:** You can list recent logins and at least one way to count failed attempts. ✅

---

## Lab 05 — Permission audit

**Goal:** Look for permission risks without changing the system.

**Steps:**

1. Find setuid programs (binaries that run as their owner, often root):
   ```bash
   find / -perm -4000 -type f 2>/dev/null | head -20
   ```
   (Your own `/usr/bin/sudo` and `/usr/bin/passwd` should be there — that's normal.)
2. Check your home directory's permissions: `ls -ld ~`.
   Should be `drwx------` or `drwxr-x---` (not world-writable!). Tighten if needed: `chmod 700 ~`.
3. Check SSH key permissions if you have keys:
   ```bash
   ls -ld ~/.ssh 2>/dev/null
   ls -l ~/.ssh 2>/dev/null
   ```
4. Find world-writable files in your home (should be very few or none):
   ```bash
   find ~ -xdev -type f -perm -0002 2>/dev/null | head -20
   ```
5. Look at sticky-bit directories: `ls -ld /tmp` (should end in `t`).

<details><summary>Show solution</summary>

```bash
find / -perm -4000 -type f 2>/dev/null | head -20
ls -ld ~
ls -ld ~/.ssh 2>/dev/null
ls -l ~/.ssh 2>/dev/null
find ~ -xdev -type f -perm -0002 2>/dev/null | head -20
ls -ld /tmp
```

</details>

**Check yourself:** You spotted the `t` on `/tmp`, saw setuid binaries, and your home directory is not world-writable. ✅

---

🎉 **Well protected!** Continue with [Module 10 — Advanced Topics](../../10-Advanced/README.md).
