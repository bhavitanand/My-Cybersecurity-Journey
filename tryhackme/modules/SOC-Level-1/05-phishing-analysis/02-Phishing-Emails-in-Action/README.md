<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-soc-level-1-05-phishing-analysis-02-phishing-emails-in-action.svg" alt="Phishing Emails in Action banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Phishing Emails in Action

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Phishing Samples)  
**Difficulty:** Beginner  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails2rytmuv"><img src="https://cdn-images.tryhackme.com/room-icons/dcee6ebae40a07669dbec48b3c7f0a61.png" width="110" alt="Phishing Emails in Action room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/phishingemails2rytmuv"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room studies **real phishing samples** and the techniques each one uses.

It covers:

- Spoofed senders and display names
- URL shorteners and redirection chains
- Tracking pixels
- Credential harvesting
- Malicious attachments

> Every sample borrows **a brand people already trust**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Cancel Your Order | Spoofing and short links | ✔ |
| 3 | Track Your Package | Pixel tracking | ✔ |
| 4 | Download Document Here | Credential harvesting | ✔ |
| 5 | Your Account Is on Hold | Attachment lure | ✔ |
| 6 | Your Recent Purchase | BCC and .dot file | ✔ |
| 7 | Scheduled Shipment | Excel payload | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Display name mismatch
- Link manipulation
- Tracking pixels
- Redirect chains
- BCC delivery

---

# Samples at a Glance

| Sample | Impersonates | Main trick |
|-------|-------------|-----------|
| Order receipt | PayPal | Shortened "Cancel the order" button |
| Parcel notice | Distribution Center | Tracking pixel and link |
| Fax document | OneDrive / Adobe | Redirects to a fake login |
| Account on hold | Netflix | PDF containing the link |
| Purchase notice | Apple Support | Blank body, .dot attachment |
| Shipment | DHL | Excel file that runs code |

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Spoofed display name")
    n1("Urgent message")
    n2("Disguised link")
    n3("Redirect chain")
    n4("Credential page")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Phishing Emails in Action))
    Introduction
      Room goals
    Cancel Your Order
      Spoofing and short links
    Track Your Package
      Pixel tracking
    Download Document Here
      Credential harvesting
    Your Account Is on Hold
      Attachment lure
    Your Recent Purchase
      BCC and .dot file
    Scheduled Shipment
      Excel payload
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Learn to tell a routine notification from a credential attack.

---

### Key Learning

- These are samples built from **real phishing emails**
- The aim is to tell a routine notification apart from credential theft or malware delivery
- Nothing in them should be clicked or visited

---

The previous room explained the parts of an email. This one shows how attackers arrange those parts to look like mail people receive every day: receipts, parcel notices, shared documents, billing problems and shipping invoices. For each sample I looked for the same four things: who it claims to be, who it really came from, what it wants me to do and what would happen if I did it.

---

### Insight

> [!TIP]
> The most effective lure is the most ordinary looking one

---

### Common Struggles

> [!WARNING]
> - Forgetting these contain real indicators and handling them casually

---

## Task 2: Cancel Your Order

**Room Objective:**  
Spot spoofing and hidden destinations.

---

### Key Learning

- A transaction you did not make creates instant urgency
- The sender text claims PayPal but the address is on an unrelated domain
- A **URL shortener** hides the destination

---

- Subject creates urgency over a purchase
- Claims `service@paypal.com` but is sent from another domain
- Button uses a URL shortener; tools such as WhereGoes expand it safely

---

The only thing to interact with is the "Cancel the order" button, which is the point: a worried victim has one obvious way to "fix" the problem. The To address was also unusual for a Yahoo mailbox. The raw source shows the button leading to a shortened link, and an expander such as WhereGoes follows the redirects without my browser ever loading the page.

---

### Q1: Who is listed as the Merchant in the email body?

`Amazing Stuff`

> [!NOTE]
> **Explanation:**  
> Shown on the fake receipt.

---

### Insight

> [!TIP]
> The button offering to cancel the problem is the attack

---

### Common Struggles

> [!WARNING]
> - Hovering over a shortened link and learning nothing from it
> - Opening the link to find out where it goes

---

## Task 3: Track Your Package

**Room Objective:**  
Understand pixel tracking and link manipulation.

---

### Key Learning

- A tracking number in the subject adds false legitimacy
- A **tracking pixel** reports that the message was opened
- Link text and link destination are independent

---

- Display name and sender address do not match
- A tiny image (`Tracking.png`) reports that the mail was opened
- Many providers block images for this reason

---

Yahoo blocked the images and disabled the link, so hovering showed nothing and the source was needed. There the "tracking number" link includes an image file named `Tracking.png`. Loading it would contact the sender's server and confirm that the address is live and read, which makes the victim a better target next time. This is why many providers block remote images by default.

---

### Q1: What root domain does the hyperlink point to? (defanged)

`devret[.]xyz`

> [!NOTE]
> **Explanation:**  
> Read from the raw source.

---

### Insight

> [!TIP]
> Just opening a mail with images enabled can tell an attacker something

---

### Common Struggles

> [!WARNING]
> - Assuming an email with no attachment cannot report anything back

---

## Task 4: Download Document Here

**Room Objective:**  
Follow a multi stage redirection.

---

### Key Learning

- Layering brands (OneDrive, then Adobe, then a mail login) builds trust step by step
- A same day expiry stops the victim from pausing
- The error message after login is deliberate

