# TryHackMe Room: Snort

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Sniffing, logging, IDS/IPS modes, PCAP analysis and rules.

---

## Tasks 2-3: Concepts

**Q:** Output of ./.easy.sh?  
**Answer:** `Too Easy!`  
**Why:** Script check.

**Q:** Stops threats on a local machine?  
**Answer:** `HIPS`  
**Why:** Host prevention.

**Q:** Detects threats on a network?  
**Answer:** `NIDS`  
**Why:** Network detection.

**Q:** Detects threats on a machine?  
**Answer:** `HIDS`  
**Why:** Host detection.

**Q:** Stops threats on a network?  
**Answer:** `NIPS`  
**Why:** Network prevention.

**Q:** Works by detecting anomalies?  
**Answer:** `NBA`  
**Why:** Behaviour analysis.

**Q:** What kind of NIPS is Snort?  
**Answer:** `full-blown`  
**Why:** Official description.

**Q:** NBA training period is called?  
**Answer:** `baselining`  
**Why:** Learns normal.

---

## Task 4: First run

**Q:** Build number?  
**Answer:** `149`  
**Why:** snort -V.

**Q:** Rules loaded with snort.conf?  
**Answer:** `4151`  
**Why:** Config test.

**Q:** Rules loaded with snortv2.conf?  
**Answer:** `1`  
**Why:** Config test.

---

## Task 6: Packet logger

**Q:** Source port used to reach port 53?  
**Answer:** `3009`  
**Why:** Log folder.

**Q:** IP ID of packet 10?  
**Answer:** `49313`  
**Why:** snort -r.

**Q:** Referer of packet 4?  
**Answer:** `http://www.ethereal.com/development.html`  
**Why:** Packet payload.

**Q:** Ack number of packet 8?  
**Answer:** `0x38AFFFF3`  
**Why:** TCP header.

**Q:** TCP port 80 packets?  
**Answer:** `41`  
**Why:** BPF filter.

---

## Tasks 7-8: IDS mode and PCAPs

**Q:** HTTP GET methods detected?  
**Answer:** `2`  
**Why:** Summary.

**Q:** Alerts for mx-1 (default config)?  
**Answer:** `170`  
**Why:** Summary.

**Q:** TCP segments queued?  
**Answer:** `18`  
**Why:** Summary.

**Q:** HTTP response headers extracted?  
**Answer:** `3`  
**Why:** Summary.

**Q:** Alerts for mx-1 (v2 config)?  
**Answer:** `68`  
**Why:** Summary.

**Q:** Alerts for mx-2?  
**Answer:** `340`  
**Why:** Summary.

**Q:** TCP packets detected?  
**Answer:** `82`  
**Why:** Summary.

**Q:** Alerts for mx-2 and mx-3?  
**Answer:** `1020`  
**Why:** Summary.

---

## Task 9: Rules

**Q:** Request name detected?  
**Answer:** `TIMESTAMP REQUEST`  
**Why:** Custom rule alert.

**Q:** Packets with SYN flag?  
**Answer:** `1`  
**Why:** Flag rule.

**Q:** Packets with PSH-ACK?  
**Answer:** `216`  
**Why:** Flag rule.

**Q:** Packets with same source and destination?  
**Answer:** `7`  
**Why:** sameip rule.

**Q:** Option to change after editing a rule?  
**Answer:** `rev`  
**Why:** Revision number.
