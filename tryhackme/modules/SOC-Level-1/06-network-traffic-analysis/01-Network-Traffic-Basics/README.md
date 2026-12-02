# TryHackMe Room: Network Traffic Basics

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

What traffic to watch and where it comes from.

---

## Tasks 2-3: Purpose and visibility

**Q:** Technique smuggling C2 commands through DNS?  
**Answer:** `DNS tunneling`  
**Why:** DNS is rarely blocked.

**Q:** Size of the ZIP attachment in bytes?  
**Answer:** `10485760`  
**Why:** From the HTTP response.

**Q:** Attack used to evade an IDS?  
**Answer:** `fragmentation`  
**Why:** Splits payloads across packets.

**Q:** TCP field that helps detect session hijacking?  
**Answer:** `sequence number`  
**Why:** Unexpected jumps stand out.

---

## Tasks 4-5: Sources and observation

**Q:** Category generating the most traffic?  
**Answer:** `endpoint`  
**Why:** User devices.

**Q:** Service contacted before an SMB session?  
**Answer:** `kerberos`  
**Why:** Authentication.

**Q:** What does TLS stand for?  
**Answer:** `Transport Layer Security`  
**Why:** Definition.

**Q:** Flag in the HTTP traffic?  
**Answer:** `THM{FoundTheMalware}`  
**Why:** Scenario 1.

**Q:** Flag in the DNS traffic?  
**Answer:** `THM{C2CommandFound}`  
**Why:** Scenario 2.
