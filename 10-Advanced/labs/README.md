# 🧪 Module 10 Labs — Advanced Topics

These labs match [Module 10 — Advanced Topics](../README.md). Pick any order — they're optional power
tools, so do the ones that interest you. Install anything missing with `sudo apt install ...`.

```bash
mkdir -p ~/linux-practice/lab10
cd ~/linux-practice/lab10
```

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Editor survival](#lab-01--editor-survival) | `nano` and `vim` | ⭐ |
| [02 — Git save points](#lab-02--git-save-points) | `git init/add/commit/log` | ⭐⭐ |
| [03 — Disk explorer](#lab-03--disk-explorer) | `lsblk`, `df`, `mount` | ⭐ |
| [04 — JSON with jq](#lab-04--json-with-jq) | `curl` + `jq` | ⭐⭐ |
| [05 — Docker hello](#lab-05--docker-hello) | `docker run/build/ps` | ⭐⭐⭐ |

---

## Lab 01 — Editor survival

**Goal:** Create a file with `nano`, then prove you can survive `vim` (save, quit, and don't get stuck).

**Steps (nano):**

1. Open: `nano notes.txt`.
2. Type two lines: `Linux is fun` and `nano is friendly`.
3. Save: <kbd>Ctrl</kbd>+<kbd>O</kbd>, <kbd>Enter</kbd>. Exit: <kbd>Ctrl</kbd>+<kbd>X</kbd>.
4. Verify: `cat notes.txt`.

**Steps (vim survival):**

5. Open: `vim notes.txt`.
6. Press `i` (insert mode), type a third line, press <kbd>Esc</kbd> (back to normal mode).
7. Save and quit: type `:wq` and press <kbd>Enter</kbd>.
8. Verify: `cat notes.txt`.
9. **Escape drill:** open `vim escape.txt`, make a mess, then press <kbd>Esc</kbd>, type `:q!`, Enter — quits without saving. Confirm the file doesn't exist: `ls escape.txt`.

**Hint:** In vim, if keys don't type letters, you're in normal mode — press `i`. If you're in insert mode
and want to give a command, press <kbd>Esc</kbd> first.

<details><summary>Show solution</summary>

```bash
nano notes.txt
# type two lines, Ctrl+O, Enter, Ctrl+X
cat notes.txt

vim notes.txt
# press i, type a line, press Esc, type :wq, Enter
cat notes.txt

vim escape.txt
# press i, type anything, press Esc, type :q! , Enter
ls escape.txt     # should say No such file or directory
```

</details>

**Check yourself:** `notes.txt` contains 3 lines, and `escape.txt` was not saved. ✅

---

## Lab 02 — Git save points

**Goal:** Make a tiny repository with two commits and look at the history.

**Steps:**

1. Make a folder and enter it:
   ```bash
   mkdir -p git-demo && cd git-demo
   ```
2. Tell git who you are (once per machine):
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
3. Start a repo: `git init`.
4. Create a file: `echo "version 1" > app.txt`.
5. Check status: `git status`.
6. Stage and commit: `git add app.txt` then `git commit -m "First version"`.
7. Change the file: `echo "version 2" >> app.txt`.
8. Commit again: `git add app.txt` then `git commit -m "Second version"`.
9. View history: `git log --oneline`.
10. Go back and see the first version: `git show HEAD~1:app.txt`.

**Hint:** `git status` tells you exactly what to do next — read its "use git add..." suggestions.

<details><summary>Show solution</summary>

```bash
mkdir -p git-demo && cd git-demo
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git init
echo "version 1" > app.txt
git status
git add app.txt
git commit -m "First version"
echo "version 2" >> app.txt
git add app.txt
git commit -m "Second version"
git log --oneline
git show HEAD~1:app.txt
```

</details>

**Check yourself:** `git log --oneline` shows 2 commits and `git show HEAD~1:app.txt` prints `version 1`. ✅

---

## Lab 03 — Disk explorer

**Goal:** Map the disks, partitions, and mounts on your machine (read-only).

**Steps:**

1. List block devices: `lsblk`.
2. Add filesystem types and labels: `lsblk -f`.
3. Show free space per mount: `df -h`.
4. Show current mounts (first 15 lines): `mount | head -15`.
5. Identify which device holds `/`: run `df -h /` and read the "Filesystem" column.
6. Find the biggest folder in your home: `du -sh ~/* 2>/dev/null | sort -h | tail -5`.

**Hint:** On WSL, `/dev/sdX` looks like a virtual disk; on cloud VMs it may be `/dev/sda1` or `/dev/nvme0n1p1`.

<details><summary>Show solution</summary>

```bash
lsblk
lsblk -f
df -h
mount | head -15
df -h /
du -sh ~/* 2>/dev/null | sort -h | tail -5
```

</details>

**Check yourself:** You can name the device that holds `/` and your biggest home folder. ✅

---

## Lab 04 — JSON with jq

**Goal:** Fetch a public JSON API and pull out the fields you want.

**Steps:**

1. Install `jq` if needed: `sudo apt install jq`.
2. Download the JSON into a file: `curl -s https://api.github.com/repos/torvalds/linux > repo.json`.
   *(If the network is blocked, skip to step 5 and use the sample data below.)*
3. Check it's valid JSON: `jq . repo.json | head -20`.
4. Extract fields:
   ```bash
   jq '{name: .name, stars: .stargazers_count, forks: .forks_count}' repo.json
   jq -r '.description' repo.json
   ```
5. Sample offline JSON (works without internet):
   ```bash
   echo '{"name":"demo","stars":42,"tags":["easy","fun"]}' > demo.json
   jq '.name, .stars, .tags[0]' demo.json
   ```

**Hint:** `jq .` pretty-prints; `jq -r` prints raw strings (no quotes).

<details><summary>Show solution</summary>

```bash
sudo apt install jq
curl -s https://api.github.com/repos/torvalds/linux > repo.json
jq . repo.json | head -20
jq '{name: .name, stars: .stargazers_count, forks: .forks_count}' repo.json
jq -r '.description' repo.json

echo '{"name":"demo","stars":42,"tags":["easy","fun"]}' > demo.json
jq '.name, .stars, .tags[0]' demo.json
```

</details>

**Check yourself:** `jq` printed the repo info fields without errors. ✅

---

## Lab 05 — Docker hello

**Goal:** Run a container, enter one, and build a tiny image from a Dockerfile.

> ⚠️ Needs Docker working. On WSL, Docker Desktop or `docker.io` with systemd works best. If Docker
> isn't available, just read the steps today and come back on a VM/cloud server.

**Steps:**

1. Install and start Docker (Ubuntu):
   ```bash
   sudo apt install docker.io
   sudo systemctl enable --now docker
   ```
2. Run the official hello test: `sudo docker run --rm hello-world`.
3. Run a shell inside Ubuntu (then type `exit` to leave): `sudo docker run -it ubuntu bash`.
4. See containers: `sudo docker ps -a`.
5. Build your own image:
   ```bash
   mkdir -p myimage && cd myimage
   cat > Dockerfile <<'EOF'
   FROM alpine:latest
   CMD ["echo", "Hello from my first container!"]
   EOF
   sudo docker build -t myhello .
   sudo docker run --rm myhello
   ```

**Hint:** If you add yourself to the docker group (`sudo usermod -aG docker $USER`) and log out/in, you can
drop `sudo` from docker commands.

<details><summary>Show solution</summary>

```bash
sudo apt install docker.io
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker run -it ubuntu bash      # type exit to leave
sudo docker ps -a

mkdir -p myimage && cd myimage
cat > Dockerfile <<'EOF'
FROM alpine:latest
CMD ["echo", "Hello from my first container!"]
EOF
sudo docker build -t myhello .
sudo docker run --rm myhello
```

</details>

**Check yourself:** You saw "Hello from Docker!" and your own image printed `Hello from my first container!`. ✅

---

🎉 **You've finished all the modules!** Head to the [Final Projects](../../projects/README.md) and build something real.
