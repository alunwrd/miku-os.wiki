<div align="center">

<img src="https://raw.githubusercontent.com/alunwrd/miku-os/main/docs/miku.png" width="220" alt="Miku Logo">

# MikuOS Wiki

**An experimental OS written in Rust.**

![Language](https://img.shields.io/badge/language-Rust-orange?style=for-the-badge&logo=rust)
![Arch](https://img.shields.io/badge/arch-x86--64-blueviolet?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

</div>

---

> **How to read this document.** Everything here was checked against the source tree, not against the
> previous version of this file. Where a section describes commands, it lists what is **registered in the
> dispatcher** - see [Verification status](#verification-status) for what has actually been run.

---

## Table of Contents

| Section | Description |
|---|---|
| [Verification status](#verification-status) | What is tested, what is only inventoried |
| [Building](#building) | Dependencies, toolchain, build and run |
| [Testing](#testing) | Boot smoke-test and CI |
| [Boot sequence](#boot-sequence) | What happens, in order |
| [Disk images](#disk-images) | Disk setup, QEMU drive layout |
| [GPT partitioning](#gpt-partitioning) | Partition tables |
| [Formatting](#formatting) | mkfs for ext2/3/4 |
| [Swap](#swap) | Setup and internals |
| [Storage and block layer](#storage-and-block-layer) | Devices, cache, SMART, TRIM |
| [Mounting filesystems](#mounting-filesystems) | Mount slots and workflow |
| [Shell command reference](#shell-command-reference) | In-kernel shell |
| [Userspace shell (msh)](#userspace-shell-msh) | Ring-3 shell, pipes, redirects |
| [/proc and /dev](#proc-and-dev) | Virtual filesystems |
| [Memory management](#memory-management) | PMM, VMM, mmap, swap |
| [Scheduler](#scheduler) | Preemption, run queues, SMP |
| [Kernel locking](#kernel-locking) | Which lock to use where |
| [Time and the clock](#time-and-the-clock) | RTC, NTP, clock_gettime |
| [Terminal and ioctl](#terminal-and-ioctl) | termios, line discipline |
| [Syscall interface](#syscall-interface) | Full ABI table |
| [ELF loader and dynamic linking](#elf-loader-and-dynamic-linking) | ld-miku, shared libraries |
| [Userspace SDK](#userspace-sdk) | Building ring-3 programs |
| [Network stack](#network-stack) | Drivers, protocols, TLS |
| [mikuD init daemon](#mikud-init-daemon) | Service supervisor |
| [NVIDIA GPU](#nvidia-gpu) | Bring-up state |
| [Serial output tags](#serial-output-tags) | Boot log reference |
| [Known gaps](#known-gaps) | What is missing |

---

## Verification status

Being explicit about this, because "the command exists" and "the command works" are different claims.

| Scope | State |
|---|---|
| **Boot to userspace** | Verified. QEMU, release build, 1 / 4 / 8 / 16 CPUs, every boot marker present |
| **ext4 mount and read** | Verified. 128 MiB and 8 GiB (64 block group) images, flavour reported as `ext4` |
| **msh commands run** | Verified: `date`, `pwd`, `ls`, `cat`, `echo`, `wc`, `grep`, `stty`, `uptime`, `>`, `>>`, `\|` |
| **msh commands not run** | `cd`, `stat`, `mkdir`, `rm`, `head`, `pid`, `help`, `exit` |
| **In-kernel shell commands** | **None functionally tested.** The list below is what the dispatcher registers. The in-kernel shell reads the PS/2 keyboard, and the automated runs are headless, so nothing typed into it has been exercised |
| **Preemptive timer** | Verified in QEMU only. Not tested on physical hardware - see [Scheduler](#scheduler) |

To actually exercise the in-kernel shell one needs either QEMU monitor `sendkey` injection or a boot-time
hook that feeds lines to `shell::dispatcher()`. Neither exists yet.

---

## Building

### System dependencies

```bash
# Arch
sudo pacman -S rustup xorriso mtools grub qemu-full e2fsprogs

# Debian / Ubuntu
sudo apt install xorriso mtools grub-pc-bin grub-efi-amd64-bin \
                 grub-common qemu-system-x86 e2fsprogs
```

| Tool | Needed for |
|---|---|
| `grub-mkrescue`, `xorriso`, `mtools` | ISO creation |
| `qemu-system-x86_64` | Running |
| `mke2fs` | Root image and firmware image creation |
| `debugfs` | Refreshing `/lib/firmware` and `/bin` on an existing `disk.img` |

### Rust toolchain

```bash
rustup toolchain install nightly
rustup component add rust-src llvm-tools-preview --toolchain nightly
rustup default nightly
```

### Build everything

```bash
cd builder
cargo run
```

The builder, in order:

1. builds `ld-miku` (dynamic loader) → `src/lib/ld_miku/ld-miku.bin`
2. builds the ten miku libraries → `src/lib/mikulibs/libs/*.so`
3. builds the userspace programs (`msh`, `hello`) for `x86_64-miku-app`
4. builds the kernel **in release mode**
5. creates `miku-os/miku-os.iso` with a firmware module
6. provisions `miku-os/disk.img` with `/lib/firmware` and `/bin`
7. optionally launches QEMU

### Building the kernel alone

```bash
export RUSTFLAGS="-C relocation-model=static -C link-arg=-Tlinker.ld -C link-arg=--no-dynamic-linker"
cargo build --release --target x86_64-unknown-none \
    -Z build-std=core,compiler_builtins,alloc \
    -Z build-std-features=compiler-builtins-mem
```

Output: `target/x86_64-unknown-none/release/miku-os-release` (~4.6 MiB; a debug build is ~28 MiB and has
much fatter stack frames).

### Run in QEMU

```bash
# minimal
qemu-system-x86_64 -boot d -cdrom miku-os/miku-os.iso -serial stdio -display none -m 2G

# with root disk, network, USB, 4 CPUs
qemu-system-x86_64 \
  -boot d -cdrom miku-os/miku-os.iso \
  -drive file=miku-os/disk.img,format=raw,if=none,id=disk0,cache=unsafe,aio=threads \
  -device ide-hd,drive=disk0,bus=ide.0,unit=1 \
  -serial stdio -display gtk -m 4G -smp 4 \
  -device qemu-xhci,id=xhci -device usb-kbd,bus=xhci.0

# extra controllers: AHCI, NVMe, virtio-blk appear as further block devices
qemu-system-x86_64 ... \
  -device ahci,id=ahci -drive file=sata.img,format=raw,if=none,id=s0 \
  -device ide-hd,drive=s0,bus=ahci.0 \
  -drive file=nvme.img,format=raw,if=none,id=n0 -device nvme,drive=n0,serial=deadbeef \
  -drive file=vb.img,format=raw,if=none,id=v0 -device virtio-blk-pci,drive=v0
```

Useful flags: `-no-reboot` (a triple fault ends the run instead of looping), `-display none` plus
`-serial file:boot.log` for headless capture.

### Write to a USB stick

```bash
sudo dd if=miku-os/miku-os.iso of=/dev/sdX bs=4M status=progress conv=fdatasync
```

### Common issues

| Symptom | Cause |
|---|---|
| `grub-mkrescue: command not found` | install `grub-pc-bin` / `grub` |
| ISO hangs at the GRUB menu | `grub.cfg` has `set timeout=-1`; it waits for a keypress by design |
| `Failed to get "write" lock` | another QEMU still holds the disk image |
| No firmware on the image | `mke2fs` missing - the firmware module is skipped |

---

## Testing

```bash
# full check: boot, ext4 flavour, ring-3 shell
ci/boot-smoke-test.sh --iso miku-os.iso --disk disk.img \
                      --expect-ext ext4 --expect-userspace-shell

# any CPU count
QEMU_SMP=16 ci/boot-smoke-test.sh --iso miku-os.iso --disk disk.img

# knobs
LOG=serial.log TIMEOUT=240 QEMU_MEM=2048M QEMU_SMP=4 ci/boot-smoke-test.sh ...
```

The script boots headless and requires these markers:

```
[boot] ok  Physical memory manager      [boot] ok  Interrupts
[boot] ok  APIC                         [timing] TSC ~
[boot] ok  LAPIC timer                  [boot] ok  SMP (AP bringup)
[boot] ok  Virtual file system          [smp] bringup complete: N/N cpus online
[boot] ok  Block device probe           [mikud] started 'shell'
[boot] ok  Scheduler
```

It fails on `panicked at`, `kernel stack overflow`, `DOUBLE FAULT`, `EXCEPTION`, `[boot] fail`,
`[timing] ERROR`.

`[timing] TSC ~` is the important one: it only appears after the LAPIC timer has delivered 100 real
interrupts, so a masked or misprogrammed timer cannot pass.

`.github/workflows/ci.yml` runs the build plus three boots (1, 4, 8 CPUs) on every push and PR, and
uploads the serial logs as artifacts.

---

## Boot sequence

```
[kern] MikuOS starting
  gdt → SSE → syscall MSRs → IDT → heap → scheduler reinit → framebuffer
  → memory map from GRUB → reserve kernel/trampoline

[boot] ok  Physical memory manager
[boot] ok  ACPI (RSDP/MADT)          ← CPU list, IO-APIC, interrupt overrides
[boot] ok  APIC                      ← LAPIC mapped UC, x2APIC forced to xAPIC
[boot] ok  IO-APIC
[boot] ok  LAPIC timer               ← calibrated against PIT channel 2
[boot] ok  Real-time clock           ← CMOS read, wall clock anchored
[boot] ok  IRQ routing               ← keyboard, ATA 14/15
[boot] ok  Virtual file system       ← devfs, procfs, /lib syslibs
[boot] ok  Shared library cache
[boot] ok  Block device probe        ← ATA/AHCI/NVMe/virtio
[boot] ok  Block device nodes (/dev)
[boot] ok  Network subsystem
[boot] ok  Firmware store            ← GRUB module or root disk, /bin grafted
[boot] ok  NVIDIA GPU probe
[boot] ok  Scheduler                 ← worker pool sized from ACPI CPU count
[boot] ok  Firmware SMI silence
[boot] ok  PS/2 keyboard
[boot] ok  Interrupts                ← sti
[boot] ok  Timer calibration         ← TSC frequency from 100 ticks
[boot] ok  SMP (AP bringup)
[boot] ok  mikuD init daemon
```

---

## Disk images

```bash
dd if=/dev/zero of=disk.img bs=1M count=4096
mke2fs -t ext4 -F disk.img            # 64bit and metadata_csum are fine
```

The driver mounts volumes with `64bit`, `extents`, `metadata_csum`, `flex_bg` and `dir_index` enabled and
reports them in the mount line. Volume size is limited by the filesystem, not by the driver - block group
tables live on the heap.

To stage files into an image from the host:

```bash
mkdir -p root/bin root/etc
cp src/lib/userspace/target/x86_64-miku-app/release/msh root/bin/
printf 'date\npwd\nls /bin\n' > root/etc/msh.rc
mke2fs -t ext4 -F -d root disk.img    # -d populates at format time
debugfs -w -R "ls -l /bin" disk.img   # inspect afterwards
```

### QEMU drive layout

| Slot | QEMU device | Block device |
|---|---|---|
| ide.0 unit 0 | CD-ROM (the ISO) | - |
| ide.0 unit 1 | `disk.img` | `blk1` |
| ide.1 unit 1 | `data.img` | `blk3` |
| AHCI / NVMe / virtio-blk | probed over PCI | `blk4`+ |
| GRUB firmware module | RAM | last registered |

---

## GPT partitioning

```
gpt                     show the partition table
gpt.init                write a fresh empty GPT
gpt.add <mb> <name>     append a partition
gpt.del <n>             delete partition n
partprobe               re-read the table, refresh /dev nodes
```

Example:

```
gpt.init
gpt.add 512 boot
gpt.add 3072 root
gpt.add 512 swap
partprobe
```

---

## Formatting

```
mkfs.ext2 <drive> [partition]
mkfs.ext3 <drive> [partition]
mkfs.ext4 <drive> [partition]
mkfs.dry  <drive>              layout preview, writes nothing
```

ext3 adds a journal; ext4 adds extents, 64-bit block numbers and metadata checksums.

---

## Swap

```
mkswap <drive> <partition>     create a swap area on a partition
mkswap.raw <drive>             use a whole device
swapon / swapoff / swapinfo
swapon.auto                    find and enable a swap partition
swaptest                       force eviction, for testing
```

Internals: clock-sweep eviction with aging and pinning, reverse map from frame to `(cr3, virt)`, swap PTE
encoding that preserves the original flags. Reclaim runs on the **kswapd** thread - the timer tick only
raises a flag, because eviction does disk I/O and takes locks that must never be entered from an ISR.

---

## Storage and block layer

```
VFS → block layer → buffer cache → driver → device
```

```
blkstat                  devices, partitions, I/O counters, cache hit rate
blkonline <dev>          bring a failed device back
blkdiscard <dev> ...     TRIM a range
blkzero <dev> ...        write zeroes
smart <dev>              NVMe health log / ATA SMART
fstrim <path>            discard free blocks of a mounted filesystem
fiemap <path>            extent map of a file
nvmestress               queue stress test
partprobe                re-read GPT
```

- **Buffer cache** - 512 chunks × 4 KiB, 8-way set associative, write-back; the **bdflush** service
  flushes dirty chunks in the background
- **Queues** - `&self` drivers with lockless dispatch; NVMe uses four per-CPU submission queues
- **Statistics** - per device and per partition, exposed via `blkstat` and `/proc/diskstats`
- **Drivers** - `ata` (PIO + bus-master DMA), `ahci`, `nvme`, `virtio_blk`, `ramdisk`

---

## Mounting filesystems

```
ext2mount [drive] [partition]    scan and mount (works for ext2/3/4)
mount ext<2|3|4> <path>          graft a mounted volume onto the VFS
umount <path>
fs.list                          mount slots
fs.select <n>                    switch the active slot
fs.umount [n]
```

Four ext mount slots exist at the driver level; the VFS has eight mount entries.

First boot, roughly:

```
gpt.init
gpt.add 3072 root
partprobe
mkfs.ext4 1 1
ext2mount 1 1
mount ext4 /mnt
```

---

## Shell command reference

> Registered in `kernel/shell/commands/mod.rs`. **Not functionally verified** - see
> [Verification status](#verification-status).

### Files and navigation
`ls` `cd` `pwd` `cat` `write` `touch` `mkdir` `rmdir` `rm` `mv` `cp` `tree` `du` `stat` `ln` `readlink`
`chmod` `chattr` `lsattr` `df` `dd` `echo` `clear` `history`

### ext, version-agnostic (recommended)
`extls` `extcat` `extwrite` `extappend` `extmkdir` `extrm` `extrmdir` `extcp` `extmv` `extln` `extlink`
`exttouch` `extstat` `extchmod` `extchown` `extdu` `exttree` `extinfo` `extfsck` `extsync` `extcache`
`extcacheflush`

### ext2 / ext3 / ext4 specific
`ext2*` (mount, ls, cat, write, mkdir, rm, cp, mv, stat, du, tree, fsck, info, cache…),
`ext3*` (journal, mkjournal, recover, clean, info…),
`ext4*` (extents, extinfo, checksums, fsck, sync, info…)

### Storage and partitions
`blkstat` `blkonline` `blkdiscard` `blkzero` `smart` `fstrim` `fiemap` `nvmestress` `gpt` `gpt.init`
`gpt.add` `gpt.del` `partprobe` `mkfs.ext2` `mkfs.ext3` `mkfs.ext4` `mkfs.dry` `scan`

### Swap
`mkswap` `mkswap.raw` `swapon` `swapon.auto` `swapon.raw` `swapoff` `swapinfo` `swaptest`

### Extended attributes
`getxattr` `setxattr` `listxattr`

### Processes
`ps` `top` `kill` `nice` `affinity` `exec`

### Services (mikuD)
`sv` with `start` `stop` `restart` `reload` `status` `list` `enable` `disable` `mask` `unmask` `isolate`
`target` `journal` `timer` `analyze` `rdeps` `running` `failed` `starting` `stopped` `force-stop` `remove`

### Network
`net` `ping` `dhcp` `ntp` `wget` `curl` `fetch` `traceroute` `socket`

### Dynamic linking
`ldd` `ldconfig` `load`

### GPU
`nvidia` and its subcommands

### System
`info` `heap` `memmap` `reboot` `poweroff` `help`

---

## Userspace shell (msh)

`/bin/msh` runs in ring 3 on the syscall ABI. mikuD prefers it when the root filesystem carries it and
falls back to the in-kernel shell otherwise; the choice is logged as
`[shell] using userspace shell /bin/msh`.

**Builtins:** `pwd` `cd` `ls` `cat` `stat` `mkdir` `rm` `write` `echo` `wc` `head` `grep` `uptime` `date`
`stty` `pid` `help` `exit`

**Redirection and pipes:**

```
echo hello > /f.txt
echo more >> /f.txt
cat /f.txt | wc
cat /f.txt | grep more
ls /bin | wc
```

Each pipeline stage runs in its own forked process; the shell restores its own stdio afterwards.

**Startup script** - `/etc/msh.rc` runs before the first prompt, one command per line, `#` for comments:

```
# /etc/msh.rc
date
stty
ls /bin
```

**Terminal control:**

```
stty            show icanon / echo / isig and the window size
stty raw        raw mode, no echo
stty cooked     back to canonical with echo
stty -echo      echo off only
```

---

## /proc and /dev

### /proc

`uptime` `meminfo` `diskstats` and further entries generated by `kernel/fs/procfs.rs`.

### /dev

Console, `null`, `zero`, `random`, plus a node per block device and partition (`blk1`, `blk1p1`, …)
created by `register_block_nodes()` after the block probe.

Raw device access works through the normal file path, so `dd` can read and write devices directly.

---

## Memory management

### Physical (PMM)

Bitmap allocator with word-parallel scanning, separate hints for single-frame and contiguous allocation,
CoW refcounts, and an emergency reserve pool used by the swap-in path.

### Virtual (VMM)

Four-level paging behind `AddressSpace`. User address spaces copy PML4 entries 256-511 from the kernel
tables, so kernel and HHDM mappings stay shared. Huge pages are split on demand when a 4 KiB mapping is
needed (MMIO, stack guard pages).

Layout:

| Range | Contents |
|---|---|
| `0xFFFFFFFF80000000` | Kernel image, one 1 GiB huge page |
| `0xFFFF800000000000` | HHDM direct map of all physical memory |
| user half | Program, heap, mmap, user stack |

### Heap

128 MiB, static in `.bss`, `linked_list_allocator` behind one global lock.

### Kernel stacks

| Stack | Size | Guard |
|---|---|---|
| BSP boot stack | 1 MiB | poisoned canary page below it |
| Thread stack | 512 KiB | unmapped guard page |
| AP stack | 64 KiB | unmapped guard page |

Overflow faults on the guard page and the handler names the owning pid:

```
[stack] kernel stack overflow: pid=11 'kswapd' hit its guard page at 0xffff80000942cfe0
```

### mmap

Anonymous and file-backed mappings, demand paging, copy-on-write across `fork`, `mprotect`, `msync`.

---

## Scheduler

| Parameter | Value |
|---|---|
| Algorithm | CFS-style vruntime with priority weights |
| Preemption | Timer-driven (naked stub), plus cooperative `yield_now()` |
| Max processes | 4096 |
| Thread stack | 512 KiB, guard page |
| Timer | LAPIC timer at 250 Hz (PIT is used only to calibrate it) |
| CPU window | 250 ticks |
| CPUs | up to 64 (`MAX_CPUS`) |
| Run queues | per CPU, min-vruntime ordered, work stealing |
| Worker pool | ACPI CPU count clamped to 4-32 |

### How preemption works

`extern "x86-interrupt"` cannot switch tasks: the compiler owns the prologue, so the interrupted `rsp`
cannot be replaced. The timer therefore uses a naked stub that builds the exact frame
`schedule_from_isr` expects - 15 GPRs in push order, rax last, on top of the CPU's iret frame - passes
the stack pointer to it and resumes on whatever stack it returns. Switching tasks *is* returning a
different `rsp`.

`swapgs` is conditional on the saved CS: a tick taken in ring 3 swaps on entry and again on exit, one
taken in the kernel does neither.

> **Hardware caveat.** An earlier naked timer entry worked under QEMU but wedged real hardware on the
> first hardware-delivered vector 0x20. The current version handles `swapgs` conditionally, which is the
> most likely thing the old one got wrong, but it has only been verified in QEMU. If a physical machine
> hangs right after `[boot] ok Interrupts`, set `PREEMPTIVE_TIMER = false` in
> `kernel/arch/x86_64/interrupts.rs` - the system falls back to the compiler-generated handler and
> cooperative scheduling.

### AP idle

An AP that only halts can never take work, because `hlt` does not enter the scheduler. The idle loop is:

```rust
loop {
    enable_and_hlt();      // wait for an interrupt
    sched::yield_now();    // take whatever arrived in this CPU's queue
}
```

Without the yield, every CPU but the BSP was decorative: the system reported `4/4 cpus online` while all
work ran on CPU 0.

### Process states

`Ready` · `Running` · `Sleeping` · `Blocked` · `Dead`

### API

```rust
sched::spawn(entry);
sched::spawn_named(entry, "name", priority);
sched::yield_now();
sched::sleep(ticks);
sched::kill(pid);
sched::current_pid() -> u64;
sched::current_cwd() -> u64;
sched::set_affinity(pid, mask);
```

---

## Kernel locking

Picking the wrong primitive here has cost real debugging time, so:

| Primitive | Use when | Notes |
|---|---|---|
| `spin::Mutex` | Only threads touch it, critical section is short | Cheapest |
| `kcore::irq_lock::IrqMutex` | **An interrupt handler can touch it** | Disables interrupts for the section. Used by `PMM`, `SWAP_MAP`, `EMERGENCY_POOL`, `REFCOUNTS`, `MSI_HANDLERS` |
| `kcore::sched_lock::SchedMutex` | Held across I/O or anything slow | Spins briefly, then yields. Used by the VFS lock. Never take it from an ISR |

A plain spin lock shared with an ISR deadlocks the CPU against itself: the handler spins on a lock only
the interrupted code can release.

The per-CPU run queue disables interrupts inside `with()`/`try_with()` itself, so callers cannot get it
wrong.

---

## Time and the clock

| Source | Role |
|---|---|
| CMOS/MC146818 RTC | Read once at boot, before any filesystem write |
| NTP | Re-anchors the clock when the network comes up |
| LAPIC timer | 250 Hz tick, drives elapsed time |
| TSC | Calibrated from 100 ticks, used by `udelay` |

The wall clock is stored as an epoch anchor plus the tick it was taken at, so reading it adds the elapsed
ticks. Any source can re-anchor it.

```
[clock] RTC 2026-07-25 16:57:32 UTC (unix 1784998652)
```

From userspace:

```
clock_gettime(CLOCK_REALTIME, &ts)    // seconds since the epoch
clock_gettime(CLOCK_MONOTONIC, &ts)   // seconds since boot, immune to NTP jumps
```

Resolution is one timer tick (4 ms at 250 Hz); `tv_nsec` comes from the tick remainder.

---

## Terminal and ioctl

The line discipline lives in `kernel/io/input/user_stdin.rs`.

| Mode | Behaviour |
|---|---|
| Canonical (`icanon`) | Input is delivered a line at a time, with editing |
| Raw | Every byte goes straight through |
| `echo` | Whether input is echoed |
| `isig` | Whether control characters become signals |

| Key | Effect |
|---|---|
| Ctrl-C | SIGINT to the foreground process |
| Ctrl-\ | SIGQUIT |
| Ctrl-D | EOF on an empty line, otherwise flushes the line |
| Ctrl-U | Kill the line |
| Backspace | Erase with echo |

`ioctl` requests (`fd` 0/1/2 only): `TCGETS` (0x5401), `TCSETS` (0x5402), `TIOCGWINSZ` (0x5413).

The termios struct is MikuOS-specific - three flag bytes plus padding, not POSIX's `c_iflag`/`c_oflag`/
`c_cflag`/`c_lflag` and `c_cc[]`.

---

## Syscall interface

`SYSCALL` / `SYSRET` via MSRs, naked asm bridge, `swapgs` to reach the per-CPU kernel stack.

**Convention:** `rax` = number, arguments in `rdi`, `rsi`, `rdx`, `r10`; result in `rax`. Errors are
returned as small negative values (two's complement).

Buffers are capped at 1 MiB per call. Every user pointer is validated: canonical user half, every page
`PRESENT | USER` (and `WRITABLE` where needed), lazy VMA pages faulted in first, paths copied into kernel
memory before use.

| Nr | Name | Arguments | Description |
|---|---|---|---|
| 0 | `exit` | code | Terminate; descriptors released immediately |
| 1 | `write` | fd, buf, len | Console for fd 1/2 unless redirected; socket or file otherwise |
| 2 | `read` | fd, buf, len | Terminal for fd 0 unless redirected; socket or file otherwise |
| 3 | `mmap` | addr, len, prot, flags | Anonymous mapping |
| 4 | `munmap` | addr, len | Unmap |
| 5 | `mprotect` | addr, len, prot | Change protection |
| 6 | `brk` | addr | Set program break |
| 7 | `getpid` | | Current pid |
| 8 | `getcwd` | buf, size | Real path, built by walking the VFS |
| 9 | `set_tls` | addr | Set FS base |
| 10 | `get_tls` | | Read FS base |
| 11 | `open` | path, len, flags, mode | Open, returns fd |
| 12 | `close` | fd | Close; on fd 0/1/2 drops a redirection and restores the terminal |
| 13 | `seek` | fd, offset, whence | Seek |
| 14 | `fsize` | fd | File size |
| 15 | `map_lib` | name, len | Map a shared library |
| 16 | `sleep` | ticks | Sleep (~4 ms per tick) |
| 17 | `uptime` | | Ticks since boot |
| 18 | `stat` | path, len, buf | Metadata by path |
| 19 | `fstat` | fd, buf | Metadata by fd |
| 20 | `mkdir` | path, len, mode | Create directory |
| 21 | `rmdir` | path, len | Remove empty directory |
| 22 | `unlink` | path, len | Remove file |
| 23 | `readdir` | path, entries, max | Directory entries |
| 24 | `rename` | old, oldlen, new, newlen | Rename |
| 25 | `link` | old, oldlen, new, newlen | Hard link |
| 26 | `chmod` | path, len, mode | Permissions |
| 27 | `chown` | path, len, uid, gid | Ownership |
| 28 | `dup` | fd | Duplicate |
| 29 | `dup2` | oldfd, newfd | Duplicate onto a specific fd |
| 30 | `truncate` | fd, len | Truncate |
| 31 | `write_file` | path, buf, len | Write a whole file |
| 32 | `symlink` | target, tlen, link, llen | Symbolic link |
| 33 | `readlink` | path, len, buf, buflen | Read link target |
| 34 | `pipe` | fds[2] | Create a pipe |
| 35 | `chdir` | path, len | Change directory |
| 36 | `statfs` | path, len, buf | Filesystem statistics |
| 37 | `fallocate` | fd, off, len | Preallocate |
| 38 | `getxattr` | path, name, buf, len | Read xattr |
| 39 | `setxattr` | path, name, val, len | Write xattr |
| 40 | `utimensat` | fd, path, times | Set timestamps |
| 41 | `fsync` | fd | Flush to disk |
| 42 | `punch_hole` | fd, off, len | Punch a hole |
| 43 | `fork` | | Fork (CoW) |
| 44 | `wait4` | pid, status, options | Wait for a child |
| 45 | `kill` | pid, sig | Send a signal |
| 46 | `exec` | path, len, argv, envp | Replace the image |
| 47 | `umask` | mask | Set umask |
| 48-51 | `getuid` `getgid` `geteuid` `getegid` | | Credentials |
| 52-55 | `setuid` `setgid` `seteuid` `setegid` | id | Set credentials |
| 56 | `socket` | domain, type, proto | Create a socket |
| 57 | `connect` | fd, addr, port | Connect |
| 58 | `send` | fd, buf, len, flags | Send |
| 59 | `recv` | fd, buf, len, flags | Receive |
| 60 | `mmap_file` | args | File-backed mapping |
| 61 | `msync` | addr, len | Flush a mapping |
| 62 | `bind` | fd, addr, port | Bind |
| 63 | `listen` | fd, backlog | Listen |
| 64 | `accept` | fd, addr, port | Accept |
| 65 | `sendto` | fd, buf, len, dest | Send to |
| 66 | `recvfrom` | fd, buf, len, src | Receive from |
| 67 | `execve` | args | exec with argv/envp struct |
| 68 | `sigentry` | addr | Register the signal dispatch entry |
| 69 | `sigreturn` | frame | Return from a signal handler |
| 70 | `clock_gettime` | clock_id, timespec | 0 = REALTIME, 1 = MONOTONIC |
| 71 | `ioctl` | fd, request, argp | `TCGETS`, `TCSETS`, `TIOCGWINSZ` |

**Not implemented:** `poll`, `select`, `epoll`, `clone`, `futex`, `fcntl`, `setsid`, `getpgid`.

---

## ELF loader and dynamic linking

**Loader:** ELF64 parsing, `PT_LOAD` mapping with correct protections, BSS zeroing, entry and stack setup,
argv/envp/auxv, load bias for PIE.

**ld-miku:** relocation processing (`RELA`, `JMPREL`, `GLOB_DAT`, `JUMP_SLOT`, `RELATIVE`), symbol
resolution across libraries, `DT_NEEDED` walking, TLS.

**Shared libraries** - ten, preloaded into `/lib` and served from kernel image memory without touching the
page cache:

`core_miku` `sys_miku` `text_miku` `ds_miku` `algo_miku` `codec_miku` `fs_miku` `net_miku` `parse_miku`
`libc_miku`

Read-only segments are shared between processes; only writable segments are private.

```
ldd <binary>       show dependencies
ldconfig           rebuild the library cache
load <lib>         map a library manually
```

---

## Userspace SDK

### Program template

```rust
#![no_std]
#![no_main]

#[path = "miku.rs"]
mod miku;
use miku::*;

#[no_mangle]
pub extern "C" fn _start_main() -> ! {
    println("hello from ring 3");
    exit(0);
}

#[panic_handler]
fn panic(_: &core::panic::PanicInfo) -> ! {
    eprintln("panic");
    exit(1);
}
```

`src/lib/userspace/src/miku.rs` holds the bindings and the safe wrappers; `_start` is provided by a
`global_asm!` block that passes argc/argv/envp.

### Building

```bash
cd src/lib/userspace
cargo +nightly build --release --target x86_64-miku-app.json \
    -Z json-target-spec -Z build-std=core \
    -Z build-std-features=compiler-builtins-mem --bin msh
```

Add new programs as `[[bin]]` entries in `src/lib/userspace/Cargo.toml`, and to `USERSPACE_BINS` in
`builder/src/main.rs` so they are staged into `/bin`.

### Existing programs

`msh` (shell), `hello`, `test_full`, `mmaptest`, `envtest`, `sigtest`, `spin`.

### Calling a syscall the libraries do not wrap yet

```rust
#[inline(always)]
unsafe fn syscall2(nr: u64, a1: u64, a2: u64) -> u64 {
    let ret: u64;
    core::arch::asm!("syscall",
        inlateout("rax") nr => ret,
        in("rdi") a1, in("rsi") a2,
        lateout("rcx") _, lateout("r11") _,
        options(nostack));
    ret
}
```

---

## Network stack

| Layer | Support |
|---|---|
| Drivers | Intel e1000 (82540EM/82545EM/82574L/82579LM/I217), RTL8139/8168/8169, virtio-net |
| Link | Ethernet, ARP with cache |
| Network | IPv4, ICMP |
| Transport | UDP, TCP with a full state machine, retransmission, listeners |
| Application | DHCP, DNS, HTTP/1.1, HTTP/2, NTP |
| Security | TLS 1.2/1.3 client: RSA, ECDHE, AES-GCM, bignum - **runs in ring 0** |

```
net                    interface state, MAC, IP
dhcp                   request a lease
ping <host>
traceroute <host>
ntp                    sync the clock
wget / curl / fetch <url>
socket                 socket table
```

`netd` runs DHCP at boot automatically.

---

## mikuD init daemon

PID 1.

| Concept | Values |
|---|---|
| Targets | `SysInit`, `MultiUser`, `Graphical`, `Rescue` |
| Restart policies | `Always`, `Never`, `OnFailure`, `OnSuccess`, `OnAbnormal` |
| Entry | A kernel `fn()` or an ELF path on disk (`exec_start_path`) |
| Features | Dependencies, ordering, watchdogs, restart delays, masking, journal, timer units, socket activation, `.service` unit files |

Registered at boot: `kbd`, `shell`, `netd`, `usbd`, `bdflush`, `kswapd`.

```
sv list | status <svc> | start <svc> | stop <svc> | restart <svc>
sv enable <svc> | disable <svc> | mask <svc> | unmask <svc>
sv journal | timer | analyze | rdeps <svc>
sv isolate <target>
```

---

## NVIDIA GPU

Bring-up in progress. This is not a display driver.

| Family | Target | State |
|---|---|---|
| TU116 / TU117 (Turing) | GTX 1650 / 1660 | Falcon bring-up, FWSEC, ACR, SEC2, GSP-RM boot args, message queues |
| GB206 (Blackwell) | RTX 5060 / 5060 Ti | FSP, FMC, GSP bootloader path |

Firmware is staged into `/lib/firmware`, packed into an ext2 image and handed to the kernel as a GRUB
module, so one ISO carries kernel and firmware together. Card folders live in
`kernel/drivers/gpu/nvidia/firmware/<card>/` and are mapped to Linux-style paths by `NVIDIA_FW_CARDS` in
the builder.

See [docs/Nvidia_tu116.md](docs/Nvidia_tu116.md) and [docs/Nvidia_gb206.md](docs/Nvidia_gb206.md).

---

## Serial output tags

All console output is mirrored to the serial port, so userspace `stdout` appears here too.

| Tag | Module |
|---|---|
| `[kern]` `[boot]` | Boot and init steps |
| `[gdt]` `[int]` `[apic]` `[acpi]` `[smp]` | CPU, interrupts, ACPI, AP bringup |
| `[heap]` `[pmm]` `[mmap]` `[swap]` `[swap_map]` `[kswapd]` | Memory |
| `[stack]` | Stack guard violation |
| `[clock]` `[rtc]` `[timing]` | Time, RTC, calibration |
| `[sched]` `[fork]` `[exec]` | Scheduler and processes |
| `[syscall]` `[vfs]` `[vfs_read]` `[mount]` | Syscalls and VFS |
| `[miku_extfs]` `[ext3]` `[mkfs]` `[gpt]` | Filesystems |
| `[block]` `[ata]` `[ahci]` `[nvme]` `[bdflush]` `[cache]` `[bcache]` | Storage |
| `[net]` `[e1000]` `[rtl8168]` `[dhcp]` `[netd]` | Network |
| `[ps2]` `[usb]` `[usb-handoff]` | Input |
| `[elf]` `[solib]` `[dynlink]` `[ld-miku]` | Loading and linking |
| `[mikud]` `[shell]` | Init and shell |
| `[firmware]` `[fwload]` `[fwsec]` | Firmware |
| `[nvidia]` `[gtx1650]` `[gb206]` `[gsp]` `[gsprm]` `[sec2]` `[nvdec]` | GPU |
| `[random]` `[debug]` | RNG, diagnostics |

---

## Known gaps

| Area | State |
|---|---|
| Userspace threads | No `clone`, no `futex`. A user process is single-threaded |
| `poll` / `select` | Absent - a program cannot wait on several descriptors |
| Sessions and job control | No process groups, no pty, no `/dev/tty` |
| TLS placement | Runs in ring 0 |
| In-kernel shell | Most commands still call kernel internals directly; no syscall equivalents |
| Unit tests | None. Only the boot smoke-test |
| Preemption on hardware | Verified in QEMU only |

---

<div align="center">

*MikuOS - built with love in Rust*

</div>