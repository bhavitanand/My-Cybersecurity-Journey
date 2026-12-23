<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-ai-security-01-ai-fundamentals.svg" alt="AI Fundamentals (Module 01) banner" width="100%">
</p>
<!-- /viz:banner -->

# AI Fundamentals (Module 01)

This section covers the **foundations of AI security**: how models work, what threatens them, where their data comes from, how to prompt them and how AI is used in forensics.

It is part of my structured **TryHackMe AI Security journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/aimlsecuritythreats"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1784893485639" width="56" alt="The Building Blocks of AI" title="The Building Blocks of AI"></a>
  <a href="https://tryhackme.com/room/aisecuritythreats"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1784893554437" width="56" alt="AI Security Threats" title="AI Security Threats"></a>
  <a href="https://tryhackme.com/room/aimodelsdata"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756838514" width="56" alt="AI Models &amp; Data" title="AI Models &amp; Data"></a>
  <a href="https://tryhackme.com/room/promptengineeringaisec"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775820505806" width="56" alt="Prompt Engineering" title="Prompt Engineering"></a>
  <a href="https://tryhackme.com/room/aiforensics"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756737657" width="56" alt="AI Forensics" title="AI Forensics"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("The Building Blocks of AI")
    n1("AI Security Threats")
    n2("AI Models & Data")
    n3("Prompt Engineering")
    n4("AI Forensics")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — The Building Blocks of AI  
[`01-The-Building-Blocks-of-AI`](./01-The-Building-Blocks-of-AI)

- Machine learning, neural networks and LLMs  

---

### 02 — AI Security Threats  
[`02-AI-Security-Threats`](./02-AI-Security-Threats)

- Model vulnerabilities, AI-enhanced attacks and defensive AI  

---

### 03 — AI Models & Data  
[`03-AI-Models-and-Data`](./03-AI-Models-and-Data)

- Provenance, training choices, inheritance and model cards  

---

### 04 — Prompt Engineering  
[`04-Prompt-Engineering`](./04-Prompt-Engineering)

- Tokens, settings, prompt structure and techniques  

---

### 05 — AI Forensics  
[`05-AI-Forensics`](./05-AI-Forensics)

- AI in DFIR, legal limits and a host investigation  

---

# Key Skills Developed

- Explaining how ML models and LLMs work  
- Naming model-specific threats  
- Auditing a third-party model  
- Writing structured prompts  
- Validating AI findings during an investigation  
