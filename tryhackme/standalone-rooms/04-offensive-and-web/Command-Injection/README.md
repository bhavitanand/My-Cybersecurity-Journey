<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-command-injection.svg" alt="Command Injection banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Command Injection

**Path:** Stand-alone room (Web security)  
**Module Type:** Concept + Practical  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/oscommandinjection"><img src="https://cdn-images.tryhackme.com/room-icons/a72f3f1c0445bac396659c36a1e8c355.png" width="110" alt="Command Injection room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/oscommandinjection"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

What happens when an application builds a system command out of user input. The room covers how the flaw arises, how to tell **verbose** from **blind** injection, how to fix it, and ends with a lab. Attack strings beyond the basic identification commands are left out of these notes.

It covers:

- Unsafe command execution in PHP, Python and Node.js
- Verbose and blind command injection
- Detection by output, delay and written files
- Validation, sanitisation and why filters fail

> The moment input is pasted into a shell command, the shell decides what is data and what is code

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Impact and classification | ✔ |
| 2 | Discovering Command Injection | Vulnerable code | ✔ |
| 3 | Exploiting Command Injection | Verbose and blind | ✔ |
| 4 | Practical | Lab application | ✔ |
| 5 | Remediation | Fixes and bypasses | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- CWE-78, OWASP A05:2025 Injection
- Shell operators chaining commands
- Privileges of the application account
- Allowlisting and defence in depth

---

# How the Injection Happens

```mermaid
flowchart LR
    U([User input]) --> APP["Application<br/>builds a command string"]
    APP --> SH{"Shell<br/>parses it"}
    SH --> A["Intended command"]
    SH --> B["Injected command"]
    B --> OUT["Runs as the web server's account"]
    classDef in fill:#bf8700,stroke:#7d5800,color:#ffffff
    classDef app fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef ok fill:#2ea44f,stroke:#165c2b,color:#ffffff
    classDef bad fill:#d1242f,stroke:#82071e,color:#ffffff
    class U in
    class APP,SH app
    class A ok
    class B,OUT bad
```

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Command Injection))
    Introduction
      Impact and classification
    Discovering Command Injection
      Vulnerable code
    Exploiting Command Injection
      Verbose and blind
    Practical
      Lab application
    Remediation
      Fixes and bypasses
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand what command injection is and why it is serious.

---

### Key Learning

Injected commands run with the **same privileges as the application**. **Remote code execution (RCE)** is the outcome of running code on a remote system. Command injection is one way to get there, others being insecure deserialisation and memory corruption.

---

### Q1: Proceed

No answer needed.

---

## Task 2: Discovering Command Injection

**Room Objective:**  
Recognise the vulnerable pattern in code.

---

### Key Learning

Languages offer functions that hand a string to the operating system (PHP's `system` and `exec` family, Python's `subprocess`, Node's `child_process`). They are dangerous when unchecked input ends up in that string.

In the PHP example a song title from the URL (`$_GET`) is concatenated into a `grep` command. A semicolon in the input starts a second command. The Python Flask example is more extreme: a route passes whatever is in the URL path straight to a command function, so the application is effectively a web terminal.

---

### Q1: Variable holding the user's input?

$title

### Q2: HTTP method used to receive it?

GET

### Q3: Route to visit to run `id` in the Python example?

/id

---

### Insight

> [!TIP]
> The flaw is the string concatenation, not the language

---

### Common Struggles

> [!WARNING]
> - Assuming input is safe because it comes from a form field with a fixed purpose

---

## Task 3: Exploiting Command Injection

**Room Objective:**  
Confirm and classify an injection.

---

### Key Learning

| Type | What you see | How to confirm |
|------|--------------|----------------|
| **Verbose** | Command output in the response | Run something recognisable such as `whoami` |
| **Blind** | Nothing different | A delay (`ping`, `sleep`, or `timeout` on Windows), or output redirected to a file you can then browse |

Shell operators such as `;`, `&` and `&&` chain commands. `curl` is useful for sending test requests. Syntax differs between Linux and Windows.

```mermaid
flowchart TB
    T["Send a test input"] --> Q{"Does output<br/>appear?"}
    Q -->|yes| V["Verbose injection"]
    Q -->|no| D["Ask for a delay"]
    D --> R{"Response slower<br/>by that much?"}
    R -->|yes| B["Blind injection"]
    R -->|no| N["Try other syntax<br/>or not injectable"]
    classDef q fill:#bf8700,stroke:#7d5800,color:#ffffff
    classDef hit fill:#d1242f,stroke:#82071e,color:#ffffff
    classDef step fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    class Q,R q
    class V,B hit
    class T,D,N step
```

---

### Q1: Command that shows the account the application runs as?

whoami

### Q2: Network tool for testing blind injection on Linux?

ping

### Q3: Command for testing blind injection on Windows?

timeout

> [!NOTE]
> **Explanation:** Both create a delay you can measure when no output comes back.

---

### Insight

> [!TIP]
> A delay that scales with the number you asked for is evidence, a single slow response is not

---

### Common Struggles

> [!WARNING]
> - Concluding there is no injection because nothing was printed

---

## Task 4: Practical

**Room Objective:**  
Exploit the lab's web form and read a file.

---

### Key Learning

Try normal input first to learn what the application does with it, then chain an extra command. The goal is `/home/tryhackme/flag.txt`, and more than one method works.

---

### Q1: Account the application runs as?

www-data

### Q2: Contents of the flag file?

THM{COMMAND_INJECTION_COMPLETE}

---

### Insight

> [!TIP]
> `www-data` is a small account, but it can usually read the application's configuration and its secrets

---

### Common Struggles

> [!WARNING]
> - Stopping at the first working method

---

## Task 5: Remediation

**Room Objective:**  
Prevent the flaw and understand weak fixes.

---

### Key Learning

| Layer | Example | Strength |
|-------|---------|----------|
| Client-side pattern | HTML `pattern` accepting digits only | Convenience only, bypassed by sending requests directly |
| Server-side validation | PHP `filter_input` checking the value is a number | Strong when the expected format is narrow |
| Removing characters | Stripping quotes and separators | Fragile, encodings such as hexadecimal can slip past |
| Avoiding the shell | Using a library call instead of a command | Removes the problem |

The room's advice is layered: validate, sanitise, allowlist and run with least privilege.

> [!CAUTION]
> **Study note:** the last row is the strongest fix in practice. Where a program must be run, pass its arguments as a list without a shell.

---

### Q1: Term for cleaning user input?

sanitisation

---

### Insight

> [!TIP]
> Describe what is allowed, a list of what is forbidden always misses something

---

### Common Struggles

> [!WARNING]
> - Relying on checks done in the browser

---

## Task 6: Conclusion

### Key Learning

Recognise the pattern in code, confirm it by output or delay, and fix it at the server.

---

### Q1: I can exploit command injection

No answer needed.

---

# Tools / Technologies Introduced

- curl, netcat
- PHP and Python (Flask) command execution

---

# Cheat Sheet

| Goal | Linux | Windows |
|------|-------|---------|
| Current user | `whoami` | `whoami` |
| List directory | `ls` | `dir` |
| Delay test | `sleep`, `ping` | `timeout`, `ping` |

---

# Reflection

A small coding shortcut hands over the operating system, limited only by the account the application runs under.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Alert on web server processes spawning shells or system tools
> - Look in web logs for separators and encoded characters in parameters
> - Check the web root for unexpected output files
> - Unexplained slow requests can be blind injection testing
