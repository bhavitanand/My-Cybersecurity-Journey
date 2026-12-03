# TryHackMe Room: NoScope: Finding RCE

**Path:** Security Engineer  
**Module Type:** Vendor Lab (Automated Pentest Tooling)  
**Difficulty:** Easy  
**Status:** Completed  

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

**Explanation:**  
Identified during the automated assessment.

---

### Q2: What was the flag value retrieved from flag.txt during the engagement?

`THM-{ALF_CV3_PWN}`

**Explanation:**  
Read from the file once command execution was achieved.

---

### Insight

> What the sandbox exposes matters as much as what it blocks

---

### Common Struggles

- Trusting a blocklist as a security boundary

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

**Explanation:**  
The extension is registered against that event hook.

---

### Insight

> A convenience object meant for one narrow purpose turned into a path to arbitrary code execution, because nobody restricted what it could reach

---

### Common Struggles

- Assuming a blocklist of dangerous names is enough when a helper object can load classes by string
- Missing that a sandbox's exposed API surface matters as much as its restricted keywords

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

- Any object injected into a sandboxed scripting context needs its own access review, not just the sandbox's blocklist
- Extension or plugin systems that run on business events are worth including in threat models
