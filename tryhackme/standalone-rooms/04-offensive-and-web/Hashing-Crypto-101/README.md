<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-04-offensive-and-web-hashing-crypto-101.svg" alt="Hashing - Crypto 101 banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Hashing - Crypto 101

**Path:** Stand-alone room (Cryptography)  
**Module Type:** Mixed  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/hashingcrypto101"><img src="https://cdn-images.tryhackme.com/room-icons/95360a659831708b18fea654cc0c417c.png" width="110" alt="Hashing - Crypto 101 room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/hashingcrypto101"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

Hashing from first principles: the vocabulary, hash functions and collisions, password verification, recognising formats, cracking, and integrity checking with hashes and HMACs.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Key Terms | Vocabulary | ✔ |
| 2 | Hash functions | Properties, collisions | ✔ |
| 3 | Uses | Passwords, salts | ✔ |
| 4 | Recognising hashes | Prefixes | ✔ |
| 5 | Cracking | GPU and tools | ✔ |
| 6 | Integrity | Hashes and HMAC | ✔ |

---

# Key Concepts Covered (Module-Level)

- Encoding, hashing and encryption differ
- Collisions and the pigeonhole principle
- Rainbow tables and salts
- Unix prefixes and Windows NTLM
- HMAC

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Encoding: reversible format")
    n1("Not secrecy")
    n2("Encryption: needs a key")
    n3("Secrecy")
    n4("Hashing: one way")
    n5("Integrity and passwords")
    n0 --> n1
    n2 --> n3
    n4 --> n5
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c5
    class n2 c0
    class n3 c5
    class n4 c0
    class n5 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Hashing - Crypto 101))
    Key Terms
      Vocabulary
    Hash functions
      Properties, collisions
    Uses
      Passwords, salts
    Recognising hashes
      Prefixes
    Cracking
      GPU and tools
    Integrity
      Hashes and HMAC
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Key Terms

### Key Learning

Plaintext is data before encryption or hashing. Encoding (base64, hex) is only representation and reversible. Brute force tries every option; cryptanalysis attacks the maths.

---

### Why the Vocabulary Matters

Each term implies a different way of getting the original back. Encoded data is simply decoded. Encrypted data needs the key. A hash has no way back, so the only options are guessing inputs (brute force) or finding a weakness in the mathematics (cryptanalysis). Mistaking base64 for protection is the practical error this task guards against.

---

### Q1: Is base64 encryption or encoding?

Encoding

---

## Task 2: Hash Functions

### Key Learning

No key; any input gives a fixed-size digest; one bit changes the output greatly. Collisions must exist because inputs outnumber outputs. MD5 and SHA-1 have practical engineered collisions.

---

### Digest and Encoding

A hash output is raw bytes, usually shown in hex or base64. Decoding that text only returns the bytes; it does not reverse the hash. Good functions are quick to compute, impractical to reverse and change widely for a one-bit change in input.

---

### Where Hashing Is Met Daily

Logging in to a website or a computer both rely on comparing hashes, usually without the user noticing.

### The Pigeonhole Argument

A function with a fixed output size has a limited set of results but accepts unlimited inputs, so some inputs must share one. The security property is therefore not "no collisions exist" but "nobody can produce one on purpose". MD5 and SHA-1 lost that property. The room notes that no input pair had been shown to collide in both at once, which is no reason to keep using either.

---

### Q1: MD5 output size in bytes?

16

### Q2: Can collisions be avoided?

Nay

### Q3: Possible hashes with 8-bit output?

256

---

## Task 3: Uses for Hashing

### Key Learning

Store hashes, not passwords; encryption is wrong because the key can be stolen (Adobe). Unsalted equal passwords give equal hashes, enabling rainbow tables (LinkedIn used fast SHA-1). Salts are unique per user and need not be secret.

---

### Rainbow Tables

A table trades disk space and preparation time for instant lookup. A salt per user breaks it, because a table would be needed for every salt. A single shared salt would still give identical hashes for identical passwords.

---

### Three Breaches, Three Mistakes

| Breach | What was stored | Lesson |
|--------|-----------------|--------|
| RockYou | Plaintext | Leak equals compromise; the list became a standard wordlist |
| Adobe | Passwords encrypted insecurely | Reversible storage can be reversed |
| LinkedIn | SHA-1 | A fast hash is cheap to attack with GPUs |

---

### Q1: Crack `d0199f51d2728db6011945145a1b607a` with the table

basketball

### Q2: Crack `5b31f93c09ad1d065c0491b764d04933` online

tryhackme

### Q3: Should you encrypt passwords?

Nay

---

## Task 4: Recognising Password Hashes

### Key Learning

Format `$type$rounds$salt$hash`. `$1$` md5crypt, `$2a$`-style bcrypt, `$6$` sha512crypt. Linux hashes are in `/etc/shadow`, Windows in the SAM. Use context for look-alikes.

---

### Tools and Judgement

Prefixed formats are identified reliably; bare hex values are not. Where the value came from, its length and the application that produced it matter. Windows stores LM and NT forms in the SAM and tries to stop ordinary users reading it.

---

### Reading a Unix Hash String

The fields separated by `$` name the algorithm, any cost or rounds setting, the salt and the result. The shadow file is readable by root only; hashes once sat in the world-readable passwd file, which let any user attack them.

---

### Q1: Default rounds for sha512crypt?

5000

### Q2: Hashcat example hash for Citrix Netscaler?

1765058016a22f1b4e076dccd1c3df4e8e5c0839ccded98ea

### Q3: Length of an NTLM hash in characters?

32

---

## Task 5: Password Cracking

### Key Learning

Hashes are not decrypted: candidates are hashed with the salt and compared. GPUs help for most algorithms but not bcrypt much. VMs usually lack the GPU. The room warns strongly against `--force` in Hashcat, which can cause false results.

---

### Why Not Inside a VM

Virtual machines usually cannot use the host GPU, so cracking is much slower there. John runs on the CPU and works out of the box.

---

### What Cracking Actually Does

Each candidate is combined with the stored salt, hashed with the same algorithm and compared. A salt does not stop guessing against one account; it stops one computation being reused across accounts. Online lookup tables therefore only help with unsalted values.

---

### Questions: the four supplied hashes

| # | Hash type (by format) | Plaintext |
|---|----------------------|-----------|
| 1 | bcrypt (`$2a$`) | 85208520 |
| 2 | 64 hex characters, SHA-256 style | halloween |
| 3 | sha512crypt (`$6$`) | spaceman |
| 4 | 32 hex characters | funforyou |

### Common Struggles

> [!WARNING]
> - Using the wrong mode for a 32-character hash

---

## Task 6: Integrity Checking

### Key Learning

Identical data gives identical hashes, useful for tamper and download checks and duplicates. **HMAC** adds a secret key, giving integrity and authenticity (the TryHackMe VPN uses HMAC-SHA512).

---

### Integrity Versus Authenticity

A plain hash shows a file matches a value. An HMAC also shows the value was produced by someone holding the key.

---

### Practical Integrity Uses

Checking a download against a published value, noticing a modified file and finding duplicates all use the same property. An HMAC mixes a secret key into the process, so someone who alters a message cannot produce a matching tag.

---

### Q1: SHA1 of the amd64 Kali 2019.4 ISO?

186c5227e24ceb60deb711f1bdc34ad9f4718ff9

### Q2: Hashcat mode for HMAC-SHA512 (key = $pass)?

1750

---

# Tools / Technologies Introduced

- hashID, Hashcat, John the Ripper, CrackStation

---

# Cheat Sheet

| Need | Use |
|------|-----|
| Hide and recover | Encryption |
| Verify password | Salted slow hash |
| Detect change | Hash |
| Detect change by an attacker | HMAC or signature |

---

# Reflection

A published hash only helps if the attacker cannot also change the published value.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Record SHA-256 of evidence and samples
> - Search intelligence by hash, remembering one byte changes it
