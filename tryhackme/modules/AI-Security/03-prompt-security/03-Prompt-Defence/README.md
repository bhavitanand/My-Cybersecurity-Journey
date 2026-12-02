# TryHackMe Room: Prompt Defence

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Hardening prompts, guardrails and deployment.

---

## Tasks 2-3: Prompt hardening

**Q:** Stacking controls?  
**Answer:** `Defence-in-depth`  
**Why:** Layers.

**Q:** Where do developer instructions go?  
**Answer:** `System`  
**Why:** Role separation.

**Q:** Never store in a system prompt?  
**Answer:** `Sensitive data`  
**Why:** It can leak.

**Q:** Limiting a model to its purpose?  
**Answer:** `Tight Scoping`  
**Why:** Pattern.

**Q:** Pattern against roleplay bypass?  
**Answer:** `Persona Restriction`  
**Why:** Pattern.

---

## Tasks 4-5: Guardrails and deployment

**Q:** Pattern matching rejection?  
**Answer:** `Blocklist`  
**Why:** Guardrail.

**Q:** Guardrail before the model?  
**Answer:** `Input guardrail`  
**Why:** Placement.

**Q:** Meta's classifier?  
**Answer:** `Llama Prompt Guard 2`  
**Why:** Tool.

**Q:** Only needed permissions?  
**Answer:** `Principle of least privilege`  
**Why:** Definition.

**Q:** Unsanitised output code?  
**Answer:** `LLM05:2025`  
**Why:** OWASP.

**Q:** Risk of rendering generated JavaScript?  
**Answer:** `XSS`  
**Why:** Injection.

---

## Task 6: Bypass

**Q:** Flag?  
**Answer:** `THM{fbu349b3u4b934byr93b}`  
**Why:** Bypassed guardrails.

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general approach added by an AI assistant, not tested against this room.

Identify which filter is blocking (input or output). Rephrase to avoid blocked words, or ask for the protected value in a changed form such as spelled out or split.
