<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-03-recon-osint-networking-wifi-fundamentals-and-reconnaissance.svg" alt="Wi-Fi Fundamentals and Reconnaissance banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Wi-Fi Fundamentals and Reconnaissance

**Path:** Stand-alone room (first of a Wi-Fi assessment module)  
**Module Type:** Hands-on with simulated radios  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/wififundamentalsandrecon"><img src="https://cdn-images.tryhackme.com/room-icons/645b19f5d5848d004ab9c9e2-1788932028393" width="110" alt="Wi-Fi Fundamentals and Reconnaissance room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/wififundamentalsandrecon"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Wireless pushes part of the attack surface outside the building. This room builds a picture of the airspace: how 802.11 works, which frames matter, monitor mode, scanning with airodump-ng across both bands, recovering a hidden network name and recording the results. Only for networks you are authorised to test.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Scope | ✔ |
| 2 | How Wi-Fi Works | AP, station, names, bands | ✔ |
| 3 | 802.11 Frames | Management, control, data | ✔ |
| 4 | Monitor Mode | airmon-ng | ✔ |
| 5 | airodump-ng | Reading a scan | ✔ |
| 6 | Hidden Networks | Cloaking | ✔ |
| 7 | Organising Recon | Capture files | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- BSSID versus ESSID
- 2.4, 5 and 6 GHz channels
- Beacons and probe requests
- Unauthenticated management frames
- Monitor versus managed mode
- Security columns: ENC, CIPHER, AUTH

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Monitor mode")
    n1("Beacons and probes")
    n2("Networks and clients")
    n3("Channel focus")
    n4("Analysis")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c1
    class n2 c2
    class n3 c4
    class n4 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Wi-Fi Fundamentals and Reconnaissance))
    Introduction
      Scope
    How Wi-Fi Works
      AP, station, names, bands
    802.11 Frames
      Management, control, data
    Monitor Mode
      airmon-ng
    airodump-ng
      Reading a scan
    Hidden Networks
      Cloaking
    Organising Recon
      Capture files
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Why Wireless Belongs in Scope

A radio signal does not stop at the wall, so an office access point puts part of the attack surface in the street or car park, outside every physical control. It is often left out of assessments in favour of web and internal testing. The lab simulates radios in software; on real hardware, monitor mode depends on the card and driver.

---

### Q1: Deploy and read

No answer needed.

---

## Task 2: How Wi-Fi Works

### Key Learning

An **access point** creates the network; **stations** are clients. AP plus associated stations form a BSS.

| Term | Meaning |
|------|---------|
| BSSID | MAC address of one AP radio |
| ESSID / SSID | Network name, possibly shared by many APs |

2.4 GHz reaches further but is crowded (use channels 1, 6, 11); 5 GHz has more channels and speed; 6 GHz arrived with Wi-Fi 6E and 7. A monitor radio hears one channel at a time, so tools hop, often only on 2.4 GHz by default.

---

### Counting Correctly

Because one network name can be advertised by many access points for coverage, counting BSSIDs counts radios and counting ESSIDs counts networks. A channel number is a frequency index in 5 MHz steps (channel 1 at 2412 MHz, channel 6 at 2437 MHz). Channels are wider than the step, so only ones about five apart avoid overlap.

---

### Q1: MAC address uniquely identifying an AP?

BSSID

### Q2: Human-readable network name?

ESSID

### Common Struggles

> [!WARNING]
> - Scanning only 2.4 GHz and missing enterprise networks

---

## Task 3: 802.11 Frames

### Key Learning

| Class | Role |
|-------|------|
| Management | Join and leave: beacon, probe, authentication, association, deauthentication |
| Control | RTS, CTS, ACK |
| Data | Payload (encrypted body, readable header) |

Beacons (about ten a second) advertise BSSID, name, channel, rates and security. **Probe requests** often name previously joined networks, which lets an attacker imitate one. Under WPA2, deauthentication frames are not authenticated and can be spoofed; 802.11w (Management Frame Protection) addresses this.

---

### Design Properties the Attacks Rest On

The attacks in this area come from decisions in the 802.11 standard, not from one vendor's bug. Management frames travel in the clear, so anyone in range can read them and, without protection, forge them. Data payloads may be encrypted while their headers still show who is talking to whom. Joining takes authentication then association; leaving takes one frame.

---

### Q1: Frame an AP broadcasts periodically?

Beacon

### Q2: Frame a client sends to search by name?

Probe request

---

## Task 4: Monitor Mode

### Key Learning

Managed mode filters to your own traffic; monitor mode captures everything on the channel. NetworkManager, wpa_supplicant, dhclient and avahi interfere.

