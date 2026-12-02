# TryHackMe Room: Detecting Web DDoS

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Recognising and defending against denial of service.

---

## Tasks 2-3: Concepts

**Q:** Attacks disrupting availability?  
**Answer:** `Denial-of-Service`  
**Why:** Definition.

**Q:** Network of compromised machines?  
**Answer:** `Botnet`  
**Why:** Used for DDoS.

**Q:** Motive of making customers lose confidence?  
**Answer:** `Reputational Damage`  
**Why:** Definition.

**Q:** Likely motive of the 2023 Microsoft DDoS?  
**Answer:** `Hacktivism`  
**Why:** Politically driven.

---

## Task 4: Logs

**Q:** Attacker IP?  
**Answer:** `203.12.23.195`  
**Why:** Top source.

**Q:** Targeted page?  
**Answer:** `/login`  
**Why:** Repeated.

**Q:** Error code for legitimate users?  
**Answer:** `503`  
**Why:** Service unavailable.

---

## Task 5: SIEM

**Q:** Most requested URI?  
**Answer:** `/search`  
**Why:** Top values.

**Q:** Top client IP?  
**Answer:** `203.0.113.7`  
**Why:** Top values.

**Q:** Botnet IP count?  
**Answer:** `60`  
**Why:** Distinct sources.

**Q:** Most common User-Agent?  
**Answer:** `Java/1.8.0_181`  
**Why:** Top values.

**Q:** Peak requests per second?  
**Answer:** `207`  
**Why:** Timechart.

**Q:** First legitimate IP to get 503?  
**Answer:** `10.10.0.27`  
**Why:** Sorted by time.

---

## Task 6: Defence

**Q:** Puzzle challenge that blocks bots?  
**Answer:** `CAPTCHA`  
**Why:** Human check.

**Q:** CDN feature spreading traffic?  
**Answer:** `Load-balancing`  
**Why:** Prevents overload.
