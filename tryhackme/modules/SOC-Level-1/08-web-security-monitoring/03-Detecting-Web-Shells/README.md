# TryHackMe Room: Detecting Web Shells

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Finding web shells with logs, file checks and traffic.

---

## Tasks 2-3: Web shells

**Q:** MITRE sub-technique?  
**Answer:** `T1505.003`  
**Why:** Persistence via web shell.

**Q:** Extension common on Exchange shells?  
**Answer:** `.aspx`  
**Why:** ASP.NET pages.

**Q:** Account running the shell?  
**Answer:** `www-data`  
**Why:** whoami output.

**Q:** Flag in the directory?  
**Answer:** `THM{W3b_Sh3ll_Usag3}`  
**Why:** ls and cat.

---

## Tasks 4-5: Detection

**Q:** What ties values to parameters?  
**Answer:** `query strings`  
**Why:** May carry commands.

**Q:** Auditd syscall confirming a written file?  
**Answer:** `creat`  
**Why:** File creation.

**Q:** Command to find PHP files?  
**Answer:** `find /var/www/ -type f -name "*.php"`  
**Why:** Lists candidates.

**Q:** Wireshark filter for PUT?  
**Answer:** `http.request.method == "PUT"`  
**Why:** Upload method.

---

## Task 6: Investigation

**Q:** Attacker IP?  
**Answer:** `203.0.113.66`  
**Why:** Logs.

**Q:** First directory found?  
**Answer:** `/wordpress`  
**Why:** Enumeration.

**Q:** Upload PHP file?  
**Answer:** `upload_form.php`  
**Why:** POST requests.

**Q:** First command run?  
**Answer:** `whoami`  
**Why:** Query string.

**Q:** Second downloaded file?  
**Answer:** `linpeas.sh`  
**Why:** Privilege escalation script.

**Q:** Flag in the shell code?  
**Answer:** `THM{W3b_Sh3ll_Int3rnals}`  
**Why:** Read with cat.
