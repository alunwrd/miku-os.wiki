<div align="center">

<img src="https://raw.githubusercontent.com/altushkaso2/miku-os/main/docs/miku.png" width="220" alt="Miku Logo">

# MikuOS Wiki

**An experimental OS written in Rust.**

![Version](https://img.shields.io/badge/version-0.1.1-57c5bb?style=for-the-badge)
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
| [Mounting Filesystems](#mounting-filesystems) | Mounting disks, multi-mount slots, switching |
| [VFS Commands](#vfs-commands) | Core filesystem navigation and file operations |
| [Ext2 Commands](#ext2-commands) | Direct Ext2 filesystem operations |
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

1. Compile the kernel (`cargo build`) targeting `x86_64-unknown-none`
2. Assemble a bootable ISO with GRUB
3. Ask for disk image sizes (first run only)
4. Output `miku-os.iso` ready for QEMU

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
```

> `-serial stdio` shows kernel boot logs: `[kern]`, `[int]`, `[ext2]`, `[net]`, `[pmm]`, `[swap]`, etc.

### Cargo Dependencies

| Crate | Purpose |
|---|---|
| [`x86_64`](https://crates.io/crates/x86_64) | x86-64 hardware abstractions |
| [`pic8259`](https://crates.io/crates/pic8259) | Chained 8259 PIC interrupt controller |
| [`pc-keyboard`](https://crates.io/crates/pc-keyboard) | PS/2 keyboard scancode decoder |
| [`spin`](https://crates.io/crates/spin) | `no_std` spinlock Mutex |
| [`lazy_static`](https://crates.io/crates/lazy_static) | Lazy statics for `no_std` |
| [`linked_list_allocator`](https://crates.io/crates/linked_list_allocator) | Heap allocator (256 KB) |
| [`volatile`](https://crates.io/crates/volatile) | Volatile memory access |
| [`noto-sans-mono-bitmap`](https://crates.io/crates/noto-sans-mono-bitmap) | Fallback bitmap font |
| [`log`](https://crates.io/crates/log) | Logging facade |

### Common Issues

**`error: no such target: x86_64-unknown-none`**
-> `rustup target add x86_64-unknown-none`

**`can't find crate for 'core'`**
-> `rustup component add rust-src`

**`ext2mount` - no device found**
-> Make sure you passed `-drive file=disk.img,format=raw,if=ide`

**Keyboard not working in QEMU**
-> Click inside the QEMU window, or use `-display gtk`

**No network in QEMU**
-> Make sure QEMU has network access. E1000 is detected automatically.

**Swap not working**
-> Make sure a second ATA drive is attached and `swapon` was called.

---

## Disk Images

> Disk images are created **automatically** by the builder. Just answer the prompts when running `cargo run`.

```
Disk Setup
  disk.img  ->  drive 1  (swap + ext4 root, like /dev/sda)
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
| **drive 3** | `data.img` | `ide.1, unit=1` | extra data *(optional)* |

> Drive numbering: `ide.0 unit=0` = drive 0, `ide.0 unit=1` = drive 1, `ide.1 unit=0` = drive 2, `ide.1 unit=1` = drive 3.

---

## GPT Partitioning

MikuOS has a built-in GPT partition manager. Use `gpt` commands to inspect and modify partition tables.

### Commands

| Command | Syntax | Description |
|---|---|---|
| `gpt` | `gpt <drive>` | Show partition table for a drive |
| `gpt.init` | `gpt.init <drive>` | Initialize a new GPT on a drive *(destroys all data)* |
| `gpt.add` | `gpt.add <drive> <type> <size_mb>` | Add a new partition |
| `gpt.del` | `gpt.del <drive> <partition>` | Delete a partition |

### Partition Types

| Type | Description |
|---|---|
| `swap` | Linux Swap partition |
| `fs` | Linux filesystem (ext2/3/4) |

### Full Example - disk.img (drive 1)

```bash
gpt.init 1              # initialize GPT, wipes drive 1
gpt.add 1 swap 256      # partition 1: swap, 256 MB
gpt.add 1 fs 3072       # partition 2: ext4, 3072 MB
gpt 1                   # verify the result
```

Expected output:
```
GPT partition table -- disk 1
Disk size: 8388608 sectors (4096 MB)
First LBA: 34
Last  LBA: 8388574

[ 1]  Linux Swap    34-524321      256 MB   partition
[ 2]  Linux FS      524322-6815777 3072 MB  partition
```

> Partition numbers start at **1**.

---

## Formatting

After partitioning, format each partition before use.

### mkfs Commands

| Command | Syntax | Description |
|---|---|---|
| `mkfs.ext2` | `mkfs.ext2 <drive> [partition]` | Format as ext2 |
| `mkfs.ext3` | `mkfs.ext3 <drive> [partition]` | Format as ext3 (with journal) |
| `mkfs.ext4` | `mkfs.ext4 <drive> [partition]` | Format as ext4 (journal + extents) |
| `mkswap` | `mkswap <drive> <partition>` | Format as swap |

> If `partition` is omitted, the **entire drive** is formatted (no GPT needed).

### Examples

```bash
mkswap 1 1              # format partition 1 on drive 1 as swap
mkfs.ext4 1 2           # format partition 2 on drive 1 as ext4
mkfs.ext4 3             # format entire drive 3 as ext4 (no partitions)
```

---

## Swap

Swap allows MikuOS to page out RAM to disk when physical memory is full.

### Setup

```bash
mkswap 1 1              # format swap partition (only needed once)
swapon 1 1              # enable swap from partition 1 on drive 1
swapinfo                # verify swap is active
```

### Commands

| Command | Syntax | Description |
|---|---|---|
| `mkswap` | `mkswap <drive> <partition>` | Format a partition as swap |
| `swapon` | `swapon <drive> <partition>` | Activate swap |
| `swapoff` | `swapoff` | Deactivate swap |
| `swapinfo` | `swapinfo` | Show swap usage: total / used / free pages |

### Notes

- Swap data **persists** on disk - `mkswap` only needs to be run once per disk.
- After reboot just run `swapon 1 1` again to re-enable.
- `swapinfo` shows how many 4KB pages are in use.

---

## Mounting Filesystems

MikuOS supports **2 simultaneous mount slots**. Each slot holds one mounted filesystem. All `ext2*` / `ext3*` / `ext4*` commands always operate on the **active slot**.

### Mount Commands

| Command | Syntax | Description |
|---|---|---|
| `ext2mount` | `ext2mount [drive] [partition]` | Mount ext2 filesystem |
| `ext3mount` | `ext3mount [drive] [partition]` | Mount ext3 filesystem |
| `ext4mount` | `ext4mount [drive] [partition]` | Mount ext4 filesystem |
| `fs.list` | `fs.list` | Show all mount slots and their status |
| `fs.select` | `fs.select <0\|1>` | Switch the active mount slot |
| `fs.umount` | `fs.umount [0\|1]` | Unmount a slot (default: active slot) |

### Mounting a Partition

```bash
ext4mount 1 2           # mount partition 2 on drive 1
                        # -> auto-assigned to next free slot
                        # -> active slot switches to it
```

### Mounting a Whole Drive (no partitions)

```bash
ext4mount 3             # mount entire drive 3
```

### Auto-scan (legacy)

```bash
ext4mount               # scan all drives, mount first ext4 found
```

### Multi-Mount Workflow

```bash
# Mount disk.img (drive 1, partition 2) -> slot 0
ext4mount 1 2

# Mount data.img (drive 3, whole disk) -> slot 1
ext4mount 3

# See both mounts
fs.list
```

Output:
```
Mounted filesystems:
  [0] ext4 drive=1 lba=524322 free=773997/786432 (3022 MB)
  [1] ext4 drive=3 lba=0      free=515791/524287 (2014 MB) <- active
```

### Switching Between Mounts

```bash
fs.select 0             # switch to slot 0 (disk.img)
ext4ls /                # lists files on disk.img

fs.select 1             # switch to slot 1 (data.img)
ext4ls /                # lists files on data.img
```

### Unmounting

```bash
fs.umount               # unmount active slot
fs.umount 1             # unmount slot 1 specifically
```

> After unmounting, the active slot automatically switches to the other mounted slot if one exists.

### Complete First-Boot Setup

This is the recommended sequence for a fresh disk setup:

```bash
# -- drive 1: disk.img (swap + ext4) --
gpt.init 1
gpt.add 1 swap 256
gpt.add 1 fs 3072
gpt 1

mkswap 1 1
mkfs.ext4 1 2
swapon 1 1
ext4mount 1 2

# verify
fs.list
ext4ls /
ext4write /hello.txt "hello from disk1"
ext4cat /hello.txt

# -- drive 3: data.img (whole disk ext4) --
mkfs.ext4 3
ext4mount 3

# verify both
fs.list

# work with data.img (slot 1, active)
ext4write /data.txt "hello from data"
ext4cat /data.txt

# switch back to disk.img
fs.select 0
ext4cat /hello.txt
```

### After Reboot

Formatting and `gpt.init` only need to be done **once**. After a reboot just run:

```bash
swapon 1 1
ext4mount 1 2
ext4mount 3
```

---

## VFS Commands

> In-memory virtual filesystem. Files persist in RAM while the system is running.

| Command | Syntax | Description |
|---|---|---|
| `ls` | `ls [path]` | List directory contents |
| `cd` | `cd <path>` | Change current directory |
| `pwd` | `pwd` | Print working directory |
| `mkdir` | `mkdir <n>` | Create a new directory |
| `touch` | `touch <n>` | Create an empty file |
| `cat` | `cat <file>` | Display file contents |
| `write` | `write <file> <text>` | Write text to a file *(overwrites)* |
| `stat` | `stat <path>` | Show inode / file metadata |
| `rm` | `rm <path>` | Remove a file |
| `rm -rf` | `rm -rf <path>` | Recursively force-remove a directory |
| `rmdir` | `rmdir <dir>` | Remove an empty directory |
| `mv` | `mv <old> <new>` | Move or rename a file |
| `ln -s` | `ln -s <target> <linkname>` | Create a symbolic link |
| `ln` | `ln <existing> <newname>` | Create a hard link |
| `readlink` | `readlink <path>` | Read the target of a symlink |
| `chmod` | `chmod <mode> <path>` | Change file permissions *(octal)* |
| `chown` | `chown <uid> <gid> <path>` | Change file owner |
| `df` | `df` | Show filesystem disk usage |
| `echo` | `echo <text>` | Print text to the console |
| `history` | `history` | Show last 16 commands |
| `clear` | `clear` | Clear the terminal screen |
| `help` | `help` | Show built-in help |
| `info` | `info` | Show OS version, uptime, memory |

---

## Ext2 Commands

> Always run `ext2mount` before any `ext2*` command.

| Command | Syntax | Description |
|---|---|---|
| `ext2mount` | `ext2mount [drive] [partition]` | Mount ext2 filesystem |
| `ext2info` | `ext2info` | Show superblock and filesystem info |
| `ext2ls` | `ext2ls [path]` | List directory on ext2 |
| `ext2cat` | `ext2cat <path>` | Show file contents from ext2 |
| `ext2stat` | `ext2stat <path>` | Show inode details on ext2 |
| `ext2write` | `ext2write <path> <text>` | Write to a file on ext2 *(overwrites)* |
| `ext2append` | `ext2append <path> <text>` | Append text to a file on ext2 |
| `ext2mkdir` | `ext2mkdir <path>` | Create a directory on ext2 |
| `ext2rm` | `ext2rm <path>` | Delete a file on ext2 |
| `ext2rm -rf` | `ext2rm -rf <path>` | Recursively delete on ext2 |
| `ext2rmdir` | `ext2rmdir <path>` | Delete an empty directory on ext2 |
| `ext2mv` | `ext2mv <path> <newname>` | Rename a file on ext2 |
| `ext2cp` | `ext2cp <src> <dst>` | Copy a file on ext2 |
| `ext2ln -s` | `ext2ln -s <target> <linkname>` | Create a symbolic link on ext2 |
| `ext2link` | `ext2link <existing> <linkname>` | Create a hard link on ext2 |
| `ext2chmod` | `ext2chmod <mode> <path>` | Change file permissions on ext2 |
| `ext2chown` | `ext2chown <uid> <gid> <path>` | Change file owner on ext2 |
| `ext2du` | `ext2du [path]` | Show disk usage on ext2 |
| `ext2tree` | `ext2tree [path]` | Show directory tree on ext2 |
| `ext2fsck` | `ext2fsck` | Check filesystem integrity |
| `ext2cache` | `ext2cache` | Show block cache statistics |
| `ext2cacheflush` | `ext2cacheflush` | Flush the block cache to disk |

---

## Ext3 Commands

> Ext3 adds journaling on top of Ext2. Use `ext3mkjournal` to upgrade an existing Ext2 filesystem.

| Command | Syntax | Description |
|---|---|---|
| `ext3mkjournal` | `ext3mkjournal` | Create a journal *(convert ext2 -> ext3)* |
| `ext3info` | `ext3info` | Show journal metadata and status |
| `ext3journal` | `ext3journal` | Show journal transactions |
| `ext3recover` | `ext3recover` | Replay the journal *(crash recovery)* |
| `ext3clean` | `ext3clean` | Mark the journal as clean |

---

## Ext4 Commands

> Ext4 features: extent trees, metadata checksums (crc32c), 64-bit support, flex block groups.

| Command | Syntax | Description |
|---|---|---|
| `ext4info` | `ext4info` | Show ext4 feature flags and checksum status |
| `ext4extents` | `ext4extents` | Enable extent tree feature on the filesystem |
| `ext4checksums` | `ext4checksums` | Verify superblock, group desc, and inode checksums |
| `ext4extinfo` | `ext4extinfo <path>` | Show extent tree info for a specific file |

---

## Network Commands

> Network is initialized automatically on boot. Supports Intel E1000, Realtek RTL8139/RTL8168, VirtIO Net.

### Basic

| Command | Syntax | Description |
|---|---|---|
| `dhcp` | `dhcp` | Request IP address via DHCP |
| `net` | `net [info]` | Show network adapter info: MAC, IP, gateway, DNS |

### Diagnostics

| Command | Syntax | Description |
|---|---|---|
| `ping` | `ping <host or ip> [count]` | Send ICMP echo requests |
| `traceroute` | `traceroute <host or ip>` | Trace route to host (ICMP TTL probing) |
| `tr` | `tr <host or ip>` | Alias for `traceroute` |

```bash
ping google.com
ping 8.8.8.8 5
traceroute google.com
```

### HTTP / HTTPS

| Command | Syntax | Description |
|---|---|---|
| `fetch` | `fetch <host or url> [port]` | Fetch a URL over HTTP or HTTPS (TLS 1.2) |

```bash
fetch google.com 443
fetch http://example.com
fetch https://example.com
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

```bash
cat /dev/zero
cat /dev/random
write /dev/null garbage
```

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
| `info` | - | Show OS version, uptime, VNode and heap stats |
| `heap` | - | Show detailed heap allocator statistics |
| `meminfo` | - | Show physical memory usage (PMM stats) |
| `history` | - | Show last 16 executed commands |
| `reboot` | `restart` | Restart the system |
| `poweroff` | `shutdown`, `halt` | Shut down the system |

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
| Refill trigger | Timer ISR every ~250ms |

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
| HHDM | Higher Half Direct Map for physical memory access from kernel |
| Swap PTE | PRESENT=0 pages with SWAP_MARKER encode the swap slot number |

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
  1. pick_victim()           - two-pass clock sweep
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
```

---

## Scheduler

| Parameter | Value |
|---|---|
| Max processes | 16 |
| Stack per process | 16 KB |
| Time slice | ~200ms (20 PIT ticks) |

### Process States

| State | Description |
|---|---|
| `Ready` | Waiting to be scheduled |
| `Running` | Currently executing |
| `Sleeping` | Waiting for N ticks to pass |
| `Dead` | Finished, slot can be reused |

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

### Calling Convention

| Register | Role |
|---|---|
| `rax` | Syscall number |
| `rbx` | Argument 1 |
| `rcx` | Argument 2 |
| `r10` | Argument 3 |
| `rax` *(return)* | Return value (`u64::MAX` = error) |

### Syscall Table

| Nr | Name | Arguments | Description |
|---|---|---|---|
| `0` | `sys_write` | fd, buf_ptr, len | Write to stdout/stderr |
| `1` | `sys_read` | fd, buf_ptr, len | Read from stdin |
| `2` | `sys_exit` | - | Terminate current process |
| `3` | `sys_sleep` | ticks | Sleep for N timer ticks |
| `4` | `sys_getpid` | - | Return PID of current process |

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
| `[kern]` | Boot / main | `[kern] MikuOS booting...` |
| `[pmm]` | Physical memory | `[pmm] added region: base=0x100000 size=127MB` |
| `[gdt]` | GDT/TSS | `[gdt] loaded: kernel_cs=0x8 user_cs=0x23` |
| `[int]` | Interrupts | `[int] page fault at 0xdeadbeef` |
| `[swap]` | Swap | `[swap] evicted virt=0x... slot=3` |
| `[mkfs]` | Formatter | `[mkfs] done: 786432 blks 32 grps` |
| `[miku_extfs]` | Filesystem | `[miku_extfs] slot 0 drive 1 lba=524322 - found!` |
| `[ext3]` | Journal | `[ext3] recovery: replayed 4 blocks` |
| `[net]` | Network | `[net] e1000 detected, MAC=...` |
| `[syscall]` | Syscall init | `[syscall] syscall/sysret ready` |
| `[vfs]` | VFS | `[vfs] mounted tmpfs at /` |
| `[gpt]` | GPT | `[gpt] init: 8388607 sectors` |
| `[timing]` | Perf | `[timing] ext4write disk=12ms` |

---

<div align="center">

*MikuOS v0.1.1 - Built with 🩵 in Rust*

</div>