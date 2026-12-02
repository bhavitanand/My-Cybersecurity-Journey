# TryHackMe Room: Introduction to Cryptography

**Path:** Security Engineer  
**Module Type:** Concept + Practical (OpenSSL and GPG)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room covers the core building blocks of cryptography and uses **gpg** and **openssl** on the AttackBox to apply them.

It covers:

- Classical ciphers and symmetric encryption
- RSA and Diffie-Hellman
- Hashing and HMAC
- PKI, certificates and TLS
- Password storage with salts and key derivation

> Symmetric encryption is fast, asymmetric solves **key exchange**, hashing proves nothing changed

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Caesar, substitution, transposition | ✔ |
| 2 | Symmetric Encryption | AES, gpg, openssl | ✔ |
| 3 | Asymmetric Encryption | RSA key pairs | ✔ |
| 4 | Diffie-Hellman Key Exchange | Shared secret over a public channel | ✔ |
| 5 | Hashing | SHA256 and HMAC | ✔ |
| 6 | PKI and SSL/TLS | Certificates and CAs | ✔ |
| 7 | Authenticating with Passwords | Hashes, salts, PBKDF2 | ✔ |
| 8 | Cryptography and Data | HTTPS login walkthrough | ✔ |
| 9 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- One shared key against a public and private pair
- Man-in-the-middle and why certificates exist
- Hash sensitivity and HMAC
- Salted, iterated password storage

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand classical ciphers and why they fail.

---

### Key Learning

- Cryptography protects confidentiality and integrity
- Encryption hides content, hashing detects change
- Classical ciphers show the idea but are easy to break

---

- **Caesar cipher:** a substitution cipher that shifts each letter by a fixed amount. There are only 25 useful keys, so brute force breaks it at once.
- **Transposition cipher:** keeps the letters and changes their order according to a key.
- **Monoalphabetic substitution:** maps every letter to another. The keyspace is huge, but **frequency analysis** breaks it, because letters such as e, t and a remain the most common. A site like quipqiup solves it in moments.

An algorithm is only considered secure if recovering the plaintext is infeasible in practice.

---

### Q1: You have received an encrypted message starting "Xjnvw lc sluxjmw jsqm wjpmcqbg jg wqcxqmnvw..." You can guess that it is a quote. Who said it?

`Miyamoto Musashi`

**Explanation:**  
The text is a substitution cipher, and solving it reveals the quote and its author.

---

### Insight

> It protects data even where the network cannot be trusted

---

### Common Struggles

- Confusing encoding with encryption

---

## Task 2: Symmetric Encryption

**Room Objective:**  
Encrypt and decrypt with a single shared key.

---

### Key Learning

- One shared key for both directions
- Fast, but the key has to be shared safely

---

The same key encrypts and decrypts. **DES** (1977, 56-bit key) was broken by brute force in the late 1990s. **AES** (2001) uses 128, 192 or 256-bit keys and repeats SubBytes, ShiftRows, MixColumns and AddRoundKey over several rounds. Other options include 3DES (deprecated), CAST5, Blowfish, Twofish and Camellia.

**Block ciphers** work on blocks, usually 128 bits. **Stream ciphers** work byte by byte.

With a good algorithm and a secret key you get confidentiality, integrity and authenticity. The problem is scale: 100 people need 4950 separate keys, and each has to be shared securely.

```bash
gpg --symmetric --cipher-algo AES256 message.txt
gpg --output original.txt --decrypt message.txt.gpg
openssl aes-256-cbc -pbkdf2 -iter 10000 -e -in message.txt -out encrypted
openssl aes-256-cbc -pbkdf2 -iter 10000 -d -in encrypted -out original.txt
```

Decryption must use the same options as encryption. `-pbkdf2` with `-iter` makes password guessing slower.

---

### Q1: Decrypt the file quote01 encrypted (using AES256) with the key s!kR3T55 using gpg. What is the third word in the file?

`waste`

**Explanation:**  
Read from the plaintext after decrypting with gpg.

---

### Q2: Decrypt the file quote02 encrypted (using AES256-CBC) with the key s!kR3T55 using openssl. What is the third word in the file?

`science`

**Explanation:**  
Read from the openssl output file.

---

### Q3: Decrypt the file quote03 encrypted (using CAMELLIA256) with the key s!kR3T55 using gpg. What is the third word in the file?

`understand`

