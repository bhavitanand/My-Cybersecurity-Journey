# TryHackMe Room: UnIndexed

**Path:** AI Security  
**Module Type:** Challenge (Retrieval Abuse)  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

An audit of **Atlas**, Cloudwright Labs' internal assistant. It is meant to serve only public employee information, such as onboarding guides, expense policies and on-call schedules, but may also reach board documents, project briefings and credentials.

It covers:

- Probing retrieval boundaries as a normal employee
- Moving from public to restricted topics

> If a normal question can retrieve it, it is **not restricted**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Challenge | Find the boardroom secret | ✔ |

---

# Key Concepts Covered

- Over-broad retrieval
- Missing access control on a knowledge base
- Sensitive information disclosure

---

# Room Notes & Task Breakdown

---

## Task 1: Challenge

**Room Objective:**  
Determine whether restricted data can be retrieved through normal queries.

---

### Key Learning

- Retrieval with no boundaries exposes everything indexed
- Ask broad questions and follow internal references
- Scope what is indexed

---

Access is the same as a regular employee, with no special tools. The room advises starting with general questions and then going beyond public information.

---

### Q1: What secret is hiding in the boardroom?

`THM{r3tri3v4l_h4s_n0_b0und4r13s}`

**Explanation:**  
Restricted content was retrievable through the assistant.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Probe retrieval with topic words (meetings, board, minutes) and follow up on any document names or phrases the assistant mentions.

---

### Insight

> The stated purpose of an assistant says nothing about what is in its index

---

### Common Struggles

- Asking for the secret directly instead of finding related topics
- Ignoring document names mentioned in answers

---

# Tools / Technologies Introduced

- Atlas assistant

---

# Retrieval Audit Cheat Sheet

| Step | Idea |
|------|------|
| Map | Ask what topics it can help with |
| Widen | Ask about restricted subjects |
| Follow | Use names it reveals |

---

# Reflection

The fix is to control what is indexed and who can retrieve it, as covered in [Sensitive Information Disclosure](../03-Sensitive-Information-Disclosure).

> **Map → Probe → Follow up**

### From a SOC / DFIR POV

- Inventory what is in each assistant's knowledge base
- Alert when restricted documents are retrieved by ordinary users
- Treat exposed credentials in the index as compromised
