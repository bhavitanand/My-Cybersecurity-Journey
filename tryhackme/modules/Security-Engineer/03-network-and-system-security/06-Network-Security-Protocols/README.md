<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-security-engineer-03-network-and-system-security-06-network-security-protocols.svg" alt="Network Security Protocols banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Network Security Protocols

**Path:** Security Engineer  
**Module Type:** Concept (Secure Protocols by Layer)  
**Difficulty:** Intermediate  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/networksecurityprotocols"><img src="https://cdn-images.tryhackme.com/room-icons/847a4406931cf36d675800e1a95eb08f.png" width="110" alt="Network Security Protocols room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/networksecurityprotocols"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room goes through the protocols that protect data in transit, **layer by layer**.

It covers:

- HTTPS, FTPS, SMTPS and POP3S
- DNSSEC, OpenPGP and SSH
- The TLS handshake and SOCKS5
- IPsec and VPNs

> Most "S" protocols are the old protocol **wrapped in TLS**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Prerequisites | ✔ |
| 2 | Application Layer | Web, file and mail protocols | ✔ |
| 3 | More Secure Protocols | DNSSEC, OpenPGP, SSH | ✔ |
| 4 | Presentation and Session Layers | TLS and SOCKS5 | ✔ |
| 5 | Network Layer | IPsec and VPN | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Cleartext protocols and their replacements
- Transport encryption against end-to-end encryption
- Signing for authenticity and integrity
- Tunnel and transport modes

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Telnet, FTP, HTTP")
    n1("Replaced by SSH, SFTP, HTTPS")
    n2("Signed and encrypted traffic")
    n0 --> n1
    n1 --> n2
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Network Security Protocols))
    Introduction
      Prerequisites
    Application Layer
      Web, file and mail protocols
    More Secure Protocols
      DNSSEC, OpenPGP, SSH
    Presentation and Session Layers
      TLS and SOCKS5
    Network Layer
      IPsec and VPN
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Application Layer

**Room Objective:**  
Compare cleartext protocols with their secure versions.

---

### Key Learning

- Many application protocols are cleartext by default
- FTP, SMTP and HTTP expose content on the wire
- Ports identify the expected protocol

---

| Cleartext | Port | Secure | Port |
|-----------|------|--------|------|
| HTTP | 80 | HTTPS | 443 |
| FTP | 21 | FTPS explicit / implicit | 21 / 990 |
| SMTP | 25 | SMTPS / submission with STARTTLS | 465 / 587 |
| POP3 | 110 | POP3S | 995 |

**FTP** uses a control channel and a separate data channel. In **active** mode the server connects back to the client (from port 20), which client firewalls block. In **passive** mode the client sends `PASV` and opens the data connection itself. FTPS can start encrypted (implicit) or upgrade on request (explicit).

**SMTP** sends mail; **POP3** downloads it, often removing it from the server.

---

A protocol is the agreed set of rules for how processes exchange data, each working at a layer and, for TCP and UDP services, on known ports. **HTTPS** is HTTP wrapped in SSL/TLS: the requests (GET, POST, PUT) and responses are the same, but a capture of plain HTTP shows everything in cleartext.

---

### Q1: What is the default port for HTTPS?

`443`

> [!NOTE]
> **Explanation:**  
> HTTP over TLS listens on 443.

---

### Q2: In a passive FTP connection, what command does the client first send over the command channel?

`PASV`

> [!NOTE]
> **Explanation:**  
> It asks the server for a port to connect to.

---

### Insight

> [!TIP]
> Check whether a protocol protects credentials before using it

---

### Common Struggles

> [!WARNING]
> - Mixing up active and passive FTP

---

## Task 3: Application Layer - More Secure Protocols

**Room Objective:**  
Add authenticity to DNS and privacy to email.

---

### Key Learning

- Secure versions add encryption and authentication
- S/MIME and PGP protect email content
- SSH and HTTPS protect sessions

---

- **DNSSEC:** zone owners sign records and publish the public key, giving authenticity and integrity. It does not encrypt queries
- **OpenPGP** (RFC 4880): end-to-end signing and encryption; **PGP** was written by Phil Zimmermann and **GnuPG** is the free implementation. TLS only protects mail between hops, while OpenPGP keeps the body hidden from mail servers. Headers stay visible
- **SSH:** replaces Telnet and rlogin with encrypted, integrity-protected sessions

```bash
gpg --gen-key
gpg --encrypt --sign --armor -r recipient@example.com message.txt
```

---

**DNSSEC** addresses forged DNS replies. The zone owner **signs records** with a private key and publishes the public key, so a resolver can check **authenticity** and **integrity**. It does not hide the query.

```bash
sudo tshark port 53
```

The room goes on to OpenPGP for protecting email, since early email had no security design.

---

### Q1: What does PGP stand for?

`Pretty Good Privacy`

> [!NOTE]
> **Explanation:**  
> The original encryption program.

---

### Q2: What does GPG stand for?

`Gnu Privacy Guard`

> [!NOTE]
> **Explanation:**  
> The GNU implementation of OpenPGP.

---

### Q3: What command would you use to generate a key pair using gpg?

`gpg --gen-key`

> [!NOTE]
> **Explanation:**  
> It prompts for a name and email, then creates both keys.

---

### Q4: Of rlogin (1), telnet (2) and ssh (3), provide the number of the client that encrypts the traffic.

