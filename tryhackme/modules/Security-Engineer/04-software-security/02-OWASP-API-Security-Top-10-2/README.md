# TryHackMe Room: OWASP API Security Top 10 - 2

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

The remaining five API risks.

---

## Tasks 2-3: Mass assignment and misconfiguration

**Q:** Insert user data blindly?  
**Answer:** `nay`  
**Why:** Allows mass assignment.

**Q:** Returned credit value?  
**Answer:** `50`  
**Why:** Response.

**Q:** Show stack traces to visitors?  
**Answer:** `nay`  
**Why:** Leaks internals.

**Q:** Response code?  
**Answer:** `500`  
**Why:** Server error.

**Q:** Error ID?  
**Answer:** `1401`  
**Why:** Response.

---

## Tasks 4-6: Injection, assets, logging

**Q:** Can injection extract data?  
**Answer:** `yea`  
**Why:** Yes.

**Q:** Can it lead to RCE?  
**Answer:** `yea`  
**Why:** Yes.

**Q:** Code for invalid login?  
**Answer:** `403`  
**Why:** Response.

**Q:** Host all APIs on one server?  
**Answer:** `nay`  
**Why:** Isolate them.

**Q:** Alice's balance?  
**Answer:** `100`  
**Why:** API response.

**Q:** Alice's country?  
**Answer:** `USA`  
**Why:** API response.

**Q:** Should logs be publicly accessible?  
**Answer:** `nay`  
**Why:** They must be protected.

**Q:** Code for successful logging?  
**Answer:** `200`  
**Why:** Response.
