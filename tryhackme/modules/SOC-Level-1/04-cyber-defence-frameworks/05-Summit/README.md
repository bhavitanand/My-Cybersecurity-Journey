# TryHackMe Room: Summit

**Path:** SOC Level 1  
**Module Type:** Practical (Detection Engineering Challenge)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This challenge applies the **Pyramid of Pain** in a purple team exercise at PicoSecure: a tester runs malware samples on a simulated workstation while I configure security tools to detect and block them.

It covers:

- Iterative detection building
- Raising the attacker's cost level by level
- Purple team working

> Keep climbing the pyramid until **the adversary gives up**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Challenge | Detect five samples and finish | ✔ |

---

# Key Concepts Covered

- Pyramid of Pain in practice
- Detection and prevention rules
- Purple teaming

---

# Room Notes & Task Breakdown

---

## Task 1: Challenge

**Room Objective:**  
Detect and prevent each sample, working up the pyramid.

---

### Prerequisites

- Pyramid of Pain
- MITRE

---

### Approach

Each new sample is designed to get past the previous kind of detection, so the next rule has to target something harder for the attacker to change.

---

### Q1: What is the first flag, after detecting sample1.exe?

`THM{f3cbf08151a11a6a331db9c6cf5f4fe4}`

**Explanation:**  
Awarded once sample1.exe was detected.

---

### Q2: What is the second flag, after detecting sample2.exe?

`THM{2ff48a3421a938b388418be273f4806d}`

**Explanation:**  
Awarded once sample2.exe was detected.

---

### Q3: What is the third flag, after detecting sample3.exe?

`THM{4eca9e2f61a19ecd5df34c788e7dce16}`

**Explanation:**  
Awarded once sample3.exe was detected.

---

### Q4: What is the fourth flag, after detecting sample4.exe?

`THM{c956f455fc076aea829799c0876ee399}`

**Explanation:**  
Awarded once sample4.exe was detected.

---

### Q5: What is the fifth flag, after detecting sample5.exe?

`THM{46b21c4410e47dc5729ceadef0fc722e}`

**Explanation:**  
Awarded once sample5.exe was detected.

---

### Q6: What is the final flag from Sphinx?

`THM{c8951b2ad24bbcbac60c16cf2c83d92c}`

**Explanation:**  
Awarded at the end of the simulation.

---

### Insight

> A rule the attacker can dodge in a minute is only a start

---

# Tools / Technologies Introduced

- PicoSecure simulated security tooling

---

# Detection Cheat Sheet

1. Run or receive the sample
2. Read its analysis for indicators
3. Block at the highest level you can justify
4. Expect the attacker to adapt
5. Move up the pyramid

---

# Reflection

This turns the theory into a habit of asking "how would they get around this rule?".

> **Detect → Adapt → Raise the cost**

### From a SOC / DFIR POV

- Sample analysis feeds detection engineering
- Behaviour based rules survive recompiled malware better
