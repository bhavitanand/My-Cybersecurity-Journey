# TryHackMe Room: Active Reconnaissance

**Path:** Stand-alone room (Network Security)  
**Module Type:** Hands-on  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

Active reconnaissance touches the target and therefore leaves traces. The room uses five basic tools: the browser's developer tools, ping, traceroute, telnet and netcat. It requires written authorisation outside labs.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Rules and tools | ✔ |
| 2 | Web Browser | DevTools | ✔ |
| 3 | Ping | Reachability | ✔ |
| 4 | Traceroute | Path | ✔ |
| 5 | Telnet | Banner grabbing | ✔ |
| 6 | Netcat | Client and listener | ✔ |
| 7 | Putting it together | Reference | ✔ |

---

# Key Concepts Covered (Module-Level)

- Detectability of probes
- Browser-based inspection
- ICMP echo and TTL
- TTL-expiry path discovery
- Banner grabbing
- Cleartext protocols

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Key Learning

Probes appear in access, firewall, WAF and IDS logs. Authorisation is mandatory.

---

### Why Active Probing Is Noticed More Today

CDNs, web application firewalls, zero-trust designs and SIEM analytics log or block unusual probes, many hosts filter ping, and most web traffic is encrypted. An attacker tries to blend in with normal traffic; a defender looks for the patterns that do not.

---

### Q1: Start the AttackBox

No answer needed.

---

## Task 2: Web Browser

**Room Objective:**  
Gather information while looking like normal traffic.

### Key Learning

Ports 80 and 443 (HTTP/3 runs over QUIC on UDP 443); other ports go in the URL. Developer Tools (`Ctrl+Shift+I`):

| Tab | Reveals |
|-----|---------|
| Network | Headers such as Server and X-Powered-By, cookies, status codes |
| Console | Errors, DOM access |
| Sources | JavaScript with endpoints and developer comments |
| Application | Cookies, Local and Session Storage |
| Security | Certificate details and SANs |

Extensions: FoxyProxy, User-Agent switcher, Wappalyzer, BuiltWith.

---

### What Source Files and Certificates Give Away

JavaScript delivered to the browser can contain API endpoints, directory names, references to internal services and comments. The certificate's alternative names often list related hosts. Client storage sometimes holds tokens or keys that should never have been there.

---

### Extensions as a Toolkit

Proxy switchers route traffic to an intercepting tool, user-agent switchers reveal behaviour specific to mobile or old browsers, and technology profilers identify servers, frameworks and analytics while you browse. Rapid or odd changes of identity can themselves trigger behavioural rules.

---

### Q1: Total number of questions found via Developer Tools?

8

### Insight

Anything shipped to the browser is public, however hidden it looks.

---

## Task 3: Ping

**Room Objective:**  
Check reachability.

### Key Learning

ICMP echo request (type 8) and reply (type 0). `-c` count on Linux, `-n` on Windows. Default starting TTL is about 64 on Linux and 128 on Windows, reduced once per hop, so 58 suggests Linux six hops away. No reply may mean filtering (Windows Firewall and cloud providers often block it), not a dead host.

| Result | Likely meaning |
|--------|----------------|
| Replies | Alive, ICMP allowed |
| Destination Host Unreachable | Down or no route |
| Silent 100% loss | Filtered |

---

### TTL Reasoning

The TTL is a hop limit, not a time. Each router subtracts one, so the value received is the sender's starting value minus the distance. Common starting values hint at the operating system, but they can be changed, so treat it as a hint.

---

### Why Ping Comes First

It is small and fast and answers whether further effort is worthwhile. The `-4` and `-6` options matter on dual-stack networks, where IPv4 filtering may differ from IPv6. When there is no reply, check your own side too: your machine or network may be blocking outbound ICMP.

---

### Q1: Option to set data size?

-s

### Q2: ICMP header size in bytes?

8

### Q3: Does Windows Firewall block ping by default?

Y

### Q4: Replies to `ping -c 10`?

10

---

## Task 4: Traceroute

**Room Objective:**  
Map the path.

### Key Learning

Packets are sent with TTL 1, 2, 3 and so on; each router that drops one returns ICMP Time Exceeded. Linux uses UDP by default (`-T` TCP, `-I` ICMP); Windows has `tracert`. `*` means no reply. Routes change between runs because of load balancing and anycast. `mtr` gives a live view.

---

### Interpreting Odd Output

Several addresses on one line mean packets of the same TTL took different routes. Stars can be rate limiting or a deliberate policy, not necessarily a broken path. Addresses along the way often belong to third parties and are outside any engagement.

---

### Reading Two Runs

The room shows the same destination reached in 14 hops once and 26 another time. Neither is wrong: routing protocols, load balancing and content networks pick paths dynamically. A trace is a snapshot, so record when it was taken.

---

### Q1: Last hop before tryhackme.com in Traceroute A?

100.92.9.83

### Q2: In Traceroute B?

99.83.89.19

### Q3: Routers between you and the site when the destination is line 26?

25

### Q4: Trace to the VM

No answer needed.

---

## Task 5: Telnet

**Room Objective:**  
Read service banners.

### Key Learning

Telnet (port 23) is cleartext and replaced by SSH, but its client connects to any TCP port. For HTTP, send `GET / HTTP/1.1`, a Host header and a blank line. It cannot do TLS; use `curl -I` or `openssl s_client`.

---

### Banners Are Claims

A banner reports what the service says it is. Administrators can change or hide it, and a distribution may patch a flaw without changing the version string, so verify before concluding something is vulnerable. For services that speak first, such as FTP, connecting is enough.

---

### When Telnet Fails

A refused or closed connection usually means the machine is still booting or the address is wrong, and slow typing can let the server time out. For encrypted services use a TLS-capable client.

---

### Q1: Server on port 80?

Apache

### Q2: Version?

2.4.61

---

## Task 6: Netcat

**Room Objective:**  
Use one tool as client and server.

### Key Learning

| Option | Meaning |
|--------|---------|
| `-l` | Listen |
| `-p` | Port (immediately before the number) |
| `-n` | No DNS |
| `-v` / `-vv` | Verbose |
| `-k` | Keep listening |

Ports below 1024 need root to listen.

```bash
nc <ip> 21
nc -vnlp 1234
```

---

### Client and Server

Listening on one side and connecting from the other gives a two-way channel, handy for testing reachability. The same property is why an unexplained listener is treated as suspicious. Plain netcat sends everything unencrypted.

---

### Common Mistake

The HTTP request needs a blank line to finish. Without it the server is still waiting and nothing returns.

---

### Q1: Version of the server on port 21?

0.17

---

## Task 7: Putting It All Together

---

### Order of Use

Check reachability, map the path, then probe specific ports for banners, before moving on to automated scanners.

---

### Q1: Master the tools before moving on

No answer needed.

---

# Tools / Technologies Introduced

- Developer Tools, ping, traceroute, mtr, telnet, netcat, curl

---

# Cheat Sheet

```bash
ping -c 5 <ip>
traceroute -T <ip>
curl -I http://<ip>
nc -v <ip> <port>
```

---

# Reflection

Silence from ping says little; confirming with another method avoids wrong conclusions.

### From a SOC / DFIR POV

- Hide version banners where possible
- A netcat listener on a workstation or server deserves investigation
- Correlate probes from one source across ports and paths
