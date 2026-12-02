# TryHackMe Room: Phishing Emails in Action

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Phishing Samples)  
**Difficulty:** Beginner  
**Status:** Completed  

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

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Learn to tell a routine notification from a credential attack.

---

## Task 2: Cancel Your Order

**Room Objective:**  
Spot spoofing and hidden destinations.

---

- Subject creates urgency over a purchase
- Claims `service@paypal.com` but is sent from another domain
- Button uses a URL shortener; tools such as WhereGoes expand it safely

---

### Q1: Who is listed as the Merchant in the email body?

`Amazing Stuff`

**Explanation:**  
Shown on the fake receipt.

---

## Task 3: Track Your Package

**Room Objective:**  
Understand pixel tracking and link manipulation.

---

- Display name and sender address do not match
- A tiny image (`Tracking.png`) reports that the mail was opened
- Many providers block images for this reason

---

### Q1: What root domain does the hyperlink point to? (defanged)

`devret[.]xyz`

**Explanation:**  
Read from the raw source.

---

## Task 4: Download Document Here

**Room Objective:**  
Follow a multi stage redirection.

---

1. Email with a same day expiry
2. Fake OneDrive page
3. Fake Adobe page
4. Login form that sends credentials to the attacker and shows a generic error

---

### Q1: What is this type of attack called?

`Credential Harvesting`

**Explanation:**  
The portal exists only to collect usernames and passwords.

---

### Insight

> A login error after a document link is a reason to reset the password

---

## Task 5: Your Account Is on Hold

**Room Objective:**  
Analyse an attachment based lure.

---

- Suspended account pressure
- Misspelt brand and odd phone format
- Link hidden inside a PDF
- Uses a real Netflix help link to look genuine

---

### Q1: What is the real sender address behind the "Netllx billing" name?

`z99@musacombi.online`

**Explanation:**  
The domain has nothing to do with Netflix.

---

## Task 6: Your Recent Purchase

**Room Objective:**  
Notice delivery oddities.

---

- Recipient is BCCed
- Body is blank
- Attachment is a `.dot` Word template with an image linking to a phishing site

---

### Q1: What does BCC stand for?

`Blind Carbon Copy`

**Explanation:**  
Recipients are hidden from each other.

---

### Q2: What is the file extension of the attachment?

`.dot`

**Explanation:**  
An unusual format for a receipt.

---

## Task 7: Scheduled Shipment

**Room Objective:**  
Follow an attachment that runs code.

---

- DHL branding with a mismatched sender
- German domain, Indian city and Mandarin text conflict
- A link in the spreadsheet downloads and runs a payload

If it ran: persistence, data theft or ransomware.

---

### Q1: What executable does the Excel attachment try to run?

`regasms.exe`

**Explanation:**  
Shown in the execution screenshot.

---

### Common Struggles

- Relying on spelling mistakes alone
- Assuming PDFs and spreadsheets are safe

---

## Task 8: Conclusion

- Compare sender, links and attachments against what the brand would really send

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

- Find who else received the same message
- Check proxy logs for visits to the link
