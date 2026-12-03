# TryHackMe Room: AI Threat Modelling Assessment

**Path:** AI Security  
**Module Type:** Assessment (Interactive)  
**Difficulty:** Easy  
**Status:** Completed  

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

**Explanation:**  
Awarded by the assessment site.

---

### Q2: What's the second flag?

`THM{AI_thr3at_m0dell3d}`

**Explanation:**  
Awarded by the assessment site on completion.

---

### Insight

> Knowing the framework names is not enough, they have to be applied to a given design

---

### Common Struggles

- Mixing up OWASP numbers with similar descriptions
- Choosing a risk without checking which component it affects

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

- The same mapping can be used to decide which detections an AI system needs
- Revisit the threat model when a model, tool or data source changes
