# TryHackMe Room: Phishing Analysis Fundamentals

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Email Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why phishing remains a common initial access route.

---

## Task 2: The Email Address

**Room Objective:**  
Break an address into its parts.

---

| Part | Meaning |
|-----|--------|
| Username | The mailbox |
| @ | Separator |
| Domain | The server responsible for the mail |

Ray Tomlinson introduced the `@` symbol on ARPANET in the 1970s.

---

### Q1: Identify the domain in `hatsalesman@tryhatme.com`

`tryhatme.com`

**Explanation:**  
Everything after the `@`.

---

## Task 3: Email Delivery

**Room Objective:**  
Follow an email from sender to recipient.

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

### Q1: Which protocol sends an email from a client to a mail server?

`SMTP`

**Explanation:**  
Simple Mail Transfer Protocol handles sending.

---

### Q2: Which service looks up the recipient domain's mail server?

`DNS`

**Explanation:**  
It returns where mail for that domain should go.

---

### Q3: Bob wants his email on his phone and laptop. Which protocol?

`IMAP`

**Explanation:**  
It syncs across devices.

---

## Task 4: Email Headers

**Room Objective:**  
Extract metadata from a message.

---

An email has a **header** (metadata) and a **body** (content). Key fields: From, To, Reply-To, Subject, Date.

View the raw source in Thunderbird with **View → Message Source** or `Ctrl + U`.

---

### Q1: What is the full subject line of email1.eml?

`Help protect your budget by protecting your home`

**Explanation:**  
Read from the Subject header.

---

### Q2: What IP is listed as X-Originating-IP?

`43.255.56.161`

**Explanation:**  
Visible only in the message source.

---

### Insight

> The display name is the easiest thing to fake

---

## Task 5: Email Body

**Room Objective:**  
Inspect HTML and rebuild attachments.

---

| Attachment header | Meaning |
|------------------|--------|
| Content-Type | File type |
| Content-Disposition | Attachment and filename |
| Content-Transfer-Encoding | e.g. base64 |

The base64 block can be decoded in CyberChef to recover the file.

---

### Q1: What is the Content-Type of the attachment in email2.txt?

`application/pdf`

**Explanation:**  
Read from the attachment's MIME headers.

---

### Q2: What is the name of the attachment?

`zmqpalgh.pdf`

**Explanation:**  
From Content-Disposition.

---

### Q3: Decode the base64. What is the hidden flag?

`THM{BENIGN_PDF_ATTACHMENT}`

**Explanation:**  
Found in the rebuilt PDF.

---

## Task 6: Types of Phishing

**Room Objective:**  
Recognise malicious email types and their signs.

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

### Q1: Which organisation is spoofed in email3.eml?

`Home Depot`

**Explanation:**  
The message imitates its branding.

---

### Q2: What is the sender's email address?

`support@teckbe.com`

**Explanation:**  
The real address does not belong to the brand.

---

### Q3: What is the defanged X-Originating-IP?

`103[.]234[.]236[.]83`

**Explanation:**  
Taken from the source and defanged.

---

### Q4: Which mail server generated the Authentication-Results header?

`atlas102.free.mail.gq1.yahoo.com`

**Explanation:**  
Named at the start of that header.

---

### Common Struggles

- Trusting the display name
- Clicking a link while analysing it
- Skipping the message source

---

## Task 7: Conclusion

**Business Email Compromise:** an attacker uses a real internal mailbox to trick others.

---

### Q1: What attack, abbreviated BEC, uses a compromised email to commit fraud?

`Business Email Compromise`

**Explanation:**  
It is convincing because the account is genuine.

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

- Headers are evidence of where a message really came from
- Record indicators defanged
