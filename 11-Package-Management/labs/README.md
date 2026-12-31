# 📦 Module 11 — Package Management Labs

> **How to use these labs:** Try each step **yourself first** on a practice machine (WSL, VM, or
> container), then check the solution. Type commands rather than copy-pasting — muscle memory counts!
> All labs are safe on Ubuntu/Debian; they only install/remove common, harmless tools.

**Difficulty key:** ⭐ beginner · ⭐⭐ a bit more thinking

---

## Lab 01 — Update & upgrade safely ⭐

**Objective:** Refresh the package catalogue and apply available updates safely.

**Steps:** 1. Refresh the package lists. 2. Preview available upgrades **without installing**.
3. Apply upgrades. 4. Clear cached `.deb` files.

**Expected output (abridged):**
```text
$ sudo apt update
Reading package lists... Done
$ apt list --upgradable
Listing...
```

**Hint:** `apt update` reads the catalogue; `apt list --upgradable` previews; `apt upgrade -y`
applies; `apt clean` clears downloads.

**Check your work:** Re-run `apt list --upgradable` — it prints only `Listing...` (nothing to upgrade).

<details><summary>Show solution</summary>

```bash
sudo apt update                  # 1. refresh catalogue
apt list --upgradable            # 2. preview (changes nothing)
sudo apt upgrade -y              # 3. apply updates
sudo apt clean                   # 4. clear cached .deb files
```
</details>

---

## Lab 02 — Search, inspect, install & run ⭐

**Objective:** Find a small utility, check it, install it, and actually run it.

**Steps:** 1. Search for `cowsay`. 2. Show its details. 3. Install it. 4. Run it with a message.

**Expected output (abridged):**
```text
$ cowsay "Hello Linux"
 _____________
< Hello Linux >
 -------------
        \   ^__^
         \  (oo)\_______   (cow art continues...)
```

**Hint:** `apt search cowsay`, `apt show cowsay`, `sudo apt install cowsay`, then `cowsay "..."`.

**Check your work:** `command -v cowsay` prints a path (e.g. `/usr/games/cowsay`) and running it
prints a cow with your message.

<details><summary>Show solution</summary>

```bash
apt search cowsay
apt show cowsay
sudo apt install -y cowsay
cowsay "Hello Linux"
command -v cowsay
```
</details>

---

## Lab 03 — Inspect a package's files with `dpkg -L` ⭐⭐

**Objective:** Learn where an installed package keeps its files.

**Steps:** 1. Ensure `tree` is installed. 2. List every file belonging to `tree`. 3. Show its state.
4. Confirm which package owns `tree`'s binary.

**Expected output (abridged):**
```text
$ dpkg -l tree
ii  tree  2.1.1-1  amd64  displays an indented directory tree

$ dpkg -L tree
/.
/usr
/usr/bin
/usr/bin/tree
...
```

**Hint:** `dpkg -L` lists files, `dpkg -l` lists state, `dpkg -S /usr/bin/tree` finds the owner.

**Check your work:** `dpkg -S /usr/bin/tree` prints `tree: /usr/bin/tree`.

<details><summary>Show solution</summary>

```bash
sudo apt update
sudo apt install -y tree
dpkg -L tree
dpkg -l tree
dpkg -S /usr/bin/tree
```
</details>

---

## Lab 04 — Remove, purge & autoremove ⭐

**Objective:** Remove software cleanly in the right order.

**Steps:** 1. Uninstall `cowsay`, keeping config files. 2. Confirm it's gone. 3. Purge config files
too. 4. Remove orphaned dependencies and clean the cache.

**Expected output (abridged):**
```text
$ dpkg -l cowsay
dpkg-query: no packages found matching cowsay
```

**Hint:** `remove` → verify → `purge` → `autoremove` → `clean`. `rc` in `dpkg -l` means config files
still remain.

**Check your work:** `dpkg -l | grep cowsay` prints nothing.

<details><summary>Show solution</summary>

```bash
sudo apt remove -y cowsay         # 1. remove program, keep config
dpkg -l cowsay || true            # 2. confirm gone
sudo apt purge -y cowsay          # 3. remove config too
sudo apt autoremove -y            # 4. clean orphans
sudo apt clean
```
</details>

---

## Lab 05 — APT sources hunt ⭐⭐

**Objective:** Discover where your system gets its packages from.

**Steps:** 1. View `/etc/apt/sources.list`. 2. List `/etc/apt/sources.list.d/`. 3. List enabled
repositories with `apt policy`. 4. Identify your release codename.

**Expected output (abridged):**
```text
$ ls /etc/apt/sources.list.d/
ubuntu.sources

$ apt policy
Package files:
 100 /var/lib/dpkg/status
     release a=now
 500 http://archive.ubuntu.com/ubuntu noble/main amd64 Packages
```

**Hint:** Ubuntu 24.04+ uses `.sources` files in `sources.list.d/`; `apt policy` shows the merged
result. Codename is in `VERSION_CODENAME` inside `/etc/os-release`.

**Check your work:** You can name one repository, its URL, and the codename it targets.

<details><summary>Show solution</summary>

```bash
cat /etc/apt/sources.list
ls -la /etc/apt/sources.list.d/
apt policy | head -40
grep -E '^(VERSION_CODENAME|PRETTY_NAME)' /etc/os-release
```
</details>

## 🎯 Finished?

Back to [Module 11](../README.md) or continue to [Module 12 — Text Editors](../../12-Text-Editors/README.md).
