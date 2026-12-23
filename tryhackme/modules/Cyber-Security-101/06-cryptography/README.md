<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-cyber-security-101-06-cryptography.svg" alt="Cryptography (Module 06) banner" width="100%">
</p>
<!-- /viz:banner -->

# Cryptography (Module 06)

This section covers the **fundamentals of cryptography in cybersecurity**, focusing on how data is protected, transformed, and attacked.

It is part of my structured **TryHackMe Cyber Security 101 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cryptographybasics"><img src="https://cdn-images.tryhackme.com/room-icons/cryptographybasics-1785241444536.png" width="56" alt="Cryptography Basics" title="Cryptography Basics"></a>
  <a href="https://tryhackme.com/room/publickeycrypto"><img src="https://cdn-images.tryhackme.com/room-icons/publickeycrypto-1785241451973.png" width="56" alt="Public Key Cryptography Basics" title="Public Key Cryptography Basics"></a>
  <a href="https://tryhackme.com/room/hashingbasics"><img src="https://cdn-images.tryhackme.com/room-icons/hashingbasics-1785241445529.png" width="56" alt="Hashing Basics" title="Hashing Basics"></a>
  <a href="https://tryhackme.com/room/johntheripperbasics"><img src="https://cdn-images.tryhackme.com/room-icons/johntheripperbasics-1785241446684.png" width="56" alt="John the Ripper: The Basics" title="John the Ripper: The Basics"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Cryptography Basics")
    n1("Public Key Cryptography Basics")
    n2("Hashing Basics")
    n3("John the Ripper — The Basics")
    n0 --> n1
    n1 --> n2
    n2 --> n3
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
```

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Cryptography Basics  
[`01-cryptography-basics`](./01-cryptography-basics)

- Introduction to encryption concepts  
- Symmetric vs asymmetric encryption  
- Real-world cryptographic usage  

---

### 02 — Public Key Cryptography Basics  
[`02-public-key-cryptography-basics`](./02-public-key-cryptography-basics)

- RSA fundamentals  
- Key exchange mechanisms  
- Public/private key roles  

---

### 03 — Hashing Basics  
[`03-hashing-basics`](./03-hashing-basics)

- Hash functions (MD5, SHA variants)  
- Integrity verification  
- Collision concepts  

---

### 04 — John the Ripper: The Basics  
[`04-John-the-Ripper-The-Basics`](./04-John-the-Ripper-The-Basics)

- Password cracking techniques  
- Wordlists & brute force  
- Hash identification and cracking  

---

# Key Skills Developed

- Understanding encryption mechanisms  
- Hash analysis and cracking  
- Password security concepts  
- Cryptographic attack surfaces  
- Integrity validation workflows  
