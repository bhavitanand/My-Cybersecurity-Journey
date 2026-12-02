# TryHackMe Room: Detecting Web Attacks

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Client and server-side attacks in logs, traffic and WAFs.

---

## Tasks 2-3: Attack classes

**Q:** Attacks exploiting user behaviour or device?  
**Answer:** `Client-Side`  
**Why:** Targets the user.

**Q:** Most common client-side attack?  
**Answer:** `XSS`  
**Why:** Script injection.

**Q:** Attacks exploiting web server flaws?  
**Answer:** `Server-Side`  
**Why:** Targets the server.

**Q:** Attack abusing forms to dump a database?  
**Answer:** `SQLi`  
**Why:** SQL injection.

---

## Tasks 4-5: Logs and network

**Q:** Attacker's User-Agent during fuzzing?  
**Answer:** `FFUF v2.1.0`  
**Why:** Access logs.

**Q:** Brute-forced page?  
**Answer:** `/login.php`  
**Why:** Repeated requests.

**Q:** Decoded SQLi payload?  
**Answer:** `%' OR '1'='1`  
**Why:** Always-true condition.

**Q:** Password found by brute force?  
**Answer:** `astrongpassword123`  
**Why:** Visible in traffic.

**Q:** Flag taken from the database?  
**Answer:** `THM{dumped_the_db}`  
**Why:** SQLi response.

---

## Task 6: WAF

**Q:** What do WAFs inspect and filter?  
**Answer:** `Web Requests`  
**Why:** Their job.

**Q:** Rule blocking the BotTHM User-Agent?  
**Answer:** `IF User-Agent CONTAINS "BotTHM" THEN block`  
**Why:** Simple match rule.
