<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-01-forensics-and-ir-dfir-an-introduction.svg" alt="DFIR: An Introduction banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: DFIR: An Introduction

**Path:** Stand-alone room (Digital Forensics and Incident Response)  
**Module Type:** Theory with a short timeline exercise  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introductoryroomdfirmodule"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575194436" width="110" alt="DFIR: An Introduction room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introductoryroomdfirmodule"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room is the entry point to DFIR. It explains why forensics and incident response are treated as one discipline, introduces the vocabulary that every later forensics room assumes (artefacts, evidence preservation, chain of custody, order of volatility, timelines), surveys the main tools, and compares the NIST and SANS incident response lifecycles.

The central idea:

> **Forensics tells you what happened; incident response uses that to decide what to do about it.**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Scope of the room | ✔ |
| 2 | The need for DFIR | What DFIR is for and who does it | ✔ |
| 3 | Basic concepts | Artefacts, preservation, custody, volatility, timelines | ✔ |
| 4 | DFIR tools | Survey of common tooling | ✔ |
| 5 | Incident Response process | NIST and SANS lifecycles | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- What DFIR covers and why the two halves depend on each other
- Artefacts as the evidence behind a claim about attacker activity
- Write protection and working from copies
- Chain of custody
- Order of volatility
- Timeline creation
- PICERL and NIST SP 800-61

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Digital forensics: what happened")
    n1("DFIR")
    n2("Incident response: stop it")
    n3("Evidence-backed findings")
    n0 --> n1
    n2 --> n1
    n1 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((DFIR An Introduction))
    Introduction
      Scope of the room
    The need for DFIR
      What DFIR is for and who does it
    Basic concepts
      Artefacts, preservation, custody,
    DFIR tools
      Survey of common tooling
    Incident Response process
      NIST and SANS lifecycles
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Frame why DFIR exists: incidents happen despite prevention, so the sensible approach is to be ready before they do.

---

### Key Learning

- Prevention is never complete, so preparation for response is part of defence
- The room covers concepts, the IR process and the tools

---

### Q1: Read the learning objectives

No answer needed.

---

### Insight

> [!TIP]
> A team that only plans for prevention has to design its response during the incident, which is the worst time to do it.

---

### Common Struggles

> [!WARNING]
> - Treating DFIR as something that only starts once things are on fire

---

## Task 2: The need for DFIR

**Room Objective:**  
Understand what DFIR gives an organisation.

---

### Key Learning

DFIR collects forensic artefacts from digital devices (computers, media, phones) to investigate an incident, find the attacker's footprints, judge how far the compromise went, and return the environment to its earlier state.

It helps to:

- Separate false alarms from real incidents using evidence
- Remove the attacker completely, including footholds
- Establish the extent and time frame of a breach for stakeholders
- Find the gap that allowed it, so it can be closed
- Understand attacker behaviour and block further attempts
- Share what was learned with the community

### The two skill sets

| Field | Expertise |
|------|-----------|
| Digital Forensics | Finding artefacts of human activity on devices |
| Incident Response | Using that information to identify and handle security-relevant activity |

The two are combined because each depends on the other: forensics supplies the facts, and the IR process sets the goals and scope of the forensic work.

---

### Q1: What does DFIR stand for?

Digital Forensics and Incident Response

> [!NOTE]
> **Explanation:** The name states both disciplines.

---

### Q2: DFIR requires expertise in two fields. One is Digital Forensics. What is the other?

Incident Response

> [!NOTE]
> **Explanation:** Evidence analysis alone does not contain or recover from anything; response does.

---

### Insight

> [!TIP]
> Scope is what keeps forensics finishable. Without an IR question to answer, there is no natural point to stop examining a disk.

---

### Common Struggles

> [!WARNING]
> - Confusing collecting everything with investigating something

---

## Task 3: Basic concepts of DFIR

**Room Objective:**  
Learn the rules that keep evidence usable.

---

### Key Learning

**Artefacts** are pieces of evidence pointing to activity on a system. They are collected to support a hypothesis. If the claim is that an attacker persisted through a registry key, that key is the artefact supporting it. Artefacts come from the file system, memory and network activity. Windows dominates endpoints and roles such as Domain Controllers and Exchange; Linux mostly appears as servers hosting web or database services.

**Evidence preservation:** examining evidence can change it. So the evidence is collected and write-protected first, and analysis happens on a copy. If the working copy is damaged, a new one is made from the preserved original.

**Chain of custody:** evidence is kept in secure custody and handled only by people involved in the investigation. If a drive image passes through an unqualified person's hands on its way to the analyst, nobody can say it was not altered, and the case weakens.

