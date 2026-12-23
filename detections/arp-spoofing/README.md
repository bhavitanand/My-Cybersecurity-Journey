# ARP Spoofing

**Rule:** [arp-spoofing.yml](arp-spoofing.yml) (Sigma, correlation)  
**Status:** Run against a public capture, alerts after a fix  
**Syntax check:** Passed `sigma check` and converts to a Splunk search (sigma-cli 4.2.0)  
**MITRE ATT&CK:** [T1557.002 ARP Cache Poisoning](https://attack.mitre.org/techniques/T1557/002/)  
**Log source:** ARP packets sent to the SIEM from a capture point, for example a `tshark` export. Field names follow Wireshark (`arp.opcode`, `arp.src.proto_ipv4`, `arp.src.hw_mac`)

---

## What It Detects

Two views of ARP cache poisoning within ten minutes: ARP replies where the same IP address is claimed by two or more MAC addresses, and ARP packets where one MAC address claims two or more IP addresses. The second still works when the attacker is the only one answering for the gateway.

## Test Results

- ARP poisoning capture with four ARP packets
- First version raised nothing: only the attacker answered for the gateway address
- Added the second view, which alerts on the attacker's MAC claiming two addresses
- The first view, one IP with two MAC addresses, has not matched anything yet

Data: [`arppoison.pcapng` (chrissanders/packets)](https://github.com/chrissanders/packets)

## Likely False Positives

- Gateway failover pairs (HSRP, VRRP) and clustered hosts
- A DHCP address moving to a new device
- A replaced network card or virtual machine
- Routers with secondary addresses and proxy ARP, which answer for several addresses from one MAC

## What It Misses

- An attacker who claims only one address that nothing else answers for
- Traffic on network segments the capture point cannot see

## Source Writeups

- [Man-in-the-Middle Detection](../../tryhackme/modules/SOC-Level-1/07-network-security-monitoring/04-Man-in-the-Middle-Detection/README.md)
