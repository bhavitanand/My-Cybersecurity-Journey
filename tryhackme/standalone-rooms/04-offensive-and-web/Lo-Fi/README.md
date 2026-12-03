# TryHackMe Room: Lo-Fi

**Path:** Stand-alone room (Web challenge)  
**Module Type:** Challenge  
**Difficulty:** Easy  
**Status:** Completed  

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

A harmless-looking "which page to load" parameter is a file access control decision.

### Common Struggles

- Not going up far enough directory levels
- Filters that strip patterns once and can be defeated, which is why filtering is a weak fix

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

- Hunt web logs for traversal sequences, including encoded forms
- A 200 response with unusual size after such a request suggests success