**Order of volatility:** some evidence disappears sooner than other evidence. RAM is lost at power-off, while a disk keeps its data, so memory is captured before disk.

**Timeline creation:** collected artefacts are put in chronological order, which joins information from several sources into one account of what happened.

| Concept | Question it answers |
|---------|---------------------|
| Artefact | What proves this happened? |
| Preservation | Is the original still untouched? |
| Chain of custody | Who has had it? |
| Order of volatility | What do I capture first? |
| Timeline | In what order did events occur? |

---

### Q1: From RAM and the hard disk, which storage is more volatile?

RAM

> [!NOTE]
> **Explanation:** RAM holds data only while powered.

---

### Q2: What flag do you get after completing the timeline exercise?

THM{DFIR_REPORT_DONE}

> [!NOTE]
> **Explanation:** Awarded by the static site after the events were arranged into a timeline.

---

### Insight

> [!TIP]
> Volatility order has a practical trap: shutting down a suspect machine to "stop the attack" destroys the most volatile evidence. Network isolation usually contains without losing memory.

---

### Common Struggles

> [!WARNING]
> - Analysing the original instead of a copy
> - Not recording hand-overs at the time they happen

---

## Task 4: DFIR Tools

**Room Objective:**  
Know which tool belongs to which kind of evidence.

---

### Key Learning

| Tool | Purpose |
|------|---------|
| Eric Zimmerman's tools | Windows registry, file system and timeline analysis |
| KAPE | Automated collection and parsing of forensic artefacts |
| Autopsy | Open-source analysis of disks, removable media and mobile images |
| Volatility | Analysis of Windows and Linux memory captures |
| Redline | FireEye's tool for gathering and reviewing forensic data from a host |
| Velociraptor | Open-source endpoint monitoring, forensics and response at scale |

---

### Q1: Check out the rooms related to the tools mentioned.

No answer needed.

---

### Insight

> [!TIP]
> Tools are chosen by evidence source and question. Knowing the process matters more than any single product.

---

### Common Struggles

> [!WARNING]
> - Learning a tool's buttons without knowing which artefact answers the question

---

## Task 5: The Incident Response process

**Room Objective:**  
Compare the two standard lifecycles.

---

### Key Learning

| SANS (PICERL) | NIST SP 800-61 | What happens |
|---------------|----------------|--------------|
| Preparation | Preparation | People, processes and technology are ready before an incident |
| Identification | Detection and Analysis | Indicators are analysed, false positives removed, stakeholders told |
| Containment | Containment, Eradication and Recovery | Effects are limited with short and long term fixes |
| Eradication | (same combined phase) | The threat is removed after proper analysis |
| Recovery | (same combined phase) | Disrupted services return to their previous state |
| Lessons Learned | Post-incident Activity | Review, document, improve |

Eradication depends on earlier steps: if the entry point is not closed and the threat is not contained, the actor can simply regain a foothold.

---

### Q1: At what stage are disrupted services brought back online as before the incident?

Recovery

### Q2: At what stage is the threat evicted after the forensic analysis?

Eradication

### Q3: What is the NIST equivalent of the SANS step "Lessons learned"?

Post-incident Activity

> [!NOTE]
> **Explanation:** Both are the review that feeds back into preparation.

---

### Insight

> [!TIP]
> The two models describe the same work. NIST groups containment, eradication and recovery because in practice they loop.

---

### Common Struggles

> [!WARNING]
> - Eradicating before understanding the entry point
> - Skipping the review once services are back

---

## Task 6: Conclusion

**Room Objective:**  
Recap.

---

### Key Learning

DFIR basics, why it is performed, custody, preservation and volatility, the common tools, and PICERL.

---

### Q1: Join the discussion in the social channels

No answer needed.

---

# Tools / Technologies Introduced

- Eric Zimmerman's tools, KAPE, Autopsy, Volatility, Redline, Velociraptor

---

# Cheat Sheet

| Item | Remember |
|------|----------|
| PICERL | Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned |
| NIST | Preparation; Detection and Analysis; Containment, Eradication and Recovery; Post-incident Activity |
| Capture order | Memory before disk |
| Evidence handling | Write-protect, copy, analyse the copy |

---

# Reflection

This room gives the rules that the artefact rooms (Windows, Linux, macOS, memory) rely on. Without preservation and custody, a correct finding can still be unusable.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Isolate rather than power off when memory may matter
> - Record who collected what, when and with which tool
> - Keep a running timeline from the first alert, with time zones noted
