<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-lo-fi.svg" alt="Lo-Fi banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Lo-Fi

**Path:** Stand-alone room (Web challenge)  
**Module Type:** Challenge  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/lofi"><img src="https://cdn-images.tryhackme.com/room-icons/5de96d9ca744773ea7ef8c00-1737110160739" width="110" alt="Lo-Fi room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/lofi"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A single-task challenge: a music website whose flag sits in the root of the file system. The room points to LFI and path traversal, which is the weakness class involved. My exact requests were not saved, so only the concept and flag are recorded.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Lo-Fi | File inclusion / traversal | ✔ |

---

# Key Concepts Covered (Module-Level)

- Local file inclusion
- Directory traversal
- Web root boundaries

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Page parameter")
    n1("Path traversal")
    n2("Outside web root")
    n3("Sensitive file")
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

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Lo-Fi

**Room Objective:** Read a file outside the web application's intended directory.

### Key Learning

| Term | Meaning |
|------|---------|
| Path traversal | Input moves up the directory tree to reach other files |
| Local file inclusion | The application includes a file chosen by input, which may execute it as code in some languages |

Typical cause: a page name or file parameter used directly to build a path. Defences: map input to an allow list of files, resolve the final path and check it stays inside the allowed directory, and run the web server with minimal file permissions.

### Q1: Flag in the root of the file system?

flag{e4478e0eab69bd642b8238765dcb7d18}

### Insight

> [!TIP]
> A harmless-looking "which page to load" parameter is a file access control decision.

### Common Struggles

> [!WARNING]
> - Not going up far enough directory levels
> - Filters that strip patterns once and can be defeated, which is why filtering is a weak fix

---

# Tools / Technologies Introduced

- Browser

---

# Cheat Sheet

| Check | Question |
|-------|----------|
| Parameters naming files or pages | Is the value allow-listed? |
| Resolved path | Is it still inside the web content folder? |

---

# Reflection

Short, but a good picture of how one parameter exposes the host.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Hunt web logs for traversal sequences, including encoded forms
> - A 200 response with unusual size after such a request suggests success
