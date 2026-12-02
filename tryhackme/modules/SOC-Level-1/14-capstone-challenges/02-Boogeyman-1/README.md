# TryHackMe Room: Boogeyman 1

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Phishing to data exfiltration over DNS.

---

## Task 2: Email

**Q:** Sender?  
**Answer:** `agriffin@bpakcaging.xyz`  
**Why:** Headers.

**Q:** Victim?  
**Answer:** `julianne.westcott@hotmail.com`  
**Why:** Headers.

**Q:** Relay service?  
**Answer:** `elasticemail`  
**Why:** DKIM and List-Unsubscribe.

**Q:** File inside the attachment?  
**Answer:** `Invoice_20230103.lnk`  
**Why:** Archive.

**Q:** Archive password?  
**Answer:** `Invoice2023!`  
**Why:** Email body.

---

## Task 3: Endpoint

**Q:** Hosting and C2 domains?  
**Answer:** `cdn.bpakcaging.xyz,files.bpakcaging.xyz`  
**Why:** PowerShell logs.

**Q:** Enumeration tool?  
**Answer:** `seatbelt`  
**Why:** PowerShell logs.

**Q:** File read with sq3.exe?  
**Answer:** `C:\\Users\\j.westcott\\AppData\\Local\\Packages\\Microsoft.MicrosoftStickyNotes_8wekyb3d8bbwe\\LocalState\\plum.sqlite`  
**Why:** PowerShell logs.

**Q:** Software using it?  
**Answer:** `Microsoft Sticky Notes`  
**Why:** Package path.

**Q:** Exfiltrated file?  
**Answer:** `protected_data.kdbx`  
**Why:** PowerShell logs.

**Q:** File type?  
**Answer:** `keepass`  
**Why:** Extension.

**Q:** Exfiltration encoding?  
**Answer:** `hex`  
**Why:** Command.

**Q:** Exfiltration tool?  
**Answer:** `nslookup`  
**Why:** Command.

---

## Task 4: Network

**Q:** Server software?  
**Answer:** `python`  
**Why:** HTTP headers.

**Q:** Method returning command output?  
**Answer:** `POST`  
**Why:** PCAP.

**Q:** Exfiltration protocol?  
**Answer:** `dns`  
**Why:** PCAP.

- The recovered KeePass password and card number are left out of these notes.
