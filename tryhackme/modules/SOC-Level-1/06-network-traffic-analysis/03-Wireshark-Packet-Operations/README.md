# TryHackMe Room: Wireshark: Packet Operations

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Statistics and advanced display filters.

---

## Task 2: Summary statistics

**Q:** IP of the hostname starting with bbc?  
**Answer:** `199.232.24.81`  
**Why:** Resolved addresses.

**Q:** IPv4 conversations?  
**Answer:** `435`  
**Why:** Conversations.

**Q:** Kilobytes from the Micro-St MAC?  
**Answer:** `7474`  
**Why:** Endpoints.

**Q:** IPs linked to Kansas City?  
**Answer:** `4`  
**Why:** GeoIP.

**Q:** IP linked to Blicnet?  
**Answer:** `188.246.82.7`  
**Why:** AS organisation.

---

## Task 3: Protocol details

**Q:** Most used IPv4 destination?  
**Answer:** `10.100.1.33`  
**Why:** IPv4 statistics.

**Q:** Max DNS response time?  
**Answer:** `0.467897`  
**Why:** DNS statistics.

**Q:** HTTP requests by rad[.]msn[.]com?  
**Answer:** `39`  
**Why:** HTTP statistics.

---

## Task 5: Protocol filters

**Q:** IP packets?  
**Answer:** `81420`  
**Why:** Filter ip.

**Q:** TTL below 10?  
**Answer:** `66`  
**Why:** ip.ttl < 10.

**Q:** Packets using TCP 4444?  
**Answer:** `632`  
**Why:** tcp.port == 4444.

**Q:** HTTP GET to port 80?  
**Answer:** `527`  
**Why:** Combined filter.

**Q:** Type A DNS queries?  
**Answer:** `51`  
**Why:** dns.qry.type == 1.

---

## Task 6: Advanced filtering

**Q:** IIS packets not from port 80?  
**Answer:** `21`  
**Why:** Filtered on server string and port.

**Q:** IIS version 7.5 packets?  
**Answer:** `71`  
**Why:** String match.

**Q:** Packets on 3333, 4444 or 9999?  
**Answer:** `2235`  
**Why:** Set membership filter.

**Q:** Packets with even TTL?  
**Answer:** `77289`  
**Why:** Regex-style filter.

**Q:** Bad TCP checksum packets?  
**Answer:** `34185`  
**Why:** Checksum Control profile.

**Q:** Packets shown by the filter button?  
**Answer:** `261`  
**Why:** Saved filter.
