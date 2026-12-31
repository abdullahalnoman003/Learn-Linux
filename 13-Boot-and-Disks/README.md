# 💽 Module 13 — Boot and Disks

> **Goal:** Understand what happens when Linux starts, and how disks, partitions, filesystems, and mounts fit together.

**Prev ← [Module 12 — Text Editors](../12-Text-Editors/README.md)**

A **bonus module**: most people use Linux for months without asking *"what happens between pressing the power button and the login screen?"* or *"where did my disk space go?"*. This module answers both.

---

## ✅ You'll learn

- The **boot sequence**: firmware → GRUB → kernel → systemd → targets → login
- Measure and inspect boot time with `systemd-analyze`
- **Disk vs partition vs filesystem vs mount** — the four words everyone mixes up
- Map storage with `lsblk`, `df -h`, `du -sh`, `blkid`, `sudo fdisk -l`
- How `/etc/fstab` mounts drives at boot (and how to test changes safely)
- Mount and unmount filesystems, and safe ways to reclaim disk space
- Why `mkfs`, `dd`, and `fdisk` demand extreme care

---

## 🧒 Explain it like I'm 5

**Boot = waking up a robot.**

1. You press the **power button** — the robot's body gets electricity.
2. **BIOS/UEFI** checks the body: *Is the CPU okay? Memory? Where is the boot disk?*
3. **GRUB** (the bootloader) is the "choose your brain" menu — pick which Linux to wake up.
4. The **Linux kernel** wakes up, loads drivers, and briefly uses a tiny toolbox (**initramfs**) to
   reach the real root filesystem.
5. **systemd** (PID 1, the robot's manager) starts all helper services.
6. systemd reaches the **target** (e.g. `graphical.target`), the login screen appears — ready!

**Disks = a giant library shelf.**

- The **disk** (`/dev/sda`, `/dev/nvme0n1`) is the whole shelf.
- A **partition** (`/dev/sda1`) is a labelled section of the shelf.
- A **filesystem** (`ext4`, `xfs`, `btrfs`, `vfat`) is the index system saying where each book sits.
- A **mount** attaches a section to a room in the house — `/` is the main room, `/home` can be its
  own room, and USB sticks attach under `/media/you/...`. You can't read books until it's mounted.

---

## 🚀 The boot sequence in detail

```text
Power on
  └─ BIOS / UEFI       firmware POST, finds boot device
      └─ GRUB          bootloader menu, loads kernel + initramfs
          └─ Kernel    initializes hardware, mounts initramfs (loads root-driver modules)
              └─ systemd (PID 1)  starts services in parallel
                  └─ targets  default.target -> multi-user.target -> graphical.target
                      └─ login  getty / display manager / SSH
```

```bash
systemd-analyze                                    # where boot time went
systemd-analyze blame | head -10                   # slowest services
systemctl get-default                              # default target
systemctl list-dependencies --no-pager | head -20  # what that target pulls in
```

Expected output (values vary):

```text
$ systemd-analyze
Startup finished in 2.1s (firmware) + 1.4s (loader) + 2.8s (kernel) + 12.5s (userspace) = 18.8s
graphical.target reached after 12.3s in userspace.
```

> 💡 Servers usually use `multi-user.target` (no GUI); desktops use `graphical.target`.

---

## 🗺️ Mapping your disks

```bash
lsblk                # tree of disks, partitions, sizes, mountpoints
lsblk -f             # + filesystem type, label, UUID
df -h                # human-readable usage per mounted filesystem
sudo fdisk -l        # detailed partition table
sudo blkid           # filesystem UUIDs and types
```

Expected output (trimmed):

```text
$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   50G  0 disk
├─sda1   8:1    0    1M  0 part
├─sda2   8:2    0    2G  0 part /boot
└─sda3   8:3    0   47G  0 part /

$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda3        46G   18G   26G  41% /
/dev/sda2       2.0G  120M  1.7G   7% /boot
```

### Device names

| Device | Meaning |
|--------|---------|
| `/dev/sda` | First SATA/SCSI/USB **disk** (whole disk) |
| `/dev/sda1` | First **partition** on that disk |
| `/dev/nvme0n1` | First **NVMe** SSD (whole disk) |
| `/dev/nvme0n1p1` | First partition on that NVMe disk (`p` = partition) |
| `/dev/loop0` | A **loop device** — a file pretending to be a disk |

Filesystem types: **ext4** (Ubuntu default), **xfs**, **btrfs**, **vfat/FAT32** (USB/EFI), **ntfs** (Windows), **swap** (memory overflow, not a filesystem).

---

## 📁 `/etc/fstab` — automatic mounts at boot

Each non-comment line has **6 fields**:

```text
<device>     <mount point>   <type>   <options>   <dump>   <pass>
UUID=abc...  /mnt/data       ext4     defaults    0        2
```

| Field | Meaning | Typical value |
|-------|---------|---------------|
| 1. Device | Partition, preferably by `UUID=...` (stable) | `UUID=1234...` |
| 2. Mount point | Folder where it appears (must exist) | `/mnt/data` |
| 3. Type | Filesystem type | `ext4`, `xfs`, `vfat`, `ntfs`, `swap` |
| 4. Options | Mount behavior | `defaults` (add `nofail` for USB disks) |
| 5. Dump | Backup flag — practically always `0` | `0` |
| 6. Pass | `fsck` order: root = `1`, others = `2`, skip = `0` | `2` |

```bash
cat /etc/fstab
sudo cp /etc/fstab /etc/fstab.bak      # ALWAYS back up before editing
sudo nano /etc/fstab                   # see Module 12 for editing safely
sudo findmnt --verify                  # validate syntax BEFORE rebooting
sudo mount -a                          # test mounting everything not yet mounted
```

> ⚠️ **A broken `/etc/fstab` can stop your system from booting.** Back up → edit → verify →
> `mount -a` → *then* reboot. Add `nofail` to non-essential drives so a missing disk doesn't block
> boot. Never edit `fstab` on a remote server without a recovery plan.

### Manual mount and unmount

```bash
sudo mkdir -p /mnt/test
sudo mount /dev/sdb1 /mnt/test     # ⚠️ only with a real spare/external disk!
sudo umount /mnt/test              # always unmount before unplugging
lsof +D /mnt/test                  # "target is busy"? find what's using it
```

> 🧪 **Safe practice:** don't practise on real partitions. Use a VM empty disk, a USB stick in a VM,
> or a **loop device** (a 50 MB file in your home) — see **Lab 05** in the labs.

---

## 🧹 Freeing disk space safely

```bash
du -sh * | sort -h                      # where space goes in current folder
sudo du -xh --max-depth=1 / | sort -h   # top-level folders, one filesystem only
sudo du -sh /var/log/* | sort -h | tail # biggest logs
sudo apt autoremove -y                  # orphaned packages
sudo apt clean                          # cached .deb files
sudo journalctl --vacuum-time=7d        # keep only 7 days of journal
```

Sample `du -sh * | sort -h`: `4.0K notes.txt`, `12K scripts`, `1.3M Pictures`, `48M Downloads`, `310M node_modules`.

> ⚠️ **Never `rm -rf` system folders to "make space".** Clear package caches, vacuum logs, and delete
> your own files. If you don't know what a folder is, look it up first.

---

## 🚨 Commands that can destroy data

```bash
mkfs.ext4 /dev/sda1            # erases the filesystem on that partition
dd if=image.iso of=/dev/sda    # overwrites the ENTIRE disk (one typo = disaster)
sudo fdisk /dev/sda            # edits partition tables; a wrong key wipes partitions
wipefs -a /dev/sdb             # erases filesystem signatures
```

- **Never** run these on `/dev/sda`, `/dev/nvme0n1`, or any disk with your data.
- Triple-check the device name with `lsblk` right before running.
- Practise **only** in a VM, on a disposable disk, or with a **loop device**. Classic disaster: meaning
  `/dev/sdb` but typing `/dev/sda`.

---

## 🧯 Common mistakes & fixes

| Mistake | What happens | Fix / prevention |
|---------|--------------|------------------|
| Confusing `/dev/sda` with `/dev/sda1` | Wrong device formatted/"busy" error | Run `lsblk`; match size + mountpoint |
| Editing `fstab` without backup/verify | Possible unbootable system | Back up, `findmnt --verify`, `mount -a` |
| Using `/dev/sdb1` in `fstab` | Disk order changes → wrong mount | Use `UUID=...` from `sudo blkid` |
| Pulling a USB stick without `umount` | Corrupted files | `sudo umount /media/you/usb` first |
| `umount: target is busy` | Shell or program inside the folder | `cd ~`, close apps, `lsof +D /mnt/test` |
| `dd` to `/dev/sda` instead of `/dev/sdb` | Entire main disk erased | Verify device twice; practise in a VM |
| `df` full but files are tiny | Inode exhaustion | Check `df -i` (see Module 14) |

---

## ✏️ Try it yourself

1. Run `lsblk -f` and identify your root filesystem and its type.
2. Run `systemd-analyze` and `systemd-analyze blame | head -5`. Slowest service?
3. Run `systemctl get-default` (desktop or server default?) and find your three largest folders:
   `du -sh ~/* | sort -h | tail -3`.
4. Read `/etc/fstab` and explain one line field by field (don't edit it yet!).

---

## 🏗️ Labs

Labs start read-only (map disks, find space hogs, inspect boot time) and end with an **optional,
clearly-warned loop-device lab**: create, format, mount, and unmount a fake 50 MB disk inside your
home folder — never touching a real disk.

👉 **[Open the Module 13 Labs](labs/README.md)**

- ⭐ Map disks (`lsblk`, `df`) · ⭐ Find big folders (`du`) · ⭐ Check boot time (`systemd-analyze`)
- ⭐⭐ Inspect `/etc/fstab` (read-only) · ⭐⭐ Optional safe loop-device filesystem lab

---

## 🎯 Check your understanding

1. Put the boot stages in order: systemd, kernel, GRUB, UEFI/BIOS, login manager.
2. What is the difference between a **disk**, a **partition**, a **filesystem**, and a **mount**?
3. Why is `UUID=` preferred over `/dev/sdb1` in `/etc/fstab`?
4. What are the 6 fields of an `/etc/fstab` line?
5. What is a **loop device**, and why is it safer for practising `mkfs` than `/dev/sda`?

<details><summary>Click for answers</summary>

1. UEFI/BIOS → GRUB → kernel → systemd → login manager.
2. Disk = whole drive; partition = a section of it; filesystem = structure organizing files on a partition; mount = attaching that filesystem to a directory in the tree (`/`, `/home`, `/mnt/data`).
3. Device names can change with boot order/hardware, while a UUID is tied to the filesystem itself — so the right partition is always mounted.
4. Device (often `UUID=...`), mount point, filesystem type, mount options, dump flag, pass/fsck order.
5. A loop device is a regular file (e.g. 50 MB in `~/`) exposed as a block device (e.g. `/dev/loop0`). Formatting it can only touch that test file, never your real disks.

</details>

---

**Next → [Module 14 — Monitoring and Troubleshooting](../14-Monitoring-and-Troubleshooting/README.md)**
