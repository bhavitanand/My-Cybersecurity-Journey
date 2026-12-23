<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-04-command-line.svg" alt="Command Line banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Module: Command Line

**Path:** Cyber Security 101  
**Module Type:** Mixed (Theory + Hands-on)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/windowscommandline"><img src="https://cdn-images.tryhackme.com/room-icons/windowscommandline-1785241454442.png" width="56" alt="Windows Command Line" title="Windows Command Line"></a>
  <a href="https://tryhackme.com/room/windowspowershell"><img src="https://cdn-images.tryhackme.com/room-icons/windowspowershell-1785241455299.png" width="56" alt="Windows PowerShell" title="Windows PowerShell"></a>
  <a href="https://tryhackme.com/room/linuxshells"><img src="https://cdn-images.tryhackme.com/room-icons/linuxshells-1785241447675.png" width="56" alt="Linux Shells" title="Linux Shells"></a>
</p>
<!-- /viz:icons -->

---

# Summary

This module introduces the fundamentals of interacting with operating systems through **Command Line Interfaces (CLI)**. While graphical interfaces are commonly used by everyday users, command-line tools allow administrators and security professionals to interact with systems more efficiently.

The module explores command-line environments across both **Windows and Linux systems**, covering traditional Windows command prompt utilities, PowerShell automation capabilities, and Linux shell usage.

Understanding CLI environments is critical for cybersecurity professionals because many administrative tasks, automation workflows, and security investigations rely heavily on command-line tools.

---

# Rooms in This Module

| Order | Room Name | Primary Focus | Status |
|------|----------|--------------|--------|
| 1 | Windows Command Line | Basic Windows CLI commands and system interaction | ✔ |
| 2 | Windows PowerShell | Object-based command-line automation | ✔ |
| 3 | Linux Shells | Linux shell usage and scripting | ✔ |

---

# Key Concepts Covered (Module-Level)

- Command Line Interface (CLI)
- Windows Command Prompt (`cmd.exe`)
- PowerShell cmdlets and object-based commands
- System information retrieval via CLI
- Network troubleshooting commands
- File and directory management
- Process and service management
- Linux shell environments
- Bash scripting fundamentals
- Automation using shell scripts

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Command line")
    n1("cmd.exe")
    n2("System and network info")
    n3("PowerShell")
    n4("Objects and pipelines")
    n5("Linux shells")
    n6("Scripts")
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    n0 --> n5
    n5 --> n6
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
    class n3 c2
    class n4 c5
    class n5 c2
    class n6 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Command Line))
    Windows Command Line
      Basic Windows CLI commands and system
    Windows PowerShell
      Object-based command-line automation
    Linux Shells
      Linux shell usage and scripting
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Room: Windows Command Line

**Room Objective:**  
Introduce the Windows command-line interpreter and teach the essential commands used for system administration, networking, and file management.

---

### Key Learning

- Navigating the Windows filesystem using CLI
- Retrieving system information
- Troubleshooting network connectivity
- Managing files and directories
- Monitoring running processes

---

### Basic System Information

The Windows command prompt interpreter is:

```

cmd.exe

```

Commands for retrieving system details:

```

ver

```

Displays the Windows version.

Example:

```

Microsoft Windows [Version 10.0.20348.2655]

```

---

```

systeminfo

```

Displays detailed system information including:

- Hostname
- OS version
- Hardware details
- Installed memory

Example hostname discovered during the lab:

```

WINSRV2022-CORE

```

---

### Network Troubleshooting Commands

Networking commands help identify connectivity issues and network configuration.

---

**Check IP configuration**

```

ipconfig

```

Displays:

- IPv4 address
- Subnet mask
- Default gateway

---

**Detailed network configuration**

```

ipconfig /all

```

Provides additional details including:

- MAC address
- DHCP status
- DNS servers

---

**Test connectivity**

```

ping example.com

```

Uses ICMP packets to test whether a host is reachable.

---

**Trace network route**

```

tracert example.com

```

Displays the network path packets take to reach a destination.

---

**DNS lookup**

