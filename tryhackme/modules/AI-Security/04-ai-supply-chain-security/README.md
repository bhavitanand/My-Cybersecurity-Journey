<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-ai-security-04-ai-supply-chain-security.svg" alt="AI Supply Chain Security (Module 04) banner" width="100%">
</p>
<!-- /viz:banner -->

# AI Supply Chain Security (Module 04)

This section covers the **AI supply chain**: how it is built, how it is attacked, how to secure it and two challenges.

It is part of my structured **TryHackMe AI Security journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/understanding-ai-supplychains"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775759871888" width="56" alt="Understanding AI Supply Chains" title="Understanding AI Supply Chains"></a>
  <a href="https://tryhackme.com/room/supplychain-attack-vectors"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775759902572" width="56" alt="Supply Chain Attack Vectors" title="Supply Chain Attack Vectors"></a>
  <a href="https://tryhackme.com/room/securing-the-ai-supplychain"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775819485413" width="56" alt="Securing the AI Supply Chain" title="Securing the AI Supply Chain"></a>
  <a href="https://tryhackme.com/room/payload"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775819535086" width="56" alt="Payload" title="Payload"></a>
  <a href="https://tryhackme.com/room/checkpoint"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775819390771" width="56" alt="Checkpoint" title="Checkpoint"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Understanding AI Supply Chains")
    n1("Supply Chain Attack Vectors")
    n2("Securing the AI Supply Chain")
    n3("Payload")
    n4("Checkpoint")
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

### 01 — Understanding AI Supply Chains  
[`01-Understanding-AI-Supply-Chains`](./01-Understanding-AI-Supply-Chains)

- Components, attack layers and incidents  

---

### 02 — Supply Chain Attack Vectors  
[`02-Supply-Chain-Attack-Vectors`](./02-Supply-Chain-Attack-Vectors)

- Pickle payloads, dependency confusion and providers  

---

### 03 — Securing the AI Supply Chain  
[`03-Securing-the-AI-Supply-Chain`](./03-Securing-the-AI-Supply-Chain)

- Safe formats, verification, scanning and SBOMs  

---

### 04 — Payload  
[`04-Payload`](./04-Payload)

- Challenge: investigating a replaced model  

---

### 05 — Checkpoint  
[`05-Checkpoint`](./05-Checkpoint)

- Challenge: approving or rejecting candidates  

---

# Key Skills Developed

- Analysing pickle files safely  
- Verifying and scanning models  
- Auditing dependencies and producing an SBOM  
- Investigating a model compromise  
