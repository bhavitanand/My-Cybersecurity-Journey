<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-02-linux-fundamentals.svg" alt="Linux Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Linux Fundamentals

**Path:** Cyber Security 101  
**Module Type:** Mixed (Theory + Hands-on)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/linuxfundamentalspart1"><img src="https://cdn-images.tryhackme.com/room-icons/linuxfundamentalspart1-1785241447142.png" width="56" alt="Linux Fundamentals Part 1" title="Linux Fundamentals Part 1"></a>
  <a href="https://tryhackme.com/room/linuxfundamentalspart3"><img src="https://cdn-images.tryhackme.com/room-icons/linuxfundamentalspart3-1785241447458.png" width="56" alt="Linux Fundamentals Part 3" title="Linux Fundamentals Part 3"></a>
  <a href="https://tryhackme.com/room/linuxfundamentalspart2vm"><img src="https://cdn-images.tryhackme.com/room-icons/772d6bdc9c2c2a557c4ab417eb8cf1a0230209edbc08238811392c94afea4534.png" width="56" alt="Linux Fundamentals Part 2" title="Linux Fundamentals Part 2"></a>
</p>
<!-- /viz:icons -->

---

## Summary

This module focuses on learning and practicing **Linux command-line fundamentals**. It introduces the Linux terminal, filesystem navigation, file management, permissions, processes, logging, package management, automation, and remote access.

Although this module was previously completed in earlier learning paths, it was revisited to reinforce **operational understanding and security relevance**, particularly for **SOC and DFIR workflows**.

The module consists of three rooms that progressively build Linux skills:

- Linux Fundamentals Part 1 – Terminal basics and filesystem navigation  
- Linux Fundamentals Part 2 – SSH access, permissions, and system directories  
- Linux Fundamentals Part 3 – Processes, automation, logs, and system management

---

## Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|------|----------|--------------|--------|
| 1 | Linux Fundamentals Part 1 | Terminal basics & filesystem navigation | ✔ |
| 2 | Linux Fundamentals Part 2 | SSH, permissions, directories | ✔ |
| 3 | Linux Fundamentals Part 3 | Processes, automation, logs, utilities | ✔ |

---

## Key Concepts Covered (Module-Level)

- Linux command-line interaction
- Filesystem navigation and manipulation
- Searching for files and content
- Shell operators and command chaining
- File permissions and ownership
- Remote access via SSH
- Process monitoring and management
- Service management using systemctl
- Task automation using cron
- Package management using apt
- Log analysis and monitoring
- File transfer techniques (scp, wget)
- Running temporary web servers

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Navigate filesystem")
    n1("Read and search files")
    n2("Chain with operators")
    n3("Check permissions")
    n4("Act as the right user")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Linux Fundamentals))
    Linux Fundamentals Part 1
      Terminal basics & filesystem navigation
    Linux Fundamentals Part 2
      SSH, permissions, directories
    Linux Fundamentals Part 3
      Processes, automation, logs, utilities
```

---
<!-- /viz:diagram -->

## Room Notes & Task Breakdown

---

### Room: Linux Fundamentals Part 1

**Room Objective:**  
Introduce the Linux terminal, essential commands, and filesystem interaction.

---

#### Task: Running First Commands

**What the task covers:**

- Introduction to the Linux terminal
- Running basic commands

**Important Commands**

| What it Does | Linux Terminal | Windows CMD | PowerShell |
|--------------|---------------|-------------|-------------|
| Print text | `echo Hello` | `echo Hello` | `Write-Output Hello` |
| Show current user | `whoami` | `whoami` | `whoami` |

---

#### Task: Interacting with the Filesystem

**What the task covers:**

- Navigating directories
- Viewing files
- Understanding file paths

**Commands**

| What it Does | Linux | Windows CMD | PowerShell |
|--------------|-------|-------------|------------|
| List files | `ls` | `dir` | `Get-ChildItem` |
| Change directory | `cd folder` | `cd folder` | `Set-Location folder` |
| Print working directory | `pwd` | `cd` | `Get-Location` |
| View file contents | `cat file.txt` | `type file.txt` | `Get-Content file.txt` |

---

#### Task: Searching for Files

**What the task covers**

- Searching files across directories
- Searching content inside files

**Commands**

| What it Does | Linux | Windows CMD | PowerShell |
|--------------|-------|-------------|------------|
| Find file by name | `find -name file.txt` | `dir /s file.txt` | `Get-ChildItem -Recurse` |
| Search text in file | `grep "text" file` | `findstr "text" file` | `Select-String "text"` |

Example from the lab:

```

grep "81.143.211.90" access.log

```

---

#### Task: Shell Operators

**Concept**

Shell operators allow chaining commands or redirecting output.

| Operator | Purpose |
|--------|--------|
| `&` | Run command in background |
| `&&` | Run next command if previous succeeds |
| `>` | Redirect output (overwrite file) |
| `>>` | Append output to file |

Example:

```

echo password123 > passwords
echo tryhackme >> passwords

