# TryHackMe Room: Snapped Phish-ing Line

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Challenge: trace a phishing kit.

---

## Task 1: Investigation

**Q:** Who received the Quote for Services email?  
**Answer:** `William McClean`  
**Why:** Recipient header.

**Q:** Adversary's sending address?  
**Answer:** `Accounts.Payable@groupmarketingonline.icu`  
**Why:** Sender header.

**Q:** Redirect root domain?  
**Answer:** `kennaroads.buzz`  
**Why:** Inside the attachment.

**Q:** Impersonated company?  
**Answer:** `Microsoft`  
**Why:** Login page.

**Q:** Archive in /data?  
**Answer:** `Update365.zip`  
**Why:** Exposed directory.

**Q:** Kit SHA256?  
**Answer:** `ba3c15267393419eb08c7b2652b8b6b39b406ef300ae8a18fee4d16b19ac9686`  
**Why:** sha256sum.

**Q:** Other threat category?  
**Answer:** `Trojan`  
**Why:** VirusTotal.

**Q:** Files in the archive?  
**Answer:** `49`  
**Why:** VirusTotal details.

**Q:** User who submitted credentials more than once?  
**Answer:** `michael.ascot@swiftspend.finance`  
**Why:** Kit log.

**Q:** Collection address in submit.php?  
**Answer:** `m3npat@yandex.com`  
**Why:** Kit source.

**Q:** Decoded flag.txt?  
**Answer:** `THM{pL4y_w1Th_tH3_URL}`  
**Why:** CyberChef decode.
