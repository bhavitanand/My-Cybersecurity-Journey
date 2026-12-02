# TryHackMe Room: Data Exfiltration Detection

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Finding exfiltration over DNS, FTP, HTTP and ICMP.

---

## Tasks 3-4: DNS

**Q:** HTTP exfiltration is which technique?  
**Answer:** `Network-based`  
**Why:** Leaves over the network.

**Q:** Suspicious domain?  
**Answer:** `tunnelcorp.net`  
**Why:** DNS traffic.

**Q:** Suspicious tunnelling logs?  
**Answer:** `315`  
**Why:** Filtered count.

**Q:** Local IP sending the most?  
**Answer:** `192.168.1.103`  
**Why:** Top source.

---

## Task 5: FTP

**Q:** Guest account connections?  
**Answer:** `5`  
**Why:** Filtered on USER.

**Q:** Customer file taken by root?  
**Answer:** `customer_data.xlsx`  
**Why:** FTP commands.

**Q:** Internal IP sending the largest payload?  
**Answer:** `192.168.1.105`  
**Why:** Frame length.

**Q:** Flag in the CSV stream?  
**Answer:** `THM{ftp_exfil_hidden_flag}`  
**Why:** Followed the stream.

---

## Tasks 6-7: HTTP and ICMP

**Q:** Compromised host?  
**Answer:** `192.168.1.103`  
**Why:** POST source.

**Q:** HTTP flag?  
**Answer:** `THM{http_raw_3xf1ltr4t10n_succ3ss}`  
**Why:** Request body.

**Q:** ICMP flag?  
**Answer:** `THM{1cmp_3ch0_3xf1ltr4t10n_succ3ss}`  
**Why:** Echo payload.
