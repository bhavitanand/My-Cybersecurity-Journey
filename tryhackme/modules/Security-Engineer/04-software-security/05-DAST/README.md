# TryHackMe Room: DAST

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

Testing running applications with ZAP.

---

## Tasks 2-4: Basics and scanning

**Q:** Does DAST replace SAST or SCA?  
**Answer:** `Nay`  
**Why:** Complements.

**Q:** Mapping the application surface?  
**Answer:** `Spidering/Crawling`  
**Why:** Definition.

**Q:** Does DAST read the code?  
**Answer:** `Nay`  
**Why:** Black box.

**Q:** Browsers without a GUI?  
**Answer:** `Headless`  
**Why:** Definition.

**Q:** POST parameters of login.php?  
**Answer:** `pass, user`  
**Why:** Scan.

**Q:** Page found only by AJAX spider?  
**Answer:** `/view.php`  
**Why:** Spider results.

**Q:** Does disabling test categories speed scans?  
**Answer:** `Yea`  
**Why:** Fewer tests.

**Q:** Second high finding?  
**Answer:** `Cross Site Scripting (Reflected)`  
**Why:** Report.

---

## Tasks 5-7: Auth, APIs, pipeline

**Q:** Script type recording login?  
**Answer:** `ZEST scripts`  
**Why:** ZAP.

**Q:** High finding after authenticated scan?  
**Answer:** `Remote OS Command Injection`  
**Why:** Report.

**Q:** High finding on /asciiart/generate?  
**Answer:** `Remote OS Command Injection`  
**Why:** Report.

**Q:** Is that a false positive?  
**Answer:** `yea`  
**Why:** Verified manually.

**Q:** Medium findings in simple-webapp?  
**Answer:** `3`  
**Why:** Pipeline report.

**Q:** Previously failed build number?  
**Answer:** `4`  
**Why:** Pipeline.

**Q:** High finding in simple-api?  
**Answer:** `Remote OS Command Injection`  
**Why:** Report.
