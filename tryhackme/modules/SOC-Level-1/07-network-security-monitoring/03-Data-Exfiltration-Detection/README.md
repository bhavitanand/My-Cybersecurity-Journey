# TryHackMe Room: Data Exfiltration Detection

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Exfiltration Detection)  
**Difficulty:** Intermediate  
**Status:** Completed  

---

# Summary

This room covers how data is **stolen out of a network** and how to catch it over DNS, FTP, HTTP and ICMP.

It covers:

- Motives and techniques
- Indicators per channel
- Wireshark filters and Splunk searches

> Attackers prefer protocols **you cannot easily block**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Lab Connection | Setup | ✔ |
| 3 | Overview | Techniques and indicators | ✔ |
| 4 | DNS Tunneling | Detection | ✔ |
| 5 | FTP | Detection | ✔ |
| 6 | HTTP | Detection | ✔ |
| 7 | ICMP | Detection | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Collection, staging, transport, C2 coordination
- Network, host and cloud exfiltration
- High entropy queries and large uploads

---

# Room Notes & Task Breakdown

---

## Task 3: Overview, Techniques and Indicators

**Room Objective:**  
Understand why and how data leaves.

---

Motives: money, espionage, extortion, sabotage, reconnaissance.

| Type | Examples | Where to look |
|-----|---------|--------------|
| Network | HTTP/S uploads, FTP, DNS, ICMP | Proxy, firewall, flow, DNS logs |
| Host | PowerShell, rclone, curl, archiving, USB | Sysmon, EDR, auditd |
| Cloud | Object storage uploads | Cloud audit logs |

---

### Q1: Exfiltration over HTTP is which technique?

`Network-based`

**Explanation:**  
Data leaves over network traffic.

---

## Task 4: DNS Tunneling

**Room Objective:**  
Detect data hidden in queries.

---

Indicators: very many queries to one domain, long labels, base32/64 looking names, TXT or NULL records, regular intervals.

```text
dns
dns.flags.response == 0
dns && frame.len > 70
index=data_exfil sourcetype=DNS_logs
```

---

### Q1: Which suspicious domain receives the traffic?

`tunnelcorp.net`

**Explanation:**  
Long encoded subdomains point to it.

---

### Q2: How many suspicious tunneling logs were observed?

`315`

**Explanation:**  
Count of queries to that domain.

---

### Q3: Which local IP sent the most?

`192.168.1.103`

**Explanation:**  
Top source in the statistics.

---

## Task 5: FTP

**Room Objective:**  
Find uploads and stolen files.

---

```text
ftp || ftp-data
ftp.request.command == "USER" || ftp.request.command == "PASS"
ftp contains "STOR"
ftp contains "csv"
ftp && frame.len > 90
```

Follow the TCP stream to read contents.

---

### Q1: How many connections came from the guest account?

`5`

**Explanation:**  
Count of guest sessions.

---

### Q2: Which customer file did the root account exfiltrate?

`customer_data.xlsx`

**Explanation:**  
Seen in the transfer.

---

### Q3: Which internal IP sent the largest payload outside?

`192.168.1.105`

**Explanation:**  
Largest frames to an external IP.

---

### Q4: What flag is in the CSV transfer stream?

`THM{ftp_exfil_hidden_flag}`

**Explanation:**  
Read by following the stream.

---

## Task 6: HTTP

**Room Objective:**  
Spot large or unusual POSTs.

---

Methods: bulk POST, data in GET parameters or headers, chunking, cloud staging, HTTPS.

```spl
index="data_exfil" sourcetype="http_logs" method=POST
| stats count avg(bytes_sent) max(bytes_sent) by domain | sort - count

index="data_exfil" sourcetype="http_logs" method=POST bytes_sent > 600
| table _time src_ip uri domain dst_ip bytes_sent | sort - bytes_sent
```

---

### Q1: Which internal host exfiltrated the data?

`192.168.1.103`

**Explanation:**  
Source of the large POST.

---

### Q2: What flag is in the exfiltrated data?

`THM{http_raw_3xf1ltr4t10n_succ3ss}`

**Explanation:**  
Found in the matching PCAP stream.

---

## Task 7: ICMP

**Room Objective:**  
Spot data in ping payloads.

---

```text
icmp
icmp.type == 8
icmp.type == 8 and frame.len > 100
```

A normal ping is about 74 bytes.

---

### Q1: What flag is in the ICMP data?

`THM{1cmp_3ch0_3xf1ltr4t10n_succ3ss}`

**Explanation:**  
Recovered from the large echo payloads.

---

### Insight

> Size, frequency and destination give exfiltration away

---

### Common Struggles

- Treating DNS and ICMP as harmless
- Setting thresholds without knowing the baseline

---

# Tools / Technologies Introduced

- Wireshark, tshark
- Splunk

---

# Exfiltration Cheat Sheet

| Channel | Signal |
|--------|-------|
| DNS | Long, many, one domain |
| FTP | STOR to external |
| HTTP | Large POST to rare domain |
| ICMP | Oversized echo |

---

# Reflection

By this stage the attacker is at their goal, so speed matters.

> **Who sent, how much, to where**

### From a SOC / DFIR POV

- Record volume and files for impact assessment
- Correlate process, user and network evidence