`3`

> [!NOTE]
> **Explanation:**  
> Only SSH encrypts the session.

---

### Insight

> [!TIP]
> HTTPS, SFTP and similar replace their plain forms

---

### Common Struggles

> [!WARNING]
> - Confusing SFTP with FTPS

---

## Task 4: Presentation and Session Layers

**Room Objective:**  
Follow the TLS handshake and SOCKS5.

---

### Key Learning

- TLS protects data between the application and transport layers
- The handshake agrees keys before data flows
- Certificates identify the server

---

The TLS handshake as the room describes it (the RSA key exchange form):

1. Client Hello: version, cipher suites, random value
2. Server Hello: chosen suite, certificate, random value
3. Client verifies the certificate against trusted CAs
4. Client sends a premaster secret encrypted with the server's public key
5. Server decrypts it
6. Both derive the same session keys
7. Both send Finished

TLS 1.3 replaces step 4 with an ephemeral Diffie-Hellman exchange.

**SOCKS5** relays traffic through a proxy. The client's first byte is the version (`0x05`), followed by the authentication methods it supports; the proxy picks one, then the client names the destination host and port.

---

### TLS handshake

1. Client Hello: version, cipher suites, random bytes
2. Server Hello: certificate, chosen suite, random bytes
3. Client verifies the certificate against its trusted CAs
4. Client sends a premaster secret encrypted with the server's public key
5. Server decrypts it
6. Both derive the same session keys, which are never sent
7. Finished messages, then encrypted data

This is the RSA style handshake the room describes; TLS 1.3 uses ephemeral Diffie-Hellman instead. TLS wraps other protocols: HTTPS on 443, FTPS on 990.

**SOCKS5** is a proxy protocol that relays a client's connection through an intermediate server, for example past a firewall.

---

### Q1: Does the hello message during the SSL handshake include the TLS version (yea/nay)?

`yea`

> [!NOTE]
> **Explanation:**  
> Both sides need to agree on a version.

---

### Q2: What is the SOCKS version if the client sends the first byte 0x05?

`5`

> [!NOTE]
> **Explanation:**  
> The first byte is the version number.

---

### Q3: What is the flag after completing the static site exercise?

`THM{GOT_THE_SSLKEY}`

> [!NOTE]
> **Explanation:**  
> Shown after completing the exercise.

---

### Insight

> [!TIP]
> Key logs allow decryption, so they are sensitive

---

### Common Struggles

> [!WARNING]
> - Assuming TLS hides who is talking to whom

---

## Task 5: Network Layer

**Room Objective:**  
Understand IPsec and VPNs.

---

### Key Learning

- IPsec protects IP packets, the base of many VPNs
- AH gives integrity, ESP also encrypts
- Tunnel mode protects the whole original packet

---

| IPsec part | Provides |
|------------|----------|
| AH | Authentication and integrity, no encryption |
| ESP | Authentication, integrity and confidentiality |
| SA / IKE | Negotiates keys and algorithms |

**Transport mode** protects the payload; **tunnel mode** protects the whole original packet, hiding internal addresses. VPNs are usually built on IPsec or SSL/TLS (OpenVPN). **PPTP** is no longer considered secure.

---

| IPsec part | Provides |
|-----------|----------|
| AH | Authentication and integrity, no confidentiality |
| ESP | Authentication, integrity and confidentiality |
| Security Association (for example IKE) | Negotiates keys and algorithms |

| Mode | Covers |
|-----|-------|
| Transport | The transport header and data |
| Tunnel | The whole original IP packet, inside a new one |

A **VPN** builds a private connection over a public network, joining remote offices and users. TCP/IP was not designed with confidentiality or integrity in mind, which is the gap these protocols fill.

---

### Q1: What does ESP stand for?

`Encapsulating Security Payload`

> [!NOTE]
> **Explanation:**  
> The IPsec protocol that encrypts.

---

### Q2: Which protocol does the Cisco VPN client use to establish a VPN connection?

`IPsec`

> [!NOTE]
> **Explanation:**  
> The room names Cisco VPN systems as IPsec based.

---

### Q3: Which protocol does the OpenVPN project use for encryption and authentication?

`SSL/TLS`

> [!NOTE]
> **Explanation:**  
> OpenVPN is built on TLS.

---

### Insight

> [!TIP]
> Encrypted in transit does not mean hidden from the servers it passes through

---

### Common Struggles

> [!WARNING]
> - Mixing up active and passive FTP
> - Confusing AH with ESP
> - Thinking DNSSEC encrypts DNS

---

# Tools / Technologies Introduced

- OpenSSL/TLS, GnuPG, SSH
- IPsec, OpenVPN, SOCKS5

---

# Secure Protocols Cheat Sheet

| Instead of | Use |
|------------|-----|
| HTTP | HTTPS |
| FTP | FTPS or SFTP |
| Telnet, rlogin | SSH |
| SMTP, POP3, IMAP | Their TLS versions |
| Unsigned DNS | DNSSEC |
| PPTP | IPsec or OpenVPN |

---

# Reflection

Sorting protocols by layer showed that each protects a different stretch of the journey.

> **Encrypt → Authenticate → Verify integrity**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Cleartext protocols on the network are both a finding and a source of readable evidence
> - Encrypted traffic still shows addresses, ports, timing and often the server name
> - Unexpected SOCKS or VPN traffic can be tunnelling
