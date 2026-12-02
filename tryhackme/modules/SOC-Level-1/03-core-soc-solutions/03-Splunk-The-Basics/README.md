# TryHackMe Room: Splunk: The Basics

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Splunk components, adding data and simple searches.

---

## Task 3: Splunk Components

**Q:** Which component collects and sends data to Splunk?  
**Answer:** `Forwarder`  
**Why:** A light agent on the source host.

---

## Task 4: Navigating Splunk

**Q:** Which Add Data option collects from files and ports?  
**Answer:** `Monitor`  
**Why:** It watches live sources.

---

## Task 5: Adding Data

- Uploaded the VPN log into an index named vpn_logs and filtered by field.

**Q:** How many events are in the log file?  
**Answer:** `2862`  
**Why:** Total events in the index.

**Q:** How many events for user Maleena?  
**Answer:** `60`  
**Why:** Filtered on the user field.

**Q:** Which username is tied to IP 107.14.182.38?  
**Answer:** `Smith`  
**Why:** Filtered on the source IP.

**Q:** How many events came from countries other than France?  
**Answer:** `2814`  
**Why:** Excluded France from the search.

**Q:** How many VPN events for IP 107.3.206.58?  
**Answer:** `14`  
**Why:** Filtered on the source IP.
