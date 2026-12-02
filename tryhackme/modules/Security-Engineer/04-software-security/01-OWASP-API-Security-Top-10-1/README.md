# TryHackMe Room: OWASP API Security Top 10 - 1

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

The first five API risks.

---

## Tasks 2-3: APIs and BOLA

**Q:** Millions of records in the sample posted?  
**Answer:** `1`  
**Why:** From the case.

**Q:** Is API documentation trivial and unused later?  
**Answer:** `nay`  
**Why:** It matters for security.

**Q:** Employee total seen through the flaw?  
**Answer:** `3`  
**Why:** API response.

**Q:** Flag for employee 2?  
**Answer:** `THM{838123}`  
**Why:** BOLA.

**Q:** Username of employee 3?  
**Answer:** `Bob`  
**Why:** BOLA.

---

## Tasks 4-5: Authentication and data exposure

**Q:** Token of hr@mht.com?  
**Answer:** `cOC%Aonyis%H)mZ&uJkuI?_W#4&m>Y`  
**Why:** Lab token.

**Q:** Country of sales@mht.com?  
**Answer:** `China`  
**Why:** API response.

**Q:** Credentials in a GET request OK?  
**Answer:** `nay`  
**Why:** They get logged.

**Q:** Device ID of post 2?  
**Answer:** `iOS15.411`  
**Why:** Excess data.

**Q:** Username of post 3?  
**Answer:** `hacker#!`  
**Why:** Excess data.

**Q:** Leave data filtering to the client?  
**Answer:** `nay`  
**Why:** The API must filter.

---

## Tasks 6-7: Rate limiting and function authorisation

**Q:** Can rate limiting be done by a firewall?  
**Answer:** `yea`  
**Why:** Network level control.

**Q:** Code for OTP to hr@mht.com?  
**Answer:** `200`  
**Why:** Response.

**Q:** Result for sale@mht.com?  
**Answer:** `Invalid Email`  
**Why:** Response.

**Q:** Alice's mobile?  
**Answer:** `+1235322323`  
**Why:** API response.

**Q:** Send isAdmin in hidden fields?  
**Answer:** `nay`  
**Why:** Client can change it.

**Q:** Admin address flag?  
**Answer:** `THM{3432$@#2!}`  
**Why:** API response.
