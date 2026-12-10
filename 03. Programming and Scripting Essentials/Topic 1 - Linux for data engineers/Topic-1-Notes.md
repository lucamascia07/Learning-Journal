## Topic 1 – Linux for Data Engineers

## What is Linux?
- Linux is an open-source, Unix-based operating system created by Linus Torvalds in 1991.
- FOSS (Free and Open Source Software) means its source code is freely available to use, modify and distribute under its licence.
- Linux is widely used for servers, cloud infrastructure and back-end systems.
- Different Linux distributions (distros) share the same Linux kernel but can have different tools and interfaces.
- Examples include Ubuntu, Debian and Fedora.

## Linux Filesystem
- Linux uses a hierarchical directory structure, with everything starting from the root directory `/`.
- Directories and files are organised underneath this root.
- Linux treats many system resources, including devices, as files.

Important directories:
- `/home` – Personal files and directories for users.
- `/etc` – System configuration files.
- `/var` – Variable data, including system logs.
- `/dev` – Device files representing hardware.
- `/tmp` – Temporary files.
- `/bin` – Essential user commands.
- `/boot` – Bootloader and kernel files.
- `/mnt` – Filesystem mount points.

## Linux Users and Permissions
- Linux separates regular users from the root (superuser) account.
- Root has almost complete control over the system, so it should be used carefully.
- `sudo` allows users to temporarily run commands with elevated privileges.
- Files have three permission categories: user, group and other.
- The main permissions are:
  - `r` – Read.
  - `w` – Write.
  - `x` – Execute.
- `chmod` is used to change file permissions.
- Linux uses users, groups and permissions to control access and improve security.

## Essential Linux Commands

| Command | Purpose |
|---|---|
| `pwd` | Shows the current working directory |
| `ls` | Lists files and directories |
| `cd` | Changes directory |
| `cd ..` | Moves up one directory |
| `mkdir` | Creates a directory |
| `touch` | Creates an empty file |
| `cat` | Displays file contents |
| `cp` | Copies files |
| `mv` | Moves or renames files |
| `rm` | Removes files |
| `rm -r` | Removes directories and their contents |
| `find` | Searches for files and directories |
| `grep` | Searches for text within files |
| `chmod` | Changes file permissions |
| `man` | Opens the manual for a command |
| `ps` | Displays running processes |
| `df -h` | Shows available disk space |
| `free -m` | Shows memory usage |

- Linux commands are case-sensitive.
- `rmdir` only removes empty directories, whereas `rm -r` can remove directories containing files.

## Shell Scripting and Automation
- A shell provides a command-line interface for interacting with Linux.
- Bash is a commonly used Linux shell.
- Shell scripts allow multiple commands to be saved in a file and executed together.
- Scripts can use variables, user input, loops and command outputs.
- The first line commonly identifies the interpreter using a shebang, such as `#!/bin/bash`.
- Shell scripting is useful for automating repetitive tasks and system administration.

Example:

```bash
#!/bin/bash
echo "Welcome to Linux"
echo "Today is: $(date)"
echo "Working directory: $(pwd)"
```

### Scheduling Tasks
- `cron` is used to schedule recurring tasks, such as daily scripts.
- `at` is used to schedule a task to run once at a specified time.
- Automation helps reduce manual work and ensures tasks run consistently.

## Linux in Data Engineering
- Linux is commonly used to manage servers and data infrastructure.
- The command line allows engineers to navigate systems, run scripts and investigate issues.
- Shell scripting can automate data engineering tasks.
- Commands such as `grep` and `find` are useful when investigating files and system logs.
- Linux provides an environment for running tools and applications used in data engineering.

## How Linux Is Used at SJP

At SJP, I use Linux through Windows Subsystem for Linux (WSL), which allows me to run an Ubuntu Linux environment directly within Windows. I access this environment through Visual Studio Code, where our project repository is available.

We use this setup when working with dbt and our data engineering projects. Our repository is stored within AWS, and we work with the project through VS Code using the Ubuntu environment. Within this environment, I use the Bash shell to navigate directories, run commands and execute dbt operations such as `dbt test`.

This allows us to work with our dbt project in a Linux environment while using Windows as our main operating system. dbt is used to build and test data models, which interact with our Snowflake data platform.

Using WSL and Ubuntu gives me practical experience of Linux commands, Bash and working within a Linux-based development environment. It also demonstrates how Linux is used in real-world data engineering workflows to manage code, run tools and support data development.
