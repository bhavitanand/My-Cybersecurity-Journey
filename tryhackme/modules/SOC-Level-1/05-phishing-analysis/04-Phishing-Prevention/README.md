# TryHackMe Room: Phishing Prevention

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

SPF, DKIM, DMARC, S/MIME and SMTP analysis.

---

## Tasks 2-5: Authentication

**Q:** Domains authorised in TryHackMe's SPF record?  
**Answer:** `3`  
**Why:** Counted includes.

**Q:** Intended action on SoftFail?  
**Answer:** `Flag`  
**Why:** Accept but mark.

**Q:** Reason for the DKIM permerror?  
**Answer:** `no key for signature`  
**Why:** Public key not found.

**Q:** Strictest DMARC policy?  
**Answer:** `p=reject`  
**Why:** Blocks failures.

**Q:** S/MIME part ensuring only the recipient reads it?  
**Answer:** `Encryption`  
**Why:** Confidentiality.

---

## Task 6: SMTP Responses

**Q:** Wireshark filter for response codes?  
**Answer:** `smtp.response.code`  
**Why:** Field name.

**Q:** Packets with code 220?  
**Answer:** `19`  
**Why:** Filtered count.

**Q:** Code for the spamhaus block?  
**Answer:** `553`  
**Why:** Packet details.

**Q:** Full response message?  
**Answer:** `Requested action not taken: mailbox name not allowed (553)`  
**Why:** Packet details.

**Q:** Messages blocked with code 552?  
**Answer:** `6`  
**Why:** Filtered count.

---

## Task 7: Inspecting Attachments

**Q:** SMTP packets available?  
**Answer:** `512`  
**Why:** Capture count.

**Q:** Attachment in packet 270?  
**Answer:** `document.zip`  
**Why:** Packet details.

**Q:** Unresponsive host IP?  
**Answer:** `212.253.25.152`  
**Why:** Message text.

**Q:** Client that sent attachment.scr?  
**Answer:** `Microsoft Outlook Express 6.00.2600.0000`  
**Why:** imf header.

**Q:** Attachment encoding?  
**Answer:** `base64`  
**Why:** MIME header.

---

## Task 8: Stopping Phishing

**Q:** Safe way to observe a file's behaviour?  
**Answer:** `Sandboxing`  
**Why:** Isolated execution.
