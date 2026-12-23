<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-tmux.svg" alt="tmux banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: tmux

**Path:** Stand-alone room (Linux tooling)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/rptmux"><img src="https://cdn-images.tryhackme.com/room-icons/0268d3412331f7802108c84007985d0d.png" width="110" alt="tmux room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/rptmux"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

tmux, the terminal multiplexer, keeps several shells in one terminal and keeps them running after you disconnect. The room practises sessions, windows, panes and copy mode.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | tmux primer | Key combinations | ✔ |

---

# Key Concepts Covered (Module-Level)

- Session, window, pane
- Prefix key
- Detach and reattach
- Copy mode scrolling

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Session")
    n1("Window")
    n2("Pane")
    n3("Detach")
    n4("Reattach")
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
    class n3 c2
    class n4 c5
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: tmux

**Room Objective:** Manage long-running work from one terminal.

### Key Learning

Every command starts with the prefix **Ctrl+b**, released before the next key. A session holds windows, a window splits into panes. Detaching leaves processes running.

### Questions

| # | Question | Answer |
|---|----------|--------|
| 1 | Install | No answer needed |
| 2 | New unnamed session | `tmux` |
| 3 | First key of the prefix | Control |
| 4 | Second key | b |
| 5 | Detach | d |
| 6 | List sessions | `tmux ls` |
| 7 | Default session name | 0 |
| 8 | Attach to it | `tmux a -t 0` |
| 9 | New window | c |
| 10-11 | Deploy and scan the VM (`nmap -sV -vv -sC`) | No answer needed |
| 12 | Enter copy mode | `[` |
| 13 | Go to top | g |
| 14 | Go to bottom | G |
| 15 | Leave copy mode | q |
| 16 | Split vertically | `%` |
| 17 | Split horizontally | `"` |
| 18-20 | Move, resize, switch | No answer needed |
| 21 | Kill pane | x |
| 22 | Close session | `exit` |
| 23 | New session named neat | `tmux new -s neat` |

### Insight

> [!TIP]
> If an SSH connection drops, work inside tmux survives, which matters for long scans or acquisitions.

### Common Struggles

> [!WARNING]
> - Holding Ctrl while pressing the command key
> - In tmux's own terms `%` gives side-by-side panes and `"` stacked panes

---

# Tools / Technologies Introduced

- tmux, nmap

---

# Cheat Sheet

```text
Ctrl+b d   detach        Ctrl+b c   new window
Ctrl+b %   split L/R     Ctrl+b "   split top/bottom
Ctrl+b [   copy mode     Ctrl+b x   kill pane
tmux ls    list          tmux a -t NAME   attach
```

---

# Reflection

Useful for keeping a log view, a capture and notes side by side.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Run long collections inside tmux
> - On a compromised Linux host, detached tmux or screen sessions can hide running activity; list them
