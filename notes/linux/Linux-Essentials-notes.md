# Basic Linux Commands;

mkdir = create new directory, specify -p for multiple, and use this format for creating multiple directories embedded inside one, mkdir -p africa{hello,goodbye} 

cat = concatenate, prints the contents of a text file on the screen, we can add data to a file using cat, using cat > followed by the filename, next the prompt will wait for user input, Ctrl d to exit

cd .. changes up directory 


touch = Command used to create new files, e.g. touch country.txt to create the country.txt file

ls = list, with -l does long list, with extra detail, -a shows hidden files, 

### Pagers:

more = space - scrolls down the display, enter= scrolls one line at a time, b = scrolls the display backwards / = search text

less = up arrow - scrolls the display one line, down arrow - scrolls down the display one line, / = search

q = exit


# Linux Operating System Core Concepts

## The linux Kernal

The major component of an operating system, it communicates between hardware and software. Can be thought of as a librarian in the library, keep track of all the books borrowed, and makes sure that all the resources are returned, so that they are available for the next student(application processes). The kernal is responsible for 4 major things:

- Memory Management
- Process Management
- Device Drivers
- System Calls and Security

The linux kernal is monolithic, it carries several operations by itself, and is modular, so can expand it's capability through additional kernal modules.

Naming works with first number is kernel version, next is major, then minor, then patch release, then distro.

## Kernel Space and User Space

## Working with Hardware

## Linux Boot Sequence

