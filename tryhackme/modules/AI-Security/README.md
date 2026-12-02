# AI Security — TryHackMe Journey

This section documents my structured progression through the **TryHackMe AI Security pathway**, covering how AI systems work, how they are attacked and how they are defended.

The goal of this journey is to extend my foundation towards:

**SOC Analyst → Threat Detection → DFIR (Digital Forensics & Incident Response)**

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
