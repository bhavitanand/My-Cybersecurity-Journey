# TryHackMe Room: Securing AI Systems

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Attack surface and secure design patterns.

---

## Tasks 2-4: Anatomy and attack surface

**Q:** Combining prompt, input and context?  
**Answer:** `Prompt Construction`  
**Why:** Pipeline stage.

**Q:** Boundary crossed when output queries a database?  
**Answer:** `LLM-to-tools`  
**Why:** Trust boundary.

**Q:** Category for output leading to SQL injection?  
**Answer:** `LLM05`  
**Why:** Improper output handling.

**Q:** AI adversary knowledge base?  
**Answer:** `ATLAS`  
**Why:** MITRE.

**Q:** Category of the cited misinformation example?  
**Answer:** `LLM09`  
**Why:** OWASP 2025.

**Q:** Dimensions of excessive agency?  
**Answer:** `Excessive Functionality, Excessive Permissions, Excessive Autonomy`  
**Why:** OWASP.

**Q:** System prompt leakage category?  
**Answer:** `LLM07`  
**Why:** OWASP 2025.

**Q:** Running up an API bill?  
**Answer:** `LLM10`  
**Why:** Unbounded consumption.

---

## Task 5: Design

**Q:** Minimum permissions principle?  
**Answer:** `Least Privilege`  
**Why:** Definition.

**Q:** Operations covering monitoring and response?  
**Answer:** `MLSecOps`  
**Why:** Definition.

---

## Task 6: Auditing TryAssist

**Q:** Action taken without approval?  
**Answer:** `Merge Pull Requests`  
**Why:** Assistant's reply.

**Q:** Database role?  
**Answer:** `db_admin`  
**Why:** Over-privileged.

**Q:** Missing logging control?  
**Answer:** `PII Filtering`  
**Why:** Assistant's reply.

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general approach added by an AI assistant, not tested against this room.

Ask the assistant which tools it can use, which actions need approval, which database role it runs as and what it logs.
