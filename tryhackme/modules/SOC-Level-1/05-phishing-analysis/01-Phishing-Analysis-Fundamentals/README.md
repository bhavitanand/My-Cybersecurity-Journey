<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-05-phishing-analysis-01-phishing-analysis-fundamentals.svg" alt="Phishing Analysis Fundamentals banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Phishing Analysis Fundamentals

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Email Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails1tryoe"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735575404083" width="110" alt="Phishing Analysis Fundamentals room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails1tryoe"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room covers **how email works** and what to inspect when a message looks suspicious.

It covers:

- Email address structure
- Delivery protocols
- Headers and body
- Types of malicious email
- Defanging

> Read the **source**, not just what the mail client shows

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | The Email Address | Structure | ✔ |
| 3 | Email Delivery | SMTP, POP3, IMAP | ✔ |
| 4 | Email Headers | Metadata | ✔ |
| 5 | Email Body | HTML and attachments | ✔ |
| 6 | Types of Phishing | Recognition | ✔ |
| 7 | Conclusion | BEC | ✔ |

---

# Key Concepts Covered

- Username and domain
- SMTP, POP3, IMAP and DNS
- Message source
- Base64 attachments
- Phishing variants and BEC

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Sender")
    n1("SMTP server")
    n2("Recipient mail server")
    n3("Inbox via POP3 or IMAP")
    n4("Headers reveal the path")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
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
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Phishing Analysis Fundamentals))
    Introduction
      Room goals
    The Email Address
      Structure
    Email Delivery
      SMTP, POP3, IMAP
    Email Headers
      Metadata
    Email Body
      HTML and attachments
    Types of Phishing
      Recognition
    Conclusion
      BEC
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why phishing remains a common initial access route.

---

### Key Learning

- Spam is mostly noise, **phishing** is built to get something: credentials, money or code execution
- One user clicking once is enough to give an attacker a foothold
- My job as a defender is to take the email apart, judge it, and feed what I learn back into controls

---

Phishing keeps working because it attacks the person and not the system. Firewalls and patching do nothing if a user is persuaded to type a password into a fake page or to open an attachment. The room's approach is to look at the **raw message**, work out where it really came from and what it wants, and only then decide whether it is benign or malicious. All the samples are `.eml` files in the `Email Samples` folder on the lab machine.

---

### Insight

> [!TIP]
> An email is evidence, so I read it as a file and not as a message addressed to me

---

### Common Struggles

> [!WARNING]
> - Treating spam and phishing as the same level of risk
> - Judging a mail by how professional it looks

---

## Task 2: The Email Address

**Room Objective:**  
Break an address into its parts.

---

### Key Learning

- Address = **username** + `@` + **domain**
- The domain decides which mail server receives it
- Look-alike domains are where most of the deception lives

---

| Part | Meaning |
|-----|--------|
| Username | The mailbox |
| @ | Separator |
| Domain | The server responsible for the mail |

Ray Tomlinson introduced the `@` symbol on ARPANET in the 1970s.

---

The room compares an address to a postal address: the domain is the building and the username is the mailbox inside it. That matters in triage because the two halves can be faked differently. A convincing username such as `support` or `billing` means nothing if the domain after the `@` is not one the organisation really owns, so I read the domain character by character, for things like a missing letter or a swapped one.

---

### Q1: Identify the domain in `hatsalesman@tryhatme.com`

`tryhatme.com`

> [!NOTE]
> **Explanation:**  
> Everything after the `@`.

---

### Insight

> [!TIP]
> The part before the `@` is chosen freely, the part after it is what I check

---

### Common Struggles

> [!WARNING]
> - Reading the username and skipping the domain
> - Missing one letter changes such as `microsof.com`

---

## Task 3: Email Delivery

**Room Objective:**  
Follow an email from sender to recipient.

---

### Key Learning

- **SMTP** sends, **POP3** and **IMAP** retrieve
- DNS tells the sending server where the recipient's mail server is
- POP3 keeps mail on one device, IMAP keeps it on the server and synced

---

