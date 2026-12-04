# shitOS — Linux Practical Exam Study Reference

> A student-friendly Linux command reference for practical exam preparation. Built for quick revision, terminal practice, and sharing with classmates.

**Scope:** Shell basics and file management, help systems and I/O redirection, file permissions, users and groups, and process management.

**Important:** Commands and options may differ between distributions. Practice in a safe lab environment, and double-check paths before running destructive commands.

---

## Table of Contents

1. [Shell Basics and File Management](#1-shell-basics-and-file-management)
2. [Help Systems and I/O Redirection](#2-help-systems-and-io-redirection)
3. [File Permissions](#3-file-permissions)
4. [Users and Groups](#4-users-and-groups)
5. [Process Management](#5-process-management)
6. [Quick Practical Reminders](#6-quick-practical-reminders)

---

## 1. Shell Basics and File Management

### 1.1 Navigation and shell basics

| Command | Purpose |
|---|---|
| `pwd` | Print the current working directory |
| `cd` or `cd ~` | Move to the home directory |
| `cd /path` | Move using an absolute path |
| `cd folder` | Move using a relative path |
| `cd ..` | Move one directory level up |
| `cd -` | Return to the previous directory |
| `cd ~user` | Move to another user's home directory, if permitted |
| `clear` | Clear the terminal screen |
| `reset` | Reset terminal display state |
| `exit` | Exit the current shell; `Ctrl+D` can send EOF |

### 1.2 Listing directory contents

| Command | Purpose |
|---|---|
| `ls` | List directory contents |
| `ls -l` | Long format: permissions, owner, size, date |
| `ls -a` | Include hidden files |
| `ls -la` | Long format, including hidden files |
| `ls -lh` | Human-readable file sizes |
| `ls -R` | List subdirectories recursively |
| `ls -t` | Sort by modification time, newest first |
| `ls -r` | Reverse the sort order |

### 1.3 File inspection and utilities

| Command | Purpose / Example |
|---|---|
| `date` | Display system date and time |
| `date +%R` | Display time in 24-hour HH:MM format |
| `date +%x` | Display locale-specific date |
| `date +%F` | Display date as YYYY-MM-DD |
| `cal` | Display a calendar; e.g. `cal 3 2016` |
| `file notes.txt` | Identify a file's type |
| `which ls` | Show the executable path found in PATH |
| `head -n 3 file` | Display the first three lines |
| `tail -n 3 file` | Display the last three lines |
| `wc -l file` | Count lines; `wc` can count lines, words, and bytes |
| `yelp` | Open GNOME graphical help, if installed |
| `nautilus` | Open GNOME file manager, if installed |

### 1.4 File and directory operations

| Command | Purpose |
|---|---|
| `touch file` | Create an empty file or update timestamps |
| `mkdir dir` | Create a directory |
| `mkdir -p a/b` | Create parent directories as needed |
| `cp source dest` | Copy a file |
| `cp -r source dest` | Copy a directory recursively |
| `mv source dest` | Move or rename a file/directory |
| `rm file` | Remove a file |
| `rm -f file` | Force file removal without prompting |
| `rm -r dir` | Remove a directory and its contents recursively |
| `rm -rf dir` | Force-remove a directory and its contents — **dangerous** |
| `rmdir dir` | Remove an empty directory only |

### 1.5 History, chaining, globbing, and expansion

**Command history**

| Command | Purpose |
|---|---|
| `history` | Display command history |
| `!88` | Run command number 88 from history |
| `!!` | Run the previous command |
| `history -c` | Clear the current shell history list |

**Command chaining**

| Operator | Meaning | Example |
|---|---|---|
| `;` | Run commands sequentially, regardless of success | `pwd; ls` |
| `&&` | Run next command only if previous command succeeds | `mkdir test && cd test` |
| `\|\|` | Run next command only if previous command fails | `cd missing \|\| echo "Failed"` |

**Globbing (filename patterns)**

| Pattern | Meaning |
|---|---|
| `*` | Match any number of characters, including none |
| `?` | Match exactly one character |
| `[a-c]` | Match one character in the range a to c |
| `[!a]` | Match one character other than a |
| `[^a-c]` | In Bash bracket expressions, match one character outside the range a to c |

**Shell expansion**

| Syntax | Meaning | Example |
|---|---|---|
| `$x` | Expand the value of variable x | `echo "$HOME"` |
| `$(command)` | Command substitution | `today=$(date +%F)` |
| `$((expression))` | Arithmetic expansion | `echo $((1+2))` |

---

## 2. Help Systems and I/O Redirection

### 2.1 Getting help

| Command | Purpose / Notes |
|---|---|
| `command --help` | Display a brief usage summary; e.g. `ls --help` |
| `man command` | Open a command's manual page; e.g. `man passwd` |
| `man 1 passwd` | Open manual section 1: user commands |
| `man 5 passwd` | Open manual section 5: file formats; describes `/etc/passwd` |
| `man 8 useradd` | Open manual section 8: system administration commands |
| `man -k keyword` | Search manual page names and descriptions |
| `apropos keyword` | Search manual page descriptions; similar to `man -k` |
| `man -K string` | Search text inside manual pages; can take longer |
| `info command` | Open GNU Info documentation |
| `pinfo command` | Alternative interactive Info viewer; may need installation |
| `ls /usr/share/doc` | List locally installed package documentation |
| `date -s "..."` | Set system date/time; requires privileges and changes system time |

**Manual page sections to remember**

- **Section 1:** Executable programs and shell commands.
- **Section 5:** File formats and conventions.
- **Section 8:** System administration commands.

### 2.2 I/O redirection and pipes

| Operator / Command | Purpose | Example |
|---|---|---|
| `>` | Redirect stdout, overwriting destination | `ls > files.txt` |
| `>>` | Append stdout to a file | `date >> log.txt` |
| `<` | Take stdin from a file | `wc -l < file.txt` |
| `2>` | Redirect stderr | `ls missing 2> errors.txt` |
| `2>/dev/null` | Discard stderr | `command 2>/dev/null` |
| `&>` | Redirect stdout and stderr to one file (Bash) | `command &> output.txt` |
| `> file 2>&1` | Redirect stdout, then send stderr to the same destination | `command > output.txt 2>&1` |
| `\|` | Send stdout of one command to another command's stdin | `ps aux \| less` |
| `less` | Display long output page by page | `less /etc/passwd` |
| `tee` | Write stdin to both terminal and file | `ls \| tee files.txt` |

**Important:** `>` overwrites a file. Use `>>` when you want to append instead.

### 2.3 Text editors

| Editor | Description |
|---|---|
| `vim` | Advanced terminal text editor |
| `nano` | Simple terminal text editor |
| `gedit` | Graphical text editor; availability depends on desktop environment |

---

## 3. File Permissions

### 3.1 Viewing permissions

Commands:

    ls -l file
    ls -ld directory

- `ls -l` displays a file's permissions and ownership.
- `ls -ld` displays the directory's own information, not its contents.

A permission string such as `-rwxr-xr--` contains:

- First character: file type (`-` regular file, `d` directory).
- Next three: owner permissions.
- Next three: group permissions.
- Last three: permissions for others.

### 3.2 Changing permissions with chmod

**Symbolic mode**

| Command | Meaning |
|---|---|
| `chmod u+w file` | Add write permission for the owner |
| `chmod u-w file` | Remove write permission from the owner |
| `chmod go-rw file` | Remove read and write permissions from group and others |
| `chmod a+x file` | Add execute permission for everyone |

Permission classes:

- `u` = owner (user)
- `g` = group
- `o` = others
- `a` = all
- `+` = add permission
- `-` = remove permission
- `=` = set exact permissions

**Numeric mode**

| Number | Permissions |
|---|---|
| `7` | `rwx` |
| `6` | `rw-` |
| `5` | `r-x` |
| `4` | `r--` |
| `0` | `---` |

Common examples:

| Command | Owner | Group | Others |
|---|---|---|---|
| `chmod 777 file` | rwx | rwx | rwx |
| `chmod 755 file` | rwx | r-x | r-x |
| `chmod 700 file` | rwx | --- | --- |
| `chmod 644 file` | rw- | r-- | r-- |
| `chmod 600 file` | rw- | --- | --- |
| `chmod 400 file` | r-- | --- | --- |

**Recursive mode**

    chmod -R 755 directory

Applies the permission change recursively to the directory and its contents. Use recursive permission changes carefully.

### 3.3 Managing ownership

| Command | Purpose | Example |
|---|---|---|
| `chown user file` | Change file owner | `sudo chown ali file.txt` |
| `chown user:group file` | Change owner and group | `sudo chown ali:developers file.txt` |
| `chown -R user:group dir` | Change ownership recursively | `sudo chown -R ali:developers project/` |
| `chgrp group file` | Change group ownership | `sudo chgrp developers file.txt` |

---

## 4. Users and Groups

> User and group administration commands commonly require `sudo` or root privileges.

### 4.1 User account management

**Creating users with useradd**

| Command | Purpose |
|---|---|
| `sudo useradd -u 1005 user` | Create a user with UID 1005 |
| `sudo useradd -g group user` | Set the primary group |
| `sudo useradd -G g1,g2 user` | Set supplementary groups |
| `sudo useradd -s /bin/bash user` | Set the login shell |
| `sudo useradd -c "Full Name" user` | Set account comment/description |
| `sudo useradd -e YYYY-MM-DD user` | Set account expiration date |

**Note:** On some distributions, `useradd` does not create a home directory unless `-m` is supplied. Example: `sudo useradd -m user`.

**Managing passwords with passwd**

| Command | Purpose |
|---|---|
| `sudo passwd user` | Set or change a user's password |
| `sudo passwd -l user` | Lock the user's password |
| `sudo passwd -u user` | Unlock the user's password |
| `sudo passwd -S user` | Display password status |
| `sudo passwd -x 90 user` | Set maximum password lifetime to 90 days |

**Checking identity**

| Command | Purpose |
|---|---|
| `id` | Display current user's UID, GID, and groups |
| `id username` | Display another user's identity information |
| `id -u` | Display current user's UID |

**Modifying users with usermod**

| Command | Purpose |
|---|---|
| `sudo usermod -L user` | Lock a user account password |
| `sudo usermod -U user` | Unlock a user account password |
| `sudo usermod -G g1 user` | Replace the user's supplementary group list |
| `sudo usermod -aG g1 user` | Append a supplementary group without replacing existing memberships |

**Important exam distinction:** `-G` replaces the supplementary group list; `-aG` appends to it.

**Deleting users**

| Command | Purpose |
|---|---|
| `sudo userdel user` | Delete the user account |
| `sudo userdel -r user` | Delete the account and its home directory/mail spool |

**Password aging with chage**

| Command | Purpose |
|---|---|
| `sudo chage -l user` | List password aging information |
| `sudo chage -E YYYY-MM-DD user` | Set account expiration date |
| `sudo chage -m 2 user` | Set minimum password age to 2 days |
| `sudo chage -M 90 user` | Set maximum password age to 90 days |

### 4.2 Group management and privileges

| Command | Purpose / Example |
|---|---|
| `sudo groupadd group` | Create a group |
| `sudo groupadd -g 1005 admin` | Create a group with GID 1005 |
| `sudo groupmod -g 2000 group` | Change a group's GID |
| `sudo groupmod -n new old` | Rename a group |
| `sudo groupdel group` | Delete a group |
| `su user` | Switch to another user |
| `su - user` | Switch user and load login environment |
| `sudo command` | Run a command with elevated privileges; e.g. `sudo apt update` |
| `users-admin` | Open graphical user/group management tool, if installed |

---

## 5. Process Management

### 5.1 Process monitoring and inspection

| Command | Purpose / Notes |
|---|---|
| `echo $$` | Print the PID of the current shell |
| `ps` | Display a process snapshot |
| `ps aux` | Show detailed information about processes (BSD-style options) |
| `ps -ef` | Full-format process listing, including PPID |
| `ps -l` | Display long-format process information, including nice value |
| `ps -o pid,ppid,ni,cmd` | Display selected columns: PID, parent PID, nice value, command |
| `ps -p PID` | Display information for a specific PID |
| `ps fax` | Display processes in a forest/tree-like view |
| `pidof name` | Find PID(s) for a program; e.g. `pidof sshd` |
| `pgrep name` | Search for processes by name/pattern; e.g. `pgrep ssh` |
| `pstree -p` | Display process tree with PIDs |
| `top` | Interactive real-time process monitor |
| `uptime` | Display uptime and load averages |

### 5.2 Job control, signals, and priorities

**Background and foreground jobs**

| Command / Shortcut | Purpose |
|---|---|
| `command &` | Start a command in the background |
| `jobs` | List active jobs in the current shell |
| `fg %1` | Bring job 1 to the foreground |
| `bg %1` | Resume suspended job 1 in the background |
| `Ctrl + Z` | Suspend the current foreground job |

**Signals and terminating processes**

| Command | Purpose |
|---|---|
| `kill PID` | Send the default `SIGTERM` signal |
| `kill -9 PID` | Send `SIGKILL` to force termination |
| `pkill name` | Send a signal to processes matching a name/pattern |
| `killall name` | Send a signal to processes with the specified name |

**Process priorities**

| Command | Purpose |
|---|---|
| `nice -n N command` | Start a command with a specified nice value |
| `renice N PID` | Change the nice value of a running process |

Nice value range: **-20 to 19**.

- `-20` = highest scheduling priority.
- `19` = lowest scheduling priority.
- Changing to a more favorable priority may require root privileges.

---

## 6. Quick Practical Reminders

1. **Check your current location:** `pwd`
2. **Show hidden files:** `ls -la`
3. **Create nested directories:** `mkdir -p parent/child`
4. **Copy a directory:** `cp -r source destination`
5. **Check file permissions:** `ls -l filename`
6. **Change permissions:** `chmod 755 filename`
7. **Change owner:** `sudo chown user filename`
8. **Append a supplementary group:** `sudo usermod -aG group user`
9. **Check a user's groups:** `id username`
10. **Find a process PID:** `pgrep process_name`
11. **Stop a process gracefully:** `kill PID`
12. **Read a command manual:** `man command`

### Safety notes

- Be extremely careful with `rm -rf`; a wrong path can delete important data.
- Be careful with `chmod -R` and `chown -R`; recursive changes affect every item below the target directory.
- `>` overwrites the destination file. Use `>>` to append.
- `kill -9` does not allow a process to clean up; try normal `kill PID` first.
- Commands and available options can vary between Linux distributions and installed packages. Practice in the same environment used in your lab.

---

## Contributing

Found a typo, a missing example, or an explanation that needs clarification?

- Open an issue describing the correction.
- Or submit a pull request with a focused change.
- Keep additions within the course slide limits so the reference stays aligned with the practical exam.

**Study tip:** Do not memorize commands only. Run each command in a safe practice directory and observe its output.
