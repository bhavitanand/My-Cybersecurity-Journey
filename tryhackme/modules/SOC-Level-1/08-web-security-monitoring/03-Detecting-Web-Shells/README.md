<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-08-web-security-monitoring-03-detecting-web-shells.svg" alt="Detecting Web Shells banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Detecting Web Shells

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Web Shell Detection)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/detectingwebshells"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1753976128847" width="110" alt="Detecting Web Shells room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/detectingwebshells"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers **web shells**: how they are planted, how they work and how to find them in logs, on disk and in traffic.

It covers:

- What a web shell is and how it is deployed
- Abuse of PHP execution functions
- Web server and auditd logs
- File system and network analysis
- Investigating a compromised WordPress site

> One uploaded file can become **remote command execution**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Web Shell Overview | Concepts | ✔ |
| 3 | Anatomy of a Web Shell | How it runs commands | ✔ |
| 4 | Log-Based Detection | Access and audit logs | ✔ |
| 5 | Beyond Logs | Files and traffic | ✔ |
| 6 | Investigation | WordPress compromise | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Initial access and persistence (T1505.003)
- Suspicious methods, user agents and query strings
- auditd syscalls
- Hunting with `find` and `grep`

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Upload or flaw")
    n1("Web shell written")
    n2("Odd POST requests")
    n3("Process spawns commands")
    n4("Persistence")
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
  root((Detecting Web Shells))
    Introduction
      Room goals
    Web Shell Overview
      Concepts
    Anatomy of a Web Shell
      How it runs commands
    Log-Based Detection
      Access and audit logs
    Beyond Logs
      Files and traffic
    Investigation
      WordPress compromise
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Web Shell Overview

**Room Objective:**  
Understand what a web shell is and why it matters.

---

### Key Learning

- A web shell gives **remote command execution** through the web server
- Used for access and persistence

---

A web shell is a malicious script uploaded to a web server that lets an attacker run commands remotely. It is used for **initial access** and for **persistence**, and from there for reconnaissance, privilege escalation, lateral movement and exfiltration.

Deployment needs a file upload flaw, a misconfiguration or existing access. A pet photo upload that does not check file types could accept `shell.php` or `mydog.aspx`.

