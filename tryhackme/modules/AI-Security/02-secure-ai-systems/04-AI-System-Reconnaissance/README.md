# TryHackMe Room: AI System Reconnaissance

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Finding and enumerating AI services.

---

## Tasks 2-3: Discovery

**Q:** HTTP service on port 8888?  
**Answer:** `10.10.45.20`  
**Why:** Scan.

**Q:** Default MLflow port?  
**Answer:** `5000`  
**Why:** Default.

**Q:** NVIDIA header?  
**Answer:** `NV-Status`  
**Why:** Response header.

**Q:** gRPC inference service?  
**Answer:** `inference.GRPCInferenceService`  
**Why:** Reflection.

---

## Tasks 4-6: Enumeration and detection

**Q:** Endpoint for artifact location?  
**Answer:** `/api/2.0/mlflow/model-versions/search`  
**Why:** MLflow API.

**Q:** MLflow password in the notebook?  
**Answer:** `Cyphira-MLfl0w-2024!`  
**Why:** Lab credential.

**Q:** ATLAS ID for exposed dependencies?  
**Answer:** `AML.T0010`  
**Why:** Supply chain.

**Q:** Tactic ID for the activities?  
**Answer:** `AML.TA0002`  
**Why:** Reconnaissance.

**Q:** Tool matching the access pattern?  
**Answer:** `MLOKit`  
**Why:** Detection.

**Q:** Quick win for MLflow?  
**Answer:** `Enable MLflow authentication`  
**Why:** Hardening.
