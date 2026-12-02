# TryHackMe Room: Introduction to Cryptography

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

Symmetric, asymmetric, hashing, PKI and password cracking.

---

## Tasks 1-2: Symmetric

**Q:** Who said the deciphered quote?  
**Answer:** `Miyamoto Musashi`  
**Why:** Cipher exercise.

**Q:** Third word (AES256, gpg)?  
**Answer:** `waste`  
**Why:** Decrypted file.

**Q:** Third word (AES256-CBC, openssl)?  
**Answer:** `science`  
**Why:** Decrypted file.

**Q:** Third word (CAMELLIA256, gpg)?  
**Answer:** `understand`  
**Why:** Decrypted file.

---

## Tasks 3-4: Asymmetric and Diffie-Hellman

**Q:** First word of the plaintext?  
**Answer:** `Perception`  
**Why:** RSA decryption.

**Q:** Last byte of p?  
**Answer:** `e7`  
**Why:** Private key dump.

**Q:** Last byte of q?  
**Answer:** `27`  
**Why:** Private key dump.

**Q:** Size of the prime in bits?  
**Answer:** `4096`  
**Why:** dhparam.pem.

**Q:** Prime's last byte?  
**Answer:** `4f`  
**Why:** dhparam.pem.

---

## Tasks 5-7: Hashing, PKI, passwords

**Q:** SHA256 of order.json?  
**Answer:** `2c34b68669427d15f76a1c06ab941e3e6038dacdfb9209455c87519a3ef2c660`  
**Why:** sha256sum.

**Q:** SHA256 after changing the amount?  
**Answer:** `11faeec5edc2a2bad82ab116bbe4df0f4bc6edd96adac7150bb4e6364a238466`  
**Why:** Any change alters the hash.

**Q:** HMAC result?  
**Answer:** `c7e4de386a09ef970300243a70a444ee2a4ca62413aeaeb7097d43d2c5fac89f`  
**Why:** openssl dgst.

**Q:** Public key size?  
**Answer:** `4096`  
**Why:** Certificate.

**Q:** Certificate valid until?  
**Answer:** `2039`  
**Why:** Certificate.

**Q:** Original admin password?  
**Answer:** `qwerty123`  
**Why:** Weak password hash lookup.
