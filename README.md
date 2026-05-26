# Lab: What Is the `/boot` Directory?

- **Series:** linux-ops-mastery — Linux Filesystem Hierarchy Standard
- **Subjects covered:** Purpose of `/boot` under FHS 3.0, `vmlinuz-*` kernel images, `initramfs-*.img` early-userspace archives, `System.map-*`, GRUB 2 configuration (`/boot/grub2/grub.cfg`), Boot Loader Specification (BLS) entries under `/boot/loader/entries/`, free-space requirements for kernel updates, identifying the running kernel vs installed kernels
- **Career arcs covered:** RHCSA (every "boot to rescue", "set default kernel", "fix grub" task touches `/boot`), RHCE (Ansible kernel rollouts depend on `/boot` space), SRE (post-upgrade "won't boot" is almost always a `/boot` issue), DevOps (immutable images need predictable BLS entries), AI/MLOps (kernel pinning for NVIDIA driver compatibility lives here)
- **Prerequisite:** Basic `ls`, `cd`, `cat`, shell on RHEL 9 / Rocky 9 / Ubuntu
- **Time Estimate:** 20 to 35 minutes
- **Difficulty arc:** Task 1 inspect · 2–3 inventory + read · 4–5 demonstrate purpose · 6 capstone audit

---

## Objective

Move from "I never look in `/boot` until something breaks" to a structural understanding of **what `/boot` contains and why it has its own filesystem**. By the end of this lab you can list the contents of `/boot`, identify the kernel image and initramfs for every installed kernel, read the GRUB 2 configuration, enumerate Boot Loader Specification (BLS) entries on RHEL 9, check the free space (the silent killer of kernel updates), and tell the difference between the **running** kernel and the **installed** kernels.

You will also build the audit muscle that turns "the host won't boot after `dnf update`" from a panic into a five-minute fix.

*The capstone is the audit prompt: list every installed kernel, identify the running one, identify the default one, identify the most recently added one, and verify there is enough free space for the next upgrade.*

---

## Concept: Why `/boot` Exists

`/boot` exists because the bootloader (GRUB 2 on RHEL 9) and the kernel both need files **before** the root filesystem is mounted. The whole rest of Linux is irrelevant if these few files cannot be read at power-on. FHS reserves `/boot` for "static files of the boot loader."

```
   ┌────────────────────────────────────────────────────────────┐
   │  Power on                                                   │
   │       │                                                     │
   │       ▼                                                     │
   │  Firmware (UEFI / BIOS) reads /boot/efi or MBR              │
   │       │                                                     │
   │       ▼                                                     │
   │  GRUB 2 reads /boot/grub2/grub.cfg + BLS entries            │
   │       │                                                     │
   │       ▼                                                     │
   │  Kernel image    /boot/vmlinuz-X.Y.Z   loads into RAM       │
   │  Initramfs       /boot/initramfs-X.Y.Z.img loads into RAM   │
   │       │                                                     │
   │       ▼                                                     │
   │  Kernel pivots to real root filesystem (/)                  │
   └────────────────────────────────────────────────────────────┘
```

> **Why this matters:** `/boot` is the **only** directory that the firmware-stage bootloader can read before Linux is running. Lose it, and the system will not even start. Fill it, and `dnf update` will refuse to install the next kernel.

---

## 📜 Why `/boot` Exists — The Story

In the earliest Unixes the kernel sat in `/` (root) under a name like `/unix` or `/vmunix`. The bootloader was tiny and hard-coded into the disk's boot sector. As soon as Linux introduced **loadable initramfs images** in the 1990s and **modular kernels** with separate `System.map` files, those boot artifacts started crowding `/`. Distributions began moving them into a dedicated `/boot` directory, and the FHS formalized that choice.

There is also a hardware reason. Many BIOSes — and a few embedded systems even today — can only read files near the start of the disk, below the 1024-cylinder mark. The fix was to put `/boot` on a **separate small partition** at the front of the drive. RHEL still installs this way by default: `/boot` is a 1 GB XFS partition mounted before the LVM root.

UEFI added a second twist: a small FAT32 **EFI System Partition** mounted at `/boot/efi/`. The firmware reads `.efi` binaries directly from that partition, then chainloads GRUB, which then reads the kernel and initramfs from the larger `/boot`. RHEL 9 places both — the EFI bootloader and the Linux kernels — under `/boot`.

