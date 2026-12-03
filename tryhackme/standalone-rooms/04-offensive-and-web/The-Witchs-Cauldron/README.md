# TryHackMe Room: The Witch's Cauldron

**Path:** Stand-alone room (Cryptography)  
**Module Type:** Interactive story and OpenSSL challenge  
**Difficulty:** Easy  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: The Witch's Cauldron

**Room Objective:** Help Bob share a recipe with Alice while Eve watches.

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

### Q1: Flag after decrypting `encrypted_spell.enc`?

THM{525403e42fbda51dfd0572025d78062f}

**Explanation:** Derived the shared secret from the provided keys, then used it to decrypt.

### Insight

Plain Diffie-Hellman does not prove who you are talking to; without authentication (certificates or signatures) it is open to a man-in-the-middle. CBC also gives no integrity on its own.

### Common Struggles

- Combining your own public key with your own private key instead of the peer's public key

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

- Forward secrecy means captured traffic cannot be decrypted later with the server key alone, so plan for endpoint or proxy visibility
