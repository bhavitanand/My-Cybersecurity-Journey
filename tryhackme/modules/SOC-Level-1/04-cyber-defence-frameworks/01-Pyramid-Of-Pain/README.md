# TryHackMe Room: Pyramid Of Pain

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

How costly each indicator type is for an attacker to change.

---

## Task 2: Hash Values

**Q:** Filename of the analysed sample?  
**Answer:** `Sales_Receipt 5606.xls`  
**Why:** From the sandbox report.

---

## Task 3: IP Address

**Q:** First IP contacted by PID 1632?  
**Answer:** `50.87.136.52`  
**Why:** Network activity in the report.

**Q:** First domain contacted by PID 1632?  
**Answer:** `craftingalegacy.com`  
**Why:** Network activity in the report.

---

## Task 4: Domain Names

**Q:** First suspicious domain request?  
**Answer:** `craftingalegacy.com`  
**Why:** From the any.run report.

**Q:** Term for an address used to access websites?  
**Answer:** `Domain Name`  
**Why:** Definition.

**Q:** Attack using Unicode look-alike characters?  
**Answer:** `Punycode attack`  
**Why:** Imitates a known domain.

**Q:** Where does the shortened URL redirect?  
**Answer:** `https://tryhackme.com/`  
**Why:** Checked with the URL preview.

---

## Task 5: Host Artifacts

**Q:** US IP receiving the POST on port 8080?  
**Answer:** `96.126.101.6`  
**Why:** From the report.

**Q:** Dropped executable name?  
**Answer:** `G_jugk.exe`  
**Why:** From the report.

**Q:** Vendors flagging the host as malicious?  
**Answer:** `9`  
**Why:** VirusTotal result.

---

## Task 6: Network Artifacts

**Q:** Indicator that identified Emotet?  
**Answer:** `User-Agent`  
**Why:** Distinctive request header.

**Q:** POST requests in the PCAP screenshot?  
**Answer:** `6`  
**Why:** Counted.

---

## Task 7: Tools

**Q:** Method for measuring file similarity?  
**Answer:** `Fuzzy Hashing`  
**Why:** Matches near-identical files.

**Q:** Other name for fuzzy hashes?  
**Answer:** `context triggered piecewise hashes`  
**Why:** The expanded term.

---

## Task 8: TTPs

**Q:** Top-level techniques under Exfiltration (ATT&CK v20.1)?  
**Answer:** `10`  
**Why:** Counted in the matrix.

**Q:** Commercial remote access tool used by Chimera?  
**Answer:** `Cobalt Strike`  
**Why:** Listed in ATT&CK.

---

## Task 9: Practical

**Q:** Flag?  
**Answer:** `THM{PYRAMIDS_COMPLETE}`  
**Why:** Completed the exercise.
