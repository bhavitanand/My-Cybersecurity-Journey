# TryHackMe Room: Boogeyman 3

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (Domain Compromise)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

The Boogeyman targets the **CEO**, Evan Hutchinson, and the intrusion spreads across the domain. The investigation uses Elastic.

It covers:

- ISO delivered payload
- Persistence and C2
- UAC bypass and credential dumping
- Lateral movement
- DCSync and ransomware staging

> One opened attachment ended at the **domain controller**

Attacker addresses are defanged. Credentials shown are the lab's fictional data.

My earlier rooms on this actor are [Boogeyman 1](../02-Boogeyman-1) and [Boogeyman 2](../03-Boogeyman-2).

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Elastic access | ✔ |
| 2 | The Chaos Inside | Full investigation | ✔ |

---

# Key Concepts Covered

- Following process command lines
- Pass the hash and credential reuse
- PowerShell remoting
- DCSync

---

# Room Notes & Task Breakdown

---

## Task 2: The Chaos Inside

**Room Objective:**  
Assess the impact between 29 and 30 August 2023.

---

### Key Learning

- Track each account and host as the intrusion spreads
- Move host by host
- Record credentials used at each step

---

The CEO reported an attachment that seemed to do nothing. I set that time range, found the process that started the payload and followed its children, then moved to the next account and host.

---

### Q1: What is the PID of the process that executed the stage 1 payload?

`6392`

**Explanation:**  
Start of the process chain.

---

### Q2: What command implanted a file in another location?

`"C:\Windows\System32\xcopy.exe" /s /i /e /h D:\review.dat C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat`

**Explanation:**  
Copies the file from the mounted image to Temp.

---

### Q3: What command executed the implanted file?

`"C:\Windows\System32\rundll32.exe" D:\review.dat,DllRegisterServer`

**Explanation:**  
The `.dat` file is really a DLL.

---

### Q4: What is the name of the scheduled task created for persistence?

`Review`

**Explanation:**  
Created by the stage 1 script.

---

### Q5: What IP and port was used for the C2 connection?

`165[.]232[.]170[.]151:80`

**Explanation:**  
From the network events.

---

### Q6: What process was used for the UAC bypass?

`fodhelper.exe`

**Explanation:**  
A trusted Windows binary that can be made to start a program elevated.

---

### Q7: What GitHub link was used to download the credential dumping tool?

`hxxps://github[.]com/gentilkiwi/mimikatz/releases/download/2.2.0-20220919/mimikatz_trunk.zip`

**Explanation:**  
Mimikatz.

---

### Q8: What is the new username and hash pair?

`itadmin:F84769D250EB95EB2D7D8B4A1C5613F2`

**Explanation:**  
Used afterwards without knowing the password.

---

### Q9: What file was accessed from a remote share?

`IT_Automation.ps1`

**Explanation:**  
Found while enumerating shares.

---

### Q10: What new credentials were discovered?

`QUICKLOGISTICS\allan.smith:Tr!ckyP@ssw0rd987`

**Explanation:**  
Stored in plain text in the script.

---

### Q11: What is the hostname targeted for lateral movement?

`WKSTN-1327`

**Explanation:**  
Named in the remote command.

---

### Q12: What is the parent process of the command on the second machine?

`wsmprovhost.exe`

**Explanation:**  
The host process for PowerShell remoting.

---

### Q13: What username and hash were dumped on the second machine?

`administrator:00f80f2538dcb54e7adc715c0e7091ec`

**Explanation:**  
A more powerful account for the next move.

---

### Q14: Besides administrator, which account was dumped by DCSync?

`backupda`

**Explanation:**  
Requested through directory replication.

---

### Q15: What link was used to download the ransomware binary?

`hxxp://ff[.]sillytechninja[.]io/ransomboogey[.]exe`

**Explanation:**  
The final stage.

---

### Insight

> A password saved in an automation script turned one stolen account into another

---

### Common Struggles

- Staying filtered on the first host after the attacker moved
- Losing track of which credential was used where
- Reading `rundll32` activity as normal

---

# Tools / Technologies Introduced

- Elastic, Kibana
- Mimikatz (attacker tool)

---

# Domain Intrusion Cheat Sheet

| Stage | Evidence |
|------|----------|
| Execution | `rundll32` with `review.dat` |
| Persistence | Task `Review` |
| Elevation | `fodhelper.exe` |
| Credentials | Mimikatz |
| Movement | `wsmprovhost.exe` |
| Domain | DCSync |
| Impact | `ransomboogey.exe` |

---

# Reflection

Keeping a table of accounts and hosts made the spread understandable.

> **CEO → Admin → Next Host → Domain Controller**

### From a SOC / DFIR POV

- Treat the domain as compromised: reset privileged accounts and `krbtgt`
- Remove plain text passwords from scripts and shares
- Alert on replication requests from non domain controllers