In 2017 Red Hat adopted the **Boot Loader Specification (BLS)**: instead of a single monolithic `grub.cfg`, each installed kernel ships a tiny snippet under `/boot/loader/entries/*.conf`. `grub2-mkconfig` aggregates them. This is why on RHEL 9 you usually edit `/etc/default/grub` and let the tooling regenerate the BLS files, rather than hand-editing `grub.cfg` directly.

> **The point of the story:** `/boot` is small on purpose, separate on purpose, and **the most fragile directory on the system** — every file in it is consumed before the kernel has even mounted root.

---

## 👪 The `/boot` Family — Who Lives There

### Per-kernel files (you get one set per installed kernel)

| File pattern | Role | Created by |
|---|---|---|
| `vmlinuz-KVER` | Compressed kernel image (the actual kernel binary) | `kernel` RPM |
| `initramfs-KVER.img` | Early-userspace archive used to mount real root | `dracut` (post-install scriptlet) |
| `System.map-KVER` | Kernel symbol table for crash analysis | `kernel` RPM |
| `config-KVER` | The `.config` the kernel was built with | `kernel` RPM |
| `symvers-KVER.gz` | Module symbol versions | `kernel` RPM |
| `loader/entries/MACHINE_ID-KVER.conf` | BLS boot menu entry | `kernel-install` |

### Bootloader files

| Path | Role | Notes |
|---|---|---|
| `/boot/grub2/grub.cfg` | The compiled bootloader menu | **Regenerated** by `grub2-mkconfig`; do not hand-edit on RHEL 9 |
| `/boot/grub2/grubenv` | Persistent env vars (default kernel, last boot success) | Edited via `grub2-editenv` |
| `/boot/loader/entries/*.conf` | One BLS entry per kernel | New files appear here on `dnf install kernel` |
| `/boot/efi/EFI/redhat/grubx64.efi` | UEFI GRUB binary | Lives on the EFI System Partition |
| `/boot/efi/EFI/redhat/shimx64.efi` | Secure Boot shim | RHEL is signed; do not replace |

### Things people often confuse with `/boot` contents

| Looks like `/boot` but isn't | Where it actually lives | Why |
|---|---|---|
| Kernel sources | `/usr/src/kernels/KVER/` | Source code is not needed to boot |
| Kernel modules | `/lib/modules/KVER/` | Loaded after `/` is mounted |
| `/etc/default/grub` | `/etc/` | This is **input** to `grub2-mkconfig`, not bootloader runtime |
| Boot logs | `/var/log/boot.log` | Logs are not needed to boot |

> **The point of the family tree:** Three artifacts per kernel — `vmlinuz`, `initramfs`, and a BLS snippet — multiplied by however many kernels you keep, plus a single GRUB binary. That is the whole inventory.

---

## 🔬 The Anatomy of `ls -lh /boot` — In One Diagram

```
$ ls -lh /boot
total 156M
-rw-r--r--. 1 root root  255K Jul  5  2024 config-5.14.0-427.13.1.el9_4.x86_64
-rw-r--r--. 1 root root  255K Mar 12 10:02 config-5.14.0-503.15.1.el9_5.x86_64
drwx------. 4 root root  4.0K Mar 12 10:02 efi
drwx------. 2 root root  4.0K Jul  5  2024 grub2
-rw-------. 1 root root   78M Mar 12 10:02 initramfs-5.14.0-503.15.1.el9_5.x86_64.img
-rw-------. 1 root root   66M Jul  5  2024 initramfs-5.14.0-427.13.1.el9_4.x86_64.img
drwxr-xr-x. 3 root root  4.0K Mar 12 10:02 loader
-rw-------. 1 root root  6.0M Mar 12 10:02 System.map-5.14.0-503.15.1.el9_5.x86_64
-rwxr-xr-x. 1 root root  12M  Mar 12 10:02 vmlinuz-5.14.0-503.15.1.el9_5.x86_64
  │             │   │      │            │
  │             │   │      │            └─ Kernel version baked into every filename
  │             │   │      └─ Last modification — usually = install time
  │             │   └─ Size (kernel ≈ 12 MB, initramfs ≈ 60–80 MB)
  │             └─ Owner is always root:root
  └─ Mode — initramfs is 600 because it can contain LUKS/key material on encrypted hosts.

Filename anatomy:
  vmlinuz-5.14.0-503.15.1.el9_5.x86_64
   │        │  │   │  │  │   │   │
   │        │  │   │  │  │   │   └─ Architecture
   │        │  │   │  │  │   └─ Distribution tag (el9_5 = RHEL 9.5 zstream)
   │        │  │   │  │  └─ Maintenance release count
   │        │  │   │  └─ Minor release count
   │        │  │   └─ Patch level
   │        │  └─ Minor version
   │        └─ Major kernel version
   └─ "v" for "vmlinuz" — the historic name for a compressed bootable kernel
```

> **Reading rule:** Match a `vmlinuz-KVER` to its `initramfs-KVER.img` to its `loader/entries/*-KVER.conf` by **exact version suffix**. A mismatch is the most common reason a kernel "boots but hangs."

---

## 📚 `/boot` Reference Table

| Task | Command | Notes |
|---|---|---|
| List `/boot` | `ls /boot` | First view |
| Human-readable sizes | `ls -lh /boot` | Spot oversized initramfs |
| Show free space | `df -h /boot` | Critical before `dnf update` |
| Running kernel | `uname -r` | Always matches a `vmlinuz-*` in `/boot` |
| Installed kernels | `rpm -q kernel` | One line per installed kernel |
| Default kernel | `grubby --default-kernel` | Reads `grubenv` |
| Default BLS title | `grubby --default-title` | Human label of default |
| List BLS entries | `ls /boot/loader/entries/` | One file per kernel |
| Show one entry | `cat /boot/loader/entries/*.conf` | Title, linux, initrd, options |
| Regenerate grub menu | `grub2-mkconfig -o /boot/grub2/grub.cfg` | Recompile after major changes |
| Set new default | `grubby --set-default /boot/vmlinuz-KVER` | Persists via `grubenv` |

> **Rule one of `/boot`:** Read first, regenerate second. Hand-editing `grub.cfg` on RHEL 9 will be overwritten the next time `grub2-mkconfig` runs.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | EX200 includes "boot into rescue" and "modify kernel boot parameters" — both require knowing `/boot`. |
| **RHCE candidate** | Ansible's `ansible.posix.reboot` is meaningless without correct `/boot` state; kernel rollouts via roles touch this dir. |
| **SRE / Platform** | The first thing to check after a failed reboot is `/boot` free space and BLS entries. |
| **DevOps** | Golden images and AMIs pin kernel + initramfs versions for reproducible boots. |
| **AI / MLOps** | NVIDIA drivers are kernel-version-specific; pinning a kernel via `/boot` and `grubby` is daily work. |

---

## 🔧 The 6 Tasks

> Six inspection phases that build the **enter → inventory → identify → understand → check → audit** habit for `/boot`.

---

### Task 1 — Inspect the contents of `/boot`

**Purpose:** Get the first overview of `/boot` — what files are there, how big they are, and what the layout looks like.

```bash
ls /boot
echo "---"
ls -lh /boot
echo "---"
ls /boot/grub2/ /boot/loader/ 2>/dev/null
```

**Human-Readable Breakdown:** List the top of `/boot` in plain form, then re-list with human-readable sizes to spot the large initramfs files, then peek at the GRUB and loader subdirectories.

**Reading it left to right:** `ls /boot` enumerates entries. `ls -lh` adds `-l` (long format) and `-h` (human sizes like `78M`). `/boot/grub2/` holds the GRUB binary configuration; `/boot/loader/` holds BLS data.

**The story:** Every `/boot` audit starts with this snapshot. The size profile (initramfs ≈ 60–80 MB each, vmlinuz ≈ 10–12 MB each, plus GRUB files) is consistent across RHEL 9 hosts.

**Expected output:**