```bash
sudo airmon-ng check kill
sudo airmon-ng start wlan0
iw dev
```

Restore with `airmon-ng stop` and restart NetworkManager.

---

### Why Services Are Stopped First

NetworkManager and wpa_supplicant keep retuning the radio to find and join networks, dhclient requests addresses and avahi advertises services. Any of them can change the interface mid-capture. Confirm the mode afterwards: an interface still reporting managed produces empty captures.

---

### Q1: Name of the monitor interface created?

wlan0mon

---

## Task 5: Scanning with airodump-ng

### Key Learning

```bash
sudo airodump-ng --band bg wlan0mon
sudo airodump-ng --band a -c 44 wlan0mon
```

| Column | Meaning |
|--------|---------|
| PWR | Signal in dBm, nearer 0 is stronger |
| Beacons / #Data | Liveness and activity |
| ENC | OPN, WEP, WPA, WPA2, WPA3 |
| CIPHER | CCMP, TKIP, WEP |
| AUTH | PSK, SAE, MGT (802.1X), OWE |
| ESSID | `<length: N>` means hidden |

The station list shows which client is on which AP, and unassociated clients with the names they probe for. A probed name with no AP present is a rogue access point opportunity.

---

### Reading the Two Halves

The top half describes access points and the bottom half clients. Cross-referencing gives the findings: which AP has users, which has none, and which names are being requested that no AP offers. Devices probe in bursts, so a scan needs a minute or more. OWE looks open to a user while still encrypting traffic, and a WPA3 row may still allow legacy WPA2 clients, which the summary columns do not show.

### Security Column Meanings

| Value | Meaning |
|-------|---------|
| OPN | No encryption |
| WEP | Broken, treat as open |
| WPA2 PSK | One shared password |
| SAE | WPA3 personal, resists offline cracking |
| MGT | Per-user 802.1X authentication |

---

### Q1: AUTH value for enterprise networks?

MGT

### Q2: Channel of the enterprise networks?

44

### Q3: Access points broadcasting CorpNet?

2

---

## Task 6: Uncovering Hidden Networks

### Key Learning

Cloaking removes the name from beacons only. It still appears in association and probe exchanges, and the length leaks. Two ways to recover it:

- **Passive:** capture a client reconnecting (needs a client)
- **Active:** probe with candidate names; the AP replies only to the right one

With no client on the target, the active method was used:

```bash
sudo mdk4 wlan0mon p -t <bssid> -f ssid-names.txt
```

Joining uses a managed-mode interface and a wpa_supplicant profile with `scan_ssid=1`. The gateway panel still had default credentials.

---

### Why Cloaking Fails

Hiding the name only removes it from beacons. The access point still transmits, still answers on its BSSID and still declares its security, and the name crosses the air whenever a client connects. Knowing the length narrows candidate names sharply. A client configured for a hidden network has to ask for it by name, which also leaks it wherever that device goes.

---

### Q1: SSID uncovered?

Staff-Net

### Q2: Channel?

11

### Q3: N in `<length: N>`?

9

### Q4: Option to probe by name?

scan_ssid

### Q5: Flag from the gateway panel?

THM{0e6521916c3adf08e5b6830f6675351e4eebec92}

### Insight

> [!TIP]
> The real failures were no encryption and default credentials; hiding the name protected neither.

---

## Task 7: Organising Your Recon

### Key Learning

`-w <prefix>` saves numbered sets: `.cap` (packets), `.csv`, Kismet CSV and netxml, and a log. `--output-format csv` keeps only the summary. Maintain an inventory of ESSID, BSSID, channel, security and clients.

---

### Inventory Fields

For each target record name, BSSID, channel and band, security and observed clients. The client list matters because some later techniques need one to be present. The packet capture file holds the evidence; the CSV is the readable summary.

---

### Q1: Flag that writes captures to files?

-w

---

## Task 8: Conclusion

---

### What This Phase Decides

Nothing was broken: observation alone determines which attack or which fix applies to each network.

---

### Q1: Complete

No answer needed.

---

# Tools / Technologies Introduced

- airmon-ng, airodump-ng, mdk4, wpa_supplicant, iw

---

# Cheat Sheet

```bash
sudo airmon-ng check kill && sudo airmon-ng start wlan0
sudo airodump-ng -c <ch> --bssid <bssid> -w <prefix> wlan0mon
iw dev
```

---

# Reflection

Almost everything came from listening, because networks and clients announce themselves.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Require 802.11w and WPA3 where possible
> - Alert on deauthentication floods and unknown APs using corporate names
> - Have devices forget networks they no longer need
