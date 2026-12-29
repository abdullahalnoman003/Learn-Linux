# 🧪 Module 07 Labs — Networking

These labs match [Module 07 — Networking](../README.md). All are **safe read-only checks** — you won't
change your network settings.

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Address card](#lab-01--address-card) | `ip addr`, `ip route`, DNS config | ⭐ |
| [02 — Knock knock](#lab-02--knock-knock) | `ping`, `curl` | ⭐ |
| [03 — Phone book](#lab-03--phone-book) | `nslookup`, `dig`, `/etc/hosts` | ⭐ |
| [04 — Open doors](#lab-04--open-doors) | `ss -tulnp` | ⭐⭐ |
| [05 — Key maker](#lab-05--key-maker) | `ssh-keygen`, `.ssh` permissions | ⭐⭐ |

---

## Lab 01 — Address card

**Goal:** Write down (or say) your machine's network identity.

**Steps:**

1. List interfaces and IPs: `ip addr`.
2. Find `lo` (loopback → `127.0.0.1`) and your main interface (`eth0`, `ens3`, `wlan0`, ...).
3. Show your IPs quickly: `hostname -I`.
4. Find your router (default gateway): `ip route` (look for `default via ...`).
5. See your DNS server(s): `cat /etc/resolv.conf`.

**Expected-ish:**

```text
default via 192.168.1.1 dev eth0
nameserver 127.0.0.53
```

<details><summary>Show solution</summary>

```bash
ip addr
hostname -I
ip route
cat /etc/resolv.conf
```

**Answer these:** What is your local IP? What is your router's IP? Which DNS server do you use?

</details>

**Check yourself:** You can point to `127.0.0.1` and your own private IP. ✅

---

## Lab 02 — Knock knock

**Goal:** Test connectivity step by step (self → internet IP → name → web).

**Steps:**

1. Ping yourself: `ping -c 2 127.0.0.1`.
2. Ping a public IP: `ping -c 2 8.8.8.8`.
   - If this fails, you might have no internet — that's okay, skip to step 4 or check later.
3. Ping a name: `ping -c 2 example.com`.
   - If step 2 worked but this fails → DNS issue.
   - If this times out too, the host may simply block ping.
4. Test the web with `curl -I https://example.com` (look for `HTTP/2 200` or `HTTP/1.1 200`).
   - If `curl` isn't installed: `sudo apt install curl`.

**Hint:** `-c 2` means "send only 2 pings, then stop". Without it, ping runs until Ctrl+C.

<details><summary>Show solution</summary>

```bash
ping -c 2 127.0.0.1
ping -c 2 8.8.8.8
ping -c 2 example.com
curl -I https://example.com
```

</details>

**Check yourself:** `curl -I` showed an HTTP status line. ✅

---

## Lab 03 — Phone book (DNS)

**Goal:** Ask the internet "what is the IP of this name?"

**Steps:**

1. Look up a name: `nslookup example.com` (or `dig example.com` if installed; `sudo apt install dnsutils` adds `dig`).
2. Look up another: `nslookup github.com`.
3. See local name entries: `cat /etc/hosts`.
4. Add a note to yourself: which command answered from a DNS server (usually port 53)?
5. Find your DNS server's IP in `nslookup` output (the `Server:` line).

<details><summary>Show solution</summary>

```bash
nslookup example.com
nslookup github.com
cat /etc/hosts
```

**Example output (trimmed):**

```text
Server:  127.0.0.53
Address: 127.0.0.53#53

Name:    example.com
Address: 93.184.216.34
```

</details>

**Check yourself:** You found an IP address for `example.com`. ✅

---

## Lab 04 — Open doors

**Goal:** See which ports are listening on your machine and which programs own them.

**Steps:**

1. Without sudo: `ss -tuln` — lists TCP/UDP listening sockets and ports.
2. With sudo: `sudo ss -tulnp` — now shows the **process** name (e.g. `sshd` on port 22, or `systemd-resolved` on port 53).
3. Find the SSH listener: `sudo ss -tulnp | grep :22` (may be empty if SSH server isn't installed — normal on WSL).
4. Match port numbers to services: 22 SSH, 53 DNS, 80 HTTP, 443 HTTPS.
5. **Firewall check (read-only):** `sudo ufw status verbose`. If it says `Status: inactive`, your firewall isn't running yet — that's fine; don't enable it on a remote cloud machine without reading [Module 09](../../09-Security/README.md) first.

**Hint:** `-t` TCP, `-u` UDP, `-l` listening, `-n` numeric ports (don't resolve names), `-p` process.

<details><summary>Show solution</summary>

```bash
ss -tuln
sudo ss -tulnp
sudo ss -tulnp | grep :22
sudo ufw status verbose
```

</details>

**Check yourself:** You can name at least one program listening on a port. ✅

---

## Lab 05 — Key maker

**Goal:** Create and inspect an SSH key pair (never share the private key!).

**Steps:**

1. Look at your existing SSH files: `ls -la ~/.ssh` (may say "No such file" — fine).
2. Create a key pair (press **Enter** to accept the default file path, then optionally enter a passphrase):
   ```bash
   ssh-keygen -t ed25519 -C "practice key"
   ```
3. List the files: `ls -la ~/.ssh`. You'll see:
   - `id_ed25519` — **PRIVATE** key (never share!)
   - `id_ed25519.pub` — **PUBLIC** key (safe to share, goes on servers)
4. Show the public key: `cat ~/.ssh/id_ed25519.pub` (starts with `ssh-ed25519`).
5. Check permissions: private key should be `-rw-------` (600) and `~/.ssh` should be `drwx------` (700).
   Fix if needed: `chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519`.
6. Show the key fingerprint: `ssh-keygen -lf ~/.ssh/id_ed25519.pub`.

**Hint:** Never paste the **private** key (`id_ed25519`, no `.pub`) into chats, websites, or repos.

<details><summary>Show solution</summary>

```bash
ls -la ~/.ssh
ssh-keygen -t ed25519 -C "practice key"
ls -la ~/.ssh
cat ~/.ssh/id_ed25519.pub
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

</details>

**Check yourself:** You have `id_ed25519` (600) and `id_ed25519.pub`, and you know only the `.pub` goes on servers. ✅

---

🎉 **All done!** Continue with [Module 08 — Automation](../../08-Automation/README.md).
