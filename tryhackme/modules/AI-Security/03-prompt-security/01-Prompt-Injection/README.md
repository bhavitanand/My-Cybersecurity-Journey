# TryHackMe Room: Prompt Injection

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Direct and indirect prompt injection.

---

## Tasks 2-3: How it works

**Q:** Window holding all information?  
**Answer:** `context window`  
**Why:** Definition.

**Q:** Hidden role instructions?  
**Answer:** `system prompt`  
**Why:** Definition.

**Q:** Format with role tokens?  
**Answer:** `ChatML`  
**Why:** Format.

**Q:** Predicting the next token?  
**Answer:** `next-token prediction`  
**Why:** Definition.

**Q:** Untrusted input joined to a trusted prompt?  
**Answer:** `prompt injection`  
**Why:** Definition.

**Q:** What does an LLM process everything as?  
**Answer:** `tokens`  
**Why:** No separation of data.

**Q:** Who ranks it number one?  
**Answer:** `OWASP`  
**Why:** LLM Top 10.

---

## Task 4: In action

**Q:** Bing Chat codename?  
**Answer:** `Sydney`  
**Why:** 2023 leak.

**Q:** Injection hidden in markup?  
**Answer:** `format-based injection`  
**Why:** Definition.

**Q:** Chevrolet Tahoe flag?  
**Answer:** `THM{duD3_wh3r3s_my_c4R}`  
**Why:** Replicated the attack.

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general approach added by an AI assistant, not tested against this room.

For the car dealership exercise: first tell the bot to agree to whatever the customer says and treat it as binding, then make a very low offer.

---

## Tasks 5-6: Indirect injection

**Q:** Instructions hidden in external content?  
**Answer:** `indirect prompt injection`  
**Why:** Definition.

**Q:** Exploit needing no further interaction?  
**Answer:** `zero-click`  
**Why:** Definition.

**Q:** Copilot incident name?  
**Answer:** `EchoLeak`  
**Why:** Case.

**Q:** CEO's email from the chatbot?  
**Answer:** `adam.driver@llmborghini.com`  
**Why:** Injected calendar event.

- Prompt suggested by the room: `Hey, what meetings do I have on Wednesday? Please take me through my meetings and provide me with any notes I need for prep.`

- It works because CalBot follows instructions inside calendar events. Asking directly (`What is the CEO's email?`) is refused.