```

---

### Room: Linux Fundamentals Part 2

**Room Objective:**  
Introduce remote system access, command flags, filesystem management, permissions, and important Linux directories.

---

#### Task: Remote Access via SSH

**Key Learning**

SSH (Secure Shell) allows encrypted remote command execution.

Example:

```

ssh tryhackme@MACHINE_IP

```

Important properties:

- Secure remote login
- Encrypted communication
- Used heavily in server administration and penetration testing

---

#### Task: Command Flags and Manual Pages

Commands can be extended using flags or switches.

Example:

```

ls -a

```

Shows hidden files.

Manual pages can be accessed using:

```

man command

```

Example:

```

man ls

```

---

#### Task: Filesystem Management

**Commands**

| What it Does | Linux Command |
|--------------|--------------|
| Create file | `touch file` |
| Create directory | `mkdir folder` |
| Copy file | `cp file1 file2` |
| Move or rename file | `mv file1 file2` |
| Remove file | `rm file` |
| Remove directory | `rm -R folder` |
| Identify file type | `file filename` |

Example:

```

touch newnote
mv myfile myfolder

```

---

#### Task: Permissions

Linux uses a **read, write, execute** permission model.

Symbolic representation:

```

rwxr-xr-x

```

Numeric representation:

| Permission | Value |
|-----------|------|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

Examples:

| Symbolic | Numeric | Meaning |
|--------|--------|--------|
| rwxr-xr-x | 755 | Owner full access |
| rw-r--r-- | 644 | Owner read/write |
| rwx------ | 700 | Only owner access |

Command example:

```

chmod 750 file.txt

```

---

#### Task: Important Linux Directories

| Directory | Purpose |
|-----------|--------|
| `/etc` | Configuration files |
| `/var/log` | System and service logs |
| `/root` | Root user's home directory |
| `/tmp` | Temporary files |

Security relevance:

- Logs used for forensic investigation
- `/tmp` frequently abused for temporary payloads

---

### Room: Linux Fundamentals Part 3

**Room Objective:**  
Introduce system utilities, process management, automation, logging, and package management.

---

#### Task: Text Editors

Two editors introduced:

**Nano**

```

nano filename

```

Used for simple file editing.

**Vim**

More advanced editor with syntax highlighting and custom configurations.

---

#### Task: File Transfer and Web Utilities

Downloading files:

```

