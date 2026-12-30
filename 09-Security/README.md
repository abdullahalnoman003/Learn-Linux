# 🛡️ Module 09 — Security & Hardening

> **Goal:** Make a Linux system safe to expose to the internet — secure users, SSH, firewalls, updates, and logs.

---

## ✅ You'll learn

- Keep your system updated
- Secure SSH and disable password logins
- Harden user accounts
- Configure the firewall properly
- Audit permissions and inspect security logs

---

## 🧒 Explain it like I'm 5

Think of your Linux machine as a **house** connected to the street:

- **Updates** = fixing broken locks and windows (`apt upgrade`).
- **Strong passwords / SSH keys** = strong door keys (`ssh-keygen`).
- **Turning off password logins** = saying "this door opens only with our special key, not a code".
- **Firewall** = a **security guard** at the door who says "you're not on the list, no entry".
- **Logs** = the guard's **notebook** of everyone who tried the door.
- **fail2ban** = a guard who, after 5 wrong tries, bans that visitor for a while.
- **Least privilege** = don't give the house keys to everyone; only give `sudo` to people who need it.

Security is not one magic command — it's **little good habits**, done regularly.

---

## 🔄 Keep everything updated

Outdated software is the #1 way systems get broken into.

```bash
sudo apt update                  # refresh the package list
sudo apt upgrade                 # install available updates
sudo apt full-upgrade            # upgrade even if extra packages must be installed/removed
sudo apt autoremove --purge      # remove old, no-longer-needed packages
```

> 💡 Apply security updates regularly — or enable **unattended upgrades** for automatic patching:
> ```bash
> sudo apt install unattended-upgrades
> sudo dpkg-reconfigure --priority=low unattended-upgrades
> ```

---

## 🔐 Harden SSH

If you run a server, the door to it is SSH (port 22). Harden it.

1. **Use key-based auth** (see Module 07), then **disable password logins**.

Edit `/etc/ssh/sshd_config`:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Then:

```bash
sudo systemctl restart ssh
```

> ⚠️ **IMPORTANT:** Make sure your SSH key *works* before disabling passwords, or you'll lock
> yourself out! Keep an active session open as a safety net.

2. **Change the SSH port** (optional) to reduce automated attacks:

```
Port 2222
```

3. Add firewall rules to only allow what's needed (`sudo ufw allow 22/tcp`, etc.).

---

## 👤 Secure user accounts

```bash
sudo passwd -l username        # lock an account (disable login)
sudo usermod -aG sudo alice    # only grant sudo to people who need it
cat /etc/passwd                # review accounts
sudo userdel -r olduser        # remove unused accounts
```

Principles:
- Use a **strong password** (or better, keys).
- Give `sudo` to as few users as possible.
- Remove or lock accounts you don't use.

---

## 🧱 Firewall best practices

```bash
sudo ufw enable                      # turn it on
sudo ufw default deny incoming        # block everything incoming by default
sudo ufw default allow outgoing       # allow outgoing by default
sudo ufw allow ssh                    # then allow only what you need
sudo ufw allow 80/tcp                 # web
sudo ufw allow 443/tcp                # https
sudo ufw status numbered
```

> ✅ **Default-deny incoming** is the golden rule: block everything, then explicitly open only the
> services you run.

---

## 🔍 Audit permissions

```bash
find / -perm -4000 2>/dev/null        # find setuid binaries (watch these!)
ls -la /home                          # check home dirs are private
find /home -name "id_rsa" 2>/dev/null # stray private keys?
```

Make sure home directories aren't world-readable for sensitive data:

```bash
chmod 700 /home/alice     # only alice can enter her home
chmod 600 ~/.ssh/id_ed25519   # private key readable only by owner
```

---

## 📜 Monitor logs

The security log records all logins.

```bash
sudo journalctl -u ssh -f            # live SSH events
cat /var/log/auth.log                # all authentication events
grep "Failed password" /var/log/auth.log   # brute-force attempts
lastlog                              # who has logged in & when
ls -la /var/log
```

Example we can all relate to — check for failed logins:

```bash
sudo grep "Failed password for" /var/log/auth.log | grep -oE 'from [0-9.]+' | sort | uniq -c | sort -rn
```

> 💡 These logs are where you'll see bots trying to brute-force SSH. Strong keys + disabled passwords
> make that pointless.

---

## 🧰 A few more hardening tools

- **`fail2ban`** — automatically bans IPs after repeated failures:
  ```bash
  sudo apt install fail2ban
  ```
- **`ps aux --forest`** — spot suspicious processes
- **Check open ports** — anything open that shouldn't be?
  ```bash
  sudo ss -tulnp
  ```

---

## 🧯 Common mistakes & fixes

- **Locked out after disabling SSH passwords** — you skipped testing your key first. Use your cloud provider's web console (or VM window) to log in, set `PasswordAuthentication yes` temporarily, fix the key, then disable passwords again.
- **Still asked for a password after editing `sshd_config`** — (1) run `sudo sshd -t` to check for typos, (2) `sudo systemctl restart ssh`, (3) on Ubuntu 22.04+ check `/etc/ssh/sshd_config.d/*.conf` — files there override the main file.
- **`ufw` blocks your SSH** — always `sudo ufw allow ssh` (or `22/tcp`) *before* `sudo ufw enable`. Cloud servers have a second firewall in the provider dashboard too.
- **`/var/log/auth.log` doesn't exist** — on some cloud/minimal images logs are in the journal: `sudo journalctl -u ssh`. Also use `last -a`.
- **`passwd -l alice` locks the account** — unlock later with `sudo passwd -u alice` (or `usermod -U`).
- **Copy-pasted security commands** — don't run random `chmod -R 777 /` or `ufw disable` from the internet. Understand every command first.
- **Everything seems fine after a breach?** Check open ports (`sudo ss -tulnp`), startup services, unusual cron jobs (`crontab -l`, `/etc/cron.*`), and authorized SSH keys (`~/.ssh/authorized_keys`).

---

## 🏗️ Labs

Practice safe auditing, firewall setup, and log reading:

👉 **[Module 09 Labs](labs/README.md)**

---

## ✏️ Try it yourself

1. Update your system with `sudo apt update && sudo apt upgrade`.
2. Review `/etc/ssh/sshd_config` for `PermitRootLogin` and `PasswordAuthentication`.
3. Set up `ufw` with default-deny incoming and allow `22`, `80`, `443`.
4. Count failed login attempts in `/var/log/auth.log`.
5. Check for setuid binaries with `find / -perm -4000 2>/dev/null`.

---

## 🎯 Check your understanding

1. What is the first thing to do to secure any Linux machine?
2. Why disable `PasswordAuthentication` after setting up keys?
3. What does "default deny incoming" mean?
4. Which log file records authentication events on Ubuntu?
5. Why use `fail2ban`?

<details><summary>Click for answers</summary>

1. Apply security updates (`sudo apt upgrade`).
2. So attackers can't brute-force passwords — only your key works.
3. The firewall blocks all incoming connections unless you explicitly allow that port.
4. `/var/log/auth.log`.
5. It automatically bans IP addresses that repeatedly fail to log in, slowing brute-force attacks.

</details>

---

**Next → [Module 10 — Advanced Topics](../10-Advanced/README.md)**
