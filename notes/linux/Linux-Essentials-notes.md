# Linux Essentials Notes

## Basic Linux Commands

### Directory and file operations

| Command | Purpose |
| --- | --- |
| `mkdir directory-name` | Creates a directory. |
| `mkdir -p parent/child` | Creates a directory and any missing parent directories. |
| `cd ..` | Moves up one directory. |
| `touch file-name` | Creates a new empty file or updates an existing file's timestamp. |
| `ls` | Lists directory contents. |
| `ls -l` | Lists contents with additional details. |
| `ls -a` | Includes hidden files in the listing. |

Create multiple directories with brace expansion:

```bash
mkdir -p africa{hello,goodbye}
```

### Reading and writing files

The `cat` command concatenates and prints file contents. It can also write text entered in the terminal to a file:

```bash
cat filename
cat > filename
```

After starting `cat > filename`, type the file content and press `Ctrl+D` to save and exit.

### Pagers

Use `more` or `less` to navigate through long text output.

| Key | Action |
| --- | --- |
| `Space` | Scroll down one page. |
| `Enter` | Scroll down one line. |
| `Up Arrow` | Scroll up one line. |
| `Down Arrow` | Scroll down one line. |
| `b` | Scroll backward (`more`). |
| `/` | Search forward for text. |
| `q` | Exit the pager. |

## Linux Operating System Core Concepts

### The Linux kernel

The kernel is the major component of an operating system. It communicates between hardware and software.

A useful analogy is a librarian who keeps track of borrowed books and ensures that resources are returned and available for the next student or application process.

The kernel is responsible for four major areas:

- Memory management
- Process management
- Device drivers
- System calls and security

The Linux kernel is monolithic because it carries out many operating system operations itself. It is also modular, so it can extend its capabilities through kernel modules.

#### Kernel version naming

Kernel version names are arranged as:

```text
kernel version . major . minor . patch release . distribution
```

### Kernel space and user space

Memory is separated within the linux kernel, it is divided between kernel and user space. Kernel space is the memory where the kernel executes process. In kernel space, there is unrestricted hardware access, thus it only has kernel code, kernel extensions and device drivers. Every other process resides in user space, for example applications and programs written in any programming language. This is also referred to as the user land. All user programs function byu manipulating data, it is stored in memory and on disk, it access this data by making system calls to the kernel. For example, opening a file such as slash. 

Other system calls are:

- open()
- close()
- readdir()
- strlen()
- closedir()

### Working with hardware

Device drivers detect events and act. For example a usb would trigger a uevent, which would then activate udex in user land, and mount the disk at /dev/sda(num).

- dmesg -> Shows messages from the kernel
- udevadm is a management tool for udex, the info command querries devices attached to the system, can determine the details of a newly attached device
- The lspci, lists PCI, it displays info about all PCI devices connected to the system

PCI stands for peripheral component interconnect

- lsblk lists info about block devices, sda is the original disk, the numbers 1 to whatever are the partitions, the major number on the left, identifies the type of device driver with the device, the right number which is minor is used to differentiate between devices which share the same major number.

- 1 -> RAM

- 3 -> Hard Disk or CD ROM

- 6 -> Parallel Printers

- 8 -> SCSI

To display information about the CPU architecture, use lscpu, this show the number of core, threads and model ectect. 32 bit CPU can address and store 2 to the power of 32 values in its registers, which is 4GB of memory max. In comparison a 64 bit can address and store 2 to the power of 64, which allows up to 18 exabytes of memory. For example, a 32bit machine can only run a 32 bit os, not a 64 bit, but the other way around is still possible. The same is for software running on the machines.

The command outputs:

- Architecture
- Socket(s)
- Core(s) per socket
- Thread(s) per core
- The total numbers of CPUs is sockets x cores x threads
- Vendor and model

THe lsme command output information about the memory

lshw is a tool to extract detailed information on the entire hardware configuration of the machine.
It must be run as the root user to work correctly, the sudo command is used.


### Linux boot sequence

## Kernel Space and User Space

## Working with Hardware

## Linux Boot Sequence

