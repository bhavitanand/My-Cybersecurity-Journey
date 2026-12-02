# TryHackMe Room: Phishing Analysis Fundamentals

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

How email works and what headers reveal.

---

## Task 2: Email Address

**Q:** Domain in hatsalesman@tryhatme.com?  
**Answer:** `tryhatme.com`  
**Why:** The part after @.

---

## Task 3: Delivery

**Q:** Protocol that sends mail from client to server?  
**Answer:** `SMTP`  
**Why:** Sending protocol.

**Q:** Service that finds the recipient's mail server?  
**Answer:** `DNS`  
**Why:** MX lookup.

**Q:** Protocol for access from several devices?  
**Answer:** `IMAP`  
**Why:** Mail stays synced on the server.

---

## Task 4: Headers

**Q:** Subject of email1.eml?  
**Answer:** `Help protect your budget by protecting your home`  
**Why:** Header field.

**Q:** X-Originating-IP?  
**Answer:** `43.255.56.161`  
**Why:** Message source.

---

## Task 5: Body

**Q:** Attachment Content-Type?  
**Answer:** `application/pdf`  
**Why:** MIME header.

**Q:** Attachment name?  
**Answer:** `zmqpalgh.pdf`  
**Why:** MIME header.

**Q:** Hidden flag?  
**Answer:** `THM{BENIGN_PDF_ATTACHMENT}`  
**Why:** Decoded from base64.

---

## Task 6: Types of Phishing

**Q:** Spoofed organisation?  
**Answer:** `Home Depot`  
**Why:** Email branding.

**Q:** Sender address?  
**Answer:** `support@teckbe.com`  
**Why:** Does not match the brand.

**Q:** Defanged X-Originating-IP?  
**Answer:** `103[.]234[.]236[.]83`  
**Why:** Message source.

**Q:** Server that generated Authentication-Results?  
**Answer:** `atlas102.free.mail.gq1.yahoo.com`  
**Why:** Message source.

---

## Task 7: Conclusion

**Q:** What does BEC stand for?  
**Answer:** `Business Email Compromise`  
**Why:** Definition.
