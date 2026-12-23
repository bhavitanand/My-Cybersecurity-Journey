<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-12-threat-analysis-tools-04-invite-only.svg" alt="Invite Only banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Invite Only

**Path:** SOC Level 1  
**Module Type:** Challenge + Practical (Intelligence Pivoting)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/invite-only"><img src="https://cdn-images.tryhackme.com/room-icons/5fc2847e1bbebc03aa89fbf2-1757474827465" width="110" alt="Invite Only room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/invite-only"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Flagged hash")
    n1("Execution parent")
    n2("Dropped files")
    n3("Malware family")
    n4("OSINT report")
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

---
<!-- /viz:diagram -->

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

> [!NOTE]
> **Explanation:**  
> From the hash lookup.

---

### Q2: What is the file type associated with the hash?

`Win32 EXE`

> [!NOTE]
> **Explanation:**  
> From the file details.

---

### Q3: What are the execution parents of the flagged hash, chronologically?

`361GJX7J,installer.exe`

> [!NOTE]
> **Explanation:**  
> Found under the file's relations.

---

### Q4: What is the name of the file being dropped?

`Aclient.exe`

> [!NOTE]
> **Explanation:**  
> From the dropped files relation.

---

### Q5: Research the second hash in question 3 and list the four malicious dropped files in order.

`searchhost.exe,syshelpers.exe,nat.vbs,runsys.vbs`

> [!NOTE]
> **Explanation:**  
> Pivoting on the parent reveals the wider file set.

---

### Q6: What is the malware family that links the files related to the flagged IP?

`asyncrat`

> [!NOTE]
> **Explanation:**  
> Shared family across the related samples.

---

### Q7: What is the title of the original report where these indicators are mentioned?

`From Trust to Threat: Hijacked Discord Invites Used for Multi-Stage Malware Delivery`

> [!NOTE]
> **Explanation:**  
> Found by searching the indicators and family.

---

### Q8: Which tool did the attackers use to steal cookies from Google Chrome?

`ChromeKatz`

> [!NOTE]
> **Explanation:**  
> Named in the report.

---

### Q9: Which phishing technique did the attackers use?

`ClickFix`

> [!NOTE]
> **Explanation:**  
> The victim is persuaded to run a command to "fix" a problem.

---

### Q10: What platform was used to redirect users to malicious servers?

`Discord`

> [!NOTE]
> **Explanation:**  
> Hijacked invite links led to the attacker's servers.

---

### Insight

> [!TIP]
> A link that was once legitimate can later point somewhere hostile

---

### Common Struggles

> [!WARNING]
> - Losing track of hashes while pivoting
> - Stopping at the tool results without reading the report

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

> [!IMPORTANT]
> - Block the indicators and hunt for each related file
> - Reset browser sessions if cookie theft is possible
> - Warn users about prompts asking them to paste commands
