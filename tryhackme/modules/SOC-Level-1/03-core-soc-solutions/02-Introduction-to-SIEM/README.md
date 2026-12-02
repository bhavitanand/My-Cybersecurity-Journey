# TryHackMe Room: Introduction to SIEM

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Why logs are centralised, how they are ingested and how alerts are triaged.

---

## Task 1: Introduction

**Q:** What does SIEM stand for?  
**Answer:** `Security Information and Event Management system`  
**Why:** Definition.

---

## Task 2: Logs Everywhere, Answers Nowhere

**Q:** Is Registry activity host-centric or network-centric?  
**Answer:** `host-centric`  
**Why:** It happens inside one machine.

**Q:** Is VPN activity host-centric or network-centric?  
**Answer:** `network-centric`  
**Why:** It involves traffic between systems.

---

## Task 4: Log Sources and Ingestion

**Q:** Where are HTTP logs stored on Linux?  
**Answer:** `/var/log/httpd`  
**Why:** Apache's log directory on Red Hat style systems.

---

## Task 5: Alerting and Analysis

**Q:** Which Event ID is generated when event logs are removed?  
**Answer:** `104`  
**Why:** Records that a log was cleared.

**Q:** Which type of alert may require tuning?  
**Answer:** `False Positive`  
**Why:** Tuning reduces noise.

---

## Task 6: Lab Work

**Q:** Which process caused the alert?  
**Answer:** `cudominer.exe`  
**Why:** A cryptocurrency miner.

**Q:** Which user ran it?  
**Answer:** `chris`  
**Why:** Found in the matching event.

**Q:** What is the suspect's hostname?  
**Answer:** `HR_02`  
**Why:** Found in the matching event.

**Q:** Which term matched the rule?  
**Answer:** `miner`  
**Why:** The rule looks for it in process names.

**Q:** False Positive or True Positive?  
**Answer:** `True Positive`  
**Why:** Mining on a work host is unauthorised.

**Q:** What is the flag?  
**Answer:** `THM{000_SIEM_INTRO}`  
**Why:** Shown after choosing the right action.
