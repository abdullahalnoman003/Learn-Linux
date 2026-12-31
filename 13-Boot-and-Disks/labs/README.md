# 💽 Module 13 — Boot and Disks Labs

> **How to use these labs:** Labs 01–04 are **read-only**. Lab 05 is optional and safe: it formats a
> 50 MB **image file inside your home folder** via a loop device — it never touches a real disk.
> 🚨 Never run `mkfs`, `dd`, `fdisk`, or `wipefs` on real devices like `/dev/sda`. Finish Lab 05 with cleanup.

**Difficulty key:** ⭐ beginner · ⭐⭐ a bit more thinking

## Lab 01 — Map your disks with `lsblk` and `df` ⭐

**Objective:** Build a picture of every disk, partition, and mounted filesystem.
**Steps:** 1. Run `lsblk` and `lsblk -f`. 2. Run `df -h` and find the filesystem mounted at `/`.
3. Run `sudo blkid` and match a UUID with the one from `lsblk -f`.

**Expected output (abridged):**
```text
$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   50G  0 disk
├─sda2   8:2    0    2G  0 part /boot
└─sda3   8:3    0   47G  0 part /

$ df -h
/dev/sda3        46G   18G   26G  41% /
```

**Hint:** A disk can exist without being mounted. **Check your work:** point to your root partition
and state its disk name, partition name, filesystem type, size, and mount point.

<details><summary>Show solution</summary>

```bash
lsblk
lsblk -f
df -h
sudo blkid
```

</details>

## Lab 02 — Find the biggest folders in your home ⭐

**Objective:** Discover what's eating disk space without deleting anything by accident.
**Steps:** 1. Show your five largest home items: `du -sh ~/* | sort -h | tail -5`. 2. Drill into the
biggest folder (replace `.cache` with yours): `du -sh ~/.cache/* | sort -h | tail -5`. 3. Check
`df -h /`. 4. Name one safe cleanup — but don't delete yet.

**Expected output (abridged):** `4.0K Desktop`, `12M Documents`, `85M Downloads`, `210M .cache`, `430M .local`.

**Hint:** `du -sh` summarizes each item; `sort -h` sorts human sizes (`12M` before `430M`).
**Check your work:** name the biggest space consumer in your home and the biggest folder inside it.

<details><summary>Show solution</summary>

```bash
du -sh ~/* 2>/dev/null | sort -h | tail -5
du -sh ~/.cache/* 2>/dev/null | sort -h | tail -5
df -h /
```

</details>

## Lab 03 — Measure your boot time ⭐

**Objective:** See where boot time is spent and which services are slowest.
**Steps:** 1. Run `systemd-analyze`. 2. Check the top 5 slowest units with
`systemd-analyze blame | head -5`. 3. Check `systemctl get-default`. 4. Run
`systemctl list-dependencies --no-pager | head -20`.

**Expected output (abridged):**
```text
$ systemd-analyze
Startup finished in 2.1s (firmware) + 1.4s (loader) + 2.8s (kernel) + 12.5s (userspace) = 18.8s
```

**Hint:** In containers or some WSL setups, `systemd-analyze` may say "not supported" — note it and
move on, or try on a VM. **Check your work:** state your total boot time and one slow service.

<details><summary>Show solution</summary>

```bash
systemd-analyze
systemd-analyze blame | head -5
systemctl get-default
systemctl list-dependencies --no-pager | head -20
```

</details>

## Lab 04 — Inspect `/etc/fstab` (read-only) ⭐⭐

**Objective:** Read your boot-time mount configuration and decode every field.
**Steps:** 1. Print `cat -n /etc/fstab`. 2. Pick one non-comment line and identify all 6 fields.
3. Compare its UUID with `lsblk -f`. 4. Run `sudo findmnt --verify` (makes no changes). 5. Check
`findmnt /` and `findmnt /home`.

**Expected output (abridged):**
```text
$ cat -n /etc/fstab
    10  UUID=a1b2c3d4-...  /      ext4  errors=remount-ro  0  1

$ findmnt /
TARGET SOURCE         FSTYPE OPTIONS
/      /dev/sda3      ext4   rw,relatime,errors=remount-ro
```

**Hint:** Field order: device (`UUID=`), mount point, type, options, dump (`0`), pass (`1` root,
`2` others); `#` lines are comments. **Check your work:** explain your root line field by field.

<details><summary>Show solution</summary>

```bash
cat -n /etc/fstab
lsblk -f
sudo findmnt --verify
findmnt / && findmnt /home
```

</details>

## Lab 05 — Optional: safe loop-device filesystem lab ⭐⭐

**Objective:** Create a 50 MB file, attach it as a loop disk, format it, mount it, write a file, then
unmount, detach, and clean up — without touching any real disk.

> ⚠️ **Read first:** Uses `sudo` and formats **only** `/dev/loopN` attached to `~/disk-lab.img`.
> Double-check with `losetup -a` at every step, and complete the cleanup.

**Steps:** 1. `fallocate -l 50M ~/disk-lab.img`. 2. Attach it to a free loop device:
`LOOP=$(sudo losetup -f --show ~/disk-lab.img)` — note the printed device (e.g. `/dev/loop0`).
3. Format **that device**: `sudo mkfs.ext4 "$LOOP"`. 4. Mount it: `mkdir -p ~/mnt-test` and
`sudo mount "$LOOP" ~/mnt-test`. 5. Verify with `findmnt ~/mnt-test` and `df -h ~/mnt-test`.
6. Write a file: `echo hello-loop | sudo tee ~/mnt-test/hello.txt`. 7. Cleanup: `sudo umount
~/mnt-test`, `sudo losetup -d "$LOOP"`, `rmdir ~/mnt-test`, `rm ~/disk-lab.img`.

**Expected output (abridged):**
```text
$ findmnt ~/mnt-test
TARGET             SOURCE     FSTYPE OPTIONS
/home/you/mnt-test /dev/loop0 ext4   rw,relatime
$ sudo cat ~/mnt-test/hello.txt
hello-loop
```

**Hint:** `losetup -f --show file` finds a free loop device, attaches the file, and prints its name.
Keep it in a variable in one shell; cleanup order is `umount` → `losetup -d` → `rm`.
**Check your work:** `findmnt ~/mnt-test` and `losetup -a | grep disk-lab` print nothing, and the
image file is removed.

<details><summary>Show solution</summary>

```bash
fallocate -l 50M ~/disk-lab.img
LOOP=$(sudo losetup -f --show ~/disk-lab.img)
echo "Using $LOOP"
sudo losetup -a | grep disk-lab       # confirm it's our image

sudo mkfs.ext4 "$LOOP"                # format ONLY the loop device
mkdir -p ~/mnt-test
sudo mount "$LOOP" ~/mnt-test
findmnt ~/mnt-test && df -h ~/mnt-test

echo "hello-loop" | sudo tee ~/mnt-test/hello.txt
sudo cat ~/mnt-test/hello.txt

sudo umount ~/mnt-test                # cleanup: umount -> detach -> remove
sudo losetup -d "$LOOP"
rmdir ~/mnt-test && rm ~/disk-lab.img
losetup -a | grep disk-lab || echo "cleanup complete"
```

</details>

## 🎯 Finished?

Back to [Module 13](../README.md) or continue to
[Module 14 — Monitoring and Troubleshooting](../../14-Monitoring-and-Troubleshooting/README.md).
