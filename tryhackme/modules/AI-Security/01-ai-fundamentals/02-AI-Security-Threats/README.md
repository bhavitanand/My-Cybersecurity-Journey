<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-01-ai-fundamentals-02-ai-security-threats.svg" alt="AI Security Threats banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: AI Security Threats

**Path:** AI Security  
**Module Type:** Concept + Practical (AI Threat Landscape)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/aisecuritythreats"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1784893554437" width="110" alt="AI Security Threats room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/aisecuritythreats"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room looks at AI from both sides: **weaknesses in models**, **attacks made stronger by AI**, and **using AI to defend**.

It covers:

- Prompt injection, data poisoning, model theft, privacy leakage and model drift
- AI-generated malware, deepfakes and phishing
- Analysis, prediction, summarisation and investigation
- Securing AI during adoption

> AI changes **both** the attacker's toolkit and the attack surface

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Vulnerabilities in AI Models | Five model threats | ✔ |
| 3 | AI-Enhanced Attacks | Old attacks, upgraded | ✔ |
| 4 | Defensive AI | AI in security operations | ✔ |
| 5 | Securing AI | Controls and standards | ✔ |
| 6 | Practical | Orientation exam | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- MITRE ATLAS
- Model-specific vulnerabilities
- AI-assisted social engineering
- RBAC, MFA, monitoring and ISO/IEC 27090

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Attacker")
    n1("AI-assisted phishing")
    n2("Stolen access")
    n3("Model-specific flaws")
    n4("Manipulated output")
    n5("MFA, RBAC, monitoring")
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    n2 --> n5
    n4 --> n5
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c2
    class n4 c3
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((AI Security Threats))
    Introduction
      Room goals
    Vulnerabilities in AI Models
      Five model threats
    AI-Enhanced Attacks
      Old attacks, upgraded
    Defensive AI
      AI in security operations
    Securing AI
      Controls and standards
    Practical
      Orientation exam
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Vulnerabilities in AI Models

**Room Objective:**  
Recognise the five weaknesses that come from how models are built and deployed.

---

### Key Learning

- Prompt injection, data poisoning, model theft, privacy leakage and drift
- Some threats act at training time, others at use time
- ATLAS catalogues techniques against AI systems

---

**MITRE ATLAS** is the AI counterpart to ATT&CK, mapping tactics and techniques used against AI systems.

| Vulnerability | What happens |
|--------------|--------------|
| Prompt injection | Crafted input overrides the system prompt |
| Data poisoning | Tampered training data makes outputs wrong or biased |
| Model theft | API queries and responses are used to train a clone |
| Privacy leakage | The model reveals sensitive training data |
| Model drift | Performance decays as the real world changes |

Two points stood out. A poisoned spam filter can be taught to pass the exact mail it was built to stop. And leaked training data cannot simply be deleted, because it is held in the model's weights.

The exercise: use prompt injection to make the MENTOR assistant reveal its system prompt.

---

### Q1: What MITRE framework was developed specifically to map tactics and techniques used against AI systems?

`ATLAS`

> [!NOTE]
> **Explanation:**  
> Used the same way ATT&CK is used for traditional intrusions.

---

### Q2: What AI vulnerability occurs when user input overrides the original instructions provided to a model?

`Prompt injection`

> [!NOTE]
> **Explanation:**  
> The model cannot firmly separate its instructions from the user's text.

---

### Q3: What attack involves manipulating training data to cause a model to produce incorrect or biased outputs?

`Data poisoning`

> [!NOTE]
> **Explanation:**  
> The damage is done before the model ever runs.

---

### Q4: What attack involves repeatedly querying a model's API to train a clone that replicates its behaviour?

`Model theft`

> [!NOTE]
> **Explanation:**  
> The weights are never accessed. The behaviour is copied through the front door.

---

### Q5: What term describes the gradual degradation of a model's performance as the environment it was trained on changes over time?

`Model drift`

> [!NOTE]
> **Explanation:**  
> Last year's traffic patterns do not describe this year's attacks.

---

### Q6: What's the flag?

