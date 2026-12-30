# 🧠 Module 10 — Advanced Topics

> **Goal:** Level up beyond the basics — the tools and concepts professionals use every day.

This module is a **launchpad**: each topic here could be its own course. Pick what interests you most.

---

## ✅ You'll learn

- The power of `vim` (and alternatives)
- Version control with `git`
- Containers with Docker / LXC
- Performance analysis
- Filesystems, mounts, and disks
- Beyond Bash: Python, Go, and configuration management

---

## 🧒 Explain it like I'm 5

Think of Linux as a **toy workshop**. The first ten modules taught you to use the basic tools. Now
you meet the **power tools**:

- **vim** = a super-fast keyboard-only notebook (hard at first, amazing later). Try **nano** first if vim feels scary.
- **git** = a **save point** for your files (like saving a video game). You can go back in time to any save.
- **Docker / containers** = a **lunchbox** holding an app and everything it needs, so it runs the same on any table (computer).
- **Performance tools** (`top`, `free`, `iostat`) = the **doctor's thermometer and stethoscope** for your computer.
- **Disks & filesystems** = how the computer's **bookcase shelves** are divided and labeled.
- **Python / jq / Ansible** = new tools that build on what you know.

Pick one topic at a time. You don't need to master everything today!

---

## ✍️ `vim` — the editor everyone fears, then loves

`vim` is modal: you're either in **normal** mode (navigation) or **insert** mode (typing).

```bash
vim file.txt
```

Essential keys:

| Key | Action |
|-----|--------|
| `i` | enter insert mode (start typing) |
| `Esc` | back to normal mode |
| `:w` | save (write) |
| `:q` | quit |
| `:wq` | save and quit |
| `dd` | delete a line |
| `gg` / `G` | go to start / end of file |
| `/word` | search for "word" |

> 💡 Alternatives: `nano` (simpler, great for beginners), VS Code, `micro`. But `vim` is everywhere —
> servers, containers, remote boxes — and knowing the basics is invaluable.

---

## 🧱 `git` — version control

`git` tracks changes to your code. Every developer and admin uses it.

```bash
git init                     # start a repo
git add file.txt             # stage a change
git commit -m "message"      # save a snapshot
git status                   # what changed?
git log --oneline            # history
git branch -a                # branches
git push                     # send your commits to a remote (GitHub/GitLab)
git pull                     # bring remote changes down to you
git clone <url>              # copy an existing repo to your machine
```

> This very repository is a `git` repo — you can see how it's organized with `git log`.

---

## 🐳 Containers — Docker

Containers package an app with its environment so it runs *anywhere*. This is the backbone of modern
DevOps.

```bash
sudo apt install docker.io
sudo systemctl enable --now docker

docker images                # images you have
docker pull ubuntu           # download the official ubuntu image
docker run -it ubuntu bash   # run ubuntu and get a shell inside it
docker ps                    # running containers
docker exec -it <id> bash    # enter a running container
docker build -t myapp .      # build an image from a Dockerfile
```

A tiny `Dockerfile`:

```dockerfile
FROM ubuntu:22.04
RUN apt update && apt install -y nginx
CMD ["nginx", "-g", "daemon off;"]
```

```bash
docker build -t mynginx .
docker run -p 8080:80 mynginx
# visit http://localhost:8080
```

---

## 📊 Performance analysis

```bash
top / htop           # live process/CPU/mem view
free -h              # memory
df -h                # disk space
iostat               # per-disk IO
vmstat 1 5           # virtual memory / system stats, sampled
ss -tulnp            # open ports
sar                  # historical stats (install sysstat)
ps aux --sort=-%cpu  # processes sorted by CPU
```

---

## 💽 Filesystems, mounts & disks

```bash
lsblk                # see all block devices & partitions
sudo fdisk -l        # list disks/partitions
df -h                # usage per mounted filesystem
mount                # current mounts
sudo mount /dev/sdb1 /mnt/data    # mount a partition
sudo umount /mnt/data              # unmount it
sudo blkid           # filesystem type & UUIDs
```