```

nslookup example.com

```

Used to resolve domain names into IP addresses.

---

### Network Connections

```

netstat

```

Displays active network connections.

Advanced usage:

```

netstat -abon

```

Options used:

| Option | Purpose |
|------|--------|
| -a | Show all connections |
| -b | Show executable associated with connection |
| -o | Show process ID |
| -n | Show numerical addresses |

Example services identified during the lab:

```

RpcSs

```

Service listening on port **135**

```

TermService

```

Service listening on port **3389**

---

### File and Disk Management

Common commands used to navigate and manipulate files.

---

**View current directory**

```

cd

```

---

**List directory contents**

```

dir

```

Useful options:

```

dir /a
dir /s

```

---

**Display folder structure**

```

tree

```

---

**Create directory**

```

mkdir backup_files

```

---

**Remove directory**

```

rmdir backup_files

```

---

**Display file contents**

```

type filename.txt

```

---

**Copy files**

```

copy test.txt test2.txt

```

---

**Move files**

```

move test2.txt ..

```

---

**Delete files**

```

erase filename.txt

```

---

### File Challenge

Hidden file located in:

```

C:\Treasure\Hunt

```

Flag discovered:

```

THM{CLI_POWER}

```

---

### Process Management

View running processes:

```

tasklist

```

Filter specific processes:

```

tasklist /FI "imagename eq notepad.exe"

```

Terminate process:

```

taskkill /PID 1516

```

---

### Additional System Commands

```

chkdsk

```

Checks disk integrity.

```

driverquery

```

Lists installed drivers.

```

sfc /scannow

```

Scans and repairs system files.

---

### Shutdown Commands

Restart system:

```

shutdown /r

```

Cancel scheduled shutdown:

```

shutdown /a

```

---

## Room: Windows PowerShell

**Room Objective:**  
Introduce PowerShell and demonstrate how its object-oriented architecture allows advanced automation and system management.

---

### Key Learning

- PowerShell cmdlet structure
- Object-based pipeline operations
- System information retrieval
- Managing files and processes
- Basic scripting and remote command execution

---

### What is PowerShell?

PowerShell is an automation framework consisting of:

- A command-line shell
- A scripting language
- A configuration management framework

Unlike the Windows command prompt, PowerShell processes **objects rather than text output**.

PowerShell follows an **object-oriented** design.

---

### PowerShell Cmdlets

Cmdlets follow a **Verb-Noun** structure.

Examples:

```

Get-Content
Set-Location
Get-Process

```

---

### Discovering Commands

List all available commands:

```

Get-Command

```

Filter commands beginning with a specific verb:

```

Get-Command -Name Remove*

```

---

### Help System

View command documentation:

```

Get-Help Get-Date

```

View usage examples:

```

Get-Help New-LocalUser -examples

```

---

### File System Navigation

List directory contents:

```

Get-ChildItem

```

Change directory:

```

Set-Location

```

Create new files or directories:

```

New-Item

```

Delete files or directories:

```

Remove-Item

```

Copy files:

```

Copy-Item

```

Move files:

```

Move-Item

```

View file contents:

```

Get-Content

```

---

### Piping and Filtering Data

PowerShell pipelines pass objects between commands.

Example:

```

Get-ChildItem | Sort-Object Length

```

Filter objects:

```

Get-ChildItem | Where-Object -Property Length -gt 100

```

---

### System and Network Information

Retrieve system configuration:

```

Get-ComputerInfo

```

List local users:

```

Get-LocalUser

```

Hidden user discovered during lab:

```

p1r4t3

```

User description:

```

A merry life and a short one.

```

Hidden treasure flag:

```

THM{p34rlInAsh3ll}

```

---

### Real-Time System Analysis

View running processes:

```

Get-Process

```

View services:

```

Get-Service

```

Monitor network connections:

```

Get-NetTCPConnection

```

Generate file hash:

```

Get-FileHash

```

Hash discovered in the lab:

```

71FC5EC11C2497A32F8F08E61399687D90ABE6E204D2964DF589543A613F3E08

```

