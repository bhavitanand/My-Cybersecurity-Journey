# TryHackMe Room: Wireshark: Traffic Analysis

**Path:** SOC Level 1  
**Status:** Completed  

---

# Summary

Spotting scans, MITM, tunnelling and cleartext abuse.

---

## Task 2: Nmap scans

**Q:** TCP Connect scans?  
**Answer:** `1000`  
**Why:** Filtered on flags and window size.

**Q:** Scan type on port 80?  
**Answer:** `TCP Connect`  
**Why:** Full handshake.

**Q:** UDP close port messages?  
**Answer:** `1083`  
**Why:** ICMP unreachable.

**Q:** Open UDP port in 55-70?  
**Answer:** `68`  
**Why:** No unreachable reply.

---

## Task 3: ARP poisoning

**Q:** ARP requests from the attacker?  
**Answer:** `284`  
**Why:** Filtered by attacker MAC.

**Q:** HTTP packets received by the attacker?  
**Answer:** `90`  
**Why:** Filtered by MAC.

**Q:** Sniffed credential entries?  
**Answer:** `6`  
**Why:** POST data.

**Q:** Password of Client986?  
**Answer:** `clientnothere!`  
**Why:** POST data.

**Q:** Comment by Client354?  
**Answer:** `Nice work!`  
**Why:** POST data.

---

## Task 4: Identifying hosts

**Q:** MAC of Galaxy A30?  
**Answer:** `9a:81:41:cb:96:6c`  
**Why:** DHCP.

**Q:** Registration requests by LIVALJM?  
**Answer:** `16`  
**Why:** NetBIOS.

**Q:** Host requesting 172.16.13.85?  
**Answer:** `Galaxy-A12`  
**Why:** DHCP.

**Q:** IP of user u5 (defanged)?  
**Answer:** `10[.]1[.]12[.]2`  
**Why:** Kerberos.

**Q:** Available hostname in Kerberos?  
**Answer:** `xp1$`  
**Why:** Ends with $ for machines.

---

## Task 5: Tunnelling

**Q:** Protocol inside the ICMP tunnel?  
**Answer:** `SSH`  
**Why:** Payload content.

**Q:** Anomalous DNS domain?  
**Answer:** `dataexfil[.]com`  
**Why:** Long encoded queries.

---

## Task 6: FTP

**Q:** Incorrect logins?  
**Answer:** `737`  
**Why:** Response code 530.

**Q:** Size of the file accessed by ftp?  
**Answer:** `39424`  
**Why:** Response code 213.

**Q:** Uploaded document?  
**Answer:** `resume.doc`  
**Why:** STOR command.

**Q:** Permission command?  
**Answer:** `CHMOD 777`  
**Why:** FTP commands.

---

## Task 7: HTTP

**Q:** Anomalous user-agent types?  
**Answer:** `6`  
**Why:** Reviewed the values.

**Q:** Packet with the misspelt user agent?  
**Answer:** `52`  
**Why:** Spelling check.

**Q:** Log4j starting packet?  
**Answer:** `444`  
**Why:** Search for the payload.

**Q:** IP contacted (defanged)?  
**Answer:** `62[.]210[.]130[.]250`  
**Why:** Decoded base64.

---

## Task 8: HTTPS

**Q:** Client Hello frame to accounts.google.com?  
**Answer:** `16`  
**Why:** TLS handshake filter.

**Q:** HTTP2 packets after decryption?  
**Answer:** `115`  
**Why:** Used the key log file.

**Q:** Authority header in frame 322?  
**Answer:** `safebrowsing[.]googleapis[.]com`  
**Why:** HTTP2 headers.

**Q:** Flag?  
**Answer:** `FLAG{THM-PACKETMASTER}`  
**Why:** Decrypted traffic.

---

## Tasks 9-10: Bonus

**Q:** Packet with HTTP Basic Auth credentials?  
**Answer:** `237`  
**Why:** Credentials tool.

**Q:** Packet with an empty password?  
**Answer:** `170`  
**Why:** Credentials tool.

**Q:** ipfw rule denying the source IP (packet 99)?  
**Answer:** `add deny ip from 10.121.70.151 to any in`  
**Why:** Firewall ACL rules.

**Q:** ipfw rule allowing destination MAC (packet 231)?  
**Answer:** `add allow MAC 00:d0:59:aa:af:80 any in`  
**Why:** Firewall ACL rules.