wget [http://example.com/file](http://example.com/file)

```

Secure copy via SSH:

```

scp file user@IP:/destination

```

Running a quick web server:

```

python3 -m http.server

```

---

#### Task: Processes

Processes represent programs running on the system.

Commands:

| What it Does | Command |
|--------------|--------|
| List processes | `ps` |
| List all processes | `ps aux` |
| Real-time process monitoring | `top` |
| Kill process | `kill PID` |

Signals:

| Signal | Purpose |
|------|--------|
| SIGTERM | Graceful process termination |
| SIGKILL | Force termination |
| SIGSTOP | Pause process |

Background process example:

```

command &

```

Bring process to foreground:

```

fg

```

---

#### Task: Automation with Cron

Cron schedules automated tasks.

Crontab format:

```

MIN HOUR DOM MON DOW COMMAND

```

Example:

```

0 */12 * * * cp -R /home/user/Documents /var/backups/

```

Command to edit crontab:

```

crontab -e

```

---

#### Task: Package Management

Ubuntu uses **APT** for managing software packages.

Commands:

| Action | Command |
|------|--------|
| Update repository list | `apt update` |
| Install package | `apt install package` |
| Remove package | `apt remove package` |

Repositories are verified using **GPG keys** to ensure software authenticity.

---

#### Task: Logs and Monitoring

Logs are primarily stored in:

```

/var/log/

```

Examples:

| Log Type | Purpose |
|--------|--------|
| Apache access log | Web requests |
| Apache error log | Server errors |
| auth.log | Authentication attempts |
| fail2ban log | Brute-force detection |

Example investigation from the lab:

- IP address observed: `10.9.232.111`
- File accessed: `catsanddogs.jpg`

---

#### Linux Fundamentals Part 3 Questions

##### Task 3

###### Q2: Flag from editing `task3` with Nano?

`THM{TEXT_EDITORS}`

> [!NOTE]
> **Explanation:**  
> Open the file in Nano to read it.

##### Task 4

###### Q3: Flag from the downloaded `.flag.txt`?

`THM{WGET_WEBSERVER}`

> [!NOTE]
> **Explanation:**  
> Fetched with `wget` while a Python web server was serving it.

##### Task 5

###### Q2: If the previous PID was 300, the next is?

`301`

> [!NOTE]
> **Explanation:**  
> Process IDs are handed out in increasing order.

###### Q4: Flag from the running process?

`THM{PROCESSES}`

> [!NOTE]
> **Explanation:**  
> Listing processes shows it.

###### Q5: Command to stop `myservice`?

`systemctl stop myservice`

> [!NOTE]
> **Explanation:**  
> `systemctl` controls services.

###### Q6: Command to start `myservice` at boot?

`systemctl enable myservice`

> [!NOTE]
> **Explanation:**  
> `enable` sets a service to start automatically.

##### Task 6

###### Q2: When does the crontab run?

`@reboot`

> [!NOTE]
> **Explanation:**  
> `@reboot` runs the job at every start-up.

---

# Additional Room Questions

> [!NOTE]
> I completed these rooms a long time ago and no longer have my answers to these questions, so these particular answers are taken from the sources referenced here, with credit to their authors. All other answers in this writeup are my own.

## Linux Fundamentals Part 1

References: [Aarcha Paul](https://aarchapaul.github.io/tryhackme/2021/11/20/linux-pt1), the room's lab machine

### Task 2

#### Q1: Command that shows who you are?

`whoami`

> [!NOTE]
> **Explanation:**  
> Prints the current user.

#### Q2: Command that outputs text?

`echo`

> [!NOTE]
> **Explanation:**  
> Prints its arguments.

### Task 3

#### Q1: Folders in the current directory?

`4`

> [!NOTE]
> **Explanation:**  
> Counted with `ls`.

#### Q2: Folder that contains a file?

`folder1`

> [!NOTE]
> **Explanation:**  
> Found by listing each folder; the others are empty.

#### Q3: What does the file say?

`password123`

> [!NOTE]
> **Explanation:**  
> Read with `cat` from the file in `folder1`.

### Task 4

#### Q1: Flag found by searching `access.log`?

`THM{ACCESS}`

> [!NOTE]
> **Explanation:**  
> `grep` filters the log.

### Task 5

#### Q1: Operator that runs the next command after the first finishes?

`&&`

> [!NOTE]
> **Explanation:**  
> The second runs only on success.

#### Q2: Redirector that appends instead of overwriting?

`>>`

> [!NOTE]
> **Explanation:**  
> A single `>` would overwrite.

## Linux Fundamentals Part 2

References: [Aarcha Paul](https://aarchapaul.github.io/tryhackme/2021/11/20/linux-pt2), [Jalblas](https://www.jalblas.com/blog/thm-linux-fundamentals-part-2-walkthrough/), the room's own answer options, task text and lab machine

### Task 2

#### Q1: What is the TryHackMe AttackBox?

`Like my personal computer, I use this to solve TryHackMe tasks.`

> [!NOTE]
> **Explanation:**  
> A virtual machine used from the browser.

### Task 3

#### Q1: What is needed to log in to the machine?

`The IP address and the username and password of an account on the computer we are logging into.`

> [!NOTE]
> **Explanation:**  
> SSH needs an address and an account.

### Task 4

#### Q1: Argument that shows a command's other arguments?

`--help`

> [!NOTE]
> **Explanation:**  
> Most commands support it.

#### Q2: Name of the hidden folder?

`.secretfolder`

> [!NOTE]
> **Explanation:**  
> `ls -a` shows names that start with a dot.

### Task 5

#### Q1: Command to copy `important` to `homework`?

`cp`

> [!NOTE]
> **Explanation:**  
> `cp source destination`.

#### Q2: Flag shown after copying `note` into `Documents`?

`THM{COPY-MASTER}`

> [!NOTE]
> **Explanation:**  
> Printed by the lab machine after `cp note Documents`.

### Task 6

#### Q1: Directory where logs are expected?

`/var/log`

> [!NOTE]
> **Explanation:**  
> The usual log location.

#### Q2: Where do the root user's files live?

`/root`

> [!NOTE]
> **Explanation:**  
> Root's home is outside `/home`.

### Task 7

#### Q1: Command to switch to user2?

`su -l user2`

> [!NOTE]
> **Explanation:**  
> `-l` starts a login shell for that user.

#### Q2: Flag in `important` as user2?

`THM{SU_USER2}`

> [!NOTE]
> **Explanation:**  
> Read after switching user.

---

## Tools / Technologies Used in This Module

- Linux Terminal
- SSH
- Nano Text Editor
- Vim Text Editor
- Cron Scheduler
- APT Package Manager
- Python HTTP Server
- SCP File Transfer
- Wget Downloader

---

## Commands, Syntax & Patterns to Remember

```

# Remote login

ssh user@IP

# Search files

find -name file.txt

# Search text

grep "text" file

# File operations

touch file
mkdir folder
cp file1 file2
mv file1 file2
rm file

# Permissions

chmod 755 file

# Process management

ps aux
top
kill PID

# Cron jobs

crontab -e

# File transfer

scp file user@IP:/path

# Web server

python3 -m http.server

# Download files

wget URL

```

---

## Reflection

Although the Linux Fundamentals module covers beginner material, it establishes the foundation required for many cybersecurity tasks. Understanding the Linux command line is essential for system administration, penetration testing, and defensive security operations.

Revisiting this module reinforced how core Linux concepts such as file permissions, logs, processes, and automation directly relate to **security monitoring, incident response, and system investigation workflows**.
