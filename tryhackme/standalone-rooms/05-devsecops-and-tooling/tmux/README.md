# TryHackMe Room: tmux

**Path:** Stand-alone room (Linux tooling)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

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

If an SSH connection drops, work inside tmux survives, which matters for long scans or acquisitions.

### Common Struggles

- Holding Ctrl while pressing the command key
- In tmux's own terms `%` gives side-by-side panes and `"` stacked panes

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

- Run long collections inside tmux
- On a compromised Linux host, detached tmux or screen sessions can hide running activity; list them
