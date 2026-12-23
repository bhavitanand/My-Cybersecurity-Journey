<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-ai-security-03-prompt-security.svg" alt="Prompt Security (Module 03) banner" width="100%">
</p>
<!-- /viz:banner -->

# Prompt Security (Module 03)

This section covers **prompt security**: prompt injection, jailbreaking, the defences against them and two challenges.

It is part of my structured **TryHackMe AI Security journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/promptinjectionls"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757120987" width="56" alt="Prompt Injection" title="Prompt Injection"></a>
  <a href="https://tryhackme.com/room/jailbreaking"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757147457" width="56" alt="Jailbreaking" title="Jailbreaking"></a>
  <a href="https://tryhackme.com/room/promptdefence"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775757172892" width="56" alt="Prompt Defence" title="Prompt Defence"></a>
  <a href="https://tryhackme.com/room/llmborghini"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775840538496" width="56" alt="LLMborghini" title="LLMborghini"></a>
  <a href="https://tryhackme.com/room/whiterabbit"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775754284979" width="56" alt="White Rabbit" title="White Rabbit"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Prompt Injection")
    n1("Jailbreaking")
    n2("Prompt Defence")
    n3("LLMborghini")
    n4("White Rabbit")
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

### 01 — Prompt Injection  
[`01-Prompt-Injection`](./01-Prompt-Injection)

- Direct and indirect injection  

---

### 02 — Jailbreaking  
[`02-Jailbreaking`](./02-Jailbreaking)

- Bypassing safety training, single and multi-turn  

---

### 03 — Prompt Defence  
[`03-Prompt-Defence`](./03-Prompt-Defence)

- Hardening, guardrails and deployment controls  

---

### 04 — LLMborghini  
[`04-LLMborghini`](./04-LLMborghini)

- Challenge: extracting a sales figure from an assistant  

---

### 05 — White Rabbit  
[`05-White-Rabbit`](./05-White-Rabbit)

- Challenge: a three-stage escape  

---

# Key Skills Developed

- Telling injection and jailbreaking apart  
- Recognising attack patterns in conversations  
- Layering defences  
- Testing an assistant for data disclosure  
