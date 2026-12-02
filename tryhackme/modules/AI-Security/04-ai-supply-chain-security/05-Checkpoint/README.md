# TryHackMe Room: Checkpoint

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Challenge: auditing candidate models.

---

## Task 1: Audit

**Q:** File Candidate A tried to read?  
**Answer:** `/etc/passwd`  
**Why:** Load session.

**Q:** Disabled guardrail flag?  
**Answer:** `security_review_flag`  
**Why:** Inference session.

**Q:** Policy template?  
**Answer:** `CommunityReview`  
**Why:** Configuration.

**Q:** Linking flag?  
**Answer:** `THM{supp1y_ch41n_0wn3d}`  
**Why:** Combined evidence.

**Q:** Recommendation for Candidate A?  
**Answer:** `Reject`  
**Why:** Malicious behaviour.

**Q:** Candidate to approve?  
**Answer:** `B`  
**Why:** Audit result.
