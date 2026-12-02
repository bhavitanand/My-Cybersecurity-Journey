# TryHackMe Room: Network Discovery Detection

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Recognising internal, external, horizontal and vertical scans.

---

## Tasks 2-3: Discovery

**Q:** What else is scanned to find vulnerabilities?  
**Answer:** `Services`  
**Why:** Versions reveal flaws.

**Q:** Log with internal scanning?  
**Answer:** `log-session-2.csv`  
**Why:** Internal source IP.

**Q:** Entries for the internal scanner?  
**Answer:** `2276`  
**Why:** Filtered count.

**Q:** External scanning IP?  
**Answer:** `203.0.113.25`  
**Why:** Source field.

---

## Task 4: Horizontal vs vertical

**Q:** Range scanned horizontally?  
**Answer:** `203.0.113.0/24`  
**Why:** Many hosts.

**Q:** Host scanned vertically?  
**Answer:** `192.168.230.145`  
**Why:** Many ports on one host.

**Q:** Ports scanned?  
**Answer:** `80, 445, 3389`  
**Why:** Destination ports.

---

## Task 5: Mechanics

**Q:** IP performing the ping sweep?  
**Answer:** `192.168.230.127`  
**Why:** ICMP to many hosts.

**Q:** Scan type by 203.0.113.25?  
**Answer:** `TCP SYN Scan`  
**Why:** Connection state.

**Q:** Any UDP scanning (Y/N)?  
**Answer:** `N`  
**Why:** No such entries.
