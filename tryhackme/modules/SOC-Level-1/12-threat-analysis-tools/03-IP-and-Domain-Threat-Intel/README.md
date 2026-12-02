# TryHackMe Room: IP and Domain Threat Intel

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Enriching network indicators.

---

## Tasks 2-3: Enrichment

**Q:** CDN for purematrixa[.]com?  
**Answer:** `Cloudflare`  
**Why:** Lookup.

**Q:** Domain age at alert time?  
**Answer:** `1 days old`  
**Why:** Report.

**Q:** IP country?  
**Answer:** `Netherlands`  
**Why:** Geolocation.

**Q:** C2 behind the IP?  
**Answer:** `Remcos`  
**Why:** VirusTotal comments.

**Q:** Autonomous System?  
**Answer:** `1337 Services GmbH`  
**Why:** ASN lookup.

**Q:** ASN tags?  
**Answer:** `Server Hosting, Tor Services`  
**Why:** BGP.Tools.

---

## Tasks 4-5: Exposure and VPN

**Q:** Remote access service exposed?  
**Answer:** `RDP`  
**Why:** Scan data.

**Q:** Open ports?  
**Answer:** `9`  
**Why:** Scan data.

**Q:** C2 name?  
**Answer:** `AsyncRAT`  
**Why:** Service banner.

**Q:** Certificate validity in days?  
**Answer:** `3935`  
**Why:** Certificate.

**Q:** Prioritise a Mullvad VPN alert?  
**Answer:** `Yea`  
**Why:** Anonymised source.

**Q:** Close it as False Positive?  
**Answer:** `Nay`  
**Why:** VPN alone does not clear it.

---

## Task 6: Challenge

**Q:** Resolved IP?  
**Answer:** `35.188.105.97`  
**Why:** DNS.

**Q:** Cloud provider?  
**Answer:** `Google Cloud`  
**Why:** ASN.

**Q:** Country?  
**Answer:** `United States`  
**Why:** Geolocation.

**Q:** Domain created?  
**Answer:** `21.02.2026`  
**Why:** WHOIS.

**Q:** Server OS?  
**Answer:** `Linux`  
**Why:** Exposed service.
