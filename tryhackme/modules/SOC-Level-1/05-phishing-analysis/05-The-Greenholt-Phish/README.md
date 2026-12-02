# TryHackMe Room: The Greenholt Phish

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Challenge: investigate a suspicious payment email.

---

## Task 1: Investigation

**Q:** Transfer Reference Number?  
**Answer:** `09674321`  
**Why:** Subject line.

**Q:** Sender display name?  
**Answer:** `Mr. James Jackson`  
**Why:** Header.

**Q:** Sender address?  
**Answer:** `info@mutawamarine.com`  
**Why:** Header.

**Q:** Reply-to address?  
**Answer:** `info.mutawamarine@mail.com`  
**Why:** Differs from the sender.

**Q:** Originating IP?  
**Answer:** `192.119.71.157`  
**Why:** Message source.

**Q:** IP owner?  
**Answer:** `HostPapa`  
**Why:** WHOIS.

**Q:** SPF record of the Return-Path domain?  
**Answer:** `v=spf1 include:spf.protection.outlook.com -all`  
**Why:** DNS lookup.

**Q:** DMARC record?  
**Answer:** `v=DMARC1; p=quarantine; fo=1`  
**Why:** DNS lookup.

**Q:** Attachment name?  
**Answer:** `SWT_#09674321____PDF__.CAB`  
**Why:** Poses as a PDF.

**Q:** SHA256?  
**Answer:** `2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f`  
**Why:** sha256sum.

**Q:** File size?  
**Answer:** `400.26 KB`  
**Why:** VirusTotal.

**Q:** Actual file type?  
**Answer:** `RAR`  
**Why:** Extension is misleading.
