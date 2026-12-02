# TryHackMe Room: Linux Logging for SOC

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Text logs, auth logs and auditd.

---

## Tasks 2-3: Text logs

**Q:** Time server contacted?  
**Answer:** `ntp.ubuntu.com`  
**Why:** syslog.

**Q:** Yama kernel message?  
**Answer:** `Becoming mindful.`  
**Why:** syslog.

**Q:** IP failing SSH on many users?  
**Answer:** `10.14.94.82`  
**Why:** auth.log.

**Q:** User added to sudo?  
**Answer:** `xerxes`  
**Why:** auth.log.

---

## Tasks 4-6: Other logs and auditd

**Q:** Installed unzip version?  
**Answer:** `6.0-28ubuntu4.1`  
**Why:** Package logs.

**Q:** Flag in bash history?  
**Answer:** `THM{note_to_remember}`  
**Why:** History file.

**Q:** Syscall that runs a program?  
**Answer:** `execve`  
**Why:** Linux syscall.

**Q:** Can programs bypass syscalls?  
**Answer:** `Nay`  
**Why:** Kernel mediates access.

**Q:** When was the secret file accessed?  
**Answer:** `08/13/25 18:36:54`  
**Why:** Key file_thmsecret.

**Q:** File downloaded with wget?  
**Answer:** `naabu_2.3.5_linux_amd64.zip`  
**Why:** Key proc_wget.

**Q:** Range scanned?  
**Answer:** `192.168.50.0/24`  
**Why:** Auditd command line.
