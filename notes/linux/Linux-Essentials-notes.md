# Linux Essentials Notes

These notes summarize concepts from the [Linux Essentials course](../../courses/Linux%20Essentials:%20Hands-On%20Course%20with%20Labs.md). They are a work in progress.

## Basic Linux commands

### Directories and files

| Command | Purpose |
| --- | --- |
| `mkdir directory-name` | Creates a directory. |
| `mkdir -p parent/child` | Creates a directory and any missing parent directories. |
| `cd ..` | Moves to the parent directory. |
| `touch file-name` | Creates an empty file if needed, or updates an existing file's modification time. |
| `ls` | Lists directory contents. |
| `ls -l` | Lists directory contents in a detailed format. |
| `ls -a` | Includes hidden entries in the listing. |

Bash brace expansion can create several directories in one command:

```bash
mkdir -p africa/{hello,goodbye}
```

### Reading and writing files

`cat` prints file contents and can also write terminal input to a file:

```bash
cat filename
cat > filename
```

After running `cat > filename`, enter the text and press `Ctrl+D` to finish input. This replaces the file's contents; use it carefully when the file already contains data.

### Pagers

Use `more` or `less` to navigate long output. In `less`, common keys include:

| Key | Action |
| --- | --- |
| `Space` | Scroll down one page. |
| `Enter` | Scroll down one line. |
| `Up Arrow` / `Down Arrow` | Scroll up or down one line. |
| `b` | Scroll backward one page. |
| `/text` | Search forward for `text`. |
| `q` | Exit the pager. |

## Linux operating system concepts

### The kernel

The kernel is the core of an operating system. It manages system resources and provides interfaces through which programs can use hardware and other system services.

Its responsibilities include:

- Managing memory and processes
- Coordinating access to devices through device drivers
- Providing system calls for programs
- Enforcing isolation and access controls

Linux is commonly described as a monolithic kernel: core operating-system services run in kernel space. It also supports loadable kernel modules, which can add capabilities such as device drivers without rebuilding the entire kernel.

Kernel release numbers commonly use a `major.minor.patch` form, sometimes followed by additional release or distribution-specific text. The exact format and meaning of suffixes depend on the release.

### Kernel space, user space, and system calls

The kernel runs in a privileged execution context, while ordinary applications run in user space with restricted access to hardware and kernel memory. Applications request operating-system services through system calls, such as opening or closing a file.

Examples of related interfaces include `open()`, `close()`, and `getdents()` (used by libraries to read directory entries). Functions such as `strlen()` are library functions, not system calls.

### Working with hardware

Device drivers handle communication between the kernel and hardware. When hardware is added or changes state, the kernel can emit a `uevent`; the `udev` system processes device events and manages device nodes under `/dev`. Device detection does not necessarily mean a filesystem is mounted automatically.

Useful inspection tools include:

| Command | Purpose |
| --- | --- |
| `dmesg` | Displays kernel ring-buffer messages, including many device-related messages. |
| `udevadm info` | Displays information about devices known to `udev`. |
| `lspci` | Lists PCI devices. |
| `lsblk` | Lists block devices and their partitions. |
| `lscpu` | Displays CPU architecture and topology information. |
| `lsmem` | Lists the system's memory ranges. |
| `lshw` | Displays detailed hardware information; elevated privileges may be needed for complete results. |

PCI stands for Peripheral Component Interconnect.

In `lsblk` output, a disk may have partitions listed beneath it. Names such as `/dev/sda` are common but are not guaranteed: device naming depends on the device and system configuration. Linux device nodes also have major and minor numbers. The major number identifies the associated driver or device class, while the minor number distinguishes devices handled under that major number. Their assignments depend on the device subsystem; old fixed-number examples may not apply to a current system.

`lscpu` can report the architecture, CPU model, sockets, cores per socket, and threads per core. The product of sockets, cores per socket, and threads per core gives the logical CPU count reported for that topology.

A 32-bit address space can represent up to 2^32 distinct addresses, or 4 GiB of address space; this does not by itself determine how much physical memory a system can use. A 64-bit architecture has a much larger theoretical address space, but actual usable memory depends on processor, operating-system, and hardware limits. Operating-system and application compatibility also depends on the specific architecture and its supported modes.