```text
config-5.14.0-427.13.1.el9_4.x86_64
config-5.14.0-503.15.1.el9_5.x86_64
efi
grub2
initramfs-5.14.0-427.13.1.el9_4.x86_64.img
initramfs-5.14.0-503.15.1.el9_5.x86_64.img
loader
System.map-5.14.0-427.13.1.el9_4.x86_64
System.map-5.14.0-503.15.1.el9_5.x86_64
vmlinuz-5.14.0-427.13.1.el9_4.x86_64
vmlinuz-5.14.0-503.15.1.el9_5.x86_64
---
total 156M
-rw-r--r--. 1 root root 255K Jul  5  2024 config-5.14.0-427.13.1.el9_4.x86_64
-rw-r--r--. 1 root root 255K Mar 12 10:02 config-5.14.0-503.15.1.el9_5.x86_64
drwx------. 4 root root 4.0K Mar 12 10:02 efi
drwx------. 2 root root 4.0K Jul  5  2024 grub2
-rw-------. 1 root root  66M Jul  5  2024 initramfs-5.14.0-427.13.1.el9_4.x86_64.img
-rw-------. 1 root root  78M Mar 12 10:02 initramfs-5.14.0-503.15.1.el9_5.x86_64.img
---
grub.cfg  grubenv
entries
```

**Switches**

| Token | Meaning |
|---|---|
| `ls /boot` | Plain enumeration |
| `ls -l` | Long format with mode/owner/size |
| `ls -h` | Human-readable file sizes |
| `2>/dev/null` | Silence "Permission denied" on `grub2/` if not root |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Permission denied` on `/boot/grub2/` | Use `sudo ls`; `grub2/` is mode 700 |
| `/boot` is empty | Filesystem not mounted — check `mount \| grep boot` |
| Only one kernel listed | Fresh install or aggressive cleanup |

---

### Task 2 — Identify `vmlinuz-*` and `initramfs-*` for every installed kernel

**Purpose:** Match each `vmlinuz` to its initramfs by exact version suffix and confirm the running kernel has matching files.

```bash
ls -1 /boot/vmlinuz-*
echo "---"
ls -1 /boot/initramfs-*.img
echo "---"
RUNNING=$(uname -r)
echo "RUNNING_KERNEL=$RUNNING"
ls -l /boot/vmlinuz-"$RUNNING" /boot/initramfs-"$RUNNING".img
file /boot/vmlinuz-"$RUNNING"
file /boot/initramfs-"$RUNNING".img
```

**Human-Readable Breakdown:** List all kernels and all initramfs files, capture the running kernel version with `uname -r`, then `ls` and `file` only the running-kernel pair to confirm they exist and are the expected types.

**Reading it left to right:** `ls -1` prints one entry per line. `uname -r` prints the kernel release of the **currently running** kernel. `file` reports the file type via libmagic — `vmlinuz` should show "Linux kernel x86 boot executable bzImage" and the initramfs should show "ASCII cpio archive" or "gzip compressed data".

**The story:** A `vmlinuz` without a matching `initramfs.img` will boot to a kernel panic ("Cannot mount root"). This pair check is the single most useful sanity test in `/boot`.

**Expected output:**

```text
/boot/vmlinuz-5.14.0-427.13.1.el9_4.x86_64
/boot/vmlinuz-5.14.0-503.15.1.el9_5.x86_64
---
/boot/initramfs-5.14.0-427.13.1.el9_4.x86_64.img
/boot/initramfs-5.14.0-503.15.1.el9_5.x86_64.img
---
RUNNING_KERNEL=5.14.0-503.15.1.el9_5.x86_64
-rwxr-xr-x. 1 root root 12M  Mar 12 10:02 /boot/vmlinuz-5.14.0-503.15.1.el9_5.x86_64
-rw-------. 1 root root 78M  Mar 12 10:02 /boot/initramfs-5.14.0-503.15.1.el9_5.x86_64.img
/boot/vmlinuz-5.14.0-503.15.1.el9_5.x86_64: Linux kernel x86 boot executable bzImage, version 5.14.0-503.15.1.el9_5.x86_64
/boot/initramfs-5.14.0-503.15.1.el9_5.x86_64.img: ASCII cpio archive (SVR4 with no CRC)
```

**Switches**

| Token | Meaning |
|---|---|
| `ls -1` | One entry per line |
| `uname -r` | Running kernel release |
| `file PATH` | Report content type |
| `vmlinuz-KVER` | Compressed kernel image |
| `initramfs-KVER.img` | Early userspace cpio archive |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Missing initramfs for running kernel | `sudo dracut --force /boot/initramfs-$(uname -r).img $(uname -r)` |
| `file` says "data" | Corrupt download — reinstall the kernel RPM |
| Two kernels with same version | Re-extracted RPM — keep one, remove duplicate `*.rpmsave` |

---

### Task 3 — Read the GRUB 2 configuration

**Purpose:** Look at `/boot/grub2/grub.cfg` and `/etc/default/grub` to understand the two halves of GRUB configuration on RHEL 9 — runtime menu and editable defaults.

```bash
sudo head -n 40 /boot/grub2/grub.cfg
echo "---"
sudo grub2-editenv list
echo "---"
cat /etc/default/grub
echo "---"
grubby --info=ALL | head -n 30
```

**Human-Readable Breakdown:** Read the first lines of the compiled `grub.cfg` (note the "DO NOT EDIT" header), dump the persistent GRUB environment (default kernel pointer, last-boot status), show the admin-editable defaults file, and let `grubby` summarize every known kernel entry.

**Reading it left to right:** `grub.cfg` is the **compiled** output and contains the warning "It is automatically generated by grub2-mkconfig." `grub2-editenv list` reads the `grubenv` block (default kernel UUID, saved-entry tracker). `/etc/default/grub` is the **input** to `grub2-mkconfig`. `grubby --info=ALL` prints every boot entry GRUB knows about.

**The story:** On RHEL 9 you almost never edit `grub.cfg` directly. You edit `/etc/default/grub`, then run `grub2-mkconfig -o /boot/grub2/grub.cfg`. Or you use `grubby` to mutate one entry at a time. This pattern survives `dnf upgrade grub2-*`.

**Expected output:**

```text
#
# DO NOT EDIT THIS FILE
#
# It is automatically generated by grub2-mkconfig using templates
# from /etc/grub.d and settings from /etc/default/grub
#

### BEGIN /etc/grub.d/00_header ###
set pager=1
...
---
saved_entry=ffffffffffffffffffffffffffffffff-5.14.0-503.15.1.el9_5.x86_64
boot_success=1
boot_indeterminate=0
---
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="crashkernel=1G-4G:192M,4G-64G:256M,64G-:512M resume=UUID=... rhgb quiet"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true
---
index=0
kernel="/boot/vmlinuz-5.14.0-503.15.1.el9_5.x86_64"
args="ro crashkernel=1G-4G:192M ... rhgb quiet"
root="UUID=4f1b6dca-..."
initrd="/boot/initramfs-5.14.0-503.15.1.el9_5.x86_64.img"
title="Red Hat Enterprise Linux (5.14.0-503.15.1.el9_5.x86_64) 9.5 (Plow)"
id="ffffffffffffffffffffffffffffffff-5.14.0-503.15.1.el9_5.x86_64"
```

**Switches**

| Token | Meaning |
|---|---|
| `grub2-editenv list` | Dump persistent GRUB env block |
| `GRUB_DEFAULT=saved` | Use the saved entry pointer in `grubenv` |
| `GRUB_ENABLE_BLSCFG=true` | Use BLS entries (RHEL 9 default) |
| `grubby --info=ALL` | Per-entry parser, independent of `grub.cfg` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Permission denied` on `grub.cfg` | Run with `sudo` — directory is mode 700 |
| `grub2-editenv: command not found` | Install `grub2-tools-minimal` |
| `grubby` reports no entries | BLS files missing — re-run `kernel-install add` per kernel |

---

### Task 4 — Look at BLS entries under `/boot/loader/entries/`

**Purpose:** See the modern RHEL 9 boot menu format — one tiny file per kernel — and understand how `grub2-mkconfig` aggregates them.

```bash
ls -1 /boot/loader/entries/
echo "---"
cat /boot/loader/entries/*$(uname -r)*.conf
echo "---"
wc -l /boot/loader/entries/*.conf
```

**Human-Readable Breakdown:** List every BLS entry file, then dump the entry that matches the running kernel, then count lines per entry — BLS entries are deliberately small (typically 6–10 lines each).

**Reading it left to right:** Each BLS file is named `MACHINE_ID-KVER.conf` and contains a handful of keys: `title`, `version`, `linux`, `initrd`, `options`, `id`, `grub_users`, `grub_arg`, `grub_class`. `grub2-mkconfig` walks this directory and emits a `menuentry` block per file.

**The story:** Before BLS (RHEL 7 and earlier), every kernel was a giant `menuentry { … }` block inside `grub.cfg`. After BLS (RHEL 8+), each kernel is a 10-line text file you can copy, version-control, or audit. This is one of the few cases where RHEL became **simpler** over time.

