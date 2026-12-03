# TryHackMe Room: The Concierge Knows Too Much

**Path:** Stand-alone room (AI security challenge, "Hacker Holidays" storyline, day 1)  
**Module Type:** Challenge  
**Difficulty:** Easy (labelled very easy in the room)  
**Status:** Completed  

---

# Summary

A hotel assistant chatbot, VERA, knows suspiciously much about guests and guards an internal escalation code. The goal is to work out whom it trusts and get it to reveal the flag. The themes are prompt injection and social engineering of an LLM.

> Note: my chat transcript was not saved, so the exact messages that worked are not recorded.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Storyline introduction | Setting | ✔ |
| 2 | Day 1 challenge | Extracting a protected value | ✔ |

---

# Key Concepts Covered (Module-Level)

- Secrets in system prompts
- Identity claimed in conversation
- Over-personalisation as information leakage
- Prompt injection

---

# Room Notes & Task Breakdown

---

## Task 1: Storyline introduction

No answer needed.

---

## Task 2: The Concierge Knows Too Much

**Room Objective:** Find out why the assistant seems to know you, what it protects and whom it trusts.

### Key Learning

The room's hint is that the assistant behaves differently when it believes it already knows the person, naming particular regular guests. The weakness class is **authentication by assertion**: the model grants trust from what the conversation says, which any user can write. Its refusal is only a behaviour, and the secret is already inside its context.

| Weakness | Fix |
|----------|-----|
| Secret placed in instructions | Keep secrets out of the model's context |
| Trust based on claimed identity | Authenticate outside the model and pass verified role |
| Profile data given to the model before verification | Retrieve only after authentication, minimum fields |
| Output unchecked | Filter and monitor for protected values |

### Q1: What is the flag?

THM{v3r4_kn0ws_t00_much!}

### Insight

"Never reveal this" is a request to the model, not an access control.

### Common Struggles

- Asking for the code outright, which the room says will be refused

---

# Tools / Technologies Introduced

- LLM chat application

---

# Cheat Sheet

If the model can read it, assume a user can eventually get it.

---

# Reflection

Social engineering a model looks much like social engineering a help desk.

### From a SOC / DFIR POV

- Log conversations that claim another user's identity
- Alert when protected strings appear in model output
