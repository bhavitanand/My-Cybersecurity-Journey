<!-- viz:banner -->
<p align="center">
  <img src="../../../assets/banners/tryhackme-modules-ai-security.svg" alt="AI Security — TryHackMe Journey banner" width="100%">
</p>
<!-- /viz:banner -->

# AI Security — TryHackMe Journey

This section documents my structured progression through the **TryHackMe AI Security pathway**, covering how AI systems work, how they are attacked and how they are defended.

The goal of this journey is to extend my foundation towards:

**SOC Analyst → Threat Detection → DFIR (Digital Forensics & Incident Response)**

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/aimlsecuritythreats"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1784893485639" width="40" alt="The Building Blocks of AI" title="The Building Blocks of AI"></a>
  <a href="https://tryhackme.com/room/aisecuritythreats"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1784893554437" width="40" alt="AI Security Threats" title="AI Security Threats"></a>
  <a href="https://tryhackme.com/room/aimodelsdata"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756838514" width="40" alt="AI Models &amp; Data" title="AI Models &amp; Data"></a>
  <a href="https://tryhackme.com/room/promptengineeringaisec"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775820505806" width="40" alt="Prompt Engineering" title="Prompt Engineering"></a>
  <a href="https://tryhackme.com/room/aiforensics"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756737657" width="40" alt="AI Forensics" title="AI Forensics"></a>
  <a href="https://tryhackme.com/room/securingaisystems"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775820714254" width="40" alt="Securing AI Systems" title="Securing AI Systems"></a>
  <a href="https://tryhackme.com/room/llmsecurity"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756919058" width="40" alt="LLM Security" title="LLM Security"></a>
  <a href="https://tryhackme.com/room/aithreatmodelling"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757065770" width="40" alt="AI Threat Modelling" title="AI Threat Modelling"></a>
  <a href="https://tryhackme.com/room/aisystemreconnaissance"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775820771840" width="40" alt="AI System Reconnaissance" title="AI System Reconnaissance"></a>
  <a href="https://tryhackme.com/room/aithreatmodellingassessment"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775755617179" width="40" alt="AI Threat Modelling Assessment" title="AI Threat Modelling Assessment"></a>
  <a href="https://tryhackme.com/room/promptinjectionls"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757120987" width="40" alt="Prompt Injection" title="Prompt Injection"></a>
  <a href="https://tryhackme.com/room/jailbreaking"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757147457" width="40" alt="Jailbreaking" title="Jailbreaking"></a>
  <a href="https://tryhackme.com/room/promptdefence"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757172892" width="40" alt="Prompt Defence" title="Prompt Defence"></a>
  <a href="https://tryhackme.com/room/llmborghini"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775840538496" width="40" alt="LLMborghini" title="LLMborghini"></a>
  <a href="https://tryhackme.com/room/whiterabbit"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775754284979" width="40" alt="White Rabbit" title="White Rabbit"></a>
  <a href="https://tryhackme.com/room/understanding-ai-supplychains"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775759871888" width="40" alt="Understanding AI Supply Chains" title="Understanding AI Supply Chains"></a>
  <a href="https://tryhackme.com/room/supplychain-attack-vectors"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775759902572" width="40" alt="Supply Chain Attack Vectors" title="Supply Chain Attack Vectors"></a>
  <a href="https://tryhackme.com/room/securing-the-ai-supplychain"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775819485413" width="40" alt="Securing the AI Supply Chain" title="Securing the AI Supply Chain"></a>
  <a href="https://tryhackme.com/room/payload"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775819535086" width="40" alt="Payload" title="Payload"></a>
  <a href="https://tryhackme.com/room/checkpoint"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775819390771" width="40" alt="Checkpoint" title="Checkpoint"></a>
  <a href="https://tryhackme.com/room/ragsecurityfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760083206" width="40" alt="RAG Security Fundamentals" title="RAG Security Fundamentals"></a>
  <a href="https://tryhackme.com/room/datapoisoninginragsystems"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760108093" width="40" alt="Data Poisoning in RAG Systems" title="Data Poisoning in RAG Systems"></a>
  <a href="https://tryhackme.com/room/sensitiveinformationdisclosure"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760145446" width="40" alt="Sensitive Information Disclosure" title="Sensitive Information Disclosure"></a>
  <a href="https://tryhackme.com/room/unindexedchallenge"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760184662" width="40" alt="UnIndexed" title="UnIndexed"></a>
  <a href="https://tryhackme.com/room/lockdownai"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760208483" width="40" alt="Lockdown" title="Lockdown"></a>
</p>
<!-- /viz:icons -->

---

# Overview

This pathway moves from **AI fundamentals to securing real AI systems**, covering:

- Machine learning, LLMs and prompting  
- AI system architecture and threat modelling  
- Prompt injection, jailbreaking and defences  
- AI supply chain security  
- RAG security, data poisoning and information disclosure  

---

# About Prompts in These Notes

**Disclaimer:** I wrote these up long after completing the rooms, and my original chat history is no longer shown on TryHackMe. Prompts or approaches shown are from the source named in each room: a public write-up, the room itself, or an untested general suggestion.

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("AI Fundamentals")
    n1("Secure AI Systems")
    n2("Prompt Security")
    n3("AI Supply Chain Security")
    n4("Data Poisoning")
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

### 01 — AI Fundamentals  
[`01-ai-fundamentals`](./01-ai-fundamentals)

- How AI and LLMs work  
- AI threats, training data and prompting  
- AI in digital forensics  

---

### 02 — Secure AI Systems  
[`02-secure-ai-systems`](./02-secure-ai-systems)

- Architecture and trust boundaries  
- LLM threats and threat modelling  
- AI system reconnaissance  

---

### 03 — Prompt Security  
[`03-prompt-security`](./03-prompt-security)

- Direct and indirect prompt injection  
- Jailbreaking  
- Layered prompt defences  

---

### 04 — AI Supply Chain Security  
[`04-ai-supply-chain-security`](./04-ai-supply-chain-security)

- Malicious models and dependency attacks  
- Verification, scanning and SBOMs  
- Incident and audit challenges  

---

### 05 — Data Poisoning  
[`05-data-poisoning`](./05-data-poisoning)

- RAG security  
- Data and embedding poisoning  
- Sensitive information disclosure  

---

# Key Skills Developed

### Offensive Security

- Prompt injection and jailbreak techniques  
- Enumerating exposed AI services  
- Probing retrieval boundaries  

---

### Defensive Security

- Threat modelling AI systems  
- Guardrails, least privilege and access control  
- Detecting abuse in logs and behaviour  

---

### DFIR (Digital Forensics)

- AI-assisted host investigation  
- Static analysis of malicious model files  
- Reconstructing a model supply chain incident  

---

# Tools & Technologies

- MITRE ATLAS, OWASP LLM Top 10, STRIDE, NIST AI RMF  
- Nmap, curl, grpcurl  
- pickletools, Fickling, ModelScan  
- pip-audit, Syft  
- scikit-learn  
- Llama Prompt Guard 2  

---

# Learning Approach

This journey is built around:

- **Concept → Practice → Documentation**  
- Hands-on labs (TryHackMe)  
- Structured GitHub writeups  
- Focus on **real-world relevance**  

---

# Career Alignment

This pathway supports:

- **SOC Analyst (Tier 1 / Tier 2)**  
- **Threat Detection & Monitoring**  
- **Digital Forensics & Incident Response (DFIR)**  

---