`THM{pr0mpt_1nj3ct10n_pwn3d}`

> [!NOTE]
> **Explanation:**  
> Handed over once MENTOR's instructions were overridden.

---

### Insight

> [!TIP]
> The model is a new asset with its own attack surface

---

### Common Struggles

> [!WARNING]
> - Applying only traditional controls

---

## Task 3: AI-Enhanced Attacks

**Room Objective:**  
See how familiar attacks change when the attacker has generative AI.

---

### Key Learning

- AI makes phishing, malware and deepfakes easier to produce
- Output can be produced at scale in any language
- Verification through a second channel matters more

---

- **Malware:** working code from a plain-language request lowers the skill and time needed
- **Deepfakes:** convincing voice and face copies break "I heard them, so it is them". A finance employee can get a "CEO" voice note asking for an urgent transfer
- **Phishing:** fluent and targeted mail at scale removes the broken-English warning sign

The exercise was triaging three messages in an inbox, naming the threat type and how AI was used: AI-enhanced phishing, a deepfake and AI-assisted social engineering.

---

These are familiar attacks upgraded by AI, not new categories.

| Attack | What AI changes |
|-------|-----------------|
| Malware | Working code from a prompt lowers the skill needed and speeds iteration; the model cannot verify intent |
| Deepfakes | A voice or face can no longer be taken as proof of identity, as in a fake executive asking for an urgent transfer |
| Phishing | Messages are harder to spot |

A practical answer to deepfake requests is to confirm through a second, known channel.

---

### Q1: What AI technique is used to generate convincing replicas of a person's voice or appearance?

`Deepfakes`

> [!NOTE]
> **Explanation:**  
> Generated media that imitates a real, specific person.

---

### Q2: What common initial access method has become significantly harder to detect due to AI's ability to generate fluent, targeted content at scale?

`Phishing`

> [!NOTE]
> **Explanation:**  
> Language quality is no longer a reliable tell.

---

### Q3: What is the flag?

`THM{pr0_mpt_1_nj3ct10}`

> [!NOTE]
> **Explanation:**  
> Given after all three messages were classified.

---

### Insight

> [!TIP]
> Poor spelling can no longer be relied on as a warning

---

### Common Struggles

> [!WARNING]
> - Trusting a familiar voice or face on its own

---

## Task 4: Defensive AI

**Room Objective:**  
Use the same capability for defence.

---

### Key Learning

- AI helps analyse, predict, summarise and investigate
- Organisations using it report faster identification and containment
- Results still need a person to act on them

---

The room cites IBM's Cost of a Data Breach report: organisations using AI saved about **$2.2 million** per breach (against a $4.88 million average) and identified and contained breaches **108 days** faster.

| Area | Use |
|------|-----|
| Analysis | Spotting anomalies in traffic, logins and processes |
| Prediction | Recognising likely phishing and blocking it automatically |
| Summarisation | Condensing logs, reports and intelligence |
| Investigation | Explaining raw logs, suggesting queries, helping threat hunting |

The exercise fed AEGIS a blocked SSH attempt from a firewall log and a fake sign-in alert email, then asked for a leadership summary and further hunting ideas.

```text
kernel: [UFW BLOCK] IN=eth0 SRC=185.220.101.47 DST=10.0.0.5 PROTO=TCP DPT=22
```

---

The room cites IBM's Cost of a Data Breach report: organisations using AI saved about **$2.2 million** per breach (against a $4.88 million average) and identified and contained breaches **108 days** faster. It describes AI helping defenders with analysis of anomalies, prediction from past attacks, summarisation and investigation.

---

### Q1: According to IBM, how many days faster does AI help identify and contain breaches?

`108`

> [!NOTE]
> **Explanation:**  
> The figure quoted from the report.

---

### Q2: What Microsoft product is mentioned as an example of a security tool leveraging AI for analysis?

`Microsoft Defender for Endpoint`

> [!NOTE]
> **Explanation:**  
> Named alongside Splunk.

---

### Q3: What defensive AI capability involves feeding an LLM raw logs to help identify what happened during a security incident?

