<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-ai-security-02-secure-ai-systems.svg" alt="Secure AI Systems (Module 02) banner" width="100%">
</p>
<!-- /viz:banner -->

# Secure AI Systems (Module 02)

This section covers **securing AI systems**: architecture, LLM threats, threat modelling and reconnaissance.

It is part of my structured **TryHackMe AI Security journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/securingaisystems"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775820714254" width="56" alt="Securing AI Systems" title="Securing AI Systems"></a>
  <a href="https://tryhackme.com/room/llmsecurity"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756919058" width="56" alt="LLM Security" title="LLM Security"></a>
  <a href="https://tryhackme.com/room/aithreatmodelling"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757065770" width="56" alt="AI Threat Modelling" title="AI Threat Modelling"></a>
  <a href="https://tryhackme.com/room/aisystemreconnaissance"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775820771840" width="56" alt="AI System Reconnaissance" title="AI System Reconnaissance"></a>
  <a href="https://tryhackme.com/room/aithreatmodellingassessment"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775755617179" width="56" alt="AI Threat Modelling Assessment" title="AI Threat Modelling Assessment"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Securing AI Systems")
    n1("LLM Security")
    n2("AI Threat Modelling")
    n3("AI System Reconnaissance")
    n4("AI Threat Modelling Assessment")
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

### 01 — Securing AI Systems  
[`01-Securing-AI-Systems`](./01-Securing-AI-Systems)

- Components, trust boundaries and design controls  

---

### 02 — LLM Security  
[`02-LLM-Security`](./02-LLM-Security)

- Data, model, system and user based threats  

---

### 03 — AI Threat Modelling  
[`03-AI-Threat-Modelling`](./03-AI-Threat-Modelling)

- STRIDE for AI, ATLAS and OWASP mapping  

---

### 04 — AI System Reconnaissance  
[`04-AI-System-Reconnaissance`](./04-AI-System-Reconnaissance)

- Finding and enumerating AI services  

---

### 05 — AI Threat Modelling Assessment  
[`05-AI-Threat-Modelling-Assessment`](./05-AI-Threat-Modelling-Assessment)

- Interactive assessment  

---

# Key Skills Developed

- Reviewing an AI architecture  
- Classifying LLM threats  
- Writing a threat model  
- Fingerprinting AI services  
- Recognising reconnaissance in logs  
