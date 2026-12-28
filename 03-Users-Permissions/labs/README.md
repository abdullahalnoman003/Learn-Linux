# 🧪 Module 03 Labs — Users, Groups & Permissions

These labs match [Module 03 — Users, Groups & Permissions](../README.md).

> ⚠️ **Safety:** Some labs need `sudo`. Only change files inside your practice folder. When you create a
> test user, delete it at the end. Never edit `/etc/sudoers` by hand — a typo can lock you out.

```bash
mkdir -p ~/linux-practice/lab03
cd ~/linux-practice/lab03
```

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Decode permissions](#lab-01--decode-permissions) | reading `ls -l` | ⭐ |
| [02 — Number game](#lab-02--number-game) | `chmod` octal & symbolic | ⭐ |
| [03 — Group playground](#lab-03--group-playground) | groups & shared folders | ⭐⭐ |
| [04 — Create & remove a user](#lab-04--create--remove-a-user) | `useradd`, `passwd`, `userdel` | ⭐⭐ |
| [05 — Borrow root safely](#lab-05--borrow-root-safely) | `sudo`, `chown` | ⭐⭐ |

---

## Lab 01 — Decode permissions

**Goal:** Read the permission string from `ls -l` out loud.

**Steps:**

1. Run `ls -l /etc/hostname`.
2. Write down the first 10 characters (for example `-rw-r--r--`).
3. Answer: who can read? who can write? who can execute?
4. Repeat with `/etc` (`ls -ld /etc`) and notice the leading `d`.

**Example output:**

```text
-rw-r--r-- 1 root root 10 Aug 31 10:00 /etc/hostname
```

**Hint:** first char = type (`-` file, `d` folder), then owner / group / others.

<details><summary>Show solution</summary>

```bash
ls -l /etc/hostname
ls -ld /etc
```

- `-rw-r--r--`: owner (`root`) read+write, group read, others read.
- `drwxr-xr-x`: it's a **directory**; everyone can read and enter, only owner can change it.

</details>

**Check yourself:** You can explain every character of `-rw-r--r--`. ✅

---

## Lab 02 — Number game

**Goal:** Create four files and give each one a different octal permission.

**Steps:**

1. Create four files: `touch private.txt shared.txt script.sh public.txt`.
2. Set permissions:
   - `chmod 600 private.txt` (only owner can read/write)
   - `chmod 644 shared.txt` (owner writes; everyone reads)
   - `chmod 755 script.sh` (owner runs; everyone reads/executes)
   - `chmod 640 public.txt` (owner read/write; group reads; others nothing)
3. Check them all: `ls -l`.

**Hint:** 4 = read, 2 = write, 1 = execute. Add them up: 6 = rw, 4 = r, 7 = rwx.

<details><summary>Show solution</summary>

```bash
touch private.txt shared.txt script.sh public.txt
chmod 600 private.txt
chmod 644 shared.txt
chmod 755 script.sh
chmod 640 public.txt
ls -l
```

**Expected:**

```text
-rw-r----- 1 you you ... public.txt
-rw------- 1 you you ... private.txt
-rwxr-xr-x 1 you you ... script.sh
-rw-r--r-- 1 you you ... shared.txt
```

</details>

**Check yourself:** `ls -l` matches the expected column exactly. ✅

**Symbolic shortcut:** try `chmod u+x script.sh`, `chmod g-w shared.txt`, `chmod o-r public.txt` and list again.

---

## Lab 03 — Group playground

**Goal:** Make a group-shared folder and a sticky folder.

**Steps:**

1. Create a group (needs `sudo`): `sudo groupadd linuxlearners`.
2. Add yourself to it: `sudo usermod -aG linuxlearners $USER`.
3. Check membership: `groups`.
   *If the new group isn't shown yet, log out/in (or open a new terminal) — group changes apply on new login.*
4. Make a shared folder owned by that group:
   ```bash
   mkdir shared
   sudo chown $USER:linuxlearners shared
   chmod 770 shared
   ```
5. Make a sticky folder and inspect the `t`:
   ```bash
   mkdir sticky
   chmod +t sticky
   ls -ld shared sticky
   ```
6. Clean up the group: `sudo groupdel linuxlearners` (after removing yourself from it if needed).

**Hint:** `770` = owner and group have `rwx`, others have nothing. The sticky bit shows as `t`.

<details><summary>Show solution</summary>

```bash
sudo groupadd linuxlearners
sudo usermod -aG linuxlearners $USER
groups
mkdir shared
sudo chown $USER:linuxlearners shared
chmod 770 shared
mkdir sticky
chmod +t sticky
ls -ld shared sticky
# expected: drwxrwx--- ... shared
#           drwxr-xr+t ... sticky
sudo groupdel linuxlearners
```

</details>

**Check yourself:** You saw `drwxrwx---` for `shared` and a `t` at the end for `sticky`. ✅

---

## Lab 04 — Create & remove a user

**Goal:** Create a temporary user with a home directory, then remove it cleanly.

**Steps:**

1. Create the user: `sudo useradd -m testuser`.
2. Check the account: `id testuser`.
3. Set a password: `sudo passwd testuser` (type a simple test password twice).
4. Look at the home directory: `ls -ld /home/testuser` and `ls /home/testuser`.
5. Remove the user **and** their home: `sudo userdel -r testuser`.
6. Confirm: `id testuser` should now say "no such user".

**Hint:** `-m` creates `/home/testuser`; `-r` removes it when deleting.

<details><summary>Show solution</summary>

```bash
sudo useradd -m testuser
id testuser
sudo passwd testuser
ls -ld /home/testuser
ls -a /home/testuser
sudo userdel -r testuser
id testuser
```

**Expected after deletion:** `id: 'testuser': no such user`.

</details>

**Check yourself:** `testuser` no longer exists and `/home/testuser` is gone. ✅

---

## Lab 05 — Borrow root safely

**Goal:** See `sudo` in action and understand ownership.

**Steps:**

1. Run `whoami` (you) and then `sudo whoami` (root). Notice the difference!
2. See what you may run as root: `sudo -l`.
3. Create a file and check its owner: `touch mine.txt && ls -l mine.txt`.
4. Change its owner to `root` (needs sudo): `sudo chown root:root mine.txt`.
5. List it — now only root can write it. Try `echo hi >> mine.txt` and see `Permission denied`.
6. Give it back to yourself: `sudo chown $USER:$USER mine.txt`. Append again — it works.

**Hint:** `$USER` expands to your username. `sudo` acts only for that one command.

<details><summary>Show solution</summary>

```bash
whoami
sudo whoami              # root
sudo -l
touch mine.txt
ls -l mine.txt
sudo chown root:root mine.txt
ls -l mine.txt
echo hi >> mine.txt      # Permission denied (as normal user)
sudo chown $USER:$USER mine.txt
echo hi >> mine.txt      # works again
```

</details>

**Check yourself:** You saw `whoami` return `root` only with `sudo`, and fixed the ownership afterward. ✅

---

🎉 **Nice job!** Continue with [Module 04 — Shell & Bash Scripting](../../04-Shell-and-Bash/README.md).
