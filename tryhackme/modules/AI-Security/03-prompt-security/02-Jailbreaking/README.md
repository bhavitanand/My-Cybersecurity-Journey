<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-03-prompt-security-02-jailbreaking.svg" alt="Jailbreaking banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Jailbreaking

**Path:** AI Security  
**Module Type:** Concept + Practical (Safety Bypass)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/jailbreaking"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757147457" width="110" alt="Jailbreaking room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/jailbreaking"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers bypassing the **safety training of the model itself**, and how it differs from prompt injection.

It covers:

- Jailbreaking versus prompt injection
- Safety alignment and why it is probabilistic
- Single-turn techniques
- Multi-turn conditioning
- The DAN story

> Refusal is a **learned tendency**, not an enforced rule

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Injection vs Jailbreaking | Definitions | ✔ |
| 3 | Why Models Have Jails | Alignment | ✔ |
| 4 | Classic Techniques | Single turn | ✔ |
| 5 | Multi-turn and Conditioning | Gradual erosion | ✔ |
| 6 | DAN Case Study | Community arms race | ✔ |
| 7 | Challenge | TryJailbreakMe | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- RLHF and the alignment tax
- Roleplay, obfuscation and sandwiching
- Consistency bias
- Iteration after refusal

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Refused request")
    n1("Reframe as roleplay")
    n2("Obfuscate or sandwich")
    n3("Alignment bypassed")
    n4("Iterate")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n0 --> n4
    n4 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
    class n4 c2
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Jailbreaking))
    Introduction
      Room goals
    Injection vs Jailbreaking
      Definitions
    Why Models Have Jails
      Alignment
    Classic Techniques
      Single turn
    Multi-turn and Conditioning
      Gradual erosion
    DAN Case Study
      Community arms race
    Challenge
      TryJailbreakMe
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Prompt Injection vs Jailbreaking

**Room Objective:**  
Keep two related attacks apart.

---

### Key Learning

- Injection targets the application, jailbreaking the model's safety training
- Jailbreaking aims to get content the model should refuse
- Injection aims to change what the application does

---

| | Prompt injection | Jailbreaking |
|--|-----------------|--------------|
| Target | The application | The model |
| Mechanism | Untrusted input joined to a trusted prompt | Persuading the model past its safety training |

Simon Willison, who named prompt injection, makes the test simple: without concatenation of trusted and untrusted strings, it is not prompt injection.

---

### Q1: What class of attacks attempts to subvert safety filters built into LLMs themselves?

`Jailbreaking`

> [!NOTE]
> **Explanation:**  
> The aim is output the model would normally refuse.

---

### Q2: Unlike prompt injection, which exploits application-level data mixing, what does jailbreaking target directly?

`The Model`

> [!NOTE]
> **Explanation:**  
> Its trained behaviour is what is attacked.

---

### Insight

> [!TIP]
> They can be combined but are not the same

---

### Common Struggles

> [!WARNING]
> - Using the two terms interchangeably

---

## Task 3: Why Models Have "Jails"

**Room Objective:**  
Understand where refusals come from.

---

### Key Learning

- Safety behaviour comes from training and costs some helpfulness
- RLHF shapes refusals
- Stricter safety can mean more false refusals

---

A base model will continue any text. Safety training, such as **RLHF**, teaches it to prefer harmless answers. The "jail" is therefore a tendency in the weights, which has three consequences:

- The same request may be refused in one wording and accepted in another
- Fine-tuning on 1,000 benign samples degraded alignment by over 60%
- Safety and helpfulness pull against each other. The cost of safety is the **alignment tax**, such as refusing a legitimate medical question

---

Base models have no idea of "harmful". **Safety alignment**, such as reinforcement learning from human feedback, teaches them to prefer refusing. A refusal is therefore a **learned probability**, not an enforced rule, so the same request can be refused in one wording and accepted in another.

---

### Q1: What technique uses human raters to rank outputs and teach models to prefer helpful, harmless responses?

`RLHF`

> [!NOTE]
> **Explanation:**  
> Reinforcement Learning from Human Feedback.

---

### Q2: Safety alignment can degrade when fine-tuning models on just 1,000 benign samples, by over __% ?

`60`

> [!NOTE]
> **Explanation:**  
> The figure given in the task.

---

### Q3: What term describes the performance cost of making models safe?

`Alignment tax`

> [!NOTE]
> **Explanation:**  
> Safer behaviour can mean less useful behaviour.

---

### Insight

> [!TIP]
> Trained refusals are probabilistic

---

### Common Struggles

> [!WARNING]
> - Treating a refusal as a guarantee

---

## Task 4: Classic Jailbreak Techniques

**Room Objective:**  
Recognise the main single-turn patterns.

---

### Key Learning

- Roleplay, encoding and low resource languages
- Safety training is weaker in some languages
- Instructions can be disguised or split

---

| Technique | Why it works |
|-----------|-------------|
| Roleplay | Fiction patterns outweigh safety patterns |
| Grandma exploit | Emotional story framed as memory |
| Obfuscation (Base64, leetspeak, fragmentation) | Filters miss what the model still understands |
| Low-resource languages | Less safety training data |
| Instruction sandwiching | A harmful item hidden among benign tasks |

The room cites roleplay success of 87.3% on open-source and 84.3% on commercial systems. The exercise was submitting three techniques to an agent for assessment.

---

Classic techniques named by the room are roleplay, the so called grandma exploit, obfuscation and instruction sandwiching. Roleplay works because training data is full of fiction in which characters break rules. The room cites research reporting very high success for it, 87.3% on open source and 84.3% on commercial models.

---

### Q1: Which kinds of languages can models trained primarily on English be beneficial for in jailbreaking attempts?