| Real case | Behaviour |
|----------|-----------|
| Hafnium (ProxyLogon) | `.aspx` shells on Exchange servers, for example under `\inetpub\wwwroot\aspnet_client\` |
| Conti | `aspnetclient_log.aspx` in the same area, followed within minutes by a backup shell |

---

### Q1: Which MITRE ATT&CK Persistence sub-technique are web shells associated with?

`T1505.003`

> [!NOTE]
> **Explanation:**  
> Server Software Component: Web Shell.

---

### Q2: What file extension is commonly used for web shells targeting Microsoft Exchange?

`.aspx`

> [!NOTE]
> **Explanation:**  
> Exchange web components run on ASP.NET.

---

### Insight

> [!TIP]
> A shell is a file, so it can be found on disk

---

### Common Struggles

> [!WARNING]
> - Thinking web shells are only an initial access tool

---

## Task 3: Anatomy of a Web Shell

**Room Objective:**  
See how a simple PHP shell runs commands.

---

### Key Learning

- Legitimate execution functions are the engine
- Commands travel as request parameters

---

Web shells abuse normal functions: `shell_exec()`, `exec()`, `system()` and `passthru()`.

A basic shell:

1. Checks for a `cmd` parameter in the URL
2. Stores its value
3. Runs it with `shell_exec()`
4. Prints the output

Shells range from one line to full interfaces with password protection and a file manager. From the command line the command must be URL encoded:

```text
/awebshell.php?cmd=whoami
/awebshell.php?cmd=ls%20-la
```

---

### Q1: Access the shell and determine which account you have access to by running the whoami command.

`www-data`

> [!NOTE]
> **Explanation:**  
> The shell runs as the web server's account.

---

### Q2: List the directory contents and find the flag using the ls and cat commands.

`THM{W3b_Sh3ll_Usag3}`

> [!NOTE]
> **Explanation:**  
> Listed with `ls`, then read with `cat`.

---

### Insight

> [!TIP]
> The shell runs with whatever rights the web server has

---

### Common Struggles

> [!WARNING]
> - Forgetting to URL encode spaces

---

## Task 4: Log-Based Detection

**Room Objective:**  
Find web shell activity in access and audit logs.

---

### Key Learning

- Methods, query strings, user agents and referrers
- auditd shows what the request did on the host

---

| Method | Normal use | Possible abuse |
|-------|-----------|----------------|
| GET | Fetch a resource | Recon, running shell commands |
| POST | Send data | Uploading or controlling a shell |
| PUT | Create or replace a file | Uploading a shell |
| DELETE | Remove a resource | Cleanup |
| OPTIONS | List supported methods | Recon |
| HEAD | Headers only | Checking whether a file exists |

### Indicators

- Repeated GETs probing for upload locations, followed by a POST
- Repeated requests to one file
- Altered, outdated or tool user agents (`curl`, `wget`)
- External IPs where only internal ones are expected
- Long or encoded query strings, or `cmd=` and `exec=`
- No referrer (supporting evidence only, since browsers can also remove it)

### auditd

Linux auditing can record writes and executions under web directories.

```bash
ausearch -k web_shell
```

A suspicious POST in the web log plus a `creat` or `execve` event shows that a script **wrote a file or ran a command**. A SIEM makes this correlation much faster.

---

### Q1: What is the part of the URL that associates values to parameters and can be a valuable indicator of web shell activity?

`query strings`

> [!NOTE]
> **Explanation:**  
> Commands passed to a GET based shell show up here.

---

### Q2: What auditd syscall would confirm that a file was written to disk following a suspicious POST request to /upload.php?

`creat`

> [!NOTE]
> **Explanation:**  
> It records file creation.

---

### Insight

> [!TIP]
> Web log plus audit log shows request and consequence

---

### Common Struggles

> [!WARNING]
> - Treating a missing referrer as proof

---

## Task 5: Beyond Logs

**Room Objective:**  
Search the file system and the network traffic.

---

### Key Learning

- Search the web root for new and odd scripts
- Wireshark filters expose uploads

---

### File System

| Server | Default web root |
|-------|-----------------|
| Apache | `/var/www/html/` |
| Nginx | `/usr/share/nginx/html/` |

Check upload, image, admin and temporary folders for random names, executable extensions and double extensions such as `image.jpg.php`. Content stored in a database (WordPress posts, theme settings) will not appear in a file search.

```bash
find /var/www -type f -name "*.php" -newerct "2025-07-01" ! -newerct "2025-08-01"
grep -r "eval(" wp-content
```

### Network

```text
http.request.method == "POST"
http.request.uri contains ".php"
http.user_agent
```

A capture can show the shell's source code inside the upload request. Another strong sign is the web server process starting command line tools.

---

### Q1: What command would you use to locate .php files in the /var/www/ directory?

`find /var/www/ -type f -name "*.php"`

> [!NOTE]
> **Explanation:**  
`-type f` limits to files and `-name` matches the extension.

---

### Q2: Which Wireshark filter would you use to search specifically for PUT requests?

`http.request.method == "PUT"`

> [!NOTE]
> **Explanation:**  
> Matches on the HTTP method.

---

### Insight

> [!TIP]
> A recently modified script nobody deployed is suspicious

---

### Common Struggles

> [!WARNING]
> - Missing content stored in a database

---

## Task 6: Investigation

**Room Objective:**  
Investigate a suspected web shell on a WordPress server.

---

### Key Learning

- Pick the noisy source, then follow it in order
- Start with errors and odd requests
- Read commands in the query strings

---

```bash
cat /var/log/apache2/access.log | grep "404"
```

I looked for the source with the noisy requests first, then filtered the log on that IP to follow its steps in order.

---

### Q1: Which IP address likely belongs to the attacker?

`203.0.113.66`

> [!NOTE]
> **Explanation:**  
> The source behind the probing and shell requests.

---

### Q2: What is the first directory that the attacker successfully identifies?

`/wordpress`

> [!NOTE]
> **Explanation:**  
> The first successful response after failed guesses.

---

### Q3: What is the name of the .php file the attacker uses to upload the web shell?

`upload_form.php`

> [!NOTE]
> **Explanation:**  
> The page receiving the upload request.

---

### Q4: What is the first command run by the attacker using the newly uploaded web shell?

`whoami`

> [!NOTE]
> **Explanation:**  
> Seen in the query string.

---

### Q5: After gaining access via the web shell, the attacker uses a command to download a second file onto the server. What is the name of this file?

`linpeas.sh`

> [!NOTE]
> **Explanation:**  
> A script that searches for privilege escalation paths.

---

### Q6: The attacker has hidden a secret within the web shell. Use cat to investigate the web shell code and find the flag.

`THM{W3b_Sh3ll_Int3rnals}`

> [!NOTE]
> **Explanation:**  
> Found in the shell's source.

---

### Insight

> [!TIP]
> A `linpeas.sh` download means the attacker is already working on becoming root

---

### Common Struggles

> [!WARNING]
> - Trusting one indicator, such as an empty referrer, on its own
> - Stopping at the upload and not following the commands afterwards
> - Not decoding query strings

---

# Tools / Technologies Introduced

- auditd, ausearch
- find, grep
- Wireshark
- CyberChef
- LinPEAS

---

# Web Shell Hunting Cheat Sheet

```bash
grep "cmd=" /var/log/apache2/access.log
find /var/www -type f -name "*.php" -mtime -7
grep -rnE "shell_exec|passthru|system\(|eval\(" /var/www
ausearch -k web_shell
```

---

# Reflection

The log told a clear story once I followed one IP: enumeration, upload, `whoami`, then a second tool.

> **Enumerate → Upload → Execute → Escalate**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Preserve the shell file and its timestamps before removing it
> - Look for backup shells, since attackers often leave more than one
> - Fix the upload flaw, or the attacker can simply return
