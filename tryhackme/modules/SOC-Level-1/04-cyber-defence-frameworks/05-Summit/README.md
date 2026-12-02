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

### Key Learning

- A **purple team** style simulation that climbs the Pyramid of Pain
- Every successful detection makes the tester adapt
- The better the rule, the harder the next evasion

---

### Prerequisites

- Pyramid of Pain
- MITRE

---

### Approach

Each new sample is designed to get past the previous kind of detection, so the next rule has to target something harder for the attacker to change.

---

The challenge puts the module's first room into practice. A sample is submitted, I add a detection or block, and the next sample is changed to avoid it. That forces the move from simple indicators to behaviour.

| If the previous defence was | The attacker can respond by | So the next defence should target |
|-----------------------------|----------------------------|----------------------------------|
| A file hash | Recompiling | Network indicators |
| An IP address | Moving server | Domains |
| A domain | Registering another | Host artefacts |
| Host artefacts | Changing behaviour on disk | Network patterns, then tools and TTPs |

The table is the pyramid's logic. TryHackMe does not give per sample steps in the room text and I did not record mine, so I have not written them here.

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

### Common Struggles

- Writing a rule too narrow to survive the next sample
- Not reading the whole report before choosing what to block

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
