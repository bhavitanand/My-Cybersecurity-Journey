# TryHackMe Room: Log Analysis with SIEM

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Correlating Windows, Linux and web logs.

---

## Tasks 2-3: SIEM

**Q:** Relating individual events across sources?  
**Answer:** `Correlation`  
**Why:** Definition.

**Q:** Gathering data into one place?  
**Answer:** `Centralisation`  
**Why:** Definition.

**Q:** Converting logs to a common format?  
**Answer:** `Normalisation`  
**Why:** Definition.

**Q:** Source that detects script execution?  
**Answer:** `Host-Based`  
**Why:** Endpoint logs.

---

## Task 4: Windows

**Q:** Connected IP?  
**Answer:** `10.10.114.80`  
**Why:** Network event.

**Q:** Initiating process?  
**Answer:** `SharePoInt.exe`  
**Why:** Look-alike name.

**Q:** Its MD5?  
**Answer:** `770D14FFA142F09730B415506249E7D1`  
**Why:** Sysmon hash.

**Q:** Scheduled task?  
**Answer:** `Office365 Install`  
**Why:** Task event.

---

## Task 5: Linux

**Q:** remote-ssh account creation time?  
**Answer:** `2025-08-12 09:52:57`  
**Why:** Auth logs.

**Q:** User who became root first?  
**Answer:** `jack-brown`  
**Why:** Auth logs.

**Q:** Their login IP?  
**Answer:** `10.14.94.82`  
**Why:** Auth logs.

**Q:** Failed attempts before it?  
**Answer:** `4`  
**Why:** Auth logs.

**Q:** Persistence port?  
**Answer:** `7654`  
**Why:** Persistence entry.

---

## Task 6: Web

**Q:** Most requested URI?  
**Answer:** `/wp-login.php`  
**Why:** Top values.

**Q:** Source IP?  
**Answer:** `10.10.243.134`  
**Why:** Top values.

**Q:** Classification?  
**Answer:** `Brute Force`  
**Why:** Repeated logins.

**Q:** Tool?  
**Answer:** `WPScan`  
**Why:** User-Agent.
