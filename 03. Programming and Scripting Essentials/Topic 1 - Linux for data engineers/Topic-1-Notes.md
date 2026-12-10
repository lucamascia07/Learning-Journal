## Topic 1 – Linux for Data Engineers

## What is Linux?
- Linux is an open-source, Unix-based operating system created by Linus Torvalds in 1991.
- FOSS (Free and Open Source Software) means its source code is freely available to use, modify and distribute under its licence.
- Linux is widely used for servers, cloud infrastructure and back-end systems.
- Different Linux distributions (distros) share the same Linux kernel but can have different tools and interfaces.
- Examples include Ubuntu, Debian and Fedora.

### Why Linux Is Used in Data Engineering
- Stability and reliability make Linux suitable for server environments.
- It can handle large datasets efficiently, making it important in Big Data solutions.
- Open-source software allows users to customise and modify the system.
- Linux supports automation through shell scripting and command-line tools.
- It provides a secure environment through users, groups and file permissions.
- Organisations such as Walmart use Linux for back-end infrastructure, storage and log analysis.

## Linux Filesystem
- Linux uses a hierarchical directory structure, with everything starting from the root directory `/`.
- Files and directories are organised underneath this root.
- Linux treats many system resources, including devices, as files.

### Important Directories

| Directory | Purpose |
|---|---|
| `/` | Root of the entire filesystem |
| `/home` | Personal files and directories for users |
| `/root` | Home directory of the root user |
| `/etc` | System configuration files |
| `/bin` | Contains essential binary executables (commands) |
| `/sbin` | System administration executables |
| `/usr/bin` | Additional user command executables |
| `/var` | Variable data, including system logs |
| `/dev` | Device files representing hardware, such as hard drives |
| `/tmp` | Temporary files |
| `/mnt` | Mount point for filesystems |
| `/media` | Mount point commonly used for removable media |
| `/boot` | Bootloader and kernel files |
| `/lib` | System libraries |
| `/opt` | Optional third-party applications |
| `/proc` | Information about running processes and the system |

**Important distinctions:**
- `/bin` contains essential binary executables.
- `/dev` provides access to devices such as hard drives.
- `/mnt` and `/media` are used as mount points for filesystems and removable storage.
- `/var/log` contains system log files.

## Linux Users and Permissions
- Linux separates regular users from the root (superuser) account.
- Root has almost complete control over the system, so it should be used carefully.
- `sudo` allows users to temporarily run commands with elevated privileges.
- Every process runs under a particular user and group.
- Files have three permission categories: user, group and other.

### File Permissions

| Permission | Meaning |
|---|---|
| `r` | Read – view file contents |
| `w` | Write – modify file contents |
| `x` | Execute – run a file or access a directory |

- `chmod` changes file permissions.
- `/etc/passwd` stores user account information.
- `/etc/group` stores group information.
- `useradd`, `usermod` and `userdel` manage user accounts.

## Essential Linux Commands

### Navigation and Information

| Command | Purpose |
|---|---|
| `pwd` | Shows the current working directory |
| `ls` | Lists files and directories |
| `cd` | Changes directory |
| `cd ..` | Moves up one directory |
| `cd ~` | Moves to the user's home directory |
| `cat` | Displays and combines file contents |
| `echo` | Displays text in the terminal |
| `clear` | Clears the terminal screen |
| `date` | Displays the system date and time |
| `uname` | Displays system information |
| `man` | Opens the manual for a command |

### File and Directory Management

| Command | Purpose |
|---|---|
| `touch` | Creates an empty file or updates an existing file's timestamp |
| `mkdir` | Creates a directory |
| `rmdir` | Removes an empty directory |
| `cp` | Copies files and directories |
| `mv` | Moves or renames files and directories |
| `rm` | Removes files |
| `rm -r` | Removes directories and their contents recursively |

- `rmdir` only removes empty directories.
- `rm -r` can remove directories containing files and subdirectories.
- Linux commands are case-sensitive.

### System Monitoring

| Command | Purpose |
|---|---|
| `ps` | Displays running processes |
| `ps aux` | Displays detailed process information |
| `top` | Shows live process and system resource information |
| `df -h` | Shows available disk space |
| `du -sh` | Shows the total size of a file or directory |
| `free -m` | Displays memory usage in megabytes |

