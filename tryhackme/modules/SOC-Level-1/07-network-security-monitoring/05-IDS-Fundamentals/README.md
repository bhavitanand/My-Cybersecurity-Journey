# TryHackMe Room: IDS Fundamentals

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

IDS types and basic Snort use.

---

## Tasks 1-3: Concepts

**Q:** Can an IDS prevent a threat after detection?  
**Answer:** `Nay`  
**Why:** It only alerts.

**Q:** IDS for the whole network?  
**Answer:** `Network Intrusion Detection System`  
**Why:** NIDS.

**Q:** IDS using signatures and anomalies?  
**Answer:** `Hybrid IDS`  
**Why:** Both methods.

**Q:** Snort mode logging to PCAP?  
**Answer:** `Packet Logging Mode`  
**Why:** Snort modes.

**Q:** Snort's primary mode?  
**Answer:** `Network Intrusion Detection System Mode`  
**Why:** Rule based alerting.

---

## Tasks 4-5: Usage and lab

**Q:** Snort main directory?  
**Answer:** `/etc/snort`  
**Why:** Configuration location.

**Q:** Rule revision field?  
**Answer:** `rev`  
**Why:** Tracks changes.

**Q:** Protocol in the sample rule?  
**Answer:** `icmp`  
**Why:** Rule header.

**Q:** Custom rules file?  
**Answer:** `local.rules`  
**Why:** User rules.

**Q:** IP that tried SSH?  
**Answer:** `10.11.90.211`  
**Why:** Alert output.

**Q:** Other rule message?  
**Answer:** `Ping Detected`  
**Why:** Alert output.

**Q:** SID of the SSH rule?  
**Answer:** `1000002`  
**Why:** Rule options.