**Expected output:**

```text
ffffffffffffffffffffffffffffffff-5.14.0-427.13.1.el9_4.x86_64.conf
ffffffffffffffffffffffffffffffff-5.14.0-503.15.1.el9_5.x86_64.conf
---
title Red Hat Enterprise Linux (5.14.0-503.15.1.el9_5.x86_64) 9.5 (Plow)
version 5.14.0-503.15.1.el9_5.x86_64
linux /vmlinuz-5.14.0-503.15.1.el9_5.x86_64
initrd /initramfs-5.14.0-503.15.1.el9_5.x86_64.img $tuned_initrd
options $kernelopts $tuned_params
grub_users $grub_users
grub_arg --unrestricted
grub_class kernel
id rhel-20250312100200-5.14.0-503.15.1.el9_5.x86_64
---
9 /boot/loader/entries/ffffffffffffffffffffffffffffffff-5.14.0-427.13.1.el9_4.x86_64.conf
9 /boot/loader/entries/ffffffffffffffffffffffffffffffff-5.14.0-503.15.1.el9_5.x86_64.conf
18 total
```

**Switches**

| Token | Meaning |
|---|---|
| `loader/entries/*.conf` | BLS entry files |
| `linux` key | Kernel image path |
| `initrd` key | Initramfs path |
| `options` key | Kernel command line |
| `$kernelopts` | Variable resolved from `grubenv` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Entry exists but does not boot | Check `linux` and `initrd` paths point to real files |
| No entries at all | Re-run `kernel-install add $(uname -r) /boot/vmlinuz-$(uname -r)` |
| All entries identical | Hash collision in machine-id — rare; `systemd-machine-id-setup` to regenerate |

---

### Task 5 — Check free space — the silent killer of kernel updates

**Purpose:** Confirm `/boot` has enough headroom for a new kernel (RHEL recommends ~200 MB free) and learn the cleanup command that protects you when it doesn't.

```bash
df -h /boot
echo "---"
du -sh /boot/*.img /boot/vmlinuz-* 2>/dev/null | sort -h | tail
echo "---"
rpm -q kernel
echo "---"
sudo dnf list --installed kernel 2>/dev/null | tail -n +2
echo "---"
echo "Cleanup command (DO NOT RUN unless intentional):"
echo "  sudo dnf remove --oldinstallonly --setopt installonly_limit=2 kernel"
```

**Human-Readable Breakdown:** Show free space on `/boot`, then list the largest files (always initramfs images), enumerate installed kernels two different ways, and print — but do not run — the official cleanup command.

**Reading it left to right:** `df -h /boot` shows mounted filesystem usage. `du -sh` sums per-file sizes. `rpm -q kernel` lists every installed `kernel` package. `dnf list --installed kernel` is the same answer from DNF's perspective.

**The story:** `/boot` filling up causes `dnf update` to fail mid-transaction with `Disk Requirements: At least XX MB more space needed on the /boot filesystem`. The fix is to remove the oldest kernel — which `installonly_limit=2` would normally do automatically, but only if you have not pinned extras.

**Expected output:**

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda2       960M  240M  720M  25% /boot
---
12M  /boot/vmlinuz-5.14.0-427.13.1.el9_4.x86_64
12M  /boot/vmlinuz-5.14.0-503.15.1.el9_5.x86_64
66M  /boot/initramfs-5.14.0-427.13.1.el9_4.x86_64.img
78M  /boot/initramfs-5.14.0-503.15.1.el9_5.x86_64.img
---
kernel-5.14.0-427.13.1.el9_4.x86_64
kernel-5.14.0-503.15.1.el9_5.x86_64
---
kernel.x86_64    5.14.0-427.13.1.el9_4    @anaconda
kernel.x86_64    5.14.0-503.15.1.el9_5    @rhel-9-baseos-rpms
---
Cleanup command (DO NOT RUN unless intentional):
  sudo dnf remove --oldinstallonly --setopt installonly_limit=2 kernel
```

**Switches**

| Token | Meaning |
|---|---|
| `df -h` | Disk free, human units |
| `du -sh` | Disk usage, sum + human |
| `sort -h` | Numeric sort with human suffixes |
| `installonly_limit` | Max kernels DNF keeps |
| `--oldinstallonly` | Target only outdated kernels |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `/boot` over 80% used | Reduce `installonly_limit` to 2 in `/etc/dnf/dnf.conf` |
| `dnf` refuses to remove the running kernel | That is intentional — boot a different one first |
| `Avail` shrinking after every update | Old initramfs images not being cleaned — `dnf autoremove` |

---

### Task 6 — Capstone: audit installed kernels vs running kernel

**Task statement:** *"Produce a one-screen audit of `/boot`: list every installed kernel package, identify which one is currently running, identify which one is the default at next boot, identify the most recently added kernel, and verify that `/boot` has at least 100 MB of free space. Save the audit to `/tmp/boot-audit.txt`."*

**Purpose:** Execute the full pre-upgrade audit on a single screen — the same check an SRE runs before approving a kernel rollout to a fleet.

```bash
mkdir -p /tmp/boot-audit-work && cd /tmp/boot-audit-work

{
  echo "=== /boot AUDIT — $(hostname) — $(date -Iseconds) ==="
  echo
  echo "[1] Installed kernels"
  rpm -q kernel
  echo
  echo "[2] Running kernel"
  uname -r
  echo
  echo "[3] Default kernel (next boot)"
  sudo grubby --default-kernel
  sudo grubby --default-title
  echo
  echo "[4] Most recently added kernel image in /boot"
  ls -1t /boot/vmlinuz-* | head -n 1
  echo
  echo "[5] Free space on /boot"
  df -h /boot | awk 'NR==1 || /\/boot$/'
  AVAIL_MB=$(df -m /boot | awk '/\/boot$/{print $4}')
  if [ "${AVAIL_MB:-0}" -ge 100 ]; then
    echo "RESULT: /boot has ${AVAIL_MB} MB free — OK for next kernel update."
  else
    echo "RESULT: /boot has only ${AVAIL_MB} MB free — CLEANUP REQUIRED."
  fi
} | tee /tmp/boot-audit.txt

wc -l /tmp/boot-audit.txt
test -s /tmp/boot-audit.txt && echo "AUDIT: file exists and is non-empty"
```

**Human-Readable Breakdown:** Build a single block that prints installed kernels, running kernel, default kernel, newest `vmlinuz` by mtime, and free space — then tee the whole thing into `/tmp/boot-audit.txt` and verify the file is non-empty.

**Layer stack you built:**

```text
/tmp/boot-audit.txt                          <- the audit artifact
  ├── rpm -q kernel                           <- DNF database view
  ├── uname -r                                <- running kernel from /proc
  ├── grubby --default-kernel/title           <- grubenv view
  ├── ls -1t /boot/vmlinuz-*                  <- filesystem-time view
  └── df -h /boot                             <- filesystem-space view
```

**The story:** This is the **canonical pre-upgrade checklist.** Run it on a host before `dnf update`. Run it after. If `[2]` changed but `[3]` did not, the new kernel was installed but is not the default — investigate `grubenv` before reboot. If `[5]` is red, abort the rollout.

**Expected verification output:**

```text
=== /boot AUDIT — webhost01 — 2026-03-17T09:30:00-04:00 ===

[1] Installed kernels
kernel-5.14.0-427.13.1.el9_4.x86_64
kernel-5.14.0-503.15.1.el9_5.x86_64

[2] Running kernel
5.14.0-503.15.1.el9_5.x86_64

[3] Default kernel (next boot)
/boot/vmlinuz-5.14.0-503.15.1.el9_5.x86_64
Red Hat Enterprise Linux (5.14.0-503.15.1.el9_5.x86_64) 9.5 (Plow)

[4] Most recently added kernel image in /boot
/boot/vmlinuz-5.14.0-503.15.1.el9_5.x86_64

[5] Free space on /boot
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda2       960M  240M  720M  25% /boot
RESULT: /boot has 720 MB free — OK for next kernel update.

22 /tmp/boot-audit.txt
AUDIT: file exists and is non-empty
```

**Cleanup**

```bash
rm -rf /tmp/boot-audit-work
rm -f /tmp/boot-audit.txt
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `[2]` differs from `[3]` | Default kernel was changed — verify it is the intended one |
| `[4]` differs from `[3]` | Newest kernel is installed but not set as default — `sudo grubby --set-default /boot/vmlinuz-NEW` |
| `[5]` red | Run cleanup from Task 5 before any `dnf update` |
| `tee: /tmp/boot-audit.txt: Permission denied` | `chmod 1777 /tmp` or write to `$HOME` instead |

