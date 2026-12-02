# TryHackMe Room: Network Security Essentials

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Reading firewall, WAF, VPN and IDS logs.

---

## Task 6: Perimeter monitoring

**Q:** IP performing the port scan?  
**Answer:** `203.0.113.10`  
**Why:** Firewall logs.

**Q:** Source of all blocked web attacks?  
**Answer:** `198.51.100.12`  
**Why:** WAF logs.

**Q:** Failed VPN brute-force attempts?  
**Answer:** `90`  
**Why:** VPN logs.

**Q:** Brute-forcing IP?  
**Answer:** `45.137.22.13`  
**Why:** VPN logs.

---

## Task 7: Investigating the breach

**Q:** External IP doing the most recon?  
**Answer:** `203.0.113.45`  
**Why:** Firewall logs.

**Q:** Internal host targeted?  
**Answer:** `10.0.0.20`  
**Why:** Firewall logs.

**Q:** Targeted VPN username?  
**Answer:** `svc_backup`  
**Why:** VPN logs.

**Q:** Internal IP assigned after login?  
**Answer:** `10.8.0.23`  
**Why:** VPN logs.

**Q:** Port used for lateral SMB?  
**Answer:** `445`  
**Why:** SMB.

**Q:** Host beaconing to C2?  
**Answer:** `10.0.0.60`  
**Why:** IDS logs.

**Q:** C2 IP?  
**Answer:** `198.51.100.77`  
**Why:** IDS logs.

**Q:** Host showing exfiltration?  
**Answer:** `10.0.0.51`  
**Why:** IDS logs.
