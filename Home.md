<div align="center">

<img src="https://raw.githubusercontent.com/alunwrd/miku-os/main/docs/miku.png" width="220" alt="Miku Logo">

# MikuOS Wiki

**An experimental OS written in Rust.**

![Version](https://img.shields.io/badge/version-0.2.9--rc-57c5bb?style=for-the-badge)
![Language](https://img.shields.io/badge/language-Rust-orange?style=for-the-badge&logo=rust)
![Arch](https://img.shields.io/badge/arch-x86--64-blueviolet?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

</div>

---

## Table of Contents

| Section | Description |
|---|---|
| [Building](#building) | Dependencies, toolchain, how to build and run |
| [Disk Images](#disk-images) | Disk setup and partitioning |
| [GPT Partitioning](#gpt-partitioning) | Creating and managing GPT partition tables |
| [Formatting](#formatting) | Formatting partitions with ext2/ext3/ext4 |
| [Swap](#swap) | Setting up and using swap |
| [Storage & Block Layer](#storage--block-layer) | Block devices, buffer cache, blkstat, AHCI/NVMe/virtio-blk, SMART health |
| [Mounting Filesystems](#mounting-filesystems) | Mounting disks, multi-mount slots, switching |
| [Unified Ext Commands](#unified-ext-commands) | Auto-version ext commands (recommended) |
| [VFS Commands](#vfs-commands) | Core filesystem navigation and file operations |
| [Ext2 Commands](#ext2-commands) | Direct ext2 filesystem operations |
| [Ext3 Commands](#ext3-commands) | Journaling and recovery |
| [Ext4 Commands](#ext4-commands) | Extents, checksums, advanced features |
| [Network Commands](#network-commands) | Networking: ping, fetch, traceroute, NTP, DHCP |
| [/proc Filesystem](#proc-virtual-filesystem) | System info via virtual files |
| [/dev Filesystem](#dev-virtual-filesystem) | Device files |
| [Mount Commands](#mount-commands) | Mounting and unmounting filesystems |
| [System Commands](#system-commands) | Power, memory, system info |
| [Memory Management](#memory-management) | PMM, VMM, swap internals |
| [Scheduler](#scheduler) | Preemptive multitasking internals |
| [Syscall Interface](#syscall-interface) | Kernel syscall ABI |
| [libmiku.so](#libmikuso-standard-library) | Standard library: 63 modules, 956 functions |
| [Network Stack](#network-stack) | Drivers, protocols, TLS 1.2 / 1.3 |
| [ELF Loader](#elf-loader-and-dynamic-linking) | ELF parsing, dynamic linking, ld-miku |
| [mikuD Init](#mikud-init-daemon) | systemd-like service supervisor (PID 1) |
| [Userspace SDK](#userspace-sdk) | Rust/C SDK for building userspace programs |
| [NVIDIA GPU](#nvidia-gpu-commands) | GPU probe, Falcon engines, GSP-RM pipeline |
| [Color Macros](#color-macros) | Developer output macros |
| [Serial Output Tags](#serial-output-tags) | Boot log tag reference |

---

## Building

### System Dependencies

<details>
<summary><b>Debian / Ubuntu</b></summary>

```bash
sudo apt update && sudo apt install -y \
    git curl build-essential \
    qemu-system-x86 xorriso \
    mtools dosfstools nasm lld clang
```

</details>

<details>
<summary><b>Arch Linux</b></summary>

```bash
sudo pacman -S --needed \
    git base-devel \
    qemu-system-x86 xorriso \
    mtools dosfstools nasm lld clang
```

</details>

<details>
<summary><b>macOS (Homebrew)</b></summary>

```bash
brew install qemu xorriso mtools nasm llvm
```

</details>

### Rust Toolchain

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

rustup toolchain install nightly
rustup override set nightly
rustup component add rust-src llvm-tools-preview
rustup target add x86_64-unknown-none
```

### GRUB Bootloader

MikuOS uses [GRUB](https://www.gnu.org/software/grub/) with a **Multiboot2** header.

### Build

```bash
cd builder
cargo run
```

The builder will:

1. Compile `ld-miku.so` (dynamic linker)
2. Compile `libmiku.so` (standard library, 956 functions across 63 modules)
3. Compile the kernel (`cargo build`) targeting `x86_64-unknown-none`
4. Assemble a bootable ISO with GRUB
5. Ask for disk image sizes (first run only)
6. Output `miku-os.iso` ready for QEMU
7. Optionally launch QEMU

### Run in QEMU

```bash
# Basic run
qemu-system-x86_64 -cdrom miku-os.iso -m 128M -serial stdio -no-reboot

# With disk attached
qemu-system-x86_64 \
    -cdrom miku-os.iso \
    -drive file=disk.img,format=raw,if=ide,index=1 \
    -m 128M -serial stdio -no-reboot

# With network (E1000 auto-detected)
qemu-system-x86_64 \
    -cdrom miku-os.iso \
    -drive file=disk.img,format=raw,if=ide,index=1 \
    -m 128M -serial stdio -no-reboot \
    -net nic,model=e1000 -net user

# With AHCI (SATA), NVMe and virtio-blk disks - probed at boot,
# they appear as block devices 4-7 (see blkstat)
qemu-system-x86_64 \
    -cdrom miku-os.iso \
    -drive file=disk.img,format=raw,if=ide,index=1 \
    -device ahci,id=ahci0 \
    -drive file=sata.img,format=raw,if=none,id=sata0 \
    -device ide-hd,drive=sata0,bus=ahci0.0 \
    -drive file=nvme.img,format=raw,if=none,id=nvme0 \
    -device nvme,drive=nvme0,serial=miku001 \
    -drive file=vblk.img,format=raw,if=none,id=vblk0 \
    -device virtio-blk-pci,drive=vblk0,disable-modern=on \
    -m 2G -serial stdio -no-reboot
```

> `-serial stdio` shows kernel boot logs: `[kern]`, `[int]`, `[ext3]`, `[net]`, `[heap]`, `[swap]`, etc.

### Cargo Dependencies

| Crate | Purpose |
|---|---|
| `x86_64` | x86-64 hardware abstractions |
| `pic8259` | Chained 8259 PIC interrupt controller |
| `pc-keyboard` | PS/2 keyboard scancode decoder |
| `spin` | `no_std` spinlock Mutex |
| `lazy_static` | Lazy statics for `no_std` |
| `linked_list_allocator` | Heap allocator |
| `volatile` | Volatile memory access |
| `noto-sans-mono-bitmap` | Fallback bitmap font |
| `log` | Logging facade |
| `fontdue` *(build)* | JetBrains Mono rasterization at build time |

### Common Issues

**`error: no such target: x86_64-unknown-none`**
Run `rustup target add x86_64-unknown-none`

**`can't find crate for 'core'`**
Run `rustup component add rust-src`

**`ext4mount` - no device found**
Make sure you passed `-drive file=disk.img,format=raw,if=ide`

**Keyboard not working in QEMU**
Click inside the QEMU window, or use `-display gtk`

**No network in QEMU**
Make sure QEMU has network access. E1000 is detected automatically.

**Swap not working**
Make sure a second ATA drive is attached and `swapon` was called.

---

## Disk Images

> Disk images are created **automatically** by the builder. Just answer the prompts when running `cargo run`.

```
Disk Setup
  disk.img  ->  drive 1  (swap + ext4 root)
  data.img  ->  drive 3  (extra data storage, optional)

  disk.img size in MB (default 4096):
  Create data.img for extra storage? [y/N]:
  data.img size in MB (default 2048):
```

> If the images already exist, the builder reuses them without asking.
> To resize: delete the old `.img` files and re-run `cargo run`.

### QEMU Drive Layout

| Drive index | File | IDE bus | Purpose |
|---|---|---|---|
| **drive 1** | `disk.img` | `ide.0, unit=1` | swap + ext4 root |
| **drive 3** | `data.img` | `ide.1, unit=1` | extra data (optional) |

> Drive numbering: `ide.0 unit=0` = drive 0, `ide.0 unit=1` = drive 1, `ide.1 unit=0` = drive 2, `ide.1 unit=1` = drive 3.
> PCI block devices (AHCI / NVMe / virtio-blk) are probed at boot and get ids **4-7**.
> Every disk command (`gpt`, `mkfs.*`, `*mount`, `mkswap`, ...) accepts ids 0-7.

---

## GPT Partitioning

MikuOS has a built-in GPT partition manager.

### Commands

| Command | Syntax | Description |
|---|---|---|
| `gpt` | `gpt <drive>` | Show partition table for a drive |
| `gpt.init` | `gpt.init <drive>` | Initialize a new GPT on a drive (destroys all data) |
| `gpt.add` | `gpt.add <drive> <type> <size_mb>` | Add a new partition |
| `gpt.del` | `gpt.del <drive> <partition>` | Delete a partition |
| `partprobe` | `partprobe [drive]` | Re-read the GPT and refresh `/dev/blkNpM` nodes without a reboot |

> After `gpt.add` / `gpt.del`, the `/dev/blkNpM` nodes are stale until you
> run `partprobe`. It re-reads the table, creates nodes for new partitions
> and removes nodes for deleted ones (one held open is left in place). This
> is MikuOS's `partprobe(8)` / `blockdev --rereadpt`.

### Partition Types

| Type | Description |
|---|---|
| `swap` | Linux Swap partition |
| `fs` | Linux filesystem (ext2/3/4) |

### Example

```bash
gpt.init 1
gpt.add 1 swap 256
gpt.add 1 fs 3072
gpt 1
```

Expected output:

```
GPT partition table -- disk 1
Disk size: 8388608 sectors (4096 MB)

[ 1]  Linux Swap    34-524321      256 MB
[ 2]  Linux FS      524322-6815777 3072 MB
```

> Partition numbers start at **1**. GPT uses full 64-bit LBA - disks larger than 2 TB are supported.

---

## Formatting

After partitioning, format each partition before use.

### mkfs Commands

| Command | Syntax | Description |
|---|---|---|
| `mkfs.ext2` | `mkfs.ext2 <drive> [partition]` | Format as ext2 |
| `mkfs.ext3` | `mkfs.ext3 <drive> [partition]` | Format as ext3 (with journal) |
| `mkfs.ext4` | `mkfs.ext4 <drive> [partition]` | Format as ext4 (journal + extents) |
| `mkfs.dry` | `mkfs.dry <drive> <ext2\|ext3\|ext4>` | Dry-run format (no writes, shows layout) |
| `mkswap` | `mkswap <drive> <partition>` | Format as swap |

> If `partition` is omitted, the **entire drive** is formatted.

> On discard-capable devices (SSD, NVMe, thin images) `mkfs.*` first
> discards the whole target region, like real mkfs.ext4 - the old contents
> are released instantly.

### Examples

```bash
mkswap 1 1
mkfs.ext4 1 2
mkfs.ext4 3
```

---

## Swap

### Setup

```bash
mkswap 1 1
swapon 1 1
swapinfo
```

### Commands

| Command | Syntax | Description |
|---|---|---|
| `mkswap` | `mkswap <drive> <partition>` | Format a partition as swap |
| `mkswap.raw` | `mkswap.raw <drive> <lba> <mb>` | Format swap at a raw LBA offset |
| `swapon` | `swapon <drive> <partition>` | Activate swap on a partition |
| `swapon.raw` | `swapon.raw <drive> <lba> <sectors>` | Activate swap at a raw LBA offset |
| `swapon.auto` | `swapon.auto` | Scan all drives and activate swap automatically |
| `swapoff` | `swapoff` | Deactivate swap |
| `swapinfo` | `swapinfo` | Show swap usage: total / used / free pages |
| `swaptest` | `swaptest` | Self-test: swap out 256 pages with patterns, swap back in, byte-verify |

### Notes

- Swap data persists on disk. `mkswap` only needs to be run once.
- After reboot just run `swapon 1 1` again.
- `swapinfo` shows how many 4 KB pages are in use.

---

## Storage & Block Layer

Every disk access in MikuOS goes through a Linux-style block layer with a
shared buffer cache. Filesystems, GPT, swap and mkfs never touch a driver
directly.

```
ext2/3/4 -> VFS -> buffer cache -> block layer -> ATA | AHCI | NVMe | virtio-blk
```

### Device IDs

| ID | Backend |
|---|---|
| **0-3** | Legacy ATA slots (primary/secondary x master/slave) |
| **4-7** | PCI devices probed at boot: AHCI ports, NVMe namespaces, virtio-blk |

### blkstat

`blkstat` is the one-stop view of the storage stack (lsblk + iostat):

```bash
blkstat
# Block layer devices
# blk1 [ata]:  'QEMU HARDDISK' 8388608 sectors (4096 MB) lba48=true ro=false
#       io: read 284 KB, written 100 KB
#       |- blk1p1 Linux Data 512 MB lba 2048..1050623 'boot'
#       |- blk1p2 Linux Data 3072 MB lba 1050624..7342079 'root'
#       |- blk1p3 Linux Swap 512 MB lba 7342080..8390655 'swap'
# blk4 [ahci]: 'QEMU HARDDISK' 524288 sectors (256 MB) lba48=true ro=false
#       io: read 32 KB, written 1028 KB
# bio queue: submitted=305 completed=305 errors=0
# buffer cache: hits=282 misses=23 (92% hit rate), readaheads=8, dirty=0
```

Per-device lines include average I/O latency (`avg latency N us`); failed
requests and transparent retries show up as an `errors:` line. Transient
errors (timeout / device fault) are retried up to 2 times before being
reported - sector I/O is idempotent, so re-issue is safe.

If the drive has a GPT, `blkstat` automatically reads it and prints an
inline lsblk-style partition tree below each device line.

### Device State (failfast)

Every block device runs a small state machine modelled on the SCSI device
states Linux keeps, so one dying disk cannot hang the whole system:

| State | Meaning |
|---|---|
| **Online** | Healthy; normal operation |
| **Degraded** | Has taken I/O errors recently but is still completing requests; a successful op returns it to Online |
| **Offline** | Failed too many requests in a row (8 consecutive post-retry failures). Every further request **fails fast** - returns an error immediately instead of spinning through a full hardware timeout and its retries |

`blkstat` flags a degraded or offline device, and `/proc/diskstats` carries
the state as a trailing column. A device that recovers (or that you know is
fine again) is brought back with `blkonline`:

```bash
blkonline 4
# blk4: offline -> online, I/O will be retried
```

This is the same idea as `echo running > /sys/block/<dev>/device/state`.

### SMART / Health

`smart <drive>` queries the device health log (ATA SMART or NVMe Health
Information log page) and prints a human-readable report:

```bash
smart 1
#   SMART / health: blk1 'QEMU HARDDISK'
#   overall status: HEALTHY
#   temperature:    38 C
#   wear used:      4%
#   power-on hours: 2341
#   lifetime read:  18432 MB
#   lifetime write: 9216 MB
```

Fields that the device cannot report are omitted.

| Backend | Source |
|---|---|
| **ATA** | SMART RETURN STATUS (command 0xB0/0xDA); reads LBA mid/high signature |
| **NVMe** | Get Log Page, LID 0x02 (SMART / Health Information, 512 bytes) |
| **virtio-blk** | No health data (paravirtual device) |

### Discard / TRIM

`blkdiscard` tells the device a sector range no longer holds useful data,
so SSDs can unmap it (and thin-provisioned/qcow2 backing files shrink):

```bash
blkdiscard 6              # discard the whole device
blkdiscard 6 0 2048       # discard 2048 sectors starting at LBA 0
# blk6: discarded 2048 sectors (1 MB) at lba 0
```

Cache chunks fully inside the discarded range are dropped first - dirty
ones included, their data is dead by definition - so background writeback
can never re-materialize discarded sectors. Devices without the capability
report `discard=false` in `blkstat` and the command refuses politely.

| Backend | Mechanism | Capability check |
|---|---|---|
| **ATA** | DATA SET MANAGEMENT / TRIM, range payload via bus-master DMA | IDENTIFY word 169 bit 0 |
| **AHCI** | DATA SET MANAGEMENT / TRIM (8-byte range entries, 64 per block) | IDENTIFY word 169 bit 0 |
| **NVMe** | Dataset Management, deallocate attribute | ONCS bit 2 (Identify Controller) |
| **virtio-blk** | `VIRTIO_BLK_T_DISCARD` segments, capped at `max_discard_sectors` | `VIRTIO_BLK_F_DISCARD` feature |

Discarded volume is accounted per device (`discarded N KB` in `blkstat`,
its own column in `/proc/diskstats`).

`fstrim` is the filesystem-aware variant - fstrim(8): it walks the block
group bitmaps of the active mounted ext2/3/4 filesystem and discards every
run of free blocks, so space freed by deleted files actually returns to
the device. The filesystem is synced first, and the journal plus all
metadata are skipped naturally (their blocks are marked allocated):

```bash
fstrim
# blk4: 60 MB (15609 blocks) trimmed
```

`mkfs.ext2/3/4` also discard the whole target region before laying out the
new filesystem (the same thing real mkfs.ext4 does), so reformatting a
disk instantly releases its old contents on SSDs and thin images.

### Write Zeroes

`blkzero <drive> <lba> <count>` zeroes a sector range. Unlike discard,
the range is guaranteed to read back as zeros afterwards. On NVMe and
virtio-blk it uses the native Write Zeroes command (no data transfer over
the bus); other backends get zero-filled writes. The chunk-aligned middle
takes the fast path while unaligned edges go through the regular cached
write, so the cache stays coherent:

```bash
blkzero 5 0 2048     # zero the first 1 MB of blk5
```

| Backend | Mechanism | Capability check |
|---|---|---|
| **NVMe** | Write Zeroes (opcode 0x08) | ONCS bit 3 |
| **virtio-blk** | `VIRTIO_BLK_T_WRITE_ZEROES`, capped at `max_write_zeroes_sectors` | `VIRTIO_BLK_F_WRITE_ZEROES` |
| **ATA / AHCI** | Zero-filled buffer writes (fallback) | always available |

### Buffer Cache

| Parameter | Value |
|---|---|
| **Size** | 2 MiB: 512 x 4 KiB chunks, 8-way set-associative, per-set LRU |
| **Reads** | Whole-chunk read-around; adaptive readahead ramps 32 KiB -> 64 KiB on sustained sequential streams |
| **Writes** | Write-back: data lands in RAM and the call returns |
| **Barriers** | ext3 journal records, GPT tables and swap headers use an ordered write-through path |
| **FUA** | The journal commit block is written with Force Unit Access (NVMe FUA bit / ATA WRITE DMA FUA EXT), so it is on stable media before the journal advances - a crash can't leave a "committed" transaction that isn't durable. Backends without a FUA bit fall back to write-plus-flush |
| **Flush** | `sync` / unmount drain dirty chunks in ascending-LBA order (elevator), then flush the device cache |
| **Merging** | Adjacent dirty chunks coalesce into one driver command of up to 64 KiB during writeback (request merging; `write merges=` in `blkstat`) |
| **bdflush** | Background mikuD service writes dirty chunks back every 2 seconds |

> Data safety: `sync` returns only after everything is durable on disk.
> The `dirty=` counter in `blkstat` shows how much data is still RAM-only.

### Concurrency (blk-mq)

The block layer dispatches I/O through `&self` driver methods with **no
device-wide lock**, so multiple CPUs can have requests in flight on the
same device at once - Linux's multi-queue block layer:

| Backend | Parallelism |
|---|---|
| **NVMe** | True parallel: 4 independent I/O queue pairs, each with its own SQ/CQ/bounce/PRP and lock. Requests route to the current CPU's queue, so up to 4 CPUs submit and poll simultaneously |
| **ATA / AHCI / virtio** | Single hardware queue, so they serialize on an internal driver lock (legacy ATA additionally shares the channel bus lock). The block layer no longer wraps them in a device-wide lock |

All per-device accounting (`blkstat` counters, latency, failfast state) is
atomic, so it stays correct under concurrent dispatch. Verified with the
`nvmestress` command: N kernel threads hammer distinct NVMe regions at once
and every write reads back intact.

### Drivers

| Driver | Hardware | Notes |
|---|---|---|
| **ATA** | Legacy IDE | PIO + bus-master DMA (64 KiB per command), LBA28/48, IDENTIFY, SMART RETURN STATUS (health), TRIM |
| **AHCI** | SATA controllers (PCI 01.06) | Per-spec port bring-up, H2D FIS commands, polled completion, TRIM |
| **NVMe** | NVMe SSDs (PCI 01.08) | **Multi-queue (4 I/O queue pairs)**, per-CPU routing, per-queue locks for parallel I/O, PRP lists, phase-bit completion, health log page, DSM deallocate, FUA |
| **virtio-blk** | QEMU/KVM paravirtual | Legacy virtio-pci, ring sized from the device, FLUSH + DISCARD features |

---

## Mounting Filesystems

MikuOS supports **2 simultaneous mount slots**. All ext commands operate on the **active slot**.

### Mount Commands

| Command | Syntax | Description |
|---|---|---|
| `ext2mount` | `ext2mount [drive] [partition]` | Mount ext2 filesystem |
| `ext3mount` | `ext3mount [drive] [partition]` | Mount ext3 filesystem |
| `ext4mount` | `ext4mount [drive] [partition]` | Mount ext4 filesystem |
| `fs.list` | `fs.list` | Show all mount slots and their status |
| `fs.select` | `fs.select <0\|1>` | Switch the active mount slot |
| `fs.umount` | `fs.umount [0\|1]` | Unmount a slot (default: active slot) |

### Examples

```bash
ext4mount 1 2           # mount partition 2 on drive 1
ext4mount 3             # mount entire drive 3
ext4mount               # auto-scan all drives
```

### Multi-Mount Workflow

```bash
ext4mount 1 2           # -> slot 0
ext4mount 3             # -> slot 1

fs.list
# [0] ext4 drive=1 lba=524322 free=773997/786432 (3022 MB)
# [1] ext4 drive=3 lba=0      free=515791/524287 (2014 MB) <- active

fs.select 0
extls /

fs.select 1
extls /
```

### Complete First-Boot Setup

```bash
gpt.init 1
gpt.add 1 swap 256
gpt.add 1 fs 3072

mkswap 1 1
mkfs.ext4 1 2
swapon 1 1
ext4mount 1 2

mkfs.ext4 3
ext4mount 3

fs.list
```

### After Reboot

```bash
swapon 1 1
ext4mount 1 2
ext4mount 3
```

---

## Unified Ext Commands

> These commands automatically detect the version of the mounted filesystem (ext2, ext3, or ext4) and call the correct implementation. Use these instead of version-specific commands.

> All paths are resolved relative to the current working directory. Absolute paths are not required.

### Mounting

| Command | Syntax | Description |
|---|---|---|
| `ext2mount` | `ext2mount [drive] [partition]` | Mount ext2 |
| `ext3mount` | `ext3mount [drive] [partition]` | Mount ext3 |
| `ext4mount` | `ext4mount [drive] [partition]` | Mount ext4 |

### File and Directory Operations

| Command | Syntax | Description |
|---|---|---|
| `extls` | `extls [path]` | List directory contents |
| `extcat` | `extcat <path>` | Show file contents |
| `extstat` | `extstat <path>` | Show inode details |
| `extinfo` | `extinfo` | Show superblock and filesystem info |
| `extwrite` | `extwrite <path> <text>` | Write to file (overwrites) |
| `extappend` | `extappend <path> <text>` | Append text to file |
| `exttouch` | `exttouch <path>` | Create empty file |
| `extmkdir` | `extmkdir <path>` | Create directory |
| `extrm` | `extrm [-rf] <path>` | Delete file (or recursively with `-rf`) |
| `extrmdir` | `extrmdir <path>` | Delete empty directory |
| `extmv` | `extmv <path> <newname>` | Rename file |
| `extcp` | `extcp <src> <dst>` | Copy file |
| `extln -s` | `extln -s <target> <linkname>` | Create symbolic link |
| `extlink` | `extlink <existing> <linkname>` | Create hard link |
| `extchmod` | `extchmod <mode> <path>` | Change file permissions (octal) |
| `extchown` | `extchown <uid> <gid> <path>` | Change file owner |

### Inspection and Maintenance

| Command | Syntax | Description |
|---|---|---|
| `extdu` | `extdu [path]` | Show disk usage |
| `exttree` | `exttree [path]` | Show directory tree |
| `extfsck` | `extfsck` | Check filesystem integrity |
| `extcache` | `extcache` | Show block cache statistics |
| `extcacheflush` | `extcacheflush` | Flush block cache to disk |
| `extsync` | `extsync` | Flush all pending writes to disk |
| `sync` | `sync` | Alias for `extsync` |

### Usage Examples

```bash
ext4mount 1 2

extls
extmkdir mydir
exttouch mydir/hello.txt
extwrite mydir/hello.txt "hello world"
extcat mydir/hello.txt
extappend mydir/hello.txt " from mikuos"
extcat mydir/hello.txt

extcp mydir/hello.txt mydir/backup.txt
extmv mydir/backup.txt mydir/renamed.txt
extls mydir

extchmod 0755 mydir/hello.txt
extchown 1 1 mydir/hello.txt
extstat mydir/hello.txt

extrm mydir/renamed.txt
extrmdir mydir

extdu
exttree
extfsck
sync
```

> Legacy version-specific commands (`ext2ls`, `ext3cat`, `ext4write`, etc.) are kept as aliases for backward compatibility but are no longer the recommended way to work with the filesystem.

---

## VFS Commands

> In-memory virtual filesystem. Files persist in RAM while the system is running.
> `ls` integrates ext disk content with VFS nodes in a single view. VFS-only nodes (proc, dev, mnt, ram files) are shown with tags `[vfs]` or `[ram]`.

| Command | Syntax | Description |
|---|---|---|
| `ls` | `ls [path]` | List directory (ext disk + VFS combined) |
| `cd` | `cd <path>` | Change current directory |
| `pwd` | `pwd` | Print working directory |
| `mkdir` | `mkdir <path>` | Create a directory in RAM |
| `touch` | `touch <path>` | Create an empty file in RAM |
| `cat` | `cat <file>` | Display file contents |
| `write` | `write <file> <text>` | Write text to a RAM file (overwrites) |
| `stat` | `stat <path>` | Show inode and file metadata |
| `rm` | `rm <path>` | Remove a file |
| `rm -rf` | `rm -rf <path>` | Recursively remove a directory |
| `rmdir` | `rmdir <dir>` | Remove directory (ext-aware: removes from disk too) |
| `mv` | `mv <old> <new>` | Move or rename |
| `ln -s` | `ln -s <target> <linkname>` | Create a symbolic link |
| `ln` | `ln <existing> <newname>` | Create a hard link |
| `readlink` | `readlink <path>` | Read the target of a symlink |
| `chmod` | `chmod <mode> <path>` | Change file permissions (octal) |
| `df` | `df` | Show filesystem disk usage |
| `echo` | `echo <text>` | Print text to the console |
| `history` | `history` | Show last 16 commands |
| `clear` | `clear` | Clear the terminal screen |
| `help` | `help` | Show built-in help |
| `info` | `info` | Show OS version, uptime, memory |

---

## Ext2 Commands

> Version-specific commands. Use [Unified Ext Commands](#unified-ext-commands) for day-to-day work.
> Always run `ext2mount` before any `ext2*` command.

| Command | Syntax | Description |
|---|---|---|
| `ext2mount` | `ext2mount [drive] [partition]` | Mount ext2 filesystem |
| `ext2info` | `ext2info` | Show superblock and filesystem info |
| `ext2ls` | `ext2ls [path]` | List directory |
| `ext2cat` | `ext2cat <path>` | Show file contents |
| `ext2stat` | `ext2stat <path>` | Show inode details |
| `ext2write` | `ext2write <path> <text>` | Write to file (overwrites) |
| `ext2append` | `ext2append <path> <text>` | Append text to file |
| `ext2touch` | `ext2touch <path>` | Create empty file |
| `ext2mkdir` | `ext2mkdir <path>` | Create directory |
| `ext2rm` | `ext2rm <path>` | Delete file |
| `ext2rm -rf` | `ext2rm -rf <path>` | Recursively delete |
| `ext2rmdir` | `ext2rmdir <path>` | Delete empty directory |
| `ext2mv` | `ext2mv <path> <newname>` | Rename file |
| `ext2cp` | `ext2cp <src> <dst>` | Copy file |
| `ext2ln -s` | `ext2ln -s <target> <linkname>` | Create symbolic link |
| `ext2link` | `ext2link <existing> <linkname>` | Create hard link |
| `ext2chmod` | `ext2chmod <mode> <path>` | Change file permissions |
| `ext2chown` | `ext2chown <uid> <gid> <path>` | Change file owner |
| `ext2du` | `ext2du [path]` | Show disk usage |
| `ext2tree` | `ext2tree [path]` | Show directory tree |
| `ext2fsck` | `ext2fsck` | Check filesystem integrity |
| `ext2cache` | `ext2cache` | Show block cache statistics |
| `ext2cacheflush` | `ext2cacheflush` | Flush block cache to disk |

---

## Ext3 Commands

> Ext3 adds journaling on top of ext2. Use `ext3mkjournal` to upgrade an existing ext2 filesystem.

| Command | Syntax | Description |
|---|---|---|
| `ext3mount` | `ext3mount [drive] [partition]` | Mount ext3 filesystem |
| `ext3ls` | `ext3ls [path]` | List directory |
| `ext3cat` | `ext3cat <path>` | Show file contents |
| `ext3stat` | `ext3stat <path>` | Show inode details |
| `ext3write` | `ext3write <path> <text>` | Write to file |
| `ext3append` | `ext3append <path> <text>` | Append text to file |
| `ext3mkdir` | `ext3mkdir <path>` | Create directory |
| `ext3rm` | `ext3rm <path>` | Delete file |
| `ext3rmdir` | `ext3rmdir <path>` | Delete empty directory |
| `ext3tree` | `ext3tree [path]` | Show directory tree |
| `ext3du` | `ext3du [path]` | Show disk usage |
| `ext3mkjournal` | `ext3mkjournal` | Create journal (convert ext2 to ext3) |
| `ext3info` | `ext3info` | Show journal metadata and status |
| `ext3journal` | `ext3journal` | Show journal transactions |
| `ext3recover` | `ext3recover` | Replay the journal (crash recovery) |
| `ext3clean` | `ext3clean` | Mark the journal as clean |

---

## Ext4 Commands

> Ext4 features: extent trees, metadata checksums (crc32c), 64-bit support, flex block groups.

| Command | Syntax | Description |
|---|---|---|
| `ext4mount` | `ext4mount [drive] [partition]` | Mount ext4 filesystem |
| `ext4ls` | `ext4ls [path]` | List directory |
| `ext4cat` | `ext4cat <path>` | Show file contents |
| `ext4stat` | `ext4stat <path>` | Show inode details |
| `ext4write` | `ext4write <path> <text>` | Write to file |
| `ext4append` | `ext4append <path> <text>` | Append text to file |
| `ext4mkdir` | `ext4mkdir <path>` | Create directory |
| `ext4rm` | `ext4rm <path>` | Delete file |
| `ext4rmdir` | `ext4rmdir <path>` | Delete empty directory |
| `ext4cp` | `ext4cp <src> <dst>` | Copy file |
| `ext4tree` | `ext4tree [path]` | Show directory tree |
| `ext4du` | `ext4du [path]` | Show disk usage |
| `ext4fsck` | `ext4fsck` | Check filesystem integrity |
| `ext4sync` | `ext4sync` | Flush pending writes to disk |
| `ext4info` | `ext4info` | Show ext4 feature flags and checksum status |
| `ext4extents` | `ext4extents` | Enable extent tree feature |
| `ext4checksums` | `ext4checksums` | Verify superblock, group desc, and inode checksums |
| `ext4extinfo` | `ext4extinfo <path>` | Show extent tree info for a file |

---

## Network Commands

> Network is initialized automatically on boot. Supports Intel E1000, Realtek RTL8139/RTL8168, VirtIO Net.

### Basic

| Command | Syntax | Description |
|---|---|---|
| `dhcp` | `dhcp` | Request IP address via DHCP |
| `net` | `net [status]` | Show network adapter info: driver, link, MAC, IP, gateway, DNS, tx/rx counters |
| `net poll` | `net poll` | Receive and process pending packets |
| `net pci` | `net pci` | List detected PCI network cards |
| `net arp` | `net arp` | Show ARP table |
| `net dns` | `net dns [<ip>]` | Show or set DNS server |
| `net ip` | `net ip <ip> <gw> <mask>` | Set IP address manually |
| `net send` | `net send <ip> <port> <msg>` | Send a UDP packet |

### Diagnostics

| Command | Syntax | Description |
|---|---|---|
| `ping` | `ping <host or ip> [count]` | Send ICMP echo requests |
| `traceroute` | `traceroute <host or ip>` | Trace route to host |
| `tr` | `tr <host or ip>` | Alias for `traceroute` |

```bash
ping google.com
ping 8.8.8.8 5
traceroute google.com
```

### HTTP / HTTPS

| Command | Syntax | Description |
|---|---|---|
| `fetch` | `fetch <host or url> [port]` | Fetch a URL over HTTP or HTTPS (TLS 1.3) |
| `wget` | `wget <url> [-O <file>]` | Download a file |
| `curl` | `curl <url> [-X method] [-d data] [-o file] [-I]` | HTTP client |

```bash
fetch https://example.com
wget https://example.com/file.txt -O /file.txt
curl https://example.com -X GET
```

### Time

| Command | Syntax | Description |
|---|---|---|
| `ntp` | `ntp [server]` | Synchronize time via NTP |

```bash
ntp
ntp time.google.com
```

---

## /proc Virtual Filesystem

> Read-only virtual filesystem mounted at boot. Use `cat` to read files.

| File | Command | Description |
|---|---|---|
| `version` | `cat /proc/version` | OS name and version string |
| `uptime` | `cat /proc/uptime` | System uptime in ticks and seconds |
| `meminfo` | `cat /proc/meminfo` | Heap usage and VNode stats |
| `mounts` | `cat /proc/mounts` | Currently mounted filesystems |
| `cpuinfo` | `cat /proc/cpuinfo` | CPU architecture info |
| `stat` | `cat /proc/stat` | System statistics |
| `heap` | `cat /proc/heap` | Heap allocator detailed stats |
| `diskstats` | `cat /proc/diskstats` | Per-device I/O stats |

`/proc/diskstats` format: `blkN kind ios sectors_read sectors_written sectors_discarded errors retries avg_latency_us state`

---

## /dev Virtual Filesystem

> Device files mounted at `/dev` via devfs.

| File | Description |
|---|---|
| `/dev/null` | Discards all writes, returns EOF on read |
| `/dev/zero` | Returns an infinite stream of zero bytes |
| `/dev/random` | Returns pseudo-random bytes |
| `/dev/urandom` | Returns pseudo-random bytes (non-blocking) |
| `/dev/console` | Writes go to the framebuffer console |
| `/dev/blkN` | Raw block device N (whole disk), byte-addressable |
| `/dev/blkNpM` | Partition M of block device N (from the GPT) |

```bash
cat /dev/zero
cat /dev/random
write /dev/null garbage
```

### Raw Block Devices

Every probed block device is exposed as `/dev/blkN` (major 8, minor
`N * 16 + part`), with each used GPT partition as `/dev/blkNpM`. These are
real byte-addressable nodes on top of the block layer - reads and writes
go through the buffer cache, unaligned writes do read-modify-write on the
edge sectors, and access is clamped to the disk or partition size:

```bash
ls /dev               # blk0 .. blk7, plus blkNpM per partition
stat /dev/blk5        # Type: BlockDevice, Size: <bytes>
write /dev/blk4 hi    # raw sector-0 write (RMW)
```

### dd

`dd` copies blocks between any two VFS objects - regular/ext files,
`/dev/zero`, and the raw `/dev/blkN` nodes - so it doubles as an
image-writer and a sector-level backup tool:

```bash
dd if=/dev/zero of=/scratch bs=1K count=64        # 64 KiB of zeros
dd if=/disk.img of=/dev/blk4 bs=4K conv=fsync     # flash an image to a disk
dd if=/dev/blk4 of=/backup.img bs=4K count=256    # back up the first 1 MiB
dd if=/dev/blk4 of=/p1.img skip=2048 count=4096   # copy a partition region
```

| Operand | Meaning |
|---|---|
| `if=` / `of=` | Input / output path (required) |
| `bs=N` | Block size in bytes; accepts `K`/`M`/`G` suffixes (default 512) |
| `count=N` | Copy at most N blocks (required for endless sources like `/dev/zero`) |
| `skip=N` / `seek=N` | Skip N input blocks / seek N output blocks before copying |
| `conv=notrunc` | Do not truncate the output file |
| `conv=fsync` | Flush the output to disk before finishing (commits raw device writes) |

> Writing to `/dev/blkN` needs the node to already exist (it is created at
> boot per probed device). `dd of=/dev/blkN` does not create it, so a typo
> in the device number fails as a read-only create rather than a write.

---

## Mount Commands

| Command | Syntax | Description |
|---|---|---|
| `mount` | `mount` | List all currently mounted filesystems |
| `mount ext2` | `mount ext2 <path>` | Mount ext2 filesystem at a path |
| `umount` | `umount <path>` | Unmount a filesystem |

### Filesystem Overview

| FS | Mount point | Description |
|---|---|---|
| **tmpfs** | `/` | Root RAM filesystem |
| **devfs** | `/dev` | Device files |
| **procfs** | `/proc` | Virtual system info |
| **ext2/3/4** | slot 0 / slot 1 | Real disk filesystems |

---

## System Commands

| Command | Aliases | Description |
|---|---|---|
| `info` | | Show OS version, uptime, VNode, heap and RAM stats |
| `heap` | | Show detailed heap allocator statistics |
| `memmap` | | Show physical memory map from GRUB (base, length, type) |
| `ps` | | Show running processes with CPU%, stack usage, context switches |
| `top` | | Live process monitor sorted by CPU usage (Ctrl+C to exit) |
| `kill` | | `kill <pid>` - terminate a process |
| `nice` | | `nice <pid> <priority>` - change process priority (1-20) |
| `affinity` | | `affinity <pid> <mask>` - set CPU affinity bitmask |
| `swaptest` | | Allocate pages, swap them out and verify correctness |
| `ldconfig` | | Rebuild the shared library cache |
| `ldd` | | `ldd <path>` - show shared library dependencies of an ELF binary |
| `exec` | | `exec <path> [args...]` - load and run an ELF binary |
| `history` | | Show last 16 executed commands |
| `reboot` | `restart` | Restart the system (flushes filesystem before reboot) |
| `poweroff` | `shutdown`, `halt` | Shut down the system (flushes filesystem before poweroff) |

---

## Memory Management

### Physical Memory Manager (PMM)

MikuOS uses a bitmap-based frame allocator supporting up to 4M frames (16 GB RAM).

| Parameter | Value |
|---|---|
| Frame size | 4096 bytes (4 KB) |
| Max frames | 4,194,304 (16 GB) |
| Bitmap size | 512 KB in BSS |

#### Emergency Frame Pool

| Parameter | Value |
|---|---|
| Pool size | 64 frames (256 KB) |
| Refill source | Normal PMM |
| Refill trigger | Timer ISR at 250 Hz (every 4 ms) |

```
alloc_frame()           - normal alloc from PMM bitmap
alloc_frames(n)         - allocate n contiguous frames
alloc_frame_emergency() - take from emergency pool only (fault context)
alloc_or_evict()        - alloc or evict a page if RAM is full
alloc_for_swapin()      - emergency pool only (page fault handler)
free_frame(phys)        - return one frame to PMM
free_frames(phys, n)    - return n frames to PMM
```

### Virtual Memory Manager (VMM)

| Feature | Description |
|---|---|
| Page table depth | 4 levels: PML4 -> PDP -> PD -> PT |
| HHDM | Higher Half Direct Map (`0xFFFF800000000000`) |
| Swap PTE | PRESENT=0 pages with SWAP_MARKER encode the swap slot |

### mmap Subsystem

| Parameter | Value |
|---|---|
| **Max VMAs** | 256 entries |
| **MAP_FIXED** | Unmaps existing pages before mapping, removes overlapping VMAs |
| **VMA validation** | Rollback on insert failure |
| **Anonymous** | `sys_mmap` (syscall 3) maps zero-filled pages eagerly |
| **File-backed** | `sys_mmap_file` (syscall 60) maps a file lazily: pages fault in from the file via the page-fault handler, no I/O until first touch |
| **Writeback** | MAP_SHARED dirty pages flush back to the file on `munmap` and `msync` (syscall 61), using the PTE dirty bit to find what changed |
| **Backing** | The VMA stores the vnode id (not the fd), so the mapping survives `close(fd)` |

#### File-backed mmap flow

```
mmap_file(fd, off, len, MAP_SHARED)   register VMA{vnode, off, shared}, no pages mapped
   |
first read of a page  ->  #PF (not present)  ->  handle_file_fault:
   alloc frame, read_at_vnode(vnode, file_off) into it, map it
   |
write through pointer  ->  CPU sets PTE dirty bit
   |
msync / munmap  ->  scan pages, dirty+shared -> write_at_vnode(vnode, file_off)
```

A tail page past EOF zero-fills, exactly like Linux. MAP_PRIVATE maps the
same way but its dirtied pages are never written back (private copy).

### Swap

#### How Swap Works

```
Page fault (PRESENT=0) -> check PTE for SWAP_MARKER bit

  YES (swapped out):
    1. alloc_for_swapin()  - get frame from emergency pool
    2. ATA read            - load page from swap slot
    3. update PTE          - set PRESENT, clear SWAP_MARKER
    4. swap_map::untrack() - remove from reverse map

  NO:
    normal fault or unmapped address
```

#### Eviction (Clock Sweep)

```
evict_one():
  1. pick_victim()           - two-pass clock sweep (age >= 3 first)
  2. swap_out_internal()     - write page to ATA disk
  3. vmm::mark_swapped()     - encode swap slot in PTE
  4. swap_map::untrack()     - remove from reverse map
  5. pmm::free_frame()       - return frame to PMM
```

#### Swap PTE Encoding

```
bit 0      = 0   (PRESENT=0, page not in RAM)
bit 1      = 1   (SWAP_MARKER)
bits 12..  = swap slot number

is_swap_pte additionally verifies slot number != 0 to prevent false positives
from stale PTE entries with WRITABLE bit set.
```

---

## Scheduler

| Parameter | Value |
|---|---|
| Type | CFS (Completely Fair Scheduler), preemptive |
| Max processes | 4096 |
| Stack per process | 512 KB |
| Timer frequency | 250 Hz (PIT) |
| CPU window | 250 ticks (1 second) |

### Process States

| State | Description |
|---|---|
| `Ready` | Waiting to be scheduled |
| `Running` | Currently executing |
| `Sleeping` | Waiting for N ticks to pass |
| `Blocked` | Blocked on a resource |
| `Dead` | Finished, slot can be reused |

### Implementation Notes

Context switch is implemented in naked asm. `schedule_from_isr` acquires zero mutexes - the ISR uses atomics only.

### Scheduler API

```rust
scheduler::spawn(my_task);
scheduler::yield_now();
scheduler::sleep(ticks);
scheduler::kill(pid);
scheduler::current_pid() -> u64;
```

---

## Syscall Interface

Implemented via `SYSCALL/SYSRET` (MSR-based). Uses `swapgs` for kernel stack switching in a naked asm handler.

### Calling Convention

| Register | Role |
|---|---|
| `rax` | Syscall number |
| `rdi` | Argument 1 |
| `rsi` | Argument 2 |
| `rdx` | Argument 3 |
| `r10` | Argument 4 |
| `rax` (return) | Return value (negative value = error code) |

### Syscall Table

| Nr | Name | Arguments | Description |
|---|---|---|---|
| `0` | `sys_exit` | | Terminate current process and yield |
| `1` | `sys_write` | fd, buf_ptr, len | Write to stdout/stderr (fd 1/2), up to 65536 bytes |
| `2` | `sys_read` | fd, buf_ptr, len | Read from stdin (fd 0) or open file descriptor |
| `3` | `sys_mmap` | addr, len, prot, flags | Map anonymous memory pages |
| `60` | `sys_mmap_file` | args_ptr | Map a file lazily (args struct: addr, len, prot, flags, fd, offset) |
| `61` | `sys_msync` | addr, len | Flush a file mapping's dirty pages to disk |
| `4` | `sys_munmap` | addr, len | Unmap previously mapped pages |
| `5` | `sys_mprotect` | addr, len, prot | Change page protection flags |
| `6` | `sys_brk` | addr | Set program break (heap end) |
| `7` | `sys_getpid` | | Return PID of current process |
| `8` | `sys_getcwd` | buf, size | Write "/" into buf (stub) |
| `9` | `sys_set_tls` | addr | Set FS base register (TLS pointer) |
| `10` | `sys_get_tls` | | Read FS base register |
| `11` | `sys_open` | path_ptr, path_len | Open a file, returns fd |
| `12` | `sys_close` | fd | Close a file descriptor |
| `13` | `sys_seek` | fd, offset | Set read offset for a file descriptor |
| `14` | `sys_fsize` | fd | Return file size in bytes |
| `15` | `sys_map_lib` | name_ptr, name_len | Map a shared library into process address space |
| `16` | `sys_sleep` | ticks | Sleep for N ticks (~4ms/tick at 250 Hz) |
| `17` | `sys_uptime` | | Return ticks since boot |
| `18` | `sys_stat` | path, buf | Get file metadata by path |
| `19` | `sys_fstat` | fd, buf | Get file metadata by fd |
| `20` | `sys_mkdir` | path, mode | Create directory |
| `21` | `sys_rmdir` | path | Remove empty directory |
| `22` | `sys_unlink` | path | Remove file |
| `23` | `sys_readdir` | fd, buf, len | Read directory entries |
| `24` | `sys_rename` | old, new | Rename file / directory |
| `25` | `sys_link` | old, new | Create hard link |
| `26` | `sys_chmod` | path, mode | Change permissions |
| `27` | `sys_chown` | path, uid, gid | Change ownership |
| `28` | `sys_dup` | fd | Duplicate file descriptor |
| `29` | `sys_dup2` | oldfd, newfd | Duplicate to specific fd |
| `30` | `sys_truncate` | fd, len | Truncate file to length |
| `31` | `sys_write_file` | path, buf, len | Write whole file contents |
| `32` | `sys_symlink` | target, link | Create symbolic link |
| `33` | `sys_readlink` | path, buf, len | Read symlink target |
| `34` | `sys_pipe` | fds[2] | Create pipe (read/write fds) |
| `35` | `sys_chdir` | path | Change current directory |
| `36` | `sys_statfs` | path, buf | Filesystem statistics |
| `37` | `sys_fallocate` | fd, off, len | Preallocate file space |
| `38` | `sys_getxattr` | path, name, buf, len | Read extended attribute |
| `39` | `sys_setxattr` | path, name, val, len | Write extended attribute |
| `40` | `sys_utimensat` | fd, path, times | Set file timestamps |
| `41` | `sys_fsync` | fd | Flush file to disk |
| `42` | `sys_punch_hole` | fd, off, len | Punch hole in file |
| `43` | `sys_fork` | | Fork current process |
| `44` | `sys_wait4` | pid, status, opts | Wait for child process |
| `45` | `sys_kill` | pid, sig | Send signal to process |
| `46` | `sys_exec` | path, path_len, argv, argc | Execute ELF binary (no envp; see ABI doc) |
| `47` | `sys_umask` | mask | Set file mode creation mask |
| `48` | `sys_getuid` | | Get real user id |
| `49` | `sys_getgid` | | Get real group id |
| `50` | `sys_geteuid` | | Get effective user id |
| `51` | `sys_getegid` | | Get effective group id |
| `52` | `sys_setuid` | uid | Set user id |
| `53` | `sys_setgid` | gid | Set group id |
| `54` | `sys_seteuid` | uid | Set effective user id |
| `55` | `sys_setegid` | gid | Set effective group id |
| `56` | `sys_socket` | domain, type, proto | Create a socket (TCP/UDP) |
| `57` | `sys_connect` | fd, ip, port | Connect a socket to a remote host |
| `58` | `sys_send` | fd, buf, len, flags | Send data on a socket |
| `59` | `sys_recv` | fd, buf, len, flags | Receive data from a socket |

FD table is currently a single global table in `MikuVFS::fd_table`; per-process isolation is on the roadmap and will arrive together with per-process VFS contexts.

---

## libmiku.so (Standard Library)

libmiku is a C-compatible standard library for MikuOS userspace programs. Written in Rust, 63 modules, 956 exported functions covering I/O, data structures, cryptography, parsing, and a full POSIX libc compatibility layer (stdio, stdlib, string.h). Embedded in the kernel via `include_bytes!`, loaded dynamically by `ld-miku`.

### Module Categories

| Category | Modules |
|---|---|
| **Data Structures** | vec, list, hashmap, treemap, trie, queue, ringbuf, ringbuf2, heap_queue, bitset, channel |
| **Strings** | string, strbuf, ctype, utf8, format, regex, glob |
| **I/O** | io, bufio, stdio, file, dir, path |
| **Numbers / Math** | num, math, random, convert, endian, bitops |
| **Encoding** | base64, hex, json, csv, ini, lz |
| **Crypto / Hash** | sha256, checksum, hash, uuid |
| **System** | sys, proc, signal, env, errno, args, getopt |
| **Concurrency** | sync, channel, event, timer |
| **Time** | time, datetime |
| **Memory** | mem, heap, arena, pool, slab |
| **Logging / Testing** | log, test, panic |
| **Sorting** | sort |
| **libc compat** | libc (fopen/fclose/fread/fwrite/fprintf/fgets/fputs etc., 151 functions) |

> The previous `util` module was split into `math` (abs/min/max/clamp/isqrt/div_ceil/is_prime), `random` (srand/rand/rand_range/rand_bytes), and `panic` (assert_fail/panic/assert_eq/assert_not_null). Calls like `miku_abs` / `miku_rand_range` remain ABI-compatible.

### Core Function Reference

| Module | Key Functions |
|---|---|
| **io** | write, read, print, println, puts, putchar, getchar, readline, getline |
| **string** | strlen, strcmp, strncmp, strcpy, strncpy, strcat, strncat, strchr, strrchr, strstr, strdup, toupper, tolower, isdigit, isalpha, isalnum, isspace, strtok, strpbrk, strspn, strcspn, strtol, strtoul, strlcpy, strlcat |
| **num** | itoa, utoa, atoi, print_int, print_hex |
| **math** | abs, min, max, clamp, isqrt, div_ceil, is_prime |
| **random** | srand, rand, rand_range, rand_bytes |
| **mem** | memset, memcpy, memmove, memcmp, bzero, memchr, memrchr, memmem |
| **heap** | malloc, free, realloc, calloc |
| **fmt** | printf, snprintf (supports %s %d %u %x %c %p %%) |
| **file** | open, open_cstr, close, seek, fsize, read_file |
| **time** | sleep (~4 ms/tick), sleep_ms, uptime, uptime_ms |
| **proc** | exit, getpid, getcwd, brk, mmap, munmap, mprotect, set_tls, get_tls, map_lib |
| **panic** | assert_fail, panic, assert_eq, assert_not_null |
| **libc** | fopen, fclose, fread, fwrite, fprintf, fgets, fputs, ... (151 fns) |

### Heap Implementation

mmap-based slab allocator. Allocations under 32 KB are carved from a 128 KB slab. Allocations of 32 KB or larger get a dedicated mmap region, returned to the kernel via `munmap` on free.

### printf Implementation

`global_asm!` trampolines save `rsi`/`rdx`/`rcx`/`r8`/`r9` to a stack array, then call Rust `_impl` functions. No XMM registers used, no SSE alignment issues. `%d/%x/%u` are 32-bit (read as `i32`/`u32`).

---

## Userspace SDK

MikuOS provides a Rust SDK for building userspace programs. C is also supported.

### SDK Structure

```
src/lib/userspace/
├── Cargo.toml              crate configuration
├── build.rs                auto-generates stub libmiku.so
├── build.sh                build + deploy script
├── x86_64-miku-app.json    target specification
└── src/
    ├── miku.rs             extern bindings + safe Rust wrappers
    ├── hello.rs            Hello World example
    └── test_full.rs        1617 tests
```

### Rust Program Template

```rust
#![no_std]
#![no_main]

#[path = "miku.rs"]
mod miku;

#[no_mangle]
pub extern "C" fn _start_main() -> ! {
    miku::println("Hello MikuOS!");
    miku::exit(0);
}

#[panic_handler]
fn panic(_: &core::panic::PanicInfo) -> ! { miku::exit(1); }
```

Entry point is `_start_main` (not `_start`). `miku.rs` defines an asm trampoline `_start` that aligns the stack to 16 bytes before calling `_start_main`.

### Building

```bash
cd src/lib/userspace
./build.sh hello          # build + copy to data.img
./build.sh test_full      # test suite (1617 tests)
./build.sh                # all binaries
```

### C Programs

```bash
gcc -shared -nostdlib -fPIC -Wl,-soname,libmiku.so -o libmiku.so miku_stub.c
gcc -nostdlib -nostdinc -fno-builtin -fno-stack-protector \
    -fno-pie -no-pie -ffreestanding -mno-red-zone \
    -c app.c -o app.o
ld app.o -o app --dynamic-linker=/lib/ld-miku.so libmiku.so --no-as-needed -e _start
e2cp app ~/miku-os/miku-os/data.img:/
```

### Disk Setup for Userspace

```bash
# Create ext4 without 64bit (important for MikuOS driver compatibility)
mkfs.ext4 -O ^64bit,^metadata_csum ~/miku-os/miku-os/data.img

# Copy binary
e2cp binary ~/miku-os/miku-os/data.img:/

# List files
e2ls ~/miku-os/miku-os/data.img:/
```

### Full ABI Documentation

See [MIKUOS_ABI.md](docs/MIKUOS_ABI.md) for the complete syscall ABI, all 956 function signatures, examples, and troubleshooting.

---

## Network Stack

### Network Card Drivers

| Driver | Chip |
|---|---|
| **Intel E1000** | 82540EM, 82545EM, 82574L, 82579LM, I217 |
| **Realtek RTL8139** | RTL8139 |
| **Realtek RTL8168** | RTL8168, RTL8169 |
| **VirtIO Net** | QEMU/KVM virtual network card |

### Protocols

| Layer | Protocols |
|---|---|
| **L2** | Ethernet, ARP (with cache table, header validation) |
| **L3** | IPv4, ICMP |
| **L4** | UDP, TCP (listener + client, state machine, retransmits) |

### Socket API

Userspace programs use BSD-style socket syscalls: `sys_socket` (56),
`sys_connect` (57), `sys_send` (58), `sys_recv` (59) - see the
[Syscall Interface](#syscall-interface) table.
| **Application** | DHCP, DNS, NTP, HTTP/1.1, HTTP/2 (HPACK), Ping, Traceroute |
| **Security** | TLS 1.2 / 1.3 (ECDHE + RSA + AES-GCM, constant-time) |

### TLS 1.2 / 1.3 Implementation

- ECDH: P-256 ECDHE key exchange (`tls_ecdh.rs`), constant-time Montgomery-style scalar multiplication (always-double-always-add + `cmov`)
- RSA: ASN.1/DER certificate parsing, PKCS#1 v1.5 padding (`tls_rsa.rs`), RDRAND-sourced padding bytes
- BigNum: custom big number implementation for RSA 2048-bit (`tls_bignum.rs`)
- AES-GCM: authenticated symmetric encryption (`tls_gcm.rs`)
- SHA-256, HMAC, HKDF: hashing and key derivation (`tls_crypto.rs`)
- Handshake: ClientHello -> ServerHello -> Certificate -> [ECDHE] -> Finished (client + server Finished verify_data checked)
- HTTP/2: RFC 7540 framing and RFC 7541 HPACK with correct Appendix B Huffman table (`http2.rs`)

### Security Hardening

| Concern | Mitigation |
|---|---|
| **RNG** | RDRAND-based CSPRNG for ClientHello random, CBC IV, ECDH private key, RSA padding (`random::random_u64`) |
| **Timing (Lucky13)** | Constant-time MAC compare via OR-accumulator byte diff |
| **Padding oracle** | Full RFC 5246 padding check - all pad bytes verified, not just the last |
| **ECDH timing leak** | `fe_cmov` / `jac_cmov` XOR-mask constant-time field / point select |
| **Server impersonation** | TLS 1.2 server Finished `verify_data = PRF(master, "server finished", hs_hash)` checked constant-time |
| **PKCS#1 padding** | RDRAND-sourced non-zero padding bytes (rejection loop) |
| **ARP spoofing** | hw_type / proto_type / hlen / plen checks before accepting ARP-IPv4 entries |

---

## ELF Loader and Dynamic Linking

### ELF Loader

| Feature | Description |
|---|---|
| **Formats** | ET_EXEC (static), ET_DYN (PIE) |
| **Segments** | PT_LOAD, PT_INTERP, PT_DYNAMIC, PT_TLS, PT_GNU_RELRO, PT_GNU_STACK |
| **Relocations** | R_X86_64_RELATIVE, R_X86_64_JUMP_SLOT, R_X86_64_GLOB_DAT, R_X86_64_64 |
| **Security** | W^X enforcement (W+X segments rejected), RELRO |
| **ASLR** | 20-bit entropy for PIE binaries (RDRAND + TSC fallback) |
| **Stack** | SysV ABI compliant: argc, argv, envp, auxv (16-byte aligned) |
| **TLS** | Thread Local Storage (via FS.base register) |

### ld-miku (Dynamic Linker)

`ld-miku` is the ELF dynamic linker for MikuOS. Written in Rust in `#![no_std]`, compiled as a static PIE binary.

```
1. Kernel loads ELF -> detects PT_INTERP
2. ld-miku.so mapped from INCLUDE_BYTES into memory
3. ld-miku starts -> parses auxv (AT_PHDR/AT_ENTRY)
4. Identifies required libraries from DT_NEEDED
5. Maps shared libraries via SYS_MAP_LIB syscall
6. Applies PLT/GOT relocations
7. Exports symbols to global table
8. Executes DT_INIT / DT_INIT_ARRAY
9. Jumps to executable entry point
```

Features:
- Global symbol table (up to 1024 symbols)
- Weak symbol resolution
- Recursive dependency loading (up to 16 libraries)
- R_X86_64_COPY relocation support
- DT_HASH / DT_GNU_HASH for accurate symbol counting

### Shared Libraries (solib)

| Parameter | Value |
|---|---|
| **Max cached** | 32 libraries |
| **Search paths** | /lib, /usr/lib |
| **Page mapping** | All segments copied per-process |
| **OOM protection** | parse_and_prepare aborts on OOM without caching broken data |

`libmiku.so` is embedded in the kernel via `include_bytes!` and registered in the cache at boot via `solib::preload`.

---

## mikuD Init Daemon

mikuD is the init daemon (PID 1) - a full systemd-like service supervisor with Unix-style boundaries. It manages service lifecycle, dependency resolution, targets (runlevels), watchdog, notifications, socket activation, timers, ELF binary execution (ExecStart), and graceful shutdown with global timeout.

### Targets (Runlevels)

| Target | Value | Description |
|---|---|---|
| **SysInit** | 0 | System initialization |
| **MultiUser** | 1 | Multi-user mode (default) |
| **Graphical** | 2 | Graphical mode |
| **Rescue** | 3 | Rescue / single-user mode |

### Service Types and Restart Policies

| Type | Description |
|---|---|
| **Simple** | Long-running service (default) |
| **Oneshot** | Execute once, then mark completed |
| **Notify** | Service reports readiness via `notify_ready()` |
| **Forking** | Service forks child process |

| Restart policy | Behavior |
|---|---|
| **Always** / **Never** | Always restart / never restart |
| **OnFailure** / **OnSuccess** | Only non-zero / only zero exit code |
| **OnAbnormal** | Restart on signal or non-zero exit |

### Features

| Feature | Details |
|---|---|
| **ExecStart** | Launch ELF binaries from disk as services |
| **Watchdog** | Service must ping within timeout or gets restarted |
| **Notify** | sd_notify analog - service signals readiness |
| **Conditions** | ConditionPathExists, ConditionServiceActive, ConditionTargetActive |
| **Masking** | Completely prevent a service from starting |
| **Critical** | Protected services cannot be stopped by user |
| **Burst protection** | Max 5 restarts per 10 sec window |
| **Graceful shutdown** | Stop non-critical first, then critical, 30 sec global timeout |
| **Journal** | 128-entry ring buffer with severity levels (info/notice/warning/critical) |
| **Timers** | Interval / Oneshot / Realtime (max 16) |
| **Socket activation** | Stream (TCP) and Dgram (UDP), max 16 sockets |

### Unit File Example (`/etc/mikud/*.service`)

```ini
[Unit]
Description=My service
After=kbd network
Wants=logging
ConditionPathExists=/etc/config

[Service]
Type=simple
ExecStart=/usr/bin/myservice
Restart=always
WatchdogSec=100

[Install]
WantedBy=multi-user
```

### `sv` Shell Commands

| Command | Description |
|---|---|
| `sv list` | List all services with state, PID, restarts |
| `sv status <name>` | Detailed status + journal entries |
| `sv start/stop/restart <name>` | Service lifecycle |
| `sv reload <name>` | Send SIGHUP for config reload |
| `sv enable/disable <name>` | Enable/disable service |
| `sv mask/unmask <name>` | Prevent/allow service startup |
| `sv force-stop <name>` | Force kill (even critical services) |
| `sv journal [name]` | Show event log (last 20 or per service) |
| `sv target [name]` | Show or set active target |
| `sv analyze` | Boot timing analysis |
| `sv tree/rdeps <name>` | Dependency visualization |
| `sv cat <name>` | Show service unit config |
| `sv load <path>` / `sv scan` | Load / scan unit files |
| `sv timer list/start/stop` | Control timer units |

---

## NVIDIA GPU Commands

> Native driver for GSP-era NVIDIA GPUs. The GTX 1650 family (TU116/TU117)
> gets the full pipeline (embedded FWSEC/SEC2 firmware, Falcon engines,
> DMA loopback, GSP-RM staging); every other Turing/Ampere/Ada card is
> recognized and probed host-side. See README for driver internals.

| Command | Description |
|---|---|
| `nvidia` / `nvidia info` | Show detected GPU: chip, VRAM, BARs, state |
| `nvidia list` | List all detected NVIDIA GPUs |
| `nvidia debug` | Dump key MMIO registers |
| `nvidia firmware` | Firmware bundle status (`/lib/firmware` via fwload) |
| `nvidia falcon` | Falcon engine liveness check |
| `nvidia ungate` | Ungate engine clocks |
| `nvidia temp` | GPU temperature |
| `nvidia dma-test` | SEC2 DMEM DMA loopback self-test |
| `nvidia acr` | ACR / WPR carveout info |
| `nvidia gsp` | GSP processor state |
| `nvidia gsp-rm` | GSP-RM offload pipeline status |
| `nvidia gsp-rm-dryrun` | Stage GSP-RM boot without executing |
| `nvidia gsp-rm-load` / `gsp-rm-boot` | Load / boot GSP-RM firmware |
| `nvidia gsp-bootargs` / `bootargs` | Build + verify libos/rmargs/CMDQ-MSGQ boot args in sysmem (no Falcon kick) |
| `nvidia scan` | PMC device scan |

---

## Color Macros

| Macro | Color | RGB |
|---|---|---|
| `print_error!(...)` | Red | `(255, 50, 50)` |
| `print_success!(...)` | Green | `(100, 220, 150)` |
| `print_info!(...)` | Cyan | `(128, 222, 217)` |
| `print_warn!(...)` | Yellow | `(220, 220, 100)` |

---

## Serial Output Tags

| Tag | Module | Example |
|---|---|---|
| `[kern]` | Boot / main | `[kern] poweroff` |
| `[boot]` | Boot steps | `[boot] ok  gdt` |
| `[heap]` | Heap allocator | `[heap] 32768 KB initialized` |
| `[gdt]` | GDT/TSS | `[gdt] IST page_fault configured` |
| `[int]` | Interrupts | `[int] loading idt` |
| `[sched]` | Scheduler | `[sched] spawn pid=2 name=shell` |
| `[swap]` | Swap I/O | `[swap] swap_out: phys=0x... -> slot=3` |
| `[swap_map]` | Swap eviction | `[swap_map] evicted virt=0x... slot=3 phys=0x...` |
| `[mkfs]` | Formatter | `[mkfs] done: 786432 blks 32 grps` |
| `[miku_extfs]` | Filesystem | `[miku_extfs] slot 0 drive 1 lba=524322 - found!` |
| `[ext3]` | Journal | `[ext3] recovery done: replayed=4 blocks` |
| `[net]` | Network | `[net] init: e1000 ok` |
| `[e1000]` | E1000 driver | `[e1000] init: done` |
| `[syscall]` | Syscall init | `[syscall] MikuOS native table ready` |
| `[vfs]` | VFS | `[vfs] init done` |
| `[gpt]` | GPT | `[gpt] init: 8388607 sectors` |
| `[timing]` | Perf | `[timing] ext4write disk=12ms` |
| `[io]` | ATA I/O | `[io] ata_commands=4` |
| `[pdflush]` | Periodic sync | `[pdflush] synced 8 dirty blocks` |
| `[mmap]` | Memory mapping | `[mmap] 0x10004a000+0x10000 prot=3` |
| `[dynlink]` | Dynamic linker | `[dynlink] ...` |
| `[solib]` | Shared libraries | `[solib] mapped 'libmiku.so' at 0x100000000` |
| `[ld-miku]` | Dynamic linker | `[ld-miku] shared: @ 0x4001c0` |
| `[elf]` | ELF loader | `[elf] EXEC entry=0x4001c0 bias=0x0` |
| `[exec]` | Process exec | `[exec] spawned pid=7 from 'hello'` |
| `[vfs_read]` | File reader | `[vfs_read] read 14216 bytes from 'test_dynamic'` |
| `[random]` | ASLR/RNG | `[random] RDRAND available` |

---

<div align="center">

*MikuOS v0.2.9-rc - Built with love in Rust*

</div>