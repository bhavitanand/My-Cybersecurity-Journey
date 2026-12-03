# TryHackMe Room: Hashing - Crypto 101

**Path:** Stand-alone room (Cryptography)  
**Module Type:** Mixed  
**Difficulty:** Medium  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Key Terms

### Key Learning

Plaintext is data before encryption or hashing. Encoding (base64, hex) is only representation and reversible. Brute force tries every option; cryptanalysis attacks the maths.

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

### Questions: the four supplied hashes

| # | Hash type (by format) | Plaintext |
|---|----------------------|-----------|
| 1 | bcrypt (`$2a$`) | 85208520 |
| 2 | 63 or 64 hex characters, SHA-256 style | halloween |
| 3 | sha512crypt (`$6$`) | spaceman |
| 4 | 32 hex characters | funforyou |

### Common Struggles

- Using the wrong mode for a 32-character hash

---

## Task 6: Integrity Checking

### Key Learning

Identical data gives identical hashes, useful for tamper and download checks and duplicates. **HMAC** adds a secret key, giving integrity and authenticity (the TryHackMe VPN uses HMAC-SHA512).

---

### Integrity Versus Authenticity

A plain hash shows a file matches a value. An HMAC also shows the value was produced by someone holding the key.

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

- Record SHA-256 of evidence and samples
- Search intelligence by hash, remembering one byte changes it
