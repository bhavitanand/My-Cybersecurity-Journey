<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-05-phishing-analysis-04-phishing-prevention.svg" alt="Phishing Prevention banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Phishing Prevention

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Email Security Controls)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails4gkxh"><img src="https://cdn-images.tryhackme.com/room-icons/31b1029c54838c4a8dfc2e84057aac33.png" width="110" alt="Phishing Prevention room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails4gkxh"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers the **controls that stop phishing** and has a hands-on look at SMTP traffic.

It covers:

- SPF, DKIM, DMARC
- S/MIME
- SMTP response codes
- Inspecting email in Wireshark
- Technical and user defences

> Authentication proves the **sender's domain**, not good intent

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | SPF | Authorised senders | ✔ |
| 3 | DKIM | Signatures | ✔ |
| 4 | DMARC | Policy | ✔ |
| 5 | S/MIME | Signing and encryption | ✔ |
| 6 | SMTP Responses | PCAP analysis | ✔ |
| 7 | Inspecting Emails | IMF and attachments | ✔ |
| 8 | How Organizations Stop Phishing | Layered defence | ✔ |
| 9 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- DNS based email authentication
- Public key cryptography for mail
- SMTP status codes
- Email gateways and sandboxing

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("SPF: allowed servers")
    n1("DMARC policy")
    n2("DKIM: signature")
    n3("Deliver, quarantine or reject")
    n0 --> n1
    n2 --> n1
    n1 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c0
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Phishing Prevention))
    Introduction
      Room goals
    SPF
      Authorised senders
    DKIM
      Signatures
    DMARC
      Policy
    S/MIME
      Signing and encryption
    SMTP Responses
      PCAP analysis
    Inspecting Emails
      IMF and attachments
    How Organizations Stop Phishing
      Layered defence
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Learn how organisations reduce phishing risk.

---

### Key Learning

- Four email controls: **SPF, DKIM, DMARC, S/MIME**
- Then SMTP traffic analysis and the wider defences
- ATT&CK also tracks Phishing for Information

---

Analysis deals with mail that has already arrived. This room is about stopping it earlier and proving who sent what. Each control answers a different question, so they are used together.

| Control | Question it answers |
|--------|--------------------|
| SPF | Is this server allowed to send for the domain? |
| DKIM | Was the message signed by the domain and left unchanged? |
| DMARC | Does the visible sender match, and what if not? |
| S/MIME | Is this the named person, and can only I read it? |

---

### Insight

> [!TIP]
> No single record stops phishing, they cover each other's gaps

---

### Common Struggles

> [!WARNING]
> - Expecting these controls to detect look-alike domains

---

## Task 2: Sender Policy Framework (SPF)

**Room Objective:**  
Understand which servers may send for a domain.

---

### Key Learning

- SPF is a DNS TXT list of authorised senders
- `include:` brings in a third party's allowed servers
- The ending decides how strict it is

---

An SPF record is a DNS TXT record.

```text
v=spf1 ip4:127.0.0.1 include:_spf.google.com -all
```

| Part | Meaning |
|-----|--------|
| `v=spf1` | Start of record |
| `ip4:` | Allowed IP |
| `include:` | Allowed domain |
| `-all` | Reject everyone else |

| Result | Intended action |
|-------|----------------|
| Pass, Neutral, None | Accept |
| SoftFail, PermError | Flag |
| Fail, TempError | Reject |

---

The receiving server compares the connecting IP with the record. In TryHackMe's record no IPs appear directly; three `include` entries cover the services that send on its behalf. `-all` is a hard fail for everyone else, while `~all` gives the softer SoftFail seen in the header example, where the mail is still delivered but marked.

SPF checks the envelope sender, not necessarily the From line the user reads, which is the gap DMARC closes.

---

### Q1: How many domains may send email for TryHackMe in the record shown?

`3`

> [!NOTE]
> **Explanation:**  
> Three `include` domains are listed.

---

### Q2: What is the intended action for SoftFail?

`Flag`

> [!NOTE]
> **Explanation:**  
> Accept but mark as suspicious.

---

### Insight

> [!TIP]
> Every include is trust handed to someone else's mail servers

---

### Common Struggles

> [!WARNING]
> - Reading SoftFail as blocked
> - Thinking SPF protects the visible From address by itself

---

## Task 3: DKIM

**Room Objective:**  
Understand message signing.

---

### Key Learning

- Private key signs, public key in DNS verifies
- Survives forwarding, which SPF often does not
- `permerror` means verification could not succeed

---

The sending server signs with a private key; the receiver checks with the public key in DNS. DKIM survives forwarding.

```text
v=DKIM1; k=rsa; p=<public_key>
```

---

The signature covers parts of the message, so a change in transit breaks it. A permanent error can come from a missing or wrong DNS record, an invalid signature, a forwarder changing the message or misconfiguration. In the sample header the reason was that no key could be found for the signature.

---

### Q1: What is the reason for the permerror in the sample header?

`no key for signature`

> [!NOTE]
> **Explanation:**  
> The public key could not be found.

---

### Insight

> [!TIP]
> A failed signature is a question to investigate, not automatically an attack

---

### Common Struggles

> [!WARNING]
> - Confusing the roles of the private and public keys

---

## Task 4: DMARC

**Room Objective:**  
Understand alignment and policy.

---

### Key Learning

- DMARC adds **alignment** with the visible From domain
- Policy is `none`, `quarantine` or `reject`
- `rua` collects aggregate reports

---

DMARC requires the visible sender domain to align with SPF or DKIM and states what to do on failure.

```text
v=DMARC1; p=quarantine; rua=mailto:postmaster@website.com
```

| Policy | Effect |
|-------|-------|
| `p=none` | Monitor |
| `p=quarantine` | Send to spam |
| `p=reject` | Block |

---

SPF or DKIM can pass for a domain that is not the one shown to the user. DMARC requires the domain that passed to line up with the From domain. Organisations usually start at `p=none` to read the reports and find their own legitimate senders, then tighten. The room checked `microsoft.com`, which uses `p=reject`.

---

### Q1: Which policy gives the most protection?

`p=reject`

> [!NOTE]
> **Explanation:**  
> Failing mail is not delivered.

---

### Insight

> [!TIP]
> `p=none` tells me what is happening but protects nobody

---

### Common Struggles

> [!WARNING]
> - Believing that having a DMARC record means mail is being rejected

---

## Task 5: S/MIME

**Room Objective:**  
Understand signing and encryption of messages.

---

### Key Learning

- **Signing** proves identity and integrity
- **Encryption** keeps the content confidential
- Both rest on certificates and public key cryptography

---

| Component | Uses | Provides |
|----------|-----|---------|
| Digital signature | Sender's private key | Authentication, integrity, non-repudiation |
| Encryption | Recipient's public key | Confidentiality |

---

In the room's example Bob signs with his private key and Mary checks it with his public key. For secrecy Bob encrypts with Mary's public key and only her private key can open it. Replying works the same way in the other direction, so both need each other's certificates. My earlier notes on the underlying idea are under [Public Key Cryptography Basics](../../../Cyber-Security-101/06-cryptography/02-public-key-cryptography-basics).

---

### Q1: Which component ensures only the intended recipient can read the message?

`Encryption`

> [!NOTE]
> **Explanation:**  
> Only the recipient's private key can decrypt it.

---

### Insight

> [!TIP]
> Sign with my own key, encrypt with theirs

---

### Common Struggles

> [!WARNING]
> - Mixing up which key signs and which encrypts

---

## Task 6: Analyzing SMTP Responses

**Room Objective:**  
Filter SMTP codes in `traffic.pcap`.

---

### Key Learning

- SMTP reply codes explain what a server did with a message
- Wireshark filters on `smtp.response.code`
- Blocklist rejections appear in the response text

---

```text
smtp.response.code
smtp.response.code == 220
smtp.response.code == 552
```

---

| Code range | Meaning in general |
|-----------|-------------------|
| 2xx | Success, for example 220 service ready |
| 4xx | Temporary failure |
| 5xx | Permanent failure, for example 552 and 553 here |

Filtering by code turns a long capture into counts of what was accepted and what was refused.

---

### Q1: Which filter narrows results by SMTP response code?

`smtp.response.code`

> [!NOTE]
> **Explanation:**  
> The Wireshark field for status codes.

---

### Q2: How many packets contain 220 Service ready?

`19`

> [!NOTE]
> **Explanation:**  
> Count after filtering on 220.

