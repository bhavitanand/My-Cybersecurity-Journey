# TryHackMe Room: Secure Network Architecture

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

Segmentation, zones, ACLs and layer 2 defences.

---

## Tasks 2-5: Segmentation and zones

**Q:** Trunks in the configuration?  
**Answer:** `4`  
**Why:** Diagram.

**Q:** VLAN ID on eth12?  
**Answer:** `30`  
**Why:** Configuration.

**Q:** Zone of a user visiting a public web server?  
**Answer:** `External`  
**Why:** Outside the network.

**Q:** Zone for a public web server?  
**Answer:** `DMZ`  
**Why:** Exposed but isolated.

**Q:** Zone for a domain controller?  
**Answer:** `Restricted`  
**Why:** Most sensitive.

**Q:** First packet under the ACL?  
**Answer:** `accept`  
**Why:** Matches an allow rule.

**Q:** Second packet?  
**Answer:** `drop`  
**Why:** Not allowed.

**Q:** Zone-pair flag?  
**Answer:** `THM{M05tly_53cure}`  
**Why:** Static site.

---

## Tasks 6-7: Validation and attacks

**Q:** Does SSL inspection need a MITM proxy?  
**Answer:** `Y`  
**Why:** It must decrypt.

**Q:** Platform processing the proxy data?  
**Answer:** `Unified Threat Management`  
**Why:** UTM.

**Q:** Where does DHCP snooping store leases?  
**Answer:** `DHCP Binding Database`  
**Why:** Used for validation.

**Q:** DHCPRELEASE handling in the example?  
**Answer:** `Drop`  
**Why:** Fails validation.

**Q:** Does dynamic ARP inspection use that database?  
**Answer:** `Y`  
**Why:** To verify bindings.

**Q:** Other detail matched with the IP?  
**Answer:** `MAC Address`  
**Why:** ARP pairs them.