---

1. Email with a same day expiry
2. Fake OneDrive page
3. Fake Adobe page
4. Login form that sends credentials to the attacker and shows a generic error

---

Each redirect moves the victim further from the original email and past filters that only check the first link. The final page asks them to sign in with their email provider to view the document. It does not authenticate anything: whatever is typed is sent to the attacker and a generic error is shown, so the victim may simply think they mistyped. The sample has awkward wording, but that tell is fading as attackers can generate clean text.

### What I would do for a user who entered details

1. Reset the password immediately
2. End active sessions
3. Check mailbox rules and forwarding
4. Search for the same mail in other inboxes

---

### Q1: What is this type of attack called?

`Credential Harvesting`

> [!NOTE]
> **Explanation:**  
> The portal exists only to collect usernames and passwords.

---

### Insight

> [!TIP]
> A login error after a document link is a reason to reset the password

---

### Common Struggles

> [!WARNING]
> - Believing the victim is safe because the login "failed"

---

## Task 5: Your Account Is on Hold

**Room Objective:**  
Analyse an attachment based lure.

---

### Key Learning

- Account suspension is a pressure tactic
- Putting the link **inside a PDF** gets it past filters that read the body
- One genuine link can sit beside the malicious one

---

- Suspended account pressure
- Misspelt brand and odd phone format
- Link hidden inside a PDF
- Uses a real Netflix help link to look genuine

---

The display name reads "Netllx billing", a misspelling that is easy to read past. The body asks the user to open the PDF, where an "Update Payment Account" link points to a domain that is not Netflix's. The mail also quotes the real Netflix help centre, which makes the whole message feel verified, and uses an oddly formatted phone number. The same sample is analysed with tools in the next room.

---

### Q1: What is the real sender address behind the "Netllx billing" name?

`z99@musacombi.online`

> [!NOTE]
> **Explanation:**  
> The domain has nothing to do with Netflix.

---

### Insight

> [!TIP]
> One real link in a message says nothing about the others

---

### Common Struggles

> [!WARNING]
> - Trusting a message because part of it checks out

---

## Task 6: Your Recent Purchase

**Room Objective:**  
Notice delivery oddities.

---

### Key Learning

- **BCC** hides who else received it
- A blank body leaves the attachment as the only thing to open
- A `.dot` file is a Word **template**, strange for a receipt

---

- Recipient is BCCed
- Body is blank
- Attachment is a `.dot` Word template with an image linking to a phishing site

---

The sender shows as "Apple Support" with a mismatched address and typos in the From and To fields. Opening the template shows a large image, and clicking it goes to a very long URL containing words like `apps` and `ios` to look related. Length and complexity there are a warning sign and not a reassurance.

---

### Q1: What does BCC stand for?

`Blind Carbon Copy`

> [!NOTE]
> **Explanation:**  
> Recipients are hidden from each other.

---

### Q2: What is the file extension of the attachment?

`.dot`

> [!NOTE]
> **Explanation:**  
> An unusual format for a receipt.

---

### Insight

> [!TIP]
> When there is nothing to read, the attacker wants me to open something

---

### Common Struggles

> [!WARNING]
> - Treating familiar words inside a URL as proof of the owner

---

## Task 7: Scheduled Shipment

**Room Objective:**  
Follow an attachment that runs code.

---

### Key Learning

- Courier lures suit businesses that really do ship goods
- The spreadsheet's link downloads and runs a payload
- Conflicting countries and languages are a useful inconsistency check

---

- DHL branding with a mismatched sender
- German domain, Indian city and Mandarin text conflict
- A link in the spreadsheet downloads and runs a payload

If it ran: persistence, data theft or ransomware.

---

The attachment is an `.xlsx` with one clickable link. Clicking it tries to download and execute `regasms.exe`. In the lab it ended in a system error, but the intent is clear. The name sits very close to the legitimate Windows tool `RegAsm.exe`, so a quick look at a process list could pass over it.

---

### Q1: What executable does the Excel attachment try to run?

`regasms.exe`

> [!NOTE]
> **Explanation:**  
> Shown in the execution screenshot.

---

### Insight

> [!TIP]
> A crash in a sandbox does not make the file harmless, it shows what it tried

---

### Common Struggles

> [!WARNING]
> - Treating a failed payload as a false positive

---

## Task 8: Conclusion

### Key Learning

- Sender, links, attachments and pressure, checked in that order
- The real destination matters more than the visible text

---

- Compare sender, links and attachments against what the brand would really send

---

Across the six samples the brands changed but the structure did not: a trusted name, a reason to hurry and one action to take.

---

### Insight

> [!TIP]
> If I can name the action the mail pushes me towards, I know what to investigate

---

### Common Struggles

> [!WARNING]
> - Remembering brands instead of techniques

---

# Tools / Technologies Introduced

- WhereGoes
- Message source view

---

# Red Flag Cheat Sheet

| Check | Red flag |
|------|---------|
| From | Name and domain disagree |
| To | BCC or odd address |
| Links | Shortened or unrelated domain |
| Images | Tiny tracking pixel |
| Attachment | Unusual type |

---

# Reflection

Seeing real samples makes the signs easier to remember.

> **Lure → Click → Harvest or Execute**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Find who else received the same message
> - Check proxy logs for visits to the link
