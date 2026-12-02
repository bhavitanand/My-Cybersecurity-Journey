# TryHackMe Room: Prompt Engineering

**Path:** AI Security  
**Status:** Completed  

---

# Summary

How LLMs read prompts and how to write them.

---

## Tasks 2-3: Fundamentals

**Q:** Smallest text units?  
**Answer:** `Tokens`  
**Why:** Definition.

**Q:** Setting for near deterministic output?  
**Answer:** `Temperature`  
**Why:** Set to 0.0.

**Q:** Cumulative probability sampling?  
**Answer:** `Top-p`  
**Why:** Definition.

**Q:** Model's working memory?  
**Answer:** `Context window`  
**Why:** Measured in tokens.

**Q:** Prompt part for response structure?  
**Answer:** `Output Format`  
**Why:** Anatomy.

**Q:** Limits on the response?  
**Answer:** `Constraints`  
**Why:** Anatomy.

**Q:** Background information?  
**Answer:** `Context`  
**Why:** Anatomy.

**Q:** Core command?  
**Answer:** `Instruction`  
**Why:** Anatomy.

---

## Tasks 4-6: Techniques

**Q:** Persistent developer prompt?  
**Answer:** `System prompt`  
**Why:** Definition.

**Q:** Priority between system and user?  
**Answer:** `Instruction hierarchy`  
**Why:** Definition.

**Q:** Step-by-step reasoning technique?  
**Answer:** `Chain-of-Thought`  
**Why:** 2022 research.

**Q:** No examples given?  
**Answer:** `Zero-shot`  
**Why:** Definition.

**Q:** Reusable prompt structure?  
**Answer:** `Prompt templates`  
**Why:** Definition.

**Q:** Phrase triggering zero-shot CoT?  
**Answer:** `Let's think step by step`  
**Why:** Trigger phrase.

**Q:** Challenge flag?  
**Answer:** `THM{Pr0mpt_3ng1neer}`  
**Why:** Challenge.

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general approach added by an AI assistant, not tested against this room.

State the instruction, context, output format and constraints explicitly, then refine one of them at a time based on the reply.
