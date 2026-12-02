# TryHackMe Room: Securing the AI Supply Chain

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Safe formats, verification, scanning and SBOMs.

---

## Tasks 2-4: Verification

**Q:** Hugging Face's safe format?  
**Answer:** `SafeTensors`  
**Why:** Replaces pickle.

**Q:** PyTorch safe loading parameter?  
**Answer:** `weights_only=True`  
**Why:** Blocks code.

**Q:** First acquisition step?  
**Answer:** `Quarantine`  
**Why:** Isolate first.

**Q:** File failing its hash?  
**Answer:** `model_review_v2.pkl`  
**Why:** Checksums.

**Q:** Type returned instead of a model?  
**Answer:** `int`  
**Why:** Telemetry.

---

## Tasks 5-7: Scanning and architecture

**Q:** Trail of Bits pickle analyser?  
**Answer:** `Fickling`  
**Why:** Tool.

**Q:** ModelScan severity for os.system?  
**Answer:** `CRITICAL`  
**Why:** Tool.

**Q:** Layers in the compromised model?  
**Answer:** `5`  
**Why:** Inspection.

**Q:** Suspicious Lambda layer?  
**Answer:** `manipulate_output`  
**Why:** Inspection.

---

## Tasks 8-9: Dependencies and providers

**Q:** Specifying versions?  
**Answer:** `Version Pinning`  
**Why:** Reproducible.

**Q:** Dependency vulnerability scanner?  
**Answer:** `pip-audit`  
**Why:** Tool.

**Q:** OWASP SBOM format?  
**Answer:** `CycloneDX`  
**Why:** Standard.

**Q:** Detecting silent updates?  
**Answer:** `Behavioural Baseline`  
**Why:** Compare behaviour.

**Q:** What to control like code?  
**Answer:** `System Prompts`  
**Why:** Review changes.

**Q:** Provider named by Config B?  
**Answer:** `TryTrainML`  
**Why:** Config.
