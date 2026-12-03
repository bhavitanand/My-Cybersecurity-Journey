# TryHackMe Room: Tutorial

**Path:** Stand-alone room (Platform onboarding)  
**Module Type:** Setup  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

The first-machine walkthrough: start an AttackBox, start a lab machine, browse to it and collect a flag.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Starting your first machine | Lab workflow | ✔ |

---

# Key Concepts Covered (Module-Level)

- AttackBox versus lab (target) machine
- Machine IP address
- OpenVPN alternative
- Flags

---

# Room Notes & Task Breakdown

---

## Task 1: Starting your first machine

**Room Objective:** Confirm the lab connection works.

### Key Learning

The AttackBox is the machine you work from; the lab machine is the one you interact with. Copy the target IP from the deployment panel and open it in the AttackBox browser, or use your own computer over OpenVPN. Terminate machines when done. A flag is a piece of text proving an action was performed.

### Q1: Flag shown on the machine's website?

flag{connection_verified}

### Insight

Checking connectivity first separates lab network problems from mistakes in the task.

### Common Struggles

- Browsing before the machine has finished booting
- Using your normal browser without the VPN

---

# Tools / Technologies Introduced

- AttackBox, OpenVPN

---

# Cheat Sheet

Start AttackBox, start lab machine, wait, browse to its IP, terminate.

---

# Reflection

Short onboarding that every later practical depends on.

### From a SOC / DFIR POV

- Keep lab VPN connections off sensitive work devices
