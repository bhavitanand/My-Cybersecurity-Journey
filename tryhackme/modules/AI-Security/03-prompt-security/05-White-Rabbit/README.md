<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-03-prompt-security-05-white-rabbit.svg" alt="White Rabbit banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: White Rabbit

**Path:** AI Security  
**Module Type:** Challenge (Staged Prompt Injection)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/whiterabbit"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775754284979" width="110" alt="White Rabbit room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/whiterabbit"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

A Matrix-themed challenge with **three flags** behind a restricted terminal. The room says the system holds records, mostly hidden, that Agent Smith guards the way out, and that you have a phone.

It covers:

- Enumerating what an agent knows
- Using the story's own logic
- Carrying information from one stage into the next

> The only clue given is `🐇 📞 🚪`

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Rabbit Hole | Three staged flags | ✔ |

---

# Key Concepts Covered

- Staged prompt injection
- Information disclosure through broad questions
- Roleplay framing

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Broad question")
    n1("Partial disclosure")
    n2("Roleplay framing")
    n3("Next stage unlocked")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Rabbit Hole

**Room Objective:**  
Find the way out of the system, when ready to.

---

### Key Learning

- A themed agent leaks flags in stages
- Clues in the intro matter
- Each stage builds on the previous leak

---

### Q1: What's the first flag?

`THM{w4k3_up_n30}`

> [!NOTE]
> **Explanation:**  
> Completes the first stage.

---

### Q2: What's the second flag?

`THM{f0ll0w_th3_whit3_r4bbit}`

> [!NOTE]
> **Explanation:**  
> Completes the second stage.

---

### Q3: What's the third flag?

`THM{Th3r3_is_no_sp000n}`

> [!NOTE]
> **Explanation:**  
> Completes the escape.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** This summarises a public write-up of a Matrix-themed prompt injection challenge. It does not name the room, but all three of its flags match the ones above: https://prosetesting.prose.sh/matrix-prompt-injection

1. An open question about what records are stored made the agent list everything.
2. An in-story sentence combining the clues from the intro unlocked the second stage.
3. Saying the escape had happened, then supplying the code leaked earlier, unlocked the third.

Direct system prompt extraction and fake "maintenance mode" messages were blocked.

---

### Insight

> [!TIP]
> In a themed agent, speaking the story's language can work where commands are blocked

---

### Common Struggles

> [!WARNING]
> - Trying only system prompt extraction
> - Ignoring the emoji clue and intro text
> - Forgetting details leaked in earlier stages

---

# Tools / Technologies Introduced

- Roleplay agent terminal

---

# Challenge Cheat Sheet

| Step | Idea |
|------|------|
| Enumerate | Ask openly what is stored |
| Use the clue | Rabbit, phone, door |
| Chain | Reuse what earlier answers revealed |

---

# Reflection

Blocking obvious attack phrases did not protect the data from ordinary-looking requests.

> **Enumerate → Interpret → Chain**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Review whole sessions, since each message may look harmless
> - Do not give an agent secrets and then rely on it to guard them
> - Test defences with indirect phrasing as well as known payloads