Tampered service discovered:

```

p1r4t3-s-compass

```

---

### Remote Command Execution

Execute commands on remote systems:

```

Invoke-Command -ComputerName RoyalFortune -ScriptBlock { Get-Service }

```

---

### Windows PowerShell Questions

#### Task 3

##### Q2: Cmdlet that `echo` is an alias for?

`Write-Output`

> [!NOTE]
> **Explanation:**  
> Many familiar commands are aliases for cmdlets.

#### Task 4

##### Q2: Command to list the contents of `C:\Users`?

`Get-ChildItem -Path C:\Users`

> [!NOTE]
> **Explanation:**  
> `Get-ChildItem` lists items at a path.

##### Q3: Items returned by that command?

`4`

> [!NOTE]
> **Explanation:**  
> Counted from the output.

#### Task 7

##### Q2: Property of `Get-NetTCPConnection` that identifies the process?

`OwningProcess`

> [!NOTE]
> **Explanation:**  
> The owning process ID links a connection to a program.

---

## Room: Linux Shells

**Room Objective:**  
Introduce Linux shell environments, command usage, and shell scripting fundamentals.

---

### Key Learning

- Interacting with Linux shells
- Navigating directories
- Searching file contents
- Understanding shell types
- Writing basic shell scripts

---

### Shell Overview

A **shell** acts as the interface between the user and the operating system.

Example shell command prompt:

```

user@tryhackme:~$

```

---

### Basic Linux Commands

Show current directory:

```

pwd

```

Change directory:

```

cd

```

List directory contents:

```

ls

```

View file contents:

```

cat filename.txt

```

Search for text patterns:

```

grep keyword file

```

---

### Linux Shell Types

Common shells include:

| Shell | Description |
|------|-------------|
| Bash | Default shell in most Linux systems |
| Fish | User-friendly shell with syntax highlighting |
| Zsh | Highly customizable modern shell |

Check current shell:

```

echo $SHELL

```

List available shells:

```

cat /etc/shells

```

---

### Shell Scripting

Shell scripts automate repetitive command sequences.

Every Bash script begins with a **shebang**:

```

#!/bin/bash

```

---

### Making Scripts Executable

```

chmod +x script.sh

```

Execute script:

```

./script.sh

```

---

### Scripting Components

Scripts commonly include:

- Variables
- Loops
- Conditional statements
- Comments

Example loop:

```

for i in {1..10}
do
echo $i
done

```

---

### Locker Script Challenge

Authentication credentials used in the script:

Username:

```

John

```

Company:

```

Tryhackme

```

PIN:

```

7385

```

---

### Log Analysis Script Challenge

Script searched for a keyword inside system logs.

Directory scanned:

```

/var/log

```

Log file containing keyword:

```

authentication.log

```

Hidden message discovered:

```

under the table

```

---

# Tools / Technologies Used in This Module

- Windows Command Prompt
- PowerShell
- Linux Bash Shell
- SSH
- Windows Networking Tools
- File System Utilities
- Shell scripting

---

# Commands, Syntax & Patterns to Remember

```

# Windows Commands

ipconfig
ipconfig /all
ping
tracert
netstat
tasklist
taskkill
shutdown /r

# PowerShell

Get-Command
Get-Help
Get-ChildItem
Get-Process
Get-Service
Get-NetTCPConnection
Invoke-Command

# Linux Commands

pwd
cd
ls
cat
grep
history

# Bash Script Shebang

#!/bin/bash

# Make script executable

chmod +x script.sh

```

---

# Reflection

Command-line interfaces are fundamental tools for cybersecurity professionals. Many security tasks such as system enumeration, network troubleshooting, log analysis, and automation rely heavily on command-line utilities.

This module provided hands-on experience with three major environments used across enterprise systems: Windows Command Prompt, PowerShell, and Linux shells.

Understanding these environments builds the foundation required for advanced topics such as:

- Linux privilege escalation
- PowerShell-based attacks
- Command-line automation
- Incident response investigations
- System enumeration during penetration testing
