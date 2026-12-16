# Linux Fundamentals: My Journey with the Linux Command Line

## Introduction

As part of my journey towards becoming a DevOps Engineer, I've been building my understanding of Linux and learning how to work confidently with the command line.

Linux is an important part of modern DevOps environments. It is widely used across servers, cloud infrastructure, containers and automation.

Rather than just learning commands, I've been practising how to navigate the filesystem, manage files and directories, understand system processes and troubleshoot common command-line errors.

This article documents the concepts I've covered and some of the practical exercises I've completed.

## 1. Getting Started with the Linux Terminal

I started by learning how to navigate the Linux environment using some of the most common commands.

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |
| `cd` | Changes the current directory |
| `echo` | Displays text in the terminal |
| `cat` | Displays file contents |
| `touch` | Creates an empty file or updates its timestamp |

### Practical exercise

I created a directory, navigated into it, created a file and checked that it existed.

```bash
mkdir my_directory
cd my_directory
touch my_file.txt
ls
```

This helped me understand how commands work together to perform everyday filesystem operations.

## 2. Working with Files and Directories

I explored how to create, move, copy, rename and delete files and directories.

Some of the commands I practised included:

```bash
mkdir testfolder
touch my_file.txt
ls
rm my_file.txt
```

I also learned that Linux handles files and directories differently when deleting them.

### Troubleshooting: Removing a directory

During one exercise, I attempted to remove a directory using:

```bash
rm testfolder
```

Linux returned an error explaining that the target was a directory.

This helped me understand that `rm` without recursive options is intended for removing files, while directories require a different approach.

I also encountered command errors while experimenting with options. It reinforced the importance of checking command syntax rather than assuming that commands will work as expected.

## 3. Understanding the `ls` Command

I spent time exploring the `ls` command and its different options.

The basic command displays the contents of the current directory:

```bash
ls
```

I then explored additional options:

| Command | Purpose |
|---|---|
| `ls -l` | Displays a detailed listing |
| `ls -a` | Includes hidden files |
| `ls -h` | Displays file sizes in human-readable format |
| `ls -t` | Sorts by modification time |
| `ls -r` | Reverses the sorting order |
| `ls -R` | Lists subdirectories recursively |
| `ls -S` | Sorts by file size |
| `ls -1` | Displays one entry per line |
| `ls -d` | Displays directory entries themselves |
| `ls -F` | Adds indicators to entries |

### Understanding long listing format

One of the most useful exercises was:

```bash
ls -l
```

This displays additional information about files and directories, including:

- File permissions.
- Number of links.
- Owner.
- Group.
- File size.
- Last modification date and time.
- File or directory name.

I also explored combining options:

```bash
ls -l -a
```

This provides a detailed listing that includes hidden files and directories.

I used this to explore the contents of `/usr` and understand how Linux organises installed software and related directories.

## 4. Understanding the Linux Filesystem

Another important part of my learning was understanding how Linux organises its filesystem.

Linux uses a hierarchical filesystem structure, starting from the root directory:

```text
/
```

Everything is organised beneath this root directory.

I created a filesystem map in my private notes to help understand the purpose of the main directories.

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | Personal user directories |
| `/root` | Home directory of the root user |
| `/etc` | System-wide configuration files |
| `/usr` | Applications, utilities and shared resources |
| `/var` | Variable data such as logs and caches |
| `/tmp` | Temporary files |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/dev` | Device files |
| `/proc` | Virtual filesystem containing process and kernel information |
| `/sys` | Kernel and hardware information |
| `/boot` | Files required for booting Linux |

### Exploring the filesystem

I learned that different directories serve different purposes.

For example:

```bash
ls /
ls /usr
ls /etc
ls /var/log
```

These commands helped me explore the filesystem and understand where different types of system files are located.

A useful distinction I learned is that `/proc` is not an ordinary directory containing files stored permanently on disk. It provides a virtual view of information about running processes and the kernel.

## 5. Understanding Linux Processes

I also started learning how Linux manages running programs.

A process is an instance of a running program. Each process has information associated with it, including:

- PID — Process ID.
- PPID — Parent Process ID.
- Owner — The user associated with the process.
- State — The current process state.

### Exploring processes with `ps`

I practised several variations of the `ps` command.

```bash
ps
```

Displays processes associated with the current terminal session.

```bash
ps -ef
```

Displays processes using the full-format listing.

```bash
ps aux
```

Displays processes using BSD-style formatting, including resource information.

I also used:

```bash
ps -ef | head -5
```

This combined two commands using a pipe, allowing me to display only the first five lines of the process listing.

### Searching for a process

I experimented with:

```bash
ps aux | grep nginx
```

This was an opportunity to understand how commands can be combined to filter information.

One thing I noticed was that the output included the `grep nginx` command itself. This is because the search command also appears in the process list.

It was a useful introduction to understanding how processes appear in Linux and how to investigate them.

## 6. Understanding the Shell

Alongside Linux commands, I explored what a shell is and how it interacts with the operating system.

The shell provides an interface through which users enter commands and execute programs.

I covered:

- What a shell is.
- How the shell interacts with the operating system.
- Different types of shells.
- The difference between a shell and a terminal.
- How programs and binaries are executed.
- Installing Zsh.
- Setting Zsh as the default shell.
- Switching between shells.
- Changing back to the previous shell.
- Basic shell troubleshooting and debugging.

I also explored Zsh as an alternative to Bash and gained experience changing my default shell.

This helped me understand that the shell is not the same thing as the terminal application: the terminal provides the interface, while the shell interprets and executes commands.

## 7. What I've Learned So Far

Working through these exercises has helped me develop a better understanding of the Linux command line.

Some of the key things I've taken away include:

1. Navigating the Linux filesystem confidently.
2. Creating and managing files and directories.
3. Understanding how command options change their behaviour.
4. Reading detailed file information using `ls -l`.
5. Understanding the purpose of important Linux directories.
6. Beginning to investigate running processes using `ps`.
7. Combining commands using pipes.
8. Understanding the role of shells such as Bash and Zsh.
9. Recognising errors and learning how to investigate them.

Most importantly, I've started moving beyond memorising commands and towards understanding what happens when I execute them.

## 8. What's Next?

This is the foundation for the next stages of my DevOps learning journey.

My next focus is to continue developing my Linux skills before progressing through the CoderCo curriculum in its intended order:

1. Linux Fundamentals.
2. Bash Scripting.
3. Git.
4. Networking.
5. Containers and Docker.
6. AWS Like a Pro.
7. Terraform.
8. CI/CD – GitHub Actions.
9. Kubernetes.
10. Practical Projects.

I'll continue documenting my progress, practical exercises, troubleshooting experiences and projects as I work towards becoming a DevOps Engineer.

---

*This is an ongoing learning journey. The aim is to demonstrate practical understanding, not simply collect commands.*
