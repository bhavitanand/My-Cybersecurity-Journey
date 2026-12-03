# TryHackMe Room: Invite Only

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (Intelligence Pivoting)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

A challenge as an analyst at the provider **TrySecureMe**: turn one flagged IP and one hash into usable intelligence.

It covers:

- Hash and IP lookups
- Pivoting through file relations
- Finding the original public report
- Tools and delivery technique used

> Each answer is the starting point for **the next search**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Invite Only | Full investigation | ✔ |

---

# Key Concepts Covered

- Execution parents and dropped files
- Malware family linking
- OSINT reporting
- ClickFix

---

# Room Notes & Task Breakdown

---

## Task 1: Invite Only

**Room Objective:**  
Investigate the flagged indicators with TryDetectThis2.0.

---

### Key Learning

- Pivot from one indicator to the next
- Public reporting supplies the campaign context

---

```text
IP:     101[.]99[.]76[.]120
SHA256: 5d0509f68a9b7c415a726be75a078180e3f02e59866f193b0a99eee8e39c874f
```

Order of work: identify the file, follow its relations (parents and dropped files), analyse the files related to the IP, then search for the public report that ties them together.

---

### Q1: What is the name of the file identified with the flagged SHA256 hash?

`syshelpers.exe`

**Explanation:**  
From the hash lookup.

---

### Q2: What is the file type associated with the hash?

`Win32 EXE`

**Explanation:**  
From the file details.

---

### Q3: What are the execution parents of the flagged hash, chronologically?

`361GJX7J,installer.exe`

**Explanation:**  
Found under the file's relations.

---

### Q4: What is the name of the file being dropped?

`Aclient.exe`

**Explanation:**  
From the dropped files relation.

---

### Q5: Research the second hash in question 3 and list the four malicious dropped files in order.

`searchhost.exe,syshelpers.exe,nat.vbs,runsys.vbs`

**Explanation:**  
Pivoting on the parent reveals the wider file set.

---

### Q6: What is the malware family that links the files related to the flagged IP?

`asyncrat`

**Explanation:**  
Shared family across the related samples.

---

### Q7: What is the title of the original report where these indicators are mentioned?

`From Trust to Threat: Hijacked Discord Invites Used for Multi-Stage Malware Delivery`

**Explanation:**  
Found by searching the indicators and family.

---

### Q8: Which tool did the attackers use to steal cookies from Google Chrome?

`ChromeKatz`

**Explanation:**  
Named in the report.

---

### Q9: Which phishing technique did the attackers use?

`ClickFix`

**Explanation:**  
The victim is persuaded to run a command to "fix" a problem.

---

### Q10: What platform was used to redirect users to malicious servers?

`Discord`

**Explanation:**  
Hijacked invite links led to the attacker's servers.

---

### Insight

> A link that was once legitimate can later point somewhere hostile

---

### Common Struggles

- Losing track of hashes while pivoting
- Stopping at the tool results without reading the report

---

# Tools / Technologies Introduced

- TryDetectThis2.0
- Search engines for public reporting

---

# Pivoting Cheat Sheet

```text
hash -> parents -> dropped files -> family -> public report -> TTPs
```

---

# Reflection

Keeping a list of every hash and name made the chain manageable.

> **Indicator → Relations → Family → Campaign**

### From a SOC / DFIR POV

- Block the indicators and hunt for each related file
- Reset browser sessions if cookie theft is possible
- Warn users about prompts asking them to paste commands
