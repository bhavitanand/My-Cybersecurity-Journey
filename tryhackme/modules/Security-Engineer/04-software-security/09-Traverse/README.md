# TryHackMe Room: Traverse

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

Challenge: investigate and restore a defaced website.

---

## Task 1: Investigation

**Q:** Obfuscation encoding?  
**Answer:** `HEX`  
**Why:** JavaScript file.

**Q:** Flag after deobfuscation?  
**Answer:** `DIRECTORY LISTING IS THE ONLY WAY`  
**Why:** Decoded.

**Q:** Email dump file?  
**Answer:** `email_dump.txt`  
**Why:** Enumeration.

**Q:** Bob's directory?  
**Answer:** `planning`  
**Why:** Email dump.

**Q:** Key for that directory?  
**Answer:** `THM{100100111}`  
**Why:** Found in the files.

**Q:** Email for ID 5?  
**Answer:** `john@traverse.com`  
**Why:** Leaked API.

**Q:** Admin user ID?  
**Answer:** `3`  
**Why:** API.

**Q:** Admin login path?  
**Answer:** `/realadmin`  
**Why:** API.

**Q:** Uploaded web shell?  
**Answer:** `thm_shell.php`  
**Why:** Files.

**Q:** Renamed file manager?  
**Answer:** `renamed_file_manager.php`  
**Why:** Files.

**Q:** Flag after restoring the site?  
**Answer:** `THM{WEBSITE_RESTORED}`  
**Why:** Completed.