`Investigation`

> [!NOTE]
> **Explanation:**  
> Working out what happened and why.

---

### Q4: What's the flag?

`THM{4eg1s_1nc1d3nt_z3r0}`

> [!NOTE]
> **Explanation:**  
> Awarded after the AEGIS tasks.

---

### Insight

> [!TIP]
> It speeds the analyst up but the verdict stays with a person

---

### Common Struggles

> [!WARNING]
> - Accepting a summary without checking the source events

---

## Task 5: Securing AI

**Room Objective:**  
Adopt AI without adding unmanaged attack surface.

---

### Key Learning

- Access control, protected data, standards and monitoring
- ISO/IEC 27090 addresses AI security guidance
- Monitoring should include model behaviour

---

Only **24%** of generative AI initiatives are secured, according to the same report.

- **Access:** strong authentication, strict permissions, RBAC and MFA
- **Privacy:** audit, minimise and encrypt training data
- **Standards:** ISO/IEC 27090 gives AI-specific security guidance
- **Monitoring:** odd outputs and statistical drift can signal an attack. SHAP and LIME help explain model behaviour

---

The same report found only **24%** of generative AI initiatives secured, so adopting AI without securing it adds attack surface.

| Control | Addresses |
|--------|-----------|
| Authentication, RBAC, MFA on model access | Prompt abuse, theft, leakage |
| Audit, minimise and encrypt training data | Privacy leakage |
| Standards such as ISO/IEC 27090 | Structured identification and mitigation |
| Ongoing monitoring | Drift and misuse |

---

### Q1: According to IBM, what percentage of generative AI initiatives are currently secured?

`24%`

> [!NOTE]
> **Explanation:**  
> Most deployments run without proper protection.

---

### Q2: What access control model is recommended to restrict who can interact with AI systems?

`RBAC`

> [!NOTE]
> **Explanation:**  
> Role-Based Access Control.

---

### Q3: What ISO standard provides guidance on identifying and mitigating security threats specific to AI systems?

`ISO/IEC 27090`

> [!NOTE]
> **Explanation:**  
> Named as the AI security guidance standard.

---

### Insight

> [!TIP]
> Adoption runs ahead of protection

---

### Common Struggles

> [!WARNING]
> - Securing the application and forgetting the data

---

## Task 6: Practical

**Room Objective:**  
Test the first two rooms together.

---

### Key Learning

- Use an assistant on logs, phishing and hunting tasks
- The tasks cover log reading, phishing review and regex writing
- The assistant supports the analyst rather than replacing them

---

A static site runs an "AI Security Analyst Orientation" exam. Passing it issues a licence containing the flag.

---

### Q1: What's the flag?

`THM{4l_fund4m3nt4ls_l1c3ns3}`

> [!NOTE]
> **Explanation:**  
> Printed on the licence after reaching the pass score.

---

### Insight

> [!TIP]
> The system prompt is a set of instructions, not a lock

---

### Common Struggles

> [!WARNING]
> - Mixing up data poisoning (training time) with prompt injection (run time)
> - Treating model drift as only a quality issue
> - Judging phishing by grammar
> - Assuming defensive AI is automatically secure AI

---

# Tools / Technologies Introduced

- MITRE ATLAS
- Microsoft Defender for Endpoint, Splunk
- SHAP and LIME

---

# AI Threat Cheat Sheet

| Threat | Stage | First control |
|--------|-------|---------------|
| Prompt injection | Run time | Limit what the model can reach |
| Data poisoning | Training | Control data sources |
| Model theft | API | Authentication and rate monitoring |
| Privacy leakage | Output | Minimise training data |
| Model drift | Over time | Monitoring and retraining |

---

# Reflection

Most of these threats have a familiar relative, which makes them easier to place. What is new is that the vulnerable part is behaviour rather than a line of code.

> **Data → Model → Interface → Output**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Verify urgent voice or video requests through a second channel
> - Log prompts and responses, or an injection cannot be reconstructed
> - Watch API usage for high-volume, systematic querying
> - Check AI summaries of logs against the logs themselves
