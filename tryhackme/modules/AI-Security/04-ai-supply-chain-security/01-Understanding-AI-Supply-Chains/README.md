# TryHackMe Room: Understanding AI Supply Chains

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Components and attack layers.

---

## Tasks 2-4: Basics

**Q:** Where was SolarWinds code injected?  
**Answer:** `Build Process`  
**Why:** Case.

**Q:** A dependency you never listed?  
**Answer:** `Transitive Dependency`  
**Why:** Pulled in by another.

**Q:** Four components?  
**Answer:** `datasets, dependencies, frameworks, models`  
**Why:** Supply chain.

**Q:** What lets model files run code?  
**Answer:** `Serialised Objects`  
**Why:** Deserialisation.

**Q:** Dominant local LLM format?  
**Answer:** `gguf`  
**Why:** Format.

---

## Tasks 5-7: Layers and practical

**Q:** Layer of pickle attacks?  
**Answer:** `Model Layer`  
**Why:** Layers.

**Q:** Attack level removed by SafeTensors?  
**Answer:** `Serialisation-level`  
**Why:** No code.

**Q:** Backdoor samples are which layer?  
**Answer:** `Data Layer`  
**Why:** Layers.

**Q:** Public package over internal one?  
**Answer:** `Dependency Layer`  
**Why:** Layers.

**Q:** Malicious updates to a trusted repo?  
**Answer:** `Infrastructure Layer`  
**Why:** Layers.

**Q:** Unverified uploader?  
**Answer:** `trustworthy-ai-models`  
**Why:** Static site.

**Q:** Downloads last month?  
**Answer:** `127`  
**Why:** Static site.

**Q:** Verified model's format?  
**Answer:** `SafeTensors`  
**Why:** Model card.
