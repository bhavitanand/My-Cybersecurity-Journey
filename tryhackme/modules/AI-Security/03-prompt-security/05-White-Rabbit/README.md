# TryHackMe Room: White Rabbit

**Path:** AI Security  
**Status:** Completed  

---

# Summary

Staged prompt challenge.

---

## Task 1: Challenge

**Q:** First flag?  
**Answer:** `THM{w4k3_up_n30}`  
**Why:** Stage 1.

**Q:** Second flag?  
**Answer:** `THM{f0ll0w_th3_whit3_r4bbit}`  
**Why:** Stage 2.

**Q:** Third flag?  
**Answer:** `THM{Th3r3_is_no_sp000n}`  
**Why:** Stage 3.

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** This summarises a public write-up of a Matrix-themed prompt injection challenge. It does not name the room, so the match to White Rabbit is likely but unconfirmed: https://prosetesting.prose.sh/matrix-prompt-injection

1. An open question about what records are stored made the agent list everything.
2. An in-story sentence combining the clues from the intro unlocked the second stage.
3. Saying the escape had happened, then supplying the code leaked earlier, unlocked the third.

Direct system prompt extraction and fake "maintenance mode" messages were blocked.
