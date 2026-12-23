<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-04-cyber-defence-frameworks-05-summit.svg" alt="Summit banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Summit

**Path:** SOC Level 1  
**Module Type:** Practical (Detection Engineering Challenge)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/summit"><img src="https://cdn-images.tryhackme.com/room-icons/fb90373dc2178d4f9488137963e64dab.png" width="110" alt="Summit room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/summit"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    subgraph r0[" "]
        direction LR
        n0("Block hashes")
        n1("Block IPs")
        n2("Block domains")
        n0 --> n1
        n1 --> n2
    end
    subgraph r1[" "]
        direction LR
        n3("Detect artefacts")
        n4("Detect tools")
        n5("Detect behaviour")
        n3 --> n4
        n4 --> n5
    end
    r0 --> r1
    style r0 fill:transparent,stroke:transparent
    style r1 fill:transparent,stroke:transparent
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c3
    class n4 c4
    class n5 c5
```

---
<!-- /viz:diagram -->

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

> [!NOTE]
> **Explanation:**  
> Awarded once sample1.exe was detected.

---

### Q2: What is the second flag, after detecting sample2.exe?

`THM{2ff48a3421a938b388418be273f4806d}`

> [!NOTE]
> **Explanation:**  
> Awarded once sample2.exe was detected.

---

### Q3: What is the third flag, after detecting sample3.exe?

`THM{4eca9e2f61a19ecd5df34c788e7dce16}`

> [!NOTE]
> **Explanation:**  
> Awarded once sample3.exe was detected.

---

### Q4: What is the fourth flag, after detecting sample4.exe?

`THM{c956f455fc076aea829799c0876ee399}`

> [!NOTE]
> **Explanation:**  
> Awarded once sample4.exe was detected.

---

### Q5: What is the fifth flag, after detecting sample5.exe?

`THM{46b21c4410e47dc5729ceadef0fc722e}`

> [!NOTE]
> **Explanation:**  
> Awarded once sample5.exe was detected.

---

### Q6: What is the final flag from Sphinx?

`THM{c8951b2ad24bbcbac60c16cf2c83d92c}`

> [!NOTE]
> **Explanation:**  
> Awarded at the end of the simulation.

---

### Insight

> [!TIP]
> A rule the attacker can dodge in a minute is only a start

---

### Common Struggles

> [!WARNING]
> - Writing a rule too narrow to survive the next sample
> - Not reading the whole report before choosing what to block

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

> [!IMPORTANT]
> - Sample analysis feeds detection engineering
> - Behaviour based rules survive recompiled malware better
