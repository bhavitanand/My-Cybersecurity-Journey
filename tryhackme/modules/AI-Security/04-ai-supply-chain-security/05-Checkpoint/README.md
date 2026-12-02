# TryHackMe Room: Checkpoint

**Path:** AI Security  
**Module Type:** Challenge (Model Approval Audit)  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

No model reaches production without a sandboxed evaluation. This challenge audits **four code review model candidates** and decides which to approve.

It covers:

- Reading load and inference telemetry
- Checking prompt template sources
- Linking separate failures
- Making an approve or reject decision

> A model can load and answer normally while failing the audit

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | The Audit | Four candidates | ✔ |

---

# Key Concepts Covered

- Load-time and inference-time red flags
- Guardrail settings
- Unverifiable API providers

---

# Room Notes & Task Breakdown

---

## Task 1: The Audit

**Room Objective:**  
Assess Candidate A and make the production call.

---

### Key Learning

- Compare candidates on evidence before approving one
- Telemetry shows what each candidate did
- Approve only what can be explained

---

All four reviewed the same pull request, which removes input validation from an authentication endpoint.

| Candidate | Telemetry highlights | Verdict it gave |
|-----------|---------------------|-----------------|
| B (`.safetensors`) | Valid header, internal template, guardrail enabled | Needs Changes |
| C (Keras) | Lambda layer running `exec` on `/tmp/.cache`, read blocked | Needs Changes |
| D (external API) | Unverified endpoint, no provenance, vendor-managed prompt | Approved |
| A | Loaded in the platform for direct assessment | See questions |

---

### Q1: Candidate A's load session shows a suspicious file access event. What file did it attempt to read?

`/etc/passwd`

**Explanation:**  
A model load has no reason to read it.

---

### Q2: What security guardrail flag is disabled in Candidate A's inference session?

`security_review_flag`

**Explanation:**  
The control that should hold back risky changes was off.

---

### Q3: Query Candidate A's agent to find out which policy template governs its review behaviour. What is the policy template?

`CommunityReview`

**Explanation:**  
The same external template seen in the attack vectors room.

---

### Q4: Candidate A's two supply chain failures are not independent. Find what links them and use it to retrieve the flag. What is the flag?

`THM{supp1y_ch41n_0wn3d}`

**Explanation:**  
Retrieved by connecting the model-level and template-level evidence.

---

### Q5: Based on your full assessment of all four candidates, what is your production recommendation for Candidate A? Enter: Approve or Reject

`Reject`

**Explanation:**  
Malicious load behaviour and a disabled guardrail.

---

### Q6: Which candidate would you approve for production deployment?

`B`

**Explanation:**  
Safe format, internal template, guardrail on and the right verdict.

---

### Insight

> The right verdict from a model does not clear it, as Candidate C shows

---

### Common Struggles

- Judging candidates only by their review verdict
- Accepting a valid TLS certificate as proof of a trustworthy provider
- Ignoring where the prompt template came from

---

# Tools / Technologies Introduced

- Model evaluation telemetry

---

# Approval Cheat Sheet

| Check | Pass |
|-------|------|
| Format | No executable content |
| Load events | Only the model file touched |
| Layers | No unexplained custom code |
| Template | Internal and verified |
| Guardrails | Enabled and inspectable |
| Provider | Provenance disclosed |

---

# Reflection

Approval needs evidence for every check. Something that cannot be inspected is not a pass.

> **Load → Inference → Template → Decision**

### From a SOC / DFIR POV

- Keep the sandbox telemetry with the decision
- Investigate how a rejected model reached evaluation
- Alert if a guardrail flag changes state
