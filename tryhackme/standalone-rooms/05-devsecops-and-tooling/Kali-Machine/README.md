# TryHackMe Room: Kali Machine

**Path:** Stand-alone room (Platform tooling)  
**Module Type:** Setup  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

A setup room for TryHackMe's browser-based attack machines: the AttackBox and an in-browser Kali Linux instance. It contains little theory, so these notes stay short.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | THM AttackBox | Deploy | ✔ |
| 2 | THM Kali | Deploy and connect | ✔ |

---

# Key Concepts Covered (Module-Level)

- Browser-based lab machines without OpenVPN
- VNC and SSH access with generated passwords
- Acceptable use

---

# Room Notes & Task Breakdown

---

## Task 1: THM AttackBox

**Room Objective:** Deploy the AttackBox.

### Key Learning

It opens in split view or its own tab, needs no VPN and can be started from any room that requires it.

### Q1: Deploy and access the AttackBox

No answer needed.

---

## Task 2: THM Kali

**Room Objective:** Deploy a web-based Kali VM.

### Key Learning

Connect by browser, VNC or SSH; the password is generated and shown in the machine information panel. Listed specification: about 3.85GB RAM, 2 vCPUs, 25GiB disk. Illegal use of the machines is forbidden and the user is responsible for what is run.

### Q1: Deploy your own Kali VM

No answer needed.

### Insight

A disposable lab machine keeps offensive tooling off your everyday system.

### Common Struggles

- Leaving machines running when finished

---

# Tools / Technologies Introduced

- AttackBox, Kali Linux, VNC, SSH

---

# Cheat Sheet

| Access | Needs |
|--------|-------|
| Split view | Browser |
| VNC / SSH | Generated password |

---

# Reflection

Practical groundwork for the hands-on rooms.

### From a SOC / DFIR POV

- A Kali system appearing on a corporate network without authorisation should raise an alert
