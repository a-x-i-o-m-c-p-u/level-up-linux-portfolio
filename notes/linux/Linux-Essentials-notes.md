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

### Working with hardware

### Linux boot sequence

## Kernel Space and User Space

## Working with Hardware

## Linux Boot Sequence