Common filesystems: `ext4` (default on Linux), `xfs`, `btrfs`, `ntfs` (Windows), `swap`.

`/etc/fstab` defines what mounts at boot — edit it to auto-mount drives:

```
UUID=1234-5678   /mnt/data   ext4   defaults   0  2
```

---

## 🚀 Beyond Bash

Once you're comfortable with Bash, adjacent skills skyrocket your value:

- **Python** — automate, process data, build tools (`apt install python3`)
- **Go / Rust** — fast system tools and CLIs
- **Configuration management** — Ansible, Terraform (define infrastructure as code)
- **Networking cli tools** — `curl`, `jq` (parse JSON), `tcpdump`
- **Cloud** — AWS/GCP/Azure CLIs on top of everything you've learned

Example — parse JSON from an API with `jq`:

```bash
curl -s https://api.github.com/repos/linux/linux | jq '.stargazers_count'
```

---

## 🧯 Common mistakes & fixes

- **Stuck in `vim`?** Press <kbd>Esc</kbd>, type `:q!`, press <kbd>Enter</kbd> to quit without saving. To save and quit: <kbd>Esc</kbd>, `:wq`, Enter. (See [Module 12](../12-Text-Editors/README.md) for a friendly vim guide.)
- **`docker: permission denied`** — either prefix with `sudo`, or add yourself to the docker group: `sudo usermod -aG docker $USER`, then log out and back in (or reboot WSL: `wsl --shutdown`).
- **`docker run -it ubuntu bash` exits immediately?** Without `-it`, Docker doesn't attach a terminal; with `-it` you get an interactive shell. Exit it with `exit`.
- **`iostat`/`sar`/`jq` not found** — install them: `sudo apt install sysstat jq`.
- **Editing `/etc/fstab` wrongly can stop the system booting!** Back it up first (`sudo cp /etc/fstab /etc/fstab.bak`), then test with `sudo mount -a`. Do this only in a VM until comfortable.
- **`git commit` says "Please tell me who you are"** — set your name/email once: `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`.
- **`apt install docker.io` vs Docker's official docs** — both work; for learning, `docker.io` from Ubuntu repos is simplest.

---

## 🏗️ Labs

Try the advanced tools safely with step-by-step labs:

👉 **[Module 10 Labs](labs/README.md)**

---

## ✏️ Try it yourself

1. Open `vim`, type a few lines, and save & quit. (Or use `nano` first!)
2. Initialize a `git` repo in a test folder and make two commits.
3. Pull the `ubuntu` Docker image and run a shell inside it.
4. Use `lsblk` and `df -h` to map out your disks.
5. Pull data from a public API and filter it with `curl | jq`.

---

## 🎯 Check your understanding

1. What is the difference between `vim` insert mode and normal mode?
2. What is a Docker **image** versus a **container**?
3. What does `ps aux --sort=-%cpu` do?
4. What is `/etc/fstab` for?
5. Name two tools that "level up" beyond pure Bash.

<details><summary>Click for answers</summary>

1. Insert mode = typing; normal mode = navigation/commands.
2. An **image** is a template; a **container** is a running instance of it.
3. Lists all processes sorted by CPU usage (highest first).
4. It defines which filesystems mount automatically at boot.
5. Python, Ansible, jq, Docker, Terraform, etc. (any reasonable two).

</details>

---

**Next → Bonus modules (optional): [Module 11 — Package Management](../11-Package-Management/README.md) · [Module 12 — Text Editors](../12-Text-Editors/README.md) · [Module 13 — Boot and Disks](../13-Boot-and-Disks/README.md) · [Module 14 — Monitoring and Troubleshooting](../14-Monitoring-and-Troubleshooting/README.md) — or jump straight to [Final Projects](../projects/README.md) to prove you're expert-level!**
