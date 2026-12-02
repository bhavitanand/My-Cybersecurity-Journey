# TryHackMe Room: Linux Threat Detection 2

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Discovery, ingress and a cryptominer case.

---

## Tasks 2-3: Discovery

**Q:** systemd-detect-virt output?  
**Answer:** `Amazon`  
**Why:** Cloud detection.

**Q:** Antimalware binary?  
**Answer:** `/var/lib/ultrasec/malscan`  
**Why:** Process list.

**Q:** Script that ran hostname?  
**Answer:** `/home/itsupport/debug.sh`  
**Why:** Auditd.

**Q:** Last discovery command?  
**Answer:** `ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu`  
**Why:** Script run.

**Q:** Script author's email?  
**Answer:** `greg@tryhackme.thm`  
**Why:** Script comments.

---

## Task 4: Motivation

**Q:** Elastic agent source domain?  
**Answer:** `artifacts.elastic.co`  
**Why:** Legitimate download.

**Q:** Path of helper.sh?  
**Answer:** `/var/tmp/helper.sh`  
**Why:** Auditd.

**Q:** More likely malicious download tool here?  
**Answer:** `curl`  
**Why:** Compared both downloads.

---

## Tasks 5-6: Dota3

**Q:** Brute-forcing IP?  
**Answer:** `45.9.148.125`  
**Why:** auth.log.

**Q:** Command listing last logins?  
**Answer:** `last`  
**Why:** Auditd.

**Q:** Strings searched with egrep?  
**Answer:** `ds_agent,falcon,sentinel`  
**Why:** Looking for security tools.

**Q:** Archive sent by SCP?  
**Answer:** `kernupd.tar.gz`  
**Why:** Auditd.

**Q:** Miner command line?  
**Answer:** `nohup /tmp/.apt/kernupd/kernupd`  
**Why:** Auditd.

**Q:** Range scanned for SSH?  
**Answer:** `10.10.12.1-10.10.12.10`  
**Why:** Auditd.