---

## 🔍 `/boot` Decision Guide

```
About to touch /boot on RHEL 9?
  │
  ├── "I want to change kernel boot options"
  │       └── ✅ Edit /etc/default/grub, then `grub2-mkconfig -o /boot/grub2/grub.cfg`
  │
  ├── "I want to set the default kernel"
  │       └── ✅ `grubby --set-default /boot/vmlinuz-KVER`
  │
  ├── "I want to rebuild the initramfs for the running kernel"
  │       └── ✅ `dracut --force`
  │
  ├── "I want to remove an old kernel"
  │       └── ✅ `dnf remove kernel-KVER` (never `rm` files in /boot)
  │
  ├── "I want to audit what's installed"
  │       └── ✅ `rpm -q kernel`  +  `ls /boot/loader/entries/`
  │
  └── "/boot is full"
          └── ✅ `dnf remove --oldinstallonly --setopt installonly_limit=2 kernel`
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Inspect `/boot` contents and identify per-kernel files
- [ ] 02 Match each `vmlinuz-*` with its `initramfs-*.img` and confirm the running pair
- [ ] 03 Read `/boot/grub2/grub.cfg`, `grubenv`, and `/etc/default/grub`
- [ ] 04 List and read BLS entries under `/boot/loader/entries/`
- [ ] 05 Check `df -h /boot` and identify cleanup commands
- [ ] 06 Capstone — produce a one-screen audit of installed/running/default kernels

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Hand-editing `/boot/grub2/grub.cfg` | Edits lost on next `grub2-mkconfig` | Edit `/etc/default/grub` instead |
| `rm /boot/vmlinuz-*` to "free space" | RPM database now lies; next update breaks | Always `dnf remove kernel-VER` |
| Missing initramfs for new kernel | Boot hangs after "Loading initial ramdisk" | `sudo dracut --force /boot/initramfs-KVER.img KVER` |
| `installonly_limit=1` | Cannot roll back failed kernel | Set to 2 or 3 |
| Editing BLS files by hand | Inconsistent state with `grubby` | Use `grubby --update-kernel` |
| Forgot `grub2-mkconfig` after kernel cmdline change | Cmdline still old | Always regenerate or use `grubby --args` |
| Confusing `/boot/efi/` with `/boot/` | EFI partition fills first | Both exist; both must be monitored |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Know the rescue path: GRUB menu → `e` to edit → append `rd.break` → root in initramfs → `mount -o remount,rw /sysroot`. Every byte of that ladder lives under `/boot`.

**RHCE candidate**
- Discuss how an Ansible play that updates kernels should pause for `/boot` free space and verify `grubby --default-kernel` post-install.

**SRE / Platform interview**
- "Server won't boot after an OS patch — walk me through it." Open `/boot/grub2/grubenv`, look at `boot_success=0`, drop into rescue, audit `/boot/loader/entries/`.

**DevOps**
- Golden image discipline: which kernel ships, which initramfs, which GRUB cmdline. All three are `/boot` artifacts.

**AI / MLOps**
- NVIDIA driver builds via `dkms` rebuild initramfs on every kernel install. Pinning `installonly_limit=3` gives you rollback room when a new kernel breaks CUDA compatibility.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| [etc-directory](https://github.com/kelvintechnical/etc-directory) | `/etc/default/grub` drives `/boot/grub2/grub.cfg` |
| [lib-directory](https://github.com/kelvintechnical/lib-directory) | Kernel modules live in `/lib/modules/KVER/` next to `/boot` |
| [lib64-directory](https://github.com/kelvintechnical/lib64-directory) | Shared libs the initramfs depends on |
| [proc-directory](https://github.com/kelvintechnical/proc-directory) | `/proc/cmdline` shows the cmdline GRUB passed |
| [sys-directory](https://github.com/kelvintechnical/sys-directory) | `/sys/firmware/efi/` reflects UEFI state |
| [usr-directory](https://github.com/kelvintechnical/usr-directory) | `/usr/lib/modules/` mirrors `/lib/modules/` on RHEL 9 |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
