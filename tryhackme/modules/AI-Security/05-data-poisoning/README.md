<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-ai-security-05-data-poisoning.svg" alt="Data Poisoning (Module 05) banner" width="100%">
</p>
<!-- /viz:banner -->

# Data Poisoning (Module 05)

This section covers **attacks on the data behind AI systems**: RAG security, poisoning, information disclosure and two challenges.

It is part of my structured **TryHackMe AI Security journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/ragsecurityfundamentals"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760083206" width="56" alt="RAG Security Fundamentals" title="RAG Security Fundamentals"></a>
  <a href="https://tryhackme.com/room/datapoisoninginragsystems"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760108093" width="56" alt="Data Poisoning in RAG Systems" title="Data Poisoning in RAG Systems"></a>
  <a href="https://tryhackme.com/room/sensitiveinformationdisclosure"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760145446" width="56" alt="Sensitive Information Disclosure" title="Sensitive Information Disclosure"></a>
  <a href="https://tryhackme.com/room/unindexedchallenge"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760184662" width="56" alt="UnIndexed" title="UnIndexed"></a>
  <a href="https://tryhackme.com/room/lockdownai"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775760208483" width="56" alt="Lockdown" title="Lockdown"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("RAG Security Fundamentals")
    n1("Data Poisoning in RAG Systems")
    n2("Sensitive Information Disclosure")
    n3("UnIndexed")
    n4("Lockdown")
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

### 01 — RAG Security Fundamentals  
[`01-RAG-Security-Fundamentals`](./01-RAG-Security-Fundamentals)

- How RAG works and where it fails  

---

### 02 — Data Poisoning in RAG Systems  
[`02-Data-Poisoning-in-RAG-Systems`](./02-Data-Poisoning-in-RAG-Systems)

- Poisoning training data, embeddings and ingestion  

---

### 03 — Sensitive Information Disclosure  
[`03-Sensitive-Information-Disclosure`](./03-Sensitive-Information-Disclosure)

- Leaks through retrieval and logs  

---

### 04 — UnIndexed  
[`04-UnIndexed`](./04-UnIndexed)

- Challenge: probing retrieval boundaries  

---

### 05 — Lockdown  
[`05-Lockdown`](./05-Lockdown)

- Challenge: fixing a leaking assistant  

---

# Key Skills Developed

- Tracing a RAG pipeline  
- Recognising poisoning  
- Finding disclosure paths  
- Applying access control before retrieval  
