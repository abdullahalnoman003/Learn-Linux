# 📦 Module 11 — Package Management

> **Goal:** Install, update, search, inspect, and safely remove software on Ubuntu/Debian using `apt` and `dpkg`.

**Prev ← [Module 10 — Advanced Topics](../10-Advanced/README.md)**

A **bonus module** filling a real gap: almost every Linux task starts with installing or updating
software. Read it right after Module 01 — or whenever you need to install something!

---

## ✅ You'll learn

- What a **package**, **repository**, and **package manager** are
- `apt` vs `dpkg`, and `apt update` vs `apt upgrade` (crucial!)
- Search, inspect, install, run, and remove software safely
- Clean up leftovers with `autoremove`, `purge`, and `clean`
- Where APT's sources live (`/etc/apt/sources.list`, `/etc/apt/sources.list.d/`)
- How to fix "Could not get lock /var/lib/dpkg/lock"
- Why downloading random `.deb` files is risky

---

## 🧒 Explain it like I'm 5

Imagine your computer is a kid who wants new toys.

- A **package** is a sealed toy box: the toy plus all the parts it needs.
- A **repository** is a trusted toy catalogue online.
- The **package manager** (`apt`) is a **librarian** who fetches the right toy box from the catalogue,
  checks it matches the box, and puts it on the shelf.
- **`dpkg`** is the **person who unpacks a box you already hold** and answers questions about what's
  on the shelf.

You normally talk to the librarian (`apt`). You only ask the unpacker (`dpkg`) to inspect already
installed software. That's why you rarely install with `dpkg` directly.

---

## 📦 `apt` vs `dpkg`, and the update/upgrade trap

| Tool | What it does | Analogy |
|------|--------------|---------|
| `apt` | Talks to **online repositories**, resolves dependencies, downloads & installs | Librarian |
| `dpkg` | Works with **local `.deb` files**, lists installed packages & their files | Unpacker |

Installing software changes the whole system, so prefix these commands with `sudo`:

```bash
# The two most important commands — know the difference!
sudo apt update     # refresh the catalogue (what's available) — DOES NOT install anything
sudo apt upgrade    # actually install the newer versions listed in the catalogue
```

> ⚠️ **`apt update` ≠ `apt upgrade`.** `update` re-reads the price list; `upgrade` does the shopping.
> Always run `update` **before** `upgrade` or `install`.

---

## 🔍 Search, inspect, install & run

```bash
apt search tree      # search packages by name or description
apt show tree        # view version, size, dependencies BEFORE installing
sudo apt install tree   # install (dependencies resolved automatically)
tree --version       # actually run what you installed
tree /etc/apt       # example usage
```

Expected install output (abridged):

```text
Reading package lists... Done
The following NEW packages will be installed:
  tree
Setting up tree (2.1.1-1) ...
```

> 💡 `apt install` lists exactly what it will install and asks for confirmation. Read it; press `n`
> to cancel if something unexpected appears.

---

## 🗑️ Removing software safely

Use the gentlest cleanup that does the job — step by step:

```bash
sudo apt remove cowsay      # remove program, KEEP config files in /etc
sudo apt purge cowsay       # remove program AND its config files (usually what you want)
sudo apt autoremove         # remove orphaned dependencies no longer needed
sudo apt clean              # clear downloaded .deb files from cache

apt list --installed | head -20    # list installed packages
dpkg -l | grep tree                # dpkg's view of a package's state
```

`dpkg -l` state symbols:

```text
ii  tree  2.1.1-1  amd64  displays an indented directory tree
```

| Symbol | Meaning |
|--------|---------|
| `ii` | installed, no errors ✅ |
| `rc` | removed, config files remain (use `purge`) |
| `un` | not installed |

### Which files belong to a package?

```bash
dpkg -L tree            # every file installed by the 'tree' package
dpkg -S /usr/bin/ls     # which package owns this file
which tree              # where is this command? (also: command -v tree)
```

> 🧹 **Golden cleanup order:** `sudo apt purge <pkg>` → `sudo apt autoremove` → `sudo apt clean`.

---

## 📁 Where APT finds its repositories

```bash
cat /etc/apt/sources.list        # classic list of repositories
ls /etc/apt/sources.list.d/      # newer Ubuntu uses .sources files here
apt policy                       # what's enabled right now?
```

A typical line in `sources.list`:

```text
deb http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse
```