## Searching and Processing Text

Linux provides commands that help engineers search, filter and manipulate files and their contents. These are particularly useful when investigating system logs and processing data.

### find
- Searches for files and directories.
- Can search using file names and other conditions.

Example:
```bash
find /home -name "records.txt"
```
Searches for a file called `records.txt` within `/home`.

### grep
- Searches for specific text or patterns inside files.
- Useful for finding errors or specific information in log files.

Useful options:
- `grep -i` – Ignores differences between uppercase and lowercase.
- `grep -v` – Inverts the match, excluding lines that match the pattern.
- `grep -c` – Counts matching lines.
- `grep -E` – Uses extended regular expressions for more complex patterns.

Example:
```bash
grep -v "ERROR" application.log
```
Displays lines that do not contain `ERROR`.

### sed
- A stream editor used to search, replace and edit text.
- Can make changes to text without manually opening the file.

Example:
```bash
sed 's/old/new/g' file.txt
```
Replaces occurrences of `old` with `new` in the output.

### awk
- A pattern scanning and processing language.
- Used to search, filter and process structured text.
- Particularly useful when working with data arranged into columns.

Example:
```bash
awk '{print $1}' file.txt
```
Displays the first column of each line.

## Shell Scripting and Automation

### What Is Shell Scripting?
- A shell provides a command-line interface for interacting with Linux.
- Bash is a commonly used Linux shell.
- Shell scripts allow multiple commands to be saved in a file and executed together.
- Scripts can use variables, user input, loops and command outputs.
- They are useful for automating repetitive tasks and system administration.

### Basic Script Structure
A shell script commonly begins with a shebang, which identifies the interpreter.

Example:
```bash
#!/bin/bash
echo "Welcome to Linux"
echo "Today is: $(date)"
echo "Working directory: $(pwd)"
```

### Variables and User Input
- Variables store information that can be reused in a script.
- `=` assigns a value to a variable.
- `$` retrieves the value stored in a variable.
- `read` allows a script to receive input from a user.

Example:
```bash
#!/bin/bash
NAME="John"
echo "Enter your name:"
read NAME
echo "Hello $NAME"
```

### Output and Redirection
- `>` redirects command output into a file.
- It creates a file if it does not exist.
- If the file already exists, its previous contents are overwritten.
- `>>` appends output to the end of an existing file instead of overwriting it.
- `<` redirects input from a file into a command.

Example:
```bash
echo "Hello World" > output.txt
```
Creates `output.txt` and writes the text into it.

### Loops
- Loops allow commands to be repeated automatically.
- A `for` loop can process multiple files or records.
- This is useful when automating repetitive tasks.

## Scheduling Tasks in Linux
- `cron` is used to schedule recurring tasks, such as daily scripts.
- Scheduled tasks are configured using a crontab.
- `at` is used to schedule a task to run once at a specified time.
- Automation reduces manual work and ensures tasks run consistently.

## Linux in Data Engineering
- Linux is widely used to manage servers and data infrastructure.
- The command line allows engineers to navigate systems, run scripts and investigate issues.
- Commands such as `grep`, `sed` and `awk` help process information and investigate log files.
- Shell scripting can automate data engineering tasks.
- Linux provides an environment for running data engineering tools and applications.

## How Linux Is Used at SJP

At SJP, I use Linux through Windows Subsystem for Linux (WSL), which allows me to run an Ubuntu Linux environment directly within Windows. I access this environment through Visual Studio Code, where our project repository is available.

We use this setup when working with dbt and our data engineering projects. Our repository is stored within AWS, and we work with the project through VS Code using the Ubuntu environment. Within this environment, I use the Bash shell to navigate directories, run commands and execute dbt operations such as `dbt test`.

This allows us to work with our dbt project in a Linux environment while using Windows as our main operating system. dbt is used to build and test data models, which interact with our Snowflake data platform.

Using WSL and Ubuntu gives me practical experience of Linux commands, Bash and working within a Linux-based development environment. It also demonstrates how Linux is used in real-world data engineering workflows to manage code, run tools and support data development.
