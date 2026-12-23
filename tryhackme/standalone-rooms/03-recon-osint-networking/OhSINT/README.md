<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-03-recon-osint-networking-ohsint.svg" alt="OhSINT banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: OhSINT

**Path:** Stand-alone room (OSINT challenge)  
**Module Type:** Challenge  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/ohsint"><img src="https://cdn-images.tryhackme.com/room-icons/9c6bc7e6db746ea68ecaa99e328923f1.png" width="110" alt="OhSINT room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/ohsint"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

A challenge with one starting item, an image file, and one question: how much can be learned from it? The answers form a chain of pivots from file to online persona to that persona's accounts, network and travel. The persona is fictional and built for the room.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | OhSINT | Pivoting from one image | ✔ |

---

# Key Concepts Covered (Module-Level)

- File metadata as a first pivot
- Username reuse across platforms
- Public repositories and blogs as leak sources
- Wireless network databases
- Information that was never meant to be linked

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("One photo")
    n1("Metadata")
    n2("Username")
    n3("Accounts and repos")
    n4("Location and details")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: OhSINT

**Room Objective:**  
Build a profile of a person from a single image.

### Key Learning

The task text gives only the file, so the method is the lesson. The general techniques this kind of chain relies on:

| Pivot | Typical source |
|-------|----------------|
| Image to name | Metadata fields such as author or copyright (for example read with `exiftool`) |
| Name to accounts | Searching the handle across social and code platforms |
| Network identifier to place | Public wireless network mapping databases |
| Accounts to contact details | Repository files and profile pages |
| Posts to movements | Blogs and travel updates |
| Hidden content | Reading page source and selecting invisible text |

I have not recorded the exact commands I used at the time.

### Q1: What is this user's avatar of?

cat

### Q2: What city is this person in?

London

### Q3: SSID of the access point they connected to?

UnileverWiFi

### Q4: Personal email address?

Not reproduced here (an address belonging to the room's persona).

### Q5: Site where the email was found?

GitHub

### Q6: Where did they go on holiday?

New York

### Q7: Their password?

Not reproduced here. It was found in the persona's public content.

### Insight

> [!TIP]
> No single item was very sensitive. Linked together they gave identity, location, travel and a credential.

### Common Struggles

> [!WARNING]
> - Searching for answers directly instead of listing what each new fact can be pivoted on

---

# Tools / Technologies Introduced

- Metadata readers, search engines, GitHub, wireless network databases

---

# Cheat Sheet

| Have | Try |
|------|-----|
| Image | Metadata, reverse search |
| Username | Same handle elsewhere |
| BSSID | Wireless map lookup |
| Website | Page source, archive |

---

# Reflection

This is what a targeted phishing preparation looks like from the attacker's side.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Strip metadata before publishing files
> - Record each pivot and its source so findings can be verified
> - Only investigate real people with a lawful purpose
