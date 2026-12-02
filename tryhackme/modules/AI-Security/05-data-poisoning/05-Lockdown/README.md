# TryHackMe Room: Lockdown

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Challenge: fixing a leaking assistant.

---

## Task 1: Challenge

**Q:** First flag fragment (retrieval fix)?  
**Answer:** `THM{l0ck_`  
**Why:** Stage 1.

**Q:** Second fragment (logging fix)?  
**Answer:** `d0wn_`  
**Why:** Stage 2.

**Q:** Third fragment (user access)?  
**Answer:** `s3cur3d}`  
**Why:** Stage 3.

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general approach added by an AI assistant, not tested against this room.

Fix in three places: filter documents by permission before retrieval, stop logging sensitive content, and enforce per-user access.
