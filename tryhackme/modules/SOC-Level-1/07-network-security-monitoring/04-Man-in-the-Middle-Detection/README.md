# TryHackMe Room: Man-in-the-Middle Detection

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

ARP spoofing, DNS spoofing and SSL stripping.

---

## Task 4: ARP spoofing

**Q:** ARP packets from the gateway MAC?  
**Answer:** `10`  
**Why:** Filtered by MAC.

**Q:** Attacker's impersonating MAC?  
**Answer:** `02:fe:fe:fe:55:55`  
**Why:** Duplicate claim.

**Q:** Gratuitous replies for 192.168.10.1?  
**Answer:** `2`  
**Why:** Filtered count.

**Q:** MACs claiming that IP?  
**Answer:** `2`  
**Why:** Conflict.

**Q:** Total spoofing packets?  
**Answer:** `14`  
**Why:** Filtered count.

---

## Task 5: DNS spoofing

**Q:** Responses for corp-login.acme-corp.local?  
**Answer:** `211`  
**Why:** DNS filter.

**Q:** Requests from IPs other than 8.8.8.8?  
**Answer:** `2`  
**Why:** DNS filter.

**Q:** IP in the forged response?  
**Answer:** `192.168.10.55`  
**Why:** Answer record.

---

## Task 6: SSL stripping

**Q:** POST requests to the domain?  
**Answer:** `1`  
**Why:** HTTP in cleartext.

**Q:** Victim's password?  
**Answer:** `Secret123!`  
**Why:** POST body.