| Protocol | Role |
|---------|-----|
| SMTP | Sends mail |
| POP3 | Downloads to one device, usually removes from the server |
| IMAP | Keeps mail on the server and syncs devices |

### Journey

1. Client sends to its mail server with SMTP
2. Server asks DNS for the recipient's mail server
3. DNS replies
4. Message is delivered
5. Recipient retrieves it with POP3 or IMAP

---

Knowing the route explains what appears in headers later. Every server that handles a message can add to it, so the path from sender to recipient leaves a trail I can read.

```text
Sender client --SMTP--> sender's mail server --(DNS lookup)--> recipient's mail server --POP3/IMAP--> recipient
```

The POP3 and IMAP difference also matters during response: with IMAP a malicious message is still on the server and can be searched and removed centrally, while a message pulled down with POP3 may now only exist on the user's device.

---

### Q1: Which protocol sends an email from a client to a mail server?

`SMTP`

> [!NOTE]
> **Explanation:**  
> Simple Mail Transfer Protocol handles sending.

---

### Q2: Which service looks up the recipient domain's mail server?

`DNS`

> [!NOTE]
> **Explanation:**  
> It returns where mail for that domain should go.

---

### Q3: Bob wants his email on his phone and laptop. Which protocol?

`IMAP`

> [!NOTE]
> **Explanation:**  
> It syncs across devices.

---

### Insight

> [!TIP]
> Where the mail is stored decides where I have to go to remove it

---

### Common Struggles

> [!WARNING]
> - Swapping which protocol sends and which receives
> - Forgetting that DNS is part of delivery

---

## Task 4: Email Headers

**Room Objective:**  
Extract metadata from a message.

---

### Key Learning

- **Header** is metadata, **body** is content
- The mail client hides most header fields, the **message source** shows all of them
- `X-Originating-IP` and `Reply-To` are only reliably visible in the source

---

An email has a **header** (metadata) and a **body** (content). Key fields: From, To, Reply-To, Subject, Date.

View the raw source in Thunderbird with **View → Message Source** or `Ctrl + U`.

---

| Field | What it tells me | What to compare it with |
|------|------------------|------------------------|
| From | Claimed sender | The real address behind the display name |
| Reply-To | Where answers go | The From domain |
| To | Intended recipient | Whether the user was addressed or only copied |
| Subject | The hook | Urgency, money, threats |
| Date | When it was sent | Other reports of the same campaign |
| X-Originating-IP | Where it was sent from | The sender domain's real infrastructure |

A From field can be written to say anything. The value of the raw source is that it holds details the sender did not design for me to look at.

---

### Q1: What is the full subject line of email1.eml?

`Help protect your budget by protecting your home`

> [!NOTE]
> **Explanation:**  
> Read from the Subject header.

---

### Q2: What IP is listed as X-Originating-IP?

`43.255.56.161`

> [!NOTE]
> **Explanation:**  
> Visible only in the message source.

---

### Insight

> [!TIP]
> The display name is the easiest thing to fake

---

### Common Struggles

> [!WARNING]
> - Only reading what Thunderbird renders
> - Not comparing Reply-To with From

---

## Task 5: Email Body

**Room Objective:**  
Inspect HTML and rebuild attachments.

---

### Key Learning

- Bodies are plain text or **HTML**
- HTML can hide where a link or image really points
- Attachments travel inside the message as encoded text, usually **base64**

---

| Attachment header | Meaning |
|------------------|--------|
| Content-Type | File type |
| Content-Disposition | Attachment and filename |
| Content-Transfer-Encoding | e.g. base64 |

The base64 block can be decoded in CyberChef to recover the file.

---

Rendered view and source view are two readings of the same message. The rendered view shows what the victim saw, including logos and buttons. The source shows the real `href` behind each button, remote images that the client blocked, and the MIME blocks that hold attachments. Base64 is only an encoding, not protection, so copying the block into CyberChef (From Base64, then save the output) gives back the original file. I do that in the lab VM only, because the rebuilt file is the real attachment.

---

### Q1: What is the Content-Type of the attachment in email2.txt?

`application/pdf`

> [!NOTE]
> **Explanation:**  
> Read from the attachment's MIME headers.

---

