# TryHackMe Room: Traverse

**Path:** Security Engineer  
**Module Type:** Challenge (Investigate and Restore)  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

A compromised tourism website challenge: find how it was breached, trace the attacker's steps and **restore** it.

It covers:

- Deobfuscating a malicious JavaScript file
- Reading leaked logs and an exposed API
- Finding an uploaded web shell and a renamed management file
- Restoring the defaced site

> Restoring the page is the last step, not the investigation itself

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Traverse | Full challenge | ✔ |

---

# Key Concepts Covered

- Obfuscation and deobfuscation
- Information disclosure through logs
- Renamed files as a hiding technique

---

# Room Notes & Task Breakdown

---

## Task 1: Investigation

**Room Objective:**  
Trace the attacker from first clue to restored site.

---

### Key Learning

- Investigate a web application compromise step by step
- Follow the clues the application exposes
- Directory listing and leftover files give attackers information

---

A JavaScript file on the site was obfuscated; decoding it (the encoding used is a simple hex scheme) reveals a message about directory listing. Following that hint into exposed directories turns up email dump logs, which point to a specific directory and a key file. A leaked API endpoint then discloses user records, including which account has admin rights and the non-obvious login path for it. From there, files on the server show a web shell the attacker uploaded and a legitimate file manager the attacker renamed to hide it, which can then be used to remove the defacement message and restore the original site.

---

### Q1: What type of encoding is used by the hackers to obfuscate the JavaScript file?

`HEX`

**Explanation:**  
The script's content was hex-encoded.

---

### Q2: What is the flag value after deobfuscating the file?

`DIRECTORY LISTING IS THE ONLY WAY`

**Explanation:**  
Revealed once the hex is decoded.

---

### Q3: What is the name of the file containing email dumps?

`email_dump.txt`

**Explanation:**  
Found in an exposed logs directory.

---

### Q4: What is the name of the directory that Bob has created?

`planning`

**Explanation:**  
Referenced in the email dump logs.

---

### Q5: What is the key file for opening the directory Bob created?

`THM{100100111}`

**Explanation:**  
Found while exploring that directory's contents.

---

### Q6: What is the email address for ID 5 using the leaked API endpoint?

`john@traverse.com`

**Explanation:**  
Returned by the exposed API.

---

### Q7: What is the ID for the user with admin privileges?

`3`

**Explanation:**  
Identified from the same API data.

---

### Q8: What is the endpoint for logging in as the admin?

`/realadmin`

**Explanation:**  
A non-default admin login path found during enumeration.

---

### Q9: What is the name of the web shell the attacker uploaded?

`thm_shell.php`

**Explanation:**  
Found among the server's files.

---

### Q10: What is the name of the file renamed by the attacker for managing the web server?

`renamed_file_manager.php`

**Explanation:**  
The legitimate file manager, renamed to avoid notice.

---

### Q11: What is the flag value after restoring the main website?

`THM{WEBSITE_RESTORED}`

**Explanation:**  
Shown once the defacement message is removed using the recovered file manager.

---

### Insight

> The attacker's own renamed tool was the easiest way back into the site, once it was found

---

### Common Struggles

- Not recognising hex encoding right away
- Overlooking that a renamed file was the original file manager rather than something new

---

# Tools / Technologies Introduced

- Hex decoder / CyberChef
- Browser developer tools

---

# Traverse Cheat Sheet

| Clue | Leads to |
|------|----------|
| Obfuscated JS | Directory listing hint |
| Exposed logs | Email dump, keys |
| Leaked API | Admin ID and login path |
| Server files | Web shell, renamed tool |

---

# Reflection

Each clue only mattered once combined with the next; the challenge rewarded reading everything rather than jumping ahead.

> **Decode → Enumerate → Locate → Restore**

### From a SOC / DFIR POV

- Directory listing left enabled on production is a simple, serious finding
- A renamed but otherwise unchanged admin tool is a strong persistence indicator
- Exposed API endpoints returning full user records belong on every review checklist