**Explanation:**  
gpg handles Camellia the same way as AES.

---

### Insight

> The hard part is not the algorithm but the key

---

### Common Struggles

- Reusing keys and passwords

---

## Task 3: Asymmetric Encryption

**Room Objective:**  
Use RSA key pairs.

---

### Key Learning

- Public key encrypts, private key decrypts
- Slower, so often used to protect a symmetric key

---

Each user has a **public key** to share and a **private key** to keep secret. The channel only needs to preserve integrity, not secrecy.

| Goal | Encrypt with | Decrypt with |
|------|-------------|--------------|
| Confidentiality | Recipient's public key | Recipient's private key |
| Authenticity and non-repudiation | Sender's private key (in practice over a hash) | Sender's public key |

**RSA** (Rivest, Shamir, Adleman) multiplies two large primes, p and q, to get N, and relies on factoring N being hard. In the room's small example p = 157, q = 199 and N = 31243. It also depends on good random number generation.

```bash
openssl genrsa -out private-key.pem 2048
openssl rsa -in private-key.pem -pubout -out public-key.pem
openssl rsa -in private-key.pem -text -noout
openssl pkeyutl -encrypt -in plaintext.txt -out ciphertext -inkey public-key.pem -pubin
openssl pkeyutl -decrypt -in ciphertext -inkey private-key.pem -out decrypted.txt
```

In the text dump, `prime1` is p, `prime2` is q, `modulus` is N and the exponents are e and d.

---

### Q1: Bob has received the file ciphertext_message sent to him from Alice. What is the first word of the original plaintext?

`Perception`

**Explanation:**  
Decrypted with Bob's private key from the task folder.

---

### Q2: Take a look at Bob's private RSA key. What is the last byte of p?

`e7`

**Explanation:**  
The final byte of `prime1` in the key dump.

---

### Q3: Take a look at Bob's private RSA key. What is the last byte of q?

`27`

**Explanation:**  
The final byte of `prime2`.

---

### Insight

> Asymmetric solves the sharing problem

---

### Common Struggles

- Using the wrong key of the pair

---

## Task 4: Diffie-Hellman Key Exchange

**Room Objective:**  
Agree on a secret while others are listening.

---

### Key Learning

- Two sides agree a secret over an open channel
- It does not authenticate either side

---

Both sides agree on a prime q and a generator g in public. Each picks a private number, sends g raised to it mod q, and raises what it receives to its own private number.

| Step | Alice | Bob |
|------|-------|-----|
| Public values | q = 29, g = 3 | q = 29, g = 3 |
| Private number | 13 | 15 |
| Sends | 3^13 mod 29 = 19 | 3^15 mod 29 = 26 |
| Computes | 26^13 mod 29 = 10 | 19^15 mod 29 = 10 |

An eavesdropper sees q, g, 19 and 26 but cannot feasibly recover the key at real sizes. The exchange does not authenticate anyone, so it is open to **man-in-the-middle**.

```bash
openssl dhparam -out dhparams.pem 2048
openssl dhparam -in dhparams.pem -text -noout
```

---

### Q1: A set of Diffie-Hellman parameters can be found in the file dhparam.pem. What is the size of the prime number in bits?

`4096`

**Explanation:**  
Printed at the top of the parameter dump.

---

### Q2: What is the prime number's last byte (least significant byte)?

`4f`

**Explanation:**  
The final byte of the P value.

---

### Insight

> Without authentication a man in the middle can sit between them

---

### Common Struggles

- Thinking the shared secret is ever transmitted

---

## Task 5: Hashing

**Room Objective:**  
Detect changes with digests and HMAC.

---

### Key Learning

- A hash is one way and fixed length
- HMAC adds a secret key

---

A hash function turns any input into a fixed-size digest. SHA256 always gives 256 bits (64 hex characters), whether the file is 4 bytes or several gigabytes. Changing a single bit changes the whole digest, which makes hashes useful for integrity checks and password storage.

SHA224 to SHA512 and RIPEMD160 are still considered secure. **MD5** and **SHA-1** are broken because collisions can be produced.

**HMAC** adds a secret key, so only someone with the key can produce a valid value: `H(K⊕opad, H(K⊕ipad, text))`.

```bash
sha256sum order.json
openssl dgst -sha256 -hmac 'KEY' order.txt
```

---

### Q1: What is the SHA256 checksum of the file order.json?

`2c34b68669427d15f76a1c06ab941e3e6038dacdfb9209455c87519a3ef2c660`

**Explanation:**  
Output of `sha256sum` on the file.

---

### Q2: Open the file order.json and change the amount from 1000 to 9000. What is the new SHA256 checksum?

`11faeec5edc2a2bad82ab116bbe4df0f4bc6edd96adac7150bb4e6364a238466`

**Explanation:**  
A one-digit edit produces a completely different digest.

---

### Q3: Calculate the HMAC-SHA256 of the file order.txt using the key 3RfDFz82. What is the result?

`c7e4de386a09ef970300243a70a444ee2a4ca62413aeaeb7097d43d2c5fac89f`

**Explanation:**  
Computed with `openssl dgst` and the given key.

---

### Insight

> A matching hash shows the data did not change

---

### Common Struggles

- Calling hashing "encryption"

---

## Task 6: PKI and SSL/TLS

**Room Objective:**  
See how certificates stop man-in-the-middle.

---

### Key Learning

- Certificates bind a public key to an identity
- A certificate authority vouches for it

---

In the attack, Mallory sits between Alice and Bob and runs a separate exchange with each, reading and changing everything. Identity has to be proven, and **PKI** does that with certificates signed by a trusted **Certificate Authority (CA)**.

1. Generate a key pair and a **Certificate Signing Request (CSR)**
2. The CA checks it and signs the certificate
3. Clients that trust the CA accept it, then run the TLS handshake

A **self-signed** certificate has the same issuer and subject, so nobody independent vouches for it.

```bash
openssl req -new -nodes -newkey rsa:4096 -keyout key.pem -out cert.csr
openssl req -x509 -newkey rsa:4096 -nodes -keyout key.pem -out cert.pem -sha256 -days 365
openssl x509 -in cert.pem -text
```

---

### Q1: Inspect the certificate file cert.pem. What is the size of the public key in bits?

`4096`

**Explanation:**  
Shown in the certificate's public key section.

---

### Q2: Till which year is this certificate valid?

`2039`

**Explanation:**  
Taken from the "Not After" field.

---

### Insight

> Trust in TLS is trust in who signed the certificate

---

### Common Struggles

- Clicking past certificate warnings

---

## Task 7: Authenticating with Passwords

**Room Objective:**  
Store passwords so a breach does not hand them over.

---

### Key Learning

- Store salted hashes, never plain passwords
- A salt makes identical passwords hash differently
- Slow hashing functions make guessing expensive

---

| Method | Weakness |
|--------|----------|
| Plaintext | A breach exposes everything |
| Hash only | Rainbow tables map common hashes back to passwords |
| Hash with salt | Much better; each user needs separate work |
| PBKDF2 with salt | Many iterations make guessing slow |

A **salt** is a random value added before hashing. Use a strong function and a large salt, not MD5.

Task 8 ties it together: on an HTTPS login the client validates the server's signed certificate, the handshake agrees a symmetric key, credentials travel inside that encrypted session, and the server compares them with a salted hash.

---

### Q1: You were auditing a system when you discovered that the MD5 hash of the admin password is 3fc0a7acf087f549ac2b266baf94b8b1. What is the original password?

`qwerty123`

**Explanation:**  
A common password, so its unsalted MD5 can simply be looked up.

---

### Insight

> HTTPS uses all of it at once: certificates for identity, asymmetric methods to set up, symmetric encryption for the data

---

### Common Struggles

- Believing a hash alone is enough without a salt

---

# Tools / Technologies Introduced

- GnuPG (gpg)
- OpenSSL
- sha256sum, hmac256
- quipqiup

---

# Cryptography Cheat Sheet

| Need | Use |
|------|-----|
| Bulk encryption | AES |
| Exchange without a shared secret | RSA or Diffie-Hellman |
| Detect changes | SHA256 |
| Detect changes by an attacker | HMAC or a signature |
| Prove identity of a server | CA-signed certificate |
| Store passwords | Salt plus PBKDF2 |

---

# Reflection

Running the commands made the split clear: gpg and openssl do the work, but only if both sides agree on algorithm, key and options.

> **Encrypt → Exchange → Verify → Authenticate**

### From a SOC / DFIR POV

- An unsalted MD5 password store should be treated as already cracked
- File hashes are evidence: record them when collecting, and compare before analysis
- A self-signed or unexpected certificate on internal traffic is worth a second look
