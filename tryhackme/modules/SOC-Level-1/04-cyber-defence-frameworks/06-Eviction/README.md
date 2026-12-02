# TryHackMe Room: Eviction

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Using ATT&CK Navigator to track an APT's techniques.

---

## Task 1: Understand the Adversary

**Q:** Technique used for recon and initial access?  
**Answer:** `Spearphishing link`  
**Why:** Appears under both tactics.

**Q:** Accounts compromised during resource development?  
**Answer:** `Email accounts`  
**Why:** From the group layer.

**Q:** Two user execution techniques?  
**Answer:** `Malicious file and malicious link`  
**Why:** From the group layer.

**Q:** Scripting interpreters to search for?  
**Answer:** `Powershell and Windows Command shell`  
**Why:** From the group layer.

**Q:** Registry keys to monitor for persistence?  
**Answer:** `Registry run keys`  
**Why:** They run at logon.

**Q:** System binary used for proxy execution?  
**Answer:** `Rundll32`  
**Why:** Defence evasion.

**Q:** Discovery technique suggested by tcpdump?  
**Answer:** `Network sniffing`  
**Why:** Captures traffic.

**Q:** Remote services used for lateral movement?  
**Answer:** `SMB/Windows Admin shares`  
**Why:** From the group layer.

**Q:** Likely targeted information repository?  
**Answer:** `Sharepoint`  
**Why:** From the group layer.

**Q:** Proxy types possibly used for C2?  
**Answer:** `external proxy and multi-hop proxy`  
**Why:** From the group layer.