- `deb` = binary packages (`deb-src` = source code)
- URL = the mirror; `noble` = release codename; the rest = **components**
- Only add repositories from people you trust — a random PPA is a stranger putting toys on your shelf.

### Other formats (brief)

Snaps and flatpaks work alongside APT (`snap list`, `sudo snap install hello-world`, `flatpak list`).
For servers and learning, **stick to APT** unless a vendor requires a snap.

---

## 🔒 Fixing "Could not get lock /var/lib/dpkg/lock"

This means **another package operation is already running** (often an automatic update) or a previous
one crashed.

```text
E: Could not get lock /var/lib/dpkg/lock-frontend.
E: Unable to acquire the dpkg frontend lock (...)
```

**Safe fix — in order:**

```bash
# 1. See what's holding the lock (usually unattended-upgrade or apt)
ps aux | grep -E 'apt|dpkg|unattended'

# 2. WAIT a minute or two. Don't kill it unless it's truly stuck!

# 3. If a previous run was interrupted:
sudo dpkg --configure -a
sudo apt --fix-broken install

# 4. LAST RESORT — only if sure no apt/dpkg process is running:
sudo rm /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock /var/cache/apt/archives/lock
```

> ⚠️ Never blindly delete locks while `apt` is still running — you can corrupt the package database.

---

## 🧨 Why not download random `.deb` files?

```bash
sudo dpkg -i some-random.deb   # ⛔ no dependency resolution, untrusted file
sudo apt install ./some.deb    # ✅ better (resolves deps), still trusts the file
```

- `dpkg -i` doesn't resolve missing dependencies.
- Files from random sites get no repository security updates — a common malware route.
- Prefer: official repository → trusted vendor repo → `.deb` from a vendor you trust.
- Ubuntu's **`unattended-upgrades`** installs security updates automatically — often why `apt` is
  briefly "locked" after boot. Check it with `systemctl status unattended-upgrades`.

---

## 🧯 Common mistakes & fixes

| Mistake | What happens | Fix |
|---------|--------------|-----|
| Only running `apt update` | Software never changes | Also run `sudo apt upgrade` |
| Forgetting `sudo` | Permission denied / lock error | Prefix with `sudo` |
| Guessing package names | `Unable to locate package` | Use `apt search` / `apt show` first |
| Killing a running update | Partial/broken installs | `sudo dpkg --configure -a`, `sudo apt --fix-broken install` |
| Deleting lock files first | Corrupted dpkg state | Wait for the process, then configure/fix |
| `dpkg -i random.deb` | Missing deps, untrusted code | Install from repositories with `apt` |
| Installing then stopping | "Nothing works" | Run the program by name, e.g. `tree` |

---

## ✏️ Try it yourself

1. Run `sudo apt update`; how many packages *could* be upgraded?
2. Without installing, run `apt show cowsay`.
3. Install `cowsay`, run `cowsay "Hello Linux"`, then `sudo apt purge cowsay`.
4. Install `tree`, run `dpkg -L tree`, and find where its files live.
5. Run `apt policy` and name one enabled repository.

---

## 🏗️ Labs

Get hands-on with real packages: install, inspect, remove, and trace where repositories come from.

👉 **[Open the Module 11 Labs](labs/README.md)**

- ⭐ Safe update & upgrade
- ⭐ Search, inspect, install, and run a package
- ⭐⭐ Inspect a package's files with `dpkg -L`
- ⭐ Remove, purge & autoremove
- ⭐⭐ APT sources hunt

---

## 🎯 Check your understanding

1. What is the difference between `apt update` and `apt upgrade`?
2. What's the difference between `apt` and `dpkg`?
3. What does `apt purge` do that `apt remove` doesn't?
4. What does `apt autoremove` remove, and why is it useful?
5. Why shouldn't you install a random `.deb` you found online?

<details><summary>Click for answers</summary>

1. `apt update` refreshes the package lists from repositories; `apt upgrade` installs newer versions of installed packages from those lists.
2. `apt` talks to online repositories and resolves dependencies; `dpkg` handles local `.deb` files and queries installed packages without resolving dependencies.
3. `purge` also removes configuration files in `/etc`; `remove` keeps them.
4. Automatically installed dependencies no longer needed by any package — frees disk space and reduces clutter.
5. It may have unmet dependencies, gets no repository security updates, and can come from an untrusted source. Prefer official repositories or trusted vendors.

</details>

---

**Next → [Module 12 — Text Editors](../12-Text-Editors/README.md)**
