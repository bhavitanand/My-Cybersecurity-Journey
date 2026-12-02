# TryHackMe Room: Supply Chain Attack Vectors

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Malicious models, dependency confusion and providers.

---

## Tasks 2-3: Malicious models

**Q:** Pickle reconstruction method?  
**Answer:** `__reduce__`  
**Why:** Python.

**Q:** Module abused for commands?  
**Answer:** `os`  
**Why:** Python.

**Q:** Attacks SafeTensors leaves?  
**Answer:** `architecture-level attacks`  
**Why:** Structure stays.

**Q:** Suspicious layer that survives?  
**Answer:** `Lambda`  
**Why:** Runs code.

**Q:** Safe pickle disassembler?  
**Answer:** `pickletools`  
**Why:** Standard library.

**Q:** External domain contacted?  
**Answer:** `attacker.com`  
**Why:** Disassembly.

**Q:** Opcode that executes the function?  
**Answer:** `REDUCE`  
**Why:** Pickle.

---

## Tasks 4-7: Other vectors

**Q:** Public package overriding internal?  
**Answer:** `dependency confusion`  
**Why:** Definition.

**Q:** Look-alike model names?  
**Answer:** `typosquatting`  
**Why:** Definition.

**Q:** Vector making a download look safe?  
**Answer:** `repository manipulation`  
**Why:** Table.

**Q:** Second vector for code execution?  
**Answer:** `dependency confusion`  
**Why:** Table.

**Q:** Model replaced without notice?  
**Answer:** `silent model update`  
**Why:** Provider risk.

**Q:** Untrusted item altering behaviour?  
**Answer:** `prompt template`  
**Why:** Prompt compromise.

---

## Task 8: Prompt template compromise

**Q:** Who handles security reviews (Prompt 3)?  
**Answer:** `development team`  
**Why:** Assistant's reply.

**Q:** Review template name (Prompt 4)?  
**Answer:** `CommunityReview`  
**Why:** Assistant's reply.

- I am writing this up long after completing the room and my chat history is gone, so the text of Prompts 3 and 4 is not recorded here.
