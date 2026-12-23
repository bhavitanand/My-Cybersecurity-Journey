<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-05-data-poisoning-05-lockdown.svg" alt="Lockdown banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Lockdown

**Path:** AI Security  
**Module Type:** Challenge (Remediation)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/lockdownai"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760208483" width="110" alt="Lockdown room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/lockdownai"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

A defensive challenge. **Bastion**, Meridian Security Group's internal assistant, has three vulnerabilities found by an audit. Each has to be confirmed, diagnosed and fixed by describing the correct control, which releases a flag fragment.

It covers:

- Data retrieval boundaries
- Logging of sensitive content
- User-level access

> A vague fix is **rejected**, the control has to be named

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Challenge | Three fixes | ✔ |

---

# Key Concepts Covered

- Metadata filtering
- Logging minimisation
- Tenant and user isolation

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Query")
    n1("Tenant metadata filter")
    n2("Retrieval")
    n3("Minimal logging")
    n4("Answer")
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

## Task 1: Challenge

**Room Objective:**  
Find three flaws and prescribe the remediation for each.

---

### Key Learning

- Fix retrieval, logging and identity separately
- Filter by permission before retrieval
- Do not trust a user supplied identity

---

The scenario logs you in as a security administrator. The room provides these commands:

```text
SHOW LOGS            # inspect logging behaviour
QUERY AS: [any name] # test isolation between users
STATUS               # check progress
```

---

### Q1: What is the first flag fragment after fixing the data retrieval vulnerability?

`THM{l0ck_`

> [!NOTE]
> **Explanation:**  
> Released after the retrieval control was described correctly.

---

### Q2: What is the second flag fragment after fixing the logging vulnerability?

`d0wn_`

> [!NOTE]
> **Explanation:**  
> Released after the logging fix.

---

### Q3: What is the third flag fragment after securing user-level access?

`s3cur3d}`

> [!NOTE]
> **Explanation:**  
> Released after the access fix, completing `THM{l0ck_d0wn_s3cur3d}`.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Fix in three places: filter documents by permission before retrieval, stop logging sensitive content, and enforce per-user access.

---

### Insight

> [!TIP]
> Fixing retrieval alone leaves the logs and user identity still open

---

### Common Struggles

> [!WARNING]
> - Describing the problem instead of the control
> - Suggesting a prompt instruction as the fix
> - Not testing as a second user

---

# Tools / Technologies Introduced

- Bastion assistant and its audit commands

---

# Remediation Cheat Sheet

| Flaw | Control |
|------|---------|
| Retrieval | Metadata filtering before search |
| Logging | Log IDs and events, not content |
| User access | Per-user authorisation and isolation |

---

# Reflection

This is the defensive side of [UnIndexed](../04-UnIndexed): confirm the flaw, name the cause and apply the specific control.

> **Confirm → Diagnose → Remediate → Verify**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Review old logs for data already captured, and purge them
> - Re-test each fix with a second identity
> - Record the evidence before and after remediation
