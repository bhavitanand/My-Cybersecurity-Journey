# TryHackMe Room: SAST

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

Manual and automated code review.

---

## Tasks 2-3: Review

**Q:** Does automation replace manual review?  
**Answer:** `nay`  
**Why:** Complements it.

**Q:** Faster review?  
**Answer:** `Automated`  
**Why:** Tooling.

**Q:** More thorough review?  
**Answer:** `Manual`  
**Why:** Human context.

**Q:** Function used in the project?  
**Answer:** `include()`  
**Why:** Source search.

**Q:** Instances found?  
**Answer:** `9`  
**Why:** Count.

**Q:** Vulnerable file?  
**Answer:** `view.php`  
**Why:** Review.

**Q:** Vulnerable LFI line?  
**Answer:** `22`  
**Why:** Review.

---

## Tasks 4-6: Tools

**Q:** Does SAST need a running app?  
**Answer:** `nay`  
**Why:** Reads code.

**Q:** Analysis flagging dead code?  
**Answer:** `structural analysis`  
**Why:** Type.

**Q:** Analysis for config flaws?  
**Answer:** `configuration analysis`  
**Why:** Type.

**Q:** Grep-like analysis?  
**Answer:** `semantic analysis`  
**Why:** Type.

**Q:** Reporting a flaw that is not there?  
**Answer:** `false positive`  
**Why:** Definition.

**Q:** Problems after annotating (Psalm)?  
**Answer:** `9`  
**Why:** Tool output.

**Q:** Semgrep total problems?  
**Answer:** `27`  
**Why:** Tool output.

**Q:** Problems in showrecipe.inc.php?  
**Answer:** `8`  
**Why:** Tool output.

**Q:** Rule ID?  
**Answer:** `echoed-request`  
**Why:** Tool output.

**Q:** Vulnerability for that ID?  
**Answer:** `cross-site scripting`  
**Why:** Meaning.
