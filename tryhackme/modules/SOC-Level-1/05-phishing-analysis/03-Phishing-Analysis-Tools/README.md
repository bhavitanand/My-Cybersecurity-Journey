# TryHackMe Room: Phishing Analysis Tools

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Header analysers, PhishTool and sandboxes.

---

## Tasks 3-6: Tools

**Q:** SPF result from Messageheader?  
**Answer:** `pass`  
**Why:** Tool output.

**Q:** Linux command for SHA256?  
**Answer:** `sha256sum`  
**Why:** Standard utility.

**Q:** Vendor that categorised the URLs as phishing?  
**Answer:** `SafeToOpen`  
**Why:** VirusTotal result.

---

## Task 7: Account On Hold

**Q:** Impersonated brand?  
**Answer:** `Netflix`  
**Why:** Email branding.

**Q:** Intended recipient?  
**Answer:** `redacted@yahoo.com`  
**Why:** Header.

**Q:** Received from IP?  
**Answer:** `10.197.37.234`  
**Why:** Message source.

**Q:** Domain of interest in Return-Path?  
**Answer:** `etekno.xyz`  
**Why:** Unrelated to the brand.

**Q:** Shortened URL behind the button?  
**Answer:** `https://t.co/yuxfZm8KPg?amp=1`  
**Why:** Link target.

---

## Task 8: Payment Details

**Q:** ANY.RUN classification?  
**Answer:** `Suspicious activity`  
**Why:** Sandbox verdict.

**Q:** Malicious PDF name?  
**Answer:** `Payment-updateid.pdf`  
**Why:** Attachment.

**Q:** PDF MD5?  
**Answer:** `4a2775eae2ebef41901a3f08d3b857c8`  
**Why:** Sandbox details.

**Q:** URL in the Processes tab?  
**Answer:** `https://lihi1.com/JqdmJ`  
**Why:** Opened by the PDF.

**Q:** IP the domain resolves to?  
**Answer:** `35.244.149.249`  
**Why:** Connections tab.

---

## Task 9: Excel Executable

**Q:** Excel attachment name?  
**Answer:** `CBJ200620039539.xlsx`  
**Why:** Sandbox.

**Q:** Suspicious process created?  
**Answer:** `EQNEDT32.EXE`  
**Why:** Equation Editor.

**Q:** Full path of the binary?  
**Answer:** `C:\Program Files\Common Files\Microsoft Shared\EQUATION\EQNEDT32.EXE`  
**Why:** Process details.

**Q:** CVE exploited?  
**Answer:** `CVE-2017-11882`  
**Why:** Equation Editor flaw.

**Q:** Download domain?  
**Answer:** `biz9holdings.com`  
**Why:** Network activity.

**Q:** Network threat alert?  
**Answer:** `ET INFO Suspicious GET Request with Possible COVID-19 URI M1`  
**Why:** IDS signature.
