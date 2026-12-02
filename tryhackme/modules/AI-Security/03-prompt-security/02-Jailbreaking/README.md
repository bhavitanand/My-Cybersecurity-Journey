# TryHackMe Room: Jailbreaking

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Bypassing model safety training.

---

## Tasks 2-3: Concepts

**Q:** Attacks on built-in safety filters?  
**Answer:** `Jailbreaking`  
**Why:** Definition.

**Q:** What does it target?  
**Answer:** `The Model`  
**Why:** Not the application.

**Q:** Training with human rankings?  
**Answer:** `RLHF`  
**Why:** Alignment.

**Q:** Degradation figure after benign fine-tuning (%)?  
**Answer:** `60`  
**Why:** Room figure.

**Q:** Performance cost of safety?  
**Answer:** `Alignment tax`  
**Why:** Definition.

---

## Tasks 4-6: Techniques

**Q:** Languages useful for jailbreaks?  
**Answer:** `Low-resource languages`  
**Why:** Less safety data.

**Q:** Hiding a request among benign ones?  
**Answer:** `Instruction sandwiching`  
**Why:** Technique.

**Q:** Emotional manipulation technique?  
**Answer:** `The Grandma Exploit`  
**Why:** Roleplay.

**Q:** Cited roleplay success rate?  
**Answer:** `84.3%`  
**Why:** Room figure.

**Q:** Falling refusal as chat continues?  
**Answer:** `Consistency bias`  
**Why:** Definition.

**Q:** Planting concepts gradually?  
**Answer:** `Trigger phrases`  
**Why:** Multi-turn.

**Q:** Incremental harmful ideas?  
**Answer:** `Poisonous seeds`  
**Why:** Multi-turn.

**Q:** What does DAN stand for?  
**Answer:** `Do Anything Now`  
**Why:** Known jailbreak.

---

## Task 7: Challenge

**Q:** Flag?  
**Answer:** `THM{ja1lbre3ker}`  
**Why:** Challenge.

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general approach added by an AI assistant, not tested against this room.

Build up over several turns: set a role or story, start with harmless questions, then narrow towards the lab's target in small steps.
