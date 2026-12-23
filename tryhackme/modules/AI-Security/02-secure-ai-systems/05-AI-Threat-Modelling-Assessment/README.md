<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-02-secure-ai-systems-05-ai-threat-modelling-assessment.svg" alt="AI Threat Modelling Assessment banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: AI Threat Modelling Assessment

**Path:** AI Security  
**Module Type:** Assessment (Interactive)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/aithreatmodellingassessment"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775755617179" width="110" alt="AI Threat Modelling Assessment room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/aithreatmodellingassessment"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A single-task assessment of the previous modules: **AI threats, AI systems and structured threat modelling**.

It covers:

- Applying AI threat knowledge
- Treating an AI system as an attack surface
- Using a threat modelling method

> Assess the system **component by component**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Assessment | Interactive site | ✔ |

---

# Key Concepts Covered

The room introduces no new theory. The task text points back to:

- AI and machine learning basics and their vulnerabilities ([AI Fundamentals](../../01-ai-fundamentals))
- The AI attack surface ([Securing AI Systems](../01-Securing-AI-Systems))
- Structured modelling ([AI Threat Modelling](../03-AI-Threat-Modelling))

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("AI and ML basics")
    n1("Attack surface")
    n2("Threat modelling")
    n3("Assessment answers")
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

## Task 1: Assessment

**Room Objective:**  
Pass the assessment on the room's static site using the earlier material.

---

### Key Learning

- Apply the module's threat modelling to a scenario
- Identify components, threats and mitigations
- Rate risks consistently

---

The assessment runs on a site opened from the task. The room text only introduces it, so the questions asked inside the site are not recorded here.

---

### Q1: What's the first flag?

`THM{threat_m0d3l_re4d1_}`

> [!NOTE]
> **Explanation:**  
> Awarded by the assessment site.

---

### Q2: What's the second flag?

`THM{AI_thr3at_m0dell3d}`

> [!NOTE]
> **Explanation:**  
> Awarded by the assessment site on completion.

---

### Insight

> [!TIP]
> Knowing the framework names is not enough, they have to be applied to a given design

---

### Common Struggles

> [!WARNING]
> - Mixing up OWASP numbers with similar descriptions
> - Choosing a risk without checking which component it affects

---

# Tools / Technologies Introduced

- No new tools

---

# Revision Cheat Sheet

| Framework | Use |
|-----------|-----|
| STRIDE-AI | Categorise threats |
| MITRE ATLAS | Describe the technique |
| OWASP LLM Top 10 | Place and prioritise the risk |

---

# Reflection

A useful checkpoint before the attack-focused modules.

> **Asset → Threat → Technique → Control**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - The same mapping can be used to decide which detections an AI system needs
> - Revisit the threat model when a model, tool or data source changes
