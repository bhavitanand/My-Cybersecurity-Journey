# TryHackMe Room: Elastic Stack: The Basics

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Searching and visualising VPN logs in Kibana with KQL.

---

## Task 2: Elastic Stack Overview

**Q:** Logstash is used to visualise data (yay/nay)  
**Answer:** `nay`  
**Why:** Kibana visualises; Logstash processes.

**Q:** Elasticsearch supports all formats apart from JSON (yay/nay)  
**Answer:** `nay`  
**Why:** It stores JSON documents.

---

## Task 4: Discover Tab

**Q:** Hits between 31 Dec 2021 and 2 Feb 2022?  
**Answer:** `2861`  
**Why:** Time filter on the vpn_connections index.

**Q:** Source IP with most successful connections?  
**Answer:** `238.163.231.224`  
**Why:** Failed attempts excluded.

**Q:** User with most successful connections?  
**Answer:** `James`  
**Why:** Failed attempts excluded.

**Q:** For user Emanda, which source IP has most hits?  
**Answer:** `107.14.1.247`  
**Why:** Filtered on UserName.

**Q:** Which IP caused the 11 January spike?  
**Answer:** `172.201.60.191`  
**Why:** Found by zooming the time chart.

**Q:** Connections from 238.163.231.224 excluding New York?  
**Answer:** `48`  
**Why:** Added a negative state filter.

---

## Task 5: KQL Overview

**Q:** Records from the United States for James or Albert?  
**Answer:** `161`  
**Why:** Combined AND and OR conditions.

**Q:** VPN connections by Johny Brown after termination?  
**Answer:** `1`  
**Why:** Filtered on dates after 1 January 2022.

---

## Task 6: Visualizations

**Q:** User with the most failed attempts?  
**Answer:** `Simon`  
**Why:** Read from the visualisation.

**Q:** Wrong VPN attempts in January?  
**Answer:** `274`  
**Why:** Failed events within January.
