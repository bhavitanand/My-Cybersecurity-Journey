# TryHackMe Room: Linux Threat Detection 3

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Reverse shells, privilege escalation and persistence.

---

## Task 2: Reverse shells

**Q:** Output after the ping results?  
**Answer:** `svctrypingme`  
**Why:** Command injection.

**Q:** Flag from the reverse shell attempt?  
**Answer:** `THM{revshells_practitioner!}`  
**Why:** App response.

**Q:** IP that spawned a similar shell?  
**Answer:** `10.14.105.255`  
**Why:** Logs.

---

## Task 3: Privilege escalation

**Q:** Command searching for "pass"?  
**Answer:** `grep -iR pass .`  
**Why:** Hunting credentials.

**Q:** Escalation command?  
**Answer:** `su root`  
**Why:** Switch user.

**Q:** Root password in .env?  
**Answer:** `nGql1pQkGa`  
**Why:** Lab credential file.

---

## Tasks 4-5: Persistence

**Q:** Service malware flag?  
**Answer:** `THM{hidden_penguin!}`  
**Why:** Ran the sample.

**Q:** Cron malware flag?  
**Answer:** `THM{ressurect_on_reboot!}`  
**Why:** Ran the sample.

**Q:** User added to sudo?  
**Answer:** `koichi`  
**Why:** Auth logs.

**Q:** File changed for SSH key persistence?  
**Answer:** `/root/.ssh/authorized_keys`  
**Why:** Attacker's key added.

---

## Task 6: Recap

**Q:** Does Linux ransomware exist?  
**Answer:** `Yea`  
**Why:** It affects organisations.

**Q:** Learn Linux threats even if on Windows?  
**Answer:** `Yea`  
**Why:** Networks are mixed.
