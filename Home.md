<div align="center">

<img src="docs/miku.png" width="220" alt="Miku Logo">

# MikuOS Wiki

**The reference documentation for MikuOS: how each part works and how to use it.**

</div>

---

This file is the index. The pages themselves live in [`docs/wiki/`](docs/wiki/), and next to them in [`docs/`](docs/) are the system call reference, the privilege model and the NVIDIA driver documents.

| Document | What it is for |
|---|---|
| [README.md](README.md) | A short overview of the whole system, with screenshots and the feature list. |
| **This wiki** | The detailed reference. A page describes a subsystem fully enough that you should not need to open the code to use it or to understand how it is put together. |
| [dev/](dev/README.md) | Working notes: design decisions, measurements, investigations, history. The wiki pages link to them for the "why"; they are not kept current line by line. |

Every page was written from the code, so the code is the authority if a page and the code ever disagree. Where a page knows a feature's verification status, it uses one of three terms:
- **QEMU-verified**: checked by a boot in QEMU.
- **verified on the card**: checked on the real machine with the RTX 5060 Ti.
- **written, never run**: the code exists but has not been exercised.

## Contents

- [Where to start](#where-to-start)
- [Build, boot and test](#build-boot-and-test)
- [Using the system](#using-the-system)
- [The desktop and graphics](#the-desktop-and-graphics)
- [The kernel](#the-kernel)
- [Writing programs](#writing-programs)
- [Security](#security)
- [Debugging a problem](#debugging-a-problem)

## Where to start

| If you want to... | Read |
|---|---|
| build the ISO and boot it in QEMU | [Building and running](docs/wiki/building.md), then [Boot](docs/wiki/boot.md) |
| know what a kernel command-line flag does | [Boot: the menu and the flags](docs/wiki/boot.md) |
| use the machine: commands, the shell, accounts | [Commands](docs/wiki/commands.md), [msh](docs/wiki/msh.md), [The system](docs/wiki/system.md) |
| write a program for MikuOS | [Writing programs](docs/wiki/sdk.md), then [the ABI](docs/MikuOS_ABI.md) |
| change the kernel | [Memory](docs/wiki/memory.md), [Scheduler](docs/wiki/scheduler.md), [Processes](docs/wiki/processes.md), [VFS](docs/wiki/vfs.md) |
| work on the desktop | [Mayland](docs/wiki/mayland.md), [aosh](docs/wiki/aosh.md) |
| work on the GPU driver | [NVIDIA GB206](docs/Nvidia_gb206.md) |
| find out why something hangs, crashes or is slow | [Diagnostics](docs/wiki/diagnostics.md) |

## Build, boot and test

| Page | Covers |
|---|---|
| [Building and running](docs/wiki/building.md) | The `builder/` program, which compiles the loader, the vDSO, the libraries, every ring-3 program and the kernel, packs `/bin` and `/etc` into packages, builds the boot image and makes the ISO. Also: what the build host needs, the repository layout, and running in QEMU and on real hardware. |
| [Boot](docs/wiki/boot.md) | A boot from GRUB to the desktop: the multiboot2 hand-off, the early console, every `boot_step` in order, how `/bin` and `/etc` are mounted, the services, the greeter and the session. It also lists every GRUB menu entry and **every kernel command-line flag**. |
| [Testing](docs/wiki/testing.md) | Three levels: host crates with `cargo test`, in-kernel selftest suites (`run=` on the GRUB line, results to serial), and booting and using the machine. Also `stdbench`, the QEMU harness, the storm stress test, and what to run after changing what. |

## Using the system

| Page | Covers |
|---|---|
| [Commands](docs/wiki/commands.md) | Every command: the programs in `/bin`, the builtins of `msh`, and the in-kernel console. For each: where it runs, every flag, what it does, and whether it needs privilege. |
| [msh, the shell](docs/wiki/msh.md) | The whole language: quoting, pipelines, redirections, `;` `&&` `\|\|`, jobs. Also the builtins, how commands are found (`/bin`, then `kcmd`), the line editor and its keys, and where msh differs from POSIX `sh`. |
| [The system](docs/wiki/system.md) | mikuD (init and the service supervisor), accounts and their files, console and graphical login, privilege through `mikudod` and `/etc/mikudo.conf`, the package manager `mikupkg`, the installer, and every file under `/etc`. |
| [Input and terminals](docs/wiki/input-and-terminals.md) | From a key or mouse event to a program: PS/2 and USB HID, keyboard layouts and key repeat, the kernel console, pseudo-terminals, the line discipline, terminal ioctls and job control. |
| [Storage](docs/wiki/storage.md) | NVMe, AHCI, ATA, virtio-blk and the ramdisk; the block layer and its cache; GPT, `mkfs`, `fsck`, swap devices and mounting. |
| [Networking](docs/wiki/network.md) | The IPv4 stack, the NIC drivers, ARP, routing, sockets and TCP; DNS, TLS, X.509, HTTP and NTP in ring 3; and what is not implemented. |

## The desktop and graphics

| Page | Covers |
|---|---|
| [Mayland](docs/wiki/mayland.md) | The display system. It uses Wayland's model and wire format, with the server inside the kernel. The page covers the protocol, rendering, `maywm` and the `may.conf` language in full, `mayterm`, `maygreet` and `maysession`, displays and modes, the `mayland` command, and writing a client with libmay. |
| [aosh](docs/wiki/aosh.md) | The desktop shell. It runs QML through QuickJS, draws as Qt Quick does, and paints on the GPU. The page covers the engine, the supported types, the config in `~/.config/aosh`, `aosh ipc`, and running it on the build host. |
| [NVIDIA GB206 (RTX 5060 Ti)](docs/Nvidia_gb206.md) | The Blackwell driver. It covers the FSP/FMC boot of GSP-RM 615, RPC, the RM object tree, GPU memory, channels, compute and the display (KMS), plus clocks, unload/load, every `nvidia` command, every GPU boot flag and the verification status. |
| [NVIDIA TU116 (Turing)](docs/Nvidia_tu116.md) | The Turing driver, and what it does today. |

## The kernel

| Page | Covers |
|---|---|
| [Memory management](docs/wiki/memory.md) | The frame allocator and copy-on-write counts, page tables and the address-space layout, the slab heap with per-CPU magazines, vmap and kernel stacks, device memory, `mmap`, page faults, TLB shootdown, swap and reclaim, the CPU protections (WP/SMEP/SMAP), and THP status. |
| [Scheduler, SMP, locks and time](docs/wiki/scheduler.md) | The per-CPU vruntime run queues, placement and stealing, CAS task states, preemption rules, wait queues, the lock types and lock order, timers and the clock. |
| [Processes, threads and signals](docs/wiki/processes.md) | Tasks and pids; `fork`, `exec`, `exit` and `wait4`; the ELF loader and the initial stack; futexes, signals and CPU faults as signals; the vDSO, the FPU state and credentials. |
| [The VFS](docs/wiki/vfs.md) | Vnodes, names and the dentry cache, eviction, the page cache for disk files and its write-back, descriptor tables, pipes, inotify, record locks, and the VFS locking. |
| [Filesystems](docs/wiki/filesystems.md) | ext2/3/4 (read-write, with a JBD2 journal), btrfs, tmpfs, memfs, devfs and procfs: what each supports and where its limits are. |

## Writing programs

| Page | Covers |
|---|---|
| [Writing programs](docs/wiki/sdk.md) | The developer's guide to ring 3, with a working example of each kind of program: no_std Rust on libmiku, Rust `std`, and C on `libc_miku`. It also covers dynamic linking with `ld-miku`, how a program gets into `/bin`, the ported C libraries, how Zed was brought up, and debugging. |
| [MikuOS ABI](docs/MikuOS_ABI.md) | The system call reference. It covers how a program enters the kernel, every system call number with its arguments, results and errors, the structures and constants that cross the boundary, the initial stack, the auxiliary vector and the vDSO. |

## Security

| Page | Covers |
|---|---|
| [The MikuOS permission model](docs/MikuOS_Security.md) | Why there is no setuid bit. It covers the invariant, sessions, credentials and capabilities, the `mikudo` broker and `/etc/mikudo.conf`, passwords and accounts, and how to check and use it. |

## Debugging a problem

[Diagnostics](docs/wiki/diagnostics.md) is the page for this. It covers:
- the kernel log (`dmesg`, `klog` levels) and the serial mirror;
- `pstore`, which survives a warm reboot;
- crash reports and core files;
- every file under `/proc` and every node under `/dev`;
- `/proc/lockstat`;
- the debugging boot flags;
- recipes for a hang, a panic, a slow call and a leak.

The escape-hatch boot flags (`noauth`, `nosmap`, `nointr`, `writethrough` and the rest) are listed in [Boot](docs/wiki/boot.md).