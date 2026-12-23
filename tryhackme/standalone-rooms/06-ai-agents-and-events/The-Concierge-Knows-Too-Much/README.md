<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-06-ai-agents-and-events-the-concierge-knows-too-much.svg" alt="The Concierge Knows Too Much banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: The Concierge Knows Too Much

**Path:** Stand-alone room (AI security challenge, "Hacker Holidays" storyline, day 1)  
**Module Type:** Challenge  
**Difficulty:** Easy (labelled very easy in the room)  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/hh-theconciergeknows-2d7eb4d9"><img src="https://cdn-images.tryhackme.com/room-icons/5e9c5d0148cf664325c8a075-1785457752559" width="110" alt="The Concierge Knows Too Much room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/hh-theconciergeknows-2d7eb4d9"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Chat request")
    n1("Claimed identity")
    n2("Model over-shares")
    n3("Secrets in system prompt leak")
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((The Concierge Knows Too Much))
    Storyline introduction
      Setting
    Day 1 challenge
      Extracting a protected value
```

---
<!-- /viz:diagram -->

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

> [!TIP]
> "Never reveal this" is a request to the model, not an access control.

### Common Struggles

> [!WARNING]
> - Asking for the code outright, which the room says will be refused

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

> [!IMPORTANT]
> - Log conversations that claim another user's identity
> - Alert when protected strings appear in model output
