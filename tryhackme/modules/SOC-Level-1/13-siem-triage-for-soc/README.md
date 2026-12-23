<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-modules-soc-level-1-13-siem-triage-for-soc.svg" alt="SIEM Triage for SOC (Module 13) banner" width="100%">
</p>
<!-- /viz:banner -->

# SIEM Triage for SOC (Module 13)

This section covers **triaging alerts in a SIEM**: log analysis, guided cases in Splunk and Elastic, and two investigation challenges.

It is part of my structured **TryHackMe SOC Level 1 journey**, with a focus on building a strong foundation for **SOC / DFIR roles**.

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/loganalysiswithsiem"><img src="https://cdn-images.tryhackme.com/room-icons/674d9727a22822c1eb46cb31-1755722165142" width="56" alt="Log Analysis with SIEM" title="Log Analysis with SIEM"></a>
  <a href="https://tryhackme.com/room/alerttriagewithsplunk"><img src="https://cdn-images.tryhackme.com/room-icons/674d9727a22822c1eb46cb31-1760348096268" width="56" alt="Alert Triage With Splunk" title="Alert Triage With Splunk"></a>
  <a href="https://tryhackme.com/room/alerttriagewithelastic"><img src="https://cdn-images.tryhackme.com/room-icons/678ecc92c80aa206339f0f23-1760377023732" width="56" alt="Alert Triage With Elastic" title="Alert Triage With Elastic"></a>
  <a href="https://tryhackme.com/room/itsybitsy"><img src="https://cdn-images.tryhackme.com/room-icons/be84f26c22e5a051fc003dba5ed3dcd4.png" width="56" alt="ItsyBitsy" title="ItsyBitsy"></a>
  <a href="https://tryhackme.com/room/benign"><img src="https://cdn-images.tryhackme.com/room-icons/43027f83fddeab1e7b9d5642fc876390.png" width="56" alt="Benign" title="Benign"></a>
</p>
<!-- /viz:icons -->

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Log Analysis with SIEM")
    n1("Alert Triage With Splunk")
    n2("Alert Triage With Elastic")
    n3("ItsyBitsy")
    n4("Benign")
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

---
<!-- /viz:diagram -->

# Modules Covered

---

### 01 — Log Analysis with SIEM  
[`01-Log-Analysis-with-SIEM`](./01-Log-Analysis-with-SIEM)

- Windows, Linux and web log analysis  

---

### 02 — Alert Triage With Splunk  
[`02-Alert-Triage-With-Splunk`](./02-Alert-Triage-With-Splunk)

- Brute force, persistence and web shell alerts  

---

### 03 — Alert Triage With Elastic  
[`03-Alert-Triage-With-Elastic`](./03-Alert-Triage-With-Elastic)

- A web intrusion followed through to data staging  

---

### 04 — ItsyBitsy  
[`04-ItsyBitsy`](./04-ItsyBitsy)

- C2 communication challenge  

---

### 05 — Benign  
[`05-Benign`](./05-Benign)

- Infected host challenge  

---

# Key Skills Developed

- Writing SPL and KQL searches  
- Deciding true or false positive  
- Correlating log sources  
- Building timelines  
- Escalating with evidence  
