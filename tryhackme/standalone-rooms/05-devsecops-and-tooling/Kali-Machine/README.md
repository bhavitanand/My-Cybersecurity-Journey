<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-kali-machine.svg" alt="Kali Machine banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Kali Machine

**Path:** Stand-alone room (Platform tooling)  
**Module Type:** Setup  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/kali"><img src="https://cdn-images.tryhackme.com/room-icons/194d2fdda55101f739058127aac2976c.png" width="110" alt="Kali Machine room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/kali"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Browser")
    n1("Lab machine")
    n2("VNC or SSH")
    n3("Practise inside the rules")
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Kali Machine))
    THM AttackBox
      Deploy
    THM Kali
      Deploy and connect
```

---
<!-- /viz:diagram -->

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

> [!TIP]
> A disposable lab machine keeps offensive tooling off your everyday system.

### Common Struggles

> [!WARNING]
> - Leaving machines running when finished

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

> [!IMPORTANT]
> - A Kali system appearing on a corporate network without authorisation should raise an alert
