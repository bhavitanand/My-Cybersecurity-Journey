# TryHackMe Room: OhSINT

**Path:** Stand-alone room (OSINT challenge)  
**Module Type:** Challenge  
**Difficulty:** Easy  
**Status:** Completed  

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

No single item was very sensitive. Linked together they gave identity, location, travel and a credential.

### Common Struggles

- Searching for answers directly instead of listing what each new fact can be pivoted on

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

- Strip metadata before publishing files
- Record each pivot and its source so findings can be verified
- Only investigate real people with a lawful purpose
