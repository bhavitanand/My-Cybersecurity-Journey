# TryHackMe Room: Alert Triage With Elastic

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Following a web attack through to data staging.

---

## Tasks 2-3: Web attack

**Q:** Logs in the time range?  
**Answer:** `1467`  
**Why:** Total hits.

**Q:** client.ip in weblogs?  
**Answer:** `203.0.113.55`  
**Why:** Field value.

**Q:** POSTs to proxyLogon.ecp?  
**Answer:** `3`  
**Why:** Filtered.

**Q:** User-Agent used?  
**Answer:** `python-requests/2.25.1`  
**Why:** Field value.

**Q:** Logs with cmd=?  
**Answer:** `20`  
**Why:** Filtered.

**Q:** Command via errorEE.aspx?  
**Answer:** `hostname`  
**Why:** URL query.

---

## Task 4: Accounts

**Q:** record_id of the 4624 logon?  
**Answer:** `17166`  
**Why:** Event field.

**Q:** process.pid of the Sysmon 1 event?  
**Answer:** `964`  
**Why:** Event field.

**Q:** Event ID for account creation?  
**Answer:** `4720`  
**Why:** Windows event.

**Q:** New account?  
**Answer:** `svc_backup`  
**Why:** Event field.

---

## Task 5: Commands

**Q:** Command adding to Remote Desktop Users?  
**Answer:** `net localgroup "Remote Desktop Users" svc_backup /add`  
**Why:** Command line.

**Q:** record_id of the 4732 event?  
**Answer:** `17254`  
**Why:** Event field.

**Q:** PowerShell command at 05:16:14?  
**Answer:** `net group "Domain Admins" /domain`  
**Why:** Command line.

**Q:** Archive created with Rar.exe?  
**Answer:** `finance_it_archive.rar`  
**Why:** Command line.
