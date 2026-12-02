# TryHackMe Room: SOC Workbooks and Lookups

**Path:** SOC Level 1  
**Module Type:** Theory + Hands-on  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

Getting context on users, hosts and networks, and following a workbook so no step is missed.

---

## Task 2: Assets & Identities

Identity inventory covers accounts; asset inventory covers servers and workstations.

**Q:** What is R.Lund's role?  
**Answer:** `US Financial Adviser`  
**Why:** From the identity inventory.

**Q:** What data does HQ-FINFS-02 store?  
**Answer:** `Financial records`  
**Why:** From the asset inventory.

**Q:** Does the file sharing look legitimate? (Yea/Nay)  
**Answer:** `Yea`  
**Why:** The roles fit the data being shared.

## Task 3: Network Diagrams

Diagrams show which subnet an IP belongs to and how an attack moved.

**Q:** Which service is exposed on TCP/10443?  
**Answer:** `VPN`  
**Why:** Shown on the diagram.

**Q:** Which subnet does 172.16.15.99 belong to?  
**Answer:** `Database subnet`  
**Why:** It falls in 172.16.15.0/24.

**Q:** True Positive or False Positive?  
**Answer:** `TP`  
**Why:** VPN brute force followed by internal scanning.

## Task 4: Workbooks Theory

A workbook (playbook/runbook) has three stages: enrichment, investigation, escalation.

**Q:** Which SOC role uses workbooks the most?  
**Answer:** `SOC L1 Analyst`  
**Why:** They guide junior analysts.

**Q:** Process of gathering user, host or IP context?  
**Answer:** `Enrichment`  
**Why:** Done with threat intel and lookups.

**Q:** Which platform is the identity source in the example workbook?  
**Answer:** `BambooHR`  
**Why:** Named in the diagram.

## Task 5: Workbooks Practice

**Q:** Flag for the first workbook?  
**Answer:** `THM{the_most_common_soc_workbook}`  
**Why:** All steps placed correctly.

**Q:** Flag for the second workbook?  
**Answer:** `THM{be_vigilant_with_powershell}`  
**Why:** All steps placed correctly.

**Q:** Flag for the third workbook?  
**Answer:** `THM{asset_inventory_is_essential}`  
**Why:** All steps placed correctly.