---

### Q3: Which code was returned for the email blocked by spamhaus.org?

`553`

> [!NOTE]
> **Explanation:**  
> Found in the response text.

---

### Q4: What is the full response message?

`Requested action not taken: mailbox name not allowed (553)`

> [!NOTE]
> **Explanation:**  
> From the packet details.

---

### Q5: How many messages were blocked with code 552?

`6`

> [!NOTE]
> **Explanation:**  
> Count after filtering on 552.

---

### Insight

> [!TIP]
> The server's own reply often says why a mail was stopped

---

### Common Struggles

> [!WARNING]
> - Reading the code and not the message that comes with it

---

## Task 7: Inspecting Emails and Attachments

**Room Objective:**  
Look inside messages using IMF.

---

### Key Learning

- `imf` shows the email itself inside the capture
- Sender, recipient, client, content type and attachments are all visible
- This works because the traffic is unencrypted

---

```text
smtp
imf
```

IMF (Internet Message Format) exposes sender, recipient, content type and attachments.

---

After looking at server replies, the same capture can be read at message level. Following a packet number from the question to its details shows the attachment name, the mail client used and the encoding. An executable attachment type such as `.scr` is a strong indicator on its own.

---

### Q1: How many SMTP packets are available?

`512`

> [!NOTE]
> **Explanation:**  
> Count with the `smtp` filter.

---

### Q2: What is the attachment name in packet 270?

`document.zip`

> [!NOTE]
> **Explanation:**  
> From the packet contents.

---

### Q3: Which host IP is not responding according to packet 270?

`212.253.25.152`

> [!NOTE]
> **Explanation:**  
> Stated in the undeliverable message.

---

### Q4: Which email client sent attachment.scr?

`Microsoft Outlook Express 6.00.2600.0000`

> [!NOTE]
> **Explanation:**  
> Shown in the headers with the `imf` filter.

---

### Q5: What encoding does that attachment use?

`base64`

> [!NOTE]
> **Explanation:**  
> From its transfer encoding header.

---

### Insight

> [!TIP]
> A .scr attachment is an executable

---

### Common Struggles

> [!WARNING]
> - Using only the `smtp` filter and missing the message contents

---

## Task 8: How Organizations Stop Phishing

**Room Objective:**  
Combine technical and human controls.

---

### Key Learning

- Technical controls filter, user controls report
- Link rewriting allows a check at click time
- Reporting turns users into sensors

---

| Technical | User facing |
|----------|------------|
| Email filtering | Warning banners |
| Secure Email Gateways | Report phishing button |
| Link rewriting | Awareness training |
| Sandboxing | Simulations |

---

Gateways and filters act before delivery, banners and training act when the user is looking at the message, and a report button gets the sample to the SOC quickly. One early report lets the team remove the same mail from every other inbox before more people click.

---

### Q1: Which technique lets a team observe a file's behaviour safely?

`Sandboxing`

> [!NOTE]
> **Explanation:**  
> The file runs isolated from real systems.

---

### Insight

> [!TIP]
> A user who reports after clicking is still helping, so blame is counterproductive

---

### Common Struggles

> [!WARNING]
> - Relying on training alone or on filtering alone

---

## Task 9: Conclusion

### Key Learning

- Authenticate, filter, inspect, train
- SPF, DKIM and DMARC authenticate
- Gateways and users catch the rest

---

- Authentication, analysis and user reporting work together

---

The room links prevention back to analysis: the headers I read in earlier rooms contain the results of these very controls.

---

### Insight

> [!TIP]
> Authentication results are clues during triage as well as gates

---

### Common Struggles

> [!WARNING]
> - Treating a pass on all three as proof the mail is safe

---

# Tools / Technologies Introduced

- dmarcian tools
- Google Messageheader
- Wireshark

---

# Email Security Cheat Sheet

| Control | Question it answers |
|--------|--------------------|
| SPF | May this server send? |
| DKIM | Was it signed and unchanged? |
| DMARC | Do they align, and what if not? |
| S/MIME | Who signed, who can read? |

---

# Reflection

Reading authentication results is now part of how I judge a message.

> **SPF + DKIM + DMARC, then still look**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - A compromised real account passes all three checks
> - SMTP captures show what was blocked and why
