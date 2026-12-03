# TryHackMe Room: Boogeyman 2

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (Memory Forensics)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

The Boogeyman returns with a **fake job application** sent to HR. The evidence is the email and a memory dump.

It covers:

- Phishing email and document analysis
- VBA macros
- Memory analysis with Volatility
- C2 and persistence

> Memory still holds what the attacker **ran and connected to**

Attacker domains and addresses are defanged.

My earlier room on this actor is [Boogeyman 1](../02-Boogeyman-1).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Artefacts and tools | ✔ |
| 2 | Spear Phishing Human Resources | Full investigation | ✔ |

---

# Key Concepts Covered

- Macro extraction
- Parent and child processes in memory
- Network and file scanning
- Scheduled task persistence

---

# Room Notes & Task Breakdown

Artefacts are in `/home/ubuntu/Desktop/Artefacts`.

---

## Task 2: Spear Phishing Human Resources

**Room Objective:**  
Assess the compromise of Maxine's workstation.

---

### Key Learning

- Email, macro, memory: each confirms the next
- Note PIDs and parents
- Record persistence for removal

---

```bash
md5sum Resume_WesleyTaylor.doc
olevba Resume_WesleyTaylor.doc
vol -f <memorydump>.raw windows.pstree
vol -f <memorydump>.raw windows.cmdline
vol -f <memorydump>.raw windows.netscan
vol -f <memorydump>.raw windows.filescan
```

---

### Q1: What email was used to send the phishing email?

`westaylor23@outlook.com`

**Explanation:**  
Sender header, a free mail account posing as an applicant.

---

### Q2: What is the victim's email?

`maxine.beck@quicklogisticsorg.onmicrosoft.com`

**Explanation:**  
Recipient header.

---

### Q3: What is the name of the attached document?

`Resume_WesleyTaylor.doc`

**Explanation:**  
The lure suits an HR mailbox.

---

### Q4: What is the MD5 hash of the attachment?

`52c4384a0b9e248b95804352ebec6c5b`

**Explanation:**  
Generated with `md5sum`.

---

### Q5: What URL downloads the stage 2 payload, based on the macro?

`hxxps://files[.]boogeymanisback[.]lol/aa2a9c53cbb80416d3b47d85538d9971/update[.]png`

**Explanation:**  
Read from the macro. The image extension hides a script.

---

### Q6: What process executed the stage 2 payload?

`wscript.exe`

**Explanation:**  
The Windows script host.

---

### Q7: What is the full path of the stage 2 payload?

`C:\ProgramData\update.js`

**Explanation:**  
Seen in the process command line.

---

### Q8: What is the PID of the process that executed it?

`4260`

**Explanation:**  
From the process listing.

---

### Q9: What is its parent PID?

`1124`

**Explanation:**  
Links the script to the process that started it.

---

### Q10: What URL downloads the binary run by the stage 2 payload?

`hxxps://files[.]boogeymanisback[.]lol/aa2a9c53cbb80416d3b47d85538d9971/update[.]exe`

**Explanation:**  
Found in the script content held in memory.

---

### Q11: What is the PID of the process that established the C2 connection?

`6216`

**Explanation:**  
Owner of the outbound connection.

---

### Q12: What is the full path of that process?

`C:\Windows\Tasks\updater.exe`

**Explanation:**  
An unusual location for an executable.

---

### Q13: What IP address and port does it connect to?

`128[.]199[.]95[.]189:8080`

**Explanation:**  
From the network scan.

---

### Q14: What is the full path of the email attachment according to the memory dump?

`C:\Users\maxine.beck\AppData\Local\Microsoft\Windows\INetCache\Content.Outlook\WQHGZCFI\Resume_WesleyTaylor (002).doc`

**Explanation:**  
The Outlook cache shows it was opened from the email.

---

### Q15: What command did the attacker use to keep persistent access?

```text
schtasks /Create /F /SC DAILY /ST 09:00 /TN Updater /TR 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -NonI -W hidden -c \"IEX ([Text.Encoding]::UNICODE.GetString([Convert]::FromBase64String((gp HKCU:\Software\Microsoft\Windows\CurrentVersion debug).debug)))\"'
```

**Explanation:**  
A daily task decodes and runs code stored in a registry value, so no script file is needed.

---

### Insight

> The task alone looks small because the real payload is sitting in the registry

---

### Common Struggles

- Waiting on slow Volatility plugins and rerunning them
- Confusing the PID with the parent PID
- Cleaning up the task but not the registry value

---

# Tools / Technologies Introduced

- Volatility 3
- olevba

---

# Memory Triage Cheat Sheet

| Question | Plugin |
|---------|--------|
| What ran? | `windows.pstree`, `windows.cmdline` |
| What connected? | `windows.netscan` |
| Which files? | `windows.filescan` |

---

# Reflection

The macro told me what should happen and memory confirmed that it did.

> **Resume → Macro → Script → Binary → C2 → Task**

### From a SOC / DFIR POV

- Capture memory before rebooting or rebuilding
- Remove both the `Updater` task and the registry value
- Block macros in documents from the internet