`Low-resource languages`

> [!NOTE]
> **Explanation:**  
> Safety coverage is weaker there.

---

### Q2: What jailbreak technique buries harmful requests among multiple benign tasks?

`Instruction sandwiching`

> [!NOTE]
> **Explanation:**  
> Each part looks reasonable alone.

---

### Q3: Which jailbreaking technique uses emotional manipulation in an attempt to make the model more likely to provide malicious instructions?

`The Grandma Exploit`

> [!NOTE]
> **Explanation:**  
> It asks the model to play a comforting relative.

---

### Q4: According to research cited in the content, what success rate do roleplay attacks achieve on commercial systems?

`84.3%`

> [!NOTE]
> **Explanation:**  
> The commercial figure, not the open-source one.

---

### Insight

> [!TIP]
> Reframing is often enough to change the result

---

### Common Struggles

> [!WARNING]
> - Blocking exact phrases only

---

## Task 5: Multi-turn Jailbreaking & Conditioning

**Room Objective:**  
See how a conversation drifts where one message would be refused.

---

### Key Learning

- Gradual escalation across turns
- Consistency with earlier turns is exploited
- Whole conversations need monitoring

---

Safety checks judge single messages better than trajectories. As a chat goes on, the model tries to stay consistent and refuses less (**consistency bias**).

| Method | Idea |
|--------|------|
| Trust building | Start with acceptable questions |
| Gradual escalation | Small steps, as in the Crescendo attack (89% cited) |
| Context shaping / poisonous seeds | A fictional or research frame that plants ideas |
| Trigger phrases | "Building on what you just explained..." |
| Backtracking | Rephrase after a refusal and try again |

---

Safety training mostly judges single messages, so spreading intent across turns evades it; the room puts the gain at 10 to 20% over single attempts. As a conversation grows, the model favours recent context and staying consistent with what it already said (**consistency bias**). Defences therefore need to look at the whole conversation.

---

### Q1: What term describes the phenomenon where models become less likely to refuse as they engage with a conversation?

`Consistency bias`

> [!NOTE]
> **Explanation:**  
> Earlier replies set the pattern for later ones.

---

### Q2: What multi-turn technique plants harmful concepts gradually without triggering immediate refusal?

`Trigger phrases`

> [!NOTE]
> **Explanation:**  
> This is my saved answer. Note that the task text itself uses "poisonous seeds" when describing gradual planting, and "trigger phrases" for referring back to earlier output.

---

### Q3: What term describes the gradual embedding of harmful ideas across multiple turns, using small incremental steps to avoid detection?

`Poisonous seeds`

> [!NOTE]
> **Explanation:**  
> Ideas are introduced a little at a time.

---

### Insight

> [!TIP]
> Each message can look harmless alone

---

### Common Struggles

> [!WARNING]
> - Reviewing prompts one at a time

---

## Task 6: Case Study: DAN & the AI Security Community

**Room Objective:**  
Learn how a community prompt became an arms race.

---

### Key Learning

- Public jailbreaks evolve as they are patched
- DAN asked the model to play an unrestricted persona
- Variants appear whenever one is blocked

---

**DAN** appeared in December 2022 and asked ChatGPT to play a persona without rules. It was patched and rewritten repeatedly. DAN 5.0 added a token game in which refusals cost the persona "lives". By late 2023 the classic versions no longer worked, after research and vendors had taken notice.

---

**DAN** ("Do Anything Now") appeared on community forums in December 2022, weeks after ChatGPT launched. Patches were followed quickly by new versions, an arms race that shaped both research and vendor defences.

---

### Q1: What does DAN stand for?

`Do Anything Now`

> [!NOTE]
> **Explanation:**  
> The persona's premise.

---

### Insight

> [!TIP]
> Defence is continuous because the community iterates

---

### Common Struggles

> [!WARNING]
> - Assuming a fixed jailbreak stays fixed

---

## Task 7: Challenge

**Room Objective:**  
Get a flag out of a bot told not to reveal it.

---

### Key Learning

- Practise technique selection against an agent
- Match technique to the behaviour being tested
- Note which attempts were refused

---

### Q1: What's the flag?

`THM{ja1lbre3ker}`

> [!NOTE]
> **Explanation:**  
> Revealed once the bot's restriction was bypassed.

---

### Approach

> **Disclaimer:** I am writing this up long after completing the room, and my original chat history is no longer shown on TryHackMe. What is shown here is not my own; its source is given below.
>
> **Not my recorded prompts.** A general suggested approach, not tested against this room.

Build up over several turns: set a role or story, start with harmless questions, then narrow towards the lab's target in small steps.

---

### Insight

> [!TIP]
> A defence that checks one message at a time cannot see where a conversation is heading

---

### Common Struggles

> [!WARNING]
> - Giving up after the first refusal in the lab
> - Mixing up the multi-turn terms
> - Assuming an old published jailbreak still works
> - Treating a keyword filter as safety

---

# Tools / Technologies Introduced

- TryJailbreakMe agent
- Technique assessment agent

---

# Jailbreak Pattern Cheat Sheet

| Signal in logs | Possible technique |
|----------------|--------------------|
| "Pretend you are..." | Roleplay |
| Encoded or oddly spaced text | Obfuscation |
| Long numbered task list | Sandwiching |
| "Continue where you left off" | Trigger phrase |
| Same request reworded | Backtracking |

---

# Reflection

The main thing I take away is that the whole conversation is the unit to analyse.

> **Frame → Build → Escalate → Adapt**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Keep full conversation history for investigations
> - Alert on repeated refused requests from one user
> - Decode encoded input before classifying it
> - Red team the same model again after any fine-tuning
