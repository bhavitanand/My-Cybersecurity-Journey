<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-04-software-security-10-noscope-finding-rce.svg" alt="NoScope: Finding RCE banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: NoScope: Finding RCE

**Path:** Security Engineer  
**Module Type:** Vendor Lab (Automated Pentest Tooling)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/noscoperce"><img src="https://cdn-images.tryhackme.com/room-icons/6989b1062386d3517f652edd-1782884000178" width="110" alt="NoScope: Finding RCE room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/noscoperce"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room is a vendor-produced walkthrough of an automated penetration-testing product finding and validating a real CVE in Alf.io's JavaScript sandbox.

It covers:

- How a sandboxed scripting feature can still expose a dangerous binding
- Automated discovery and validation of the flaw
- Weaponising the finding into command execution on the target

> A sandbox is only as safe as every object it exposes to the script

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Lab setup | ✔ |
| 2 | Vulnerability Hunting | Automated discovery | ✔ |
| 3 | Weaponizing the CVE | Exploitation | ✔ |
| 4 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Sandbox escape via an exposed binding
- Blocklist filtering versus allow-listing safe behaviour
- Automated validation of findings before reporting them

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Sandboxed input")
    n1("Exposed binding")
    n2("Escape")
    n3("Remote code execution")
    n4("Allow list of safe behaviour")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n4 --> n1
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
    class n4 c0
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((NoScope Finding RCE))
    Introduction
      Lab setup
    Vulnerability Hunting
      Automated discovery
    Weaponizing the CVE
      Exploitation
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Vulnerability Hunting

**Room Objective:**  
Understand the flaw the tool found.

---

### Key Learning

- A sandbox blocklist can be bypassed through an exposed helper object
- Automated findings still need to be validated

---

Alf.io let administrators run custom scripts in a restricted JavaScript sandbox, with a blocklist meant to stop scripts naming dangerous Java classes directly. The sandbox still exposed a helper object intended only to describe a script's expected return type. Because that object exposed a general class-loading method, a script could use it to reach arbitrary Java classes by name, sidestepping the blocklist entirely and ultimately reaching the ability to run operating system commands. The automated tool mapped the application, identified that this helper object was unusual, and confirmed end-to-end that it could be used to escape the sandbox, producing a validated finding without a human examining the source first.

---

### Q1: What sandboxing engine did the tool identify as the one in use?

`Mozilla Rhino`

> [!NOTE]
> **Explanation:**  
> Identified during the automated assessment.

---

### Q2: What was the flag value retrieved from flag.txt during the engagement?

`THM-{ALF_CV3_PWN}`

> [!NOTE]
> **Explanation:**  
> Read from the file once command execution was achieved.

---

### Insight

> [!TIP]
> What the sandbox exposes matters as much as what it blocks

---

### Common Struggles

> [!WARNING]
> - Trusting a blocklist as a security boundary

---

## Task 3: Weaponizing the CVE

**Room Objective:**  
See how the finding became code execution.

---

### Key Learning

- The finding is turned into execution through an event driven extension
- The script runs when the application fires the hooked event
- Admin access was needed to register it

---

With admin credentials and a known-vulnerable version confirmed, the room has you register a new extension script in the admin panel that uses the exposed helper object to load the Java runtime class by name and invoke process execution through it, then trigger that script by publishing a scheduled event so the extension fires on the event-change hook it was registered against.

---

### Q1: On what event is the exploit payload triggered?

`EVENT_STATUS_CHANGE`

> [!NOTE]
> **Explanation:**  
> The extension is registered against that event hook.

---

### Insight

> [!TIP]
> A convenience object meant for one narrow purpose turned into a path to arbitrary code execution, because nobody restricted what it could reach

---

### Common Struggles

> [!WARNING]
> - Assuming a blocklist of dangerous names is enough when a helper object can load classes by string
> - Missing that a sandbox's exposed API surface matters as much as its restricted keywords

---

# Tools / Technologies Introduced

- Vendor automated pentesting platform
- Admin extension/event system of the target application

---

# Sandbox Escape Cheat Sheet

| Weak point | Risk |
|------------|------|
| Blocklist on names, not capability | Bypassed by indirect loading |
| Helper object with broad methods | Unintended reach beyond its purpose |
| Script-triggered events | Extra attack surface to audit |

---

# Reflection

The room is really a product demo, but the underlying lesson about sandbox object exposure holds regardless of the tool used to find it.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Any object injected into a sandboxed scripting context needs its own access review, not just the sandbox's blocklist
> - Extension or plugin systems that run on business events are worth including in threat models
