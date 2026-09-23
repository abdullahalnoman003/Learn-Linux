# 🛠️ Final Projects — Prove You're Expert-Level

> **Goal:** Combine everything you've learned into real, portfolio-worthy projects.

These projects get progressively harder. Each one tests skills from **multiple modules** across the
course. Do them in order — or jump to whichever interests you most.

---

## 🛡️ Project 1 — Personal System Administrator

**Modules used:** 01, 02, 03, 05, 08

Install Ubuntu (WSL or VM) and become the admin of your own machine:

- Create two user accounts, one in the `sudo` group, one not.
- Set up sensible file permissions on their home folders.
- Install a few packages with `apt`.
- Write a Bash script that backs up your `~/Documents` inside a dated `.tar.gz`.
- Schedule that backup with `cron` to run daily.

**Done when:** you can roll back disk space pressure and find the backup from any date.

---

## 🌐 Project 2 — Web Log Analysis Pipeline

**Modules used:** 06, 07

Generate a fake `access.log`, then build a Bash pipeline to analyze it:

- Count total requests.
- List the top 10 IP addresses by number of requests.
- Show which HTTP status codes (200, 404, 500...) appear and how often.
- List the 5 most-requested URLs.

Generate sample data with a small script or `awk`-based random IPs, then:

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
```

**Done when:** a single pipeline answers all four questions.

---

## 🖥️ Project 3 — Deploy & Secure a Web Server

**Modules used:** 05, 07, 09

On a VM or cloud instance:

- Install **nginx** (a web server).
- Serve a simple `index.html`.
- Enable `ufw` with default-deny incoming; allow only `22`, `80`, `443`.
- Set up **SSH keys** and disable password-based SSH login.
- Confirm you can still `ssh` in *after* disabling passwords.

**Done when:** your page loads over HTTP on a public IP, and the only open ports are 22/80/443.

---

## ⏰ Project 4 — Automated Monitoring Agent

**Modules used:** 04, 06, 08, 10

Build a monitoring script that runs hourly via a **systemd timer**:

- Collect `df -h`, `free -h`, `uptime`, and `ss -tulnp`.
- Detect when disk usage exceeds 80% and log a warning.
- Append everything to a dated report file in `/var/log/monitor/`.
- Use `journalctl -u` to verify it runs.

**Done when:** you can show a full week of hourly reports with at least one disk/CPU alert.

---

## 🐳 Project 5 — Containerized App

**Modules used:** 08, 10

Containerize a tiny web app:

- Write a `Dockerfile` that installs `nginx` and copies an `index.html`.
- Build and run it, mapping port `8080` to port `80`.
- Verify it from your browser.
- Then run a second containerized service (e.g. a database) and confirm the two can talk.

**Done when:** a fresh machine can run your app with `docker run` after cloning your repo.

---

## 🛰️ Project 6 — Multi-Server Architecture (Advanced)

**Modules used:** all

Simulate a small production setup on 2–3 VMs:

- **Server A (web):** nginx serving a site, SSH key-only, firewall on.
- **Server B (db):** a database, only reachable *from Server A* (firewalled off from the internet).
- **Server A** queries **Server B** through a small script (e.g. via `curl` to an API you write).
- Automate the whole install with an **Ansible** playbook or a set of Bash scripts.

**Done when:** the whole stack is reproducible from scratch by running one script.

---

## 📁 How to submit / showcase

- Put each project in its own folder in this `projects/` directory.
- Include a `README.md` describing what it does and how to run it.
- Add screenshots or sample output.
- Share it! Open a PR to add your finished project so others can learn from it.

> 🎉 **Community challenge:** make a pull request with your finished Project 3 or 5 and it may be
> featured here as a reference implementation.

---

**You've reached the end of the path. 🐧 You are now a confident, hands-on Linux user.**
