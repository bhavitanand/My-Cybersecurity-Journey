<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-the-witchs-cauldron.svg" alt="The Witch&#x27;s Cauldron banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: The Witch's Cauldron

**Path:** Stand-alone room (Cryptography)  
**Module Type:** Interactive story and OpenSSL challenge  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/cauldron"><img src="https://cdn-images.tryhackme.com/room-icons/68ddaa1cb335b491b591ad1b08e234fb.png" width="110" alt="The Witch&#x27;s Cauldron room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/cauldron"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Diffie-Hellman key exchange taught as potion brewing: two parties agree a secret over a channel an eavesdropper can read, then use it for symmetric encryption.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | The Witch's Cauldron | Story exercise | ✔ |
| 2 | Technical Components | The maths and OpenSSL | ✔ |

---

# Key Concepts Covered (Module-Level)

- Public parameters p and g
- Private and public keys
- Shared secret
- Discrete logarithm hardness
- Key exchange versus encryption

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Public p and g")
    n1("Alice mixes private a")
    n2("Bob mixes private b")
    n3("Shared secret")
    n0 --> n1
    n0 --> n2
    n1 --> n3
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c2
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((The Witch's Cauldron))
    The Witch's Cauldron
      Story exercise
    Technical Components
      The maths and OpenSSL
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: The Witch's Cauldron

**Room Objective:** Help Bob share a recipe with Alice while Eve watches.

---

### The Problem in the Story

Bob wants to send Alice a recipe while Eve listens to everything. Sending a key first would just hand it to Eve, which is the problem key exchange solves.

---

### Q1: Flag after completing the story?

THM{y0u_br3w3d_7h3_53cr37}

---

## Task 2: The Technical Components

**Room Objective:** Reproduce the exchange and decrypt a file.

### Key Learning

| Story | Cryptography | Visible to Eve? |
|-------|--------------|-----------------|
| Base potion | Prime p and base g | Yes |
| Secret potion | Private keys a and b | No |
| Mixed potion | Public keys A = g^a mod p, B = g^b mod p | Yes |
| Final potion | Shared secret B^a = A^b (mod p) | No |

Eve cannot compute a private key because that is the discrete logarithm problem. Diffie-Hellman only agrees a key; AES then does the encryption. The room uses OpenSSL to generate 2048-bit parameters and keys, derive the secret and encrypt with AES-256-CBC.

---

### Why Mixing Is One Way

Combining ingredients is easy and separating them is not. In the maths, raising g to a private power modulo a large prime is fast, while recovering the exponent is not feasible at proper sizes.

### A Small Worked Example

Using toy numbers (my own, far too small for real use): p = 23, g = 5, Alice picks 6 and Bob 15. Alice sends 8 and Bob sends 19. Alice computes 19^6 mod 23 = 2 and Bob computes 8^15 mod 23 = 2.

### Parameters and Keys

Parameters are expensive to generate and are normally prepared in advance; longer primes are stronger and slower. Each side generates its private key from the shared parameters, publishes the matching public key and derives the secret from its own private and the other's public key. The two derived files should be identical, which is a good check before decrypting.

---

### Key Exchange and Encryption Are Separate Jobs

Diffie-Hellman only produces a shared value. A symmetric cipher such as AES then uses that value as key material for both encrypting and decrypting. The same secret works in both directions, which is why neither side ever has to send it.

### What Eve Sees

| Item | Eve has it? |
|------|-------------|
| p and g | Yes |
| A and B | Yes |
| a and b | No |
| Shared secret | No |

Her only route from the public values is solving a discrete logarithm.

---

### Q1: Flag after decrypting `encrypted_spell.enc`?

THM{525403e42fbda51dfd0572025d78062f}

> [!NOTE]
> **Explanation:** Derived the shared secret from the provided keys, then used it to decrypt.

### Insight

> [!TIP]
> Plain Diffie-Hellman does not prove who you are talking to; without authentication (certificates or signatures) it is open to a man-in-the-middle. CBC also gives no integrity on its own.

### Common Struggles

> [!WARNING]
> - Combining your own public key with your own private key instead of the peer's public key

---

# Tools / Technologies Introduced

- OpenSSL, AES-256-CBC

---

# Cheat Sheet

| Operation | OpenSSL area |
|-----------|--------------|
| Parameters | `openssl dhparam` |
| Keys | `openssl genpkey`, `openssl pkey` |
| Secret | `openssl pkeyutl -derive` |
| Encrypt or decrypt | `openssl enc` |

---

# Reflection

This is the idea underneath TLS key agreement, where authentication is added by certificates.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Forward secrecy means captured traffic cannot be decrypted later with the server key alone, so plan for endpoint or proxy visibility
