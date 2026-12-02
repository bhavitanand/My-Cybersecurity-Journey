# TryHackMe Room: Benign

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Challenge: identify an infected host in Splunk.

---

## Task 2: Investigation

**Q:** Logs from March 2022?  
**Answer:** `13959`  
**Why:** Time filter.

**Q:** Imposter account?  
**Answer:** `Amel1a`  
**Why:** Look-alike name.

**Q:** HR user running scheduled tasks?  
**Answer:** `Chris.fort`  
**Why:** Process events.

**Q:** User who used a LOLBIN to download?  
**Answer:** `haroon`  
**Why:** Process events.

**Q:** Executable used?  
**Answer:** `certutil.exe`  
**Why:** Command line.

**Q:** Execution date?  
**Answer:** `2022-03-04`  
**Why:** Event time.

**Q:** Site contacted?  
**Answer:** `controlc.com`  
**Why:** Command line.

**Q:** Saved file?  
**Answer:** `benign.exe`  
**Why:** Command line.

**Q:** Pattern in the file?  
**Answer:** `THM{KJ&*H^B0}`  
**Why:** File content.

**Q:** Full URL?  
**Answer:** `https://controlc.com/e4d11035`  
**Why:** Command line.