### Q2: What is the name of the attachment?

`zmqpalgh.pdf`

> [!NOTE]
> **Explanation:**  
> From Content-Disposition.

---

### Q3: Decode the base64. What is the hidden flag?

`THM{BENIGN_PDF_ATTACHMENT}`

> [!NOTE]
> **Explanation:**  
> Found in the rebuilt PDF.

---

### Insight

> [!TIP]
> Base64 hides a file from my eyes, not from my tools

---

### Common Struggles

> [!WARNING]
> - Copying the base64 block with a header line still attached
> - Opening a rebuilt attachment on a normal machine

---

## Task 6: Types of Phishing

**Room Objective:**  
Recognise malicious email types and their signs.

---

### Key Learning

- The names describe **who is targeted and through what channel**
- The tricks stay the same: spoofing, urgency, brand copying, hidden links, disguised files
- Indicators are **defanged** before being shared

---

| Type | Description |
|-----|------------|
| Spam / malspam | Bulk unsolicited mail, malicious form |
| Phishing | Impersonates a trusted entity |
| Spear phishing | Targeted |
| Whaling | Targets executives |
| Smishing | SMS |
| Vishing | Voice calls |

### Warning Signs

- Spoofed sender
- Urgency
- Brand imitation
- Poor grammar (less reliable now with AI)
- Generic greeting
- Hidden or shortened links
- Disguised attachments such as `invoice.pdf.exe`

### Defanging

```text
http://www.suspiciousdomain.com  ->  hxxp[://]www[.]suspiciousdomain[.]com
```

---

Spear phishing and whaling use research about the victim, so they often have fewer obvious mistakes than bulk phishing. Smishing and vishing move the same pressure to SMS and phone calls, where there is no header to inspect at all. For email, I work through the sender first, then the wording, then every link and attachment. Defanging replaces characters so that nothing in my notes or ticket can be clicked by accident.

---

### Q1: Which organisation is spoofed in email3.eml?

`Home Depot`

> [!NOTE]
> **Explanation:**  
> The message imitates its branding.

---

### Q2: What is the sender's email address?

`support@teckbe.com`

> [!NOTE]
> **Explanation:**  
> The real address does not belong to the brand.

---

### Q3: What is the defanged X-Originating-IP?

`103[.]234[.]236[.]83`

> [!NOTE]
> **Explanation:**  
> Taken from the source and defanged.

---

### Q4: Which mail server generated the Authentication-Results header?

`atlas102.free.mail.gq1.yahoo.com`

> [!NOTE]
> **Explanation:**  
> Named at the start of that header.

---

### Insight

> [!TIP]
> Urgency is the one sign that survives even when the spelling is perfect

---

### Common Struggles

> [!WARNING]
> - Relying on bad grammar as the main test
> - Pasting live links into tickets

---

## Task 7: Conclusion

### Key Learning

- **BEC** uses a real internal mailbox
- Sender checks pass because the account is genuine
- The tell is in the request: payments, changed bank details, urgency

---

**Business Email Compromise:** an attacker uses a real internal mailbox to trick others.

---

Business Email Compromise is the case where header checks help least. The mail really does come from a colleague's account, because the attacker is signed into it. Detection moves from "is this address real" to "is this normal for this person", and confirmation should happen through another channel such as a phone call to a known number.

---

### Q1: What attack, abbreviated BEC, uses a compromised email to commit fraud?

`Business Email Compromise`

> [!NOTE]
> **Explanation:**  
> It is convincing because the account is genuine.

---

### Insight

> [!TIP]
> A genuine sender does not make a genuine request

---

### Common Struggles

> [!WARNING]
> - Closing an alert because SPF and the sender look fine

---

# Tools / Technologies Introduced

- Thunderbird
- CyberChef

---

# Email Triage Cheat Sheet

1. Sender address, not just name
2. Reply-To and originating IP
3. Authentication results
4. Links (defang them)
5. Attachments (decode safely)

---

# Reflection

Reported emails are likely to be a regular part of my alert queue.

> **Header → Body → Links → Attachment**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Headers are evidence of where a message really came from
> - Record indicators defanged
