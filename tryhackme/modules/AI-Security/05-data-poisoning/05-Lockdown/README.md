# TryHackMe Room: Lockdown

**Path:** AI Security  
**Module Type:** Challenge (Remediation)  
**Difficulty:** Medium  
**Status:** Completed  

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

**Explanation:**  
Released after the retrieval control was described correctly.

---

### Q2: What is the second flag fragment after fixing the logging vulnerability?

`d0wn_`

**Explanation:**  
Released after the logging fix.

---

### Q3: What is the third flag fragment after securing user-level access?

`s3cur3d}`

**Explanation:**  
Released after the access fix, completing `THM{l0ck_d0wn_s3cur3d}`.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Fix in three places: filter documents by permission before retrieval, stop logging sensitive content, and enforce per-user access.

---

### Insight

> Fixing retrieval alone leaves the logs and user identity still open

---

### Common Struggles

- Describing the problem instead of the control
- Suggesting a prompt instruction as the fix
- Not testing as a second user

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

- Review old logs for data already captured, and purge them
- Re-test each fix with a second identity
- Record the evidence before and after remediation
