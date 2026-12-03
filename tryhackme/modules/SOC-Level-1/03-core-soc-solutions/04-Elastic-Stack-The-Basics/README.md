# TryHackMe Room: Elastic Stack: The Basics

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (Log Analysis)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room introduces the **Elastic Stack (ELK)** and uses Kibana to investigate VPN logs.

It covers:

- ELK components
- The Discover tab
- Kibana Query Language (KQL)
- Visualisations and dashboards

> ELK is not a traditional SIEM, but many SOC teams **use it like one**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Elastic Stack Overview | Components | ✔ |
| 3 | Lab Connection | Setup | ✔ |
| 4 | Discover Tab | Searching and filtering | ✔ |
| 5 | KQL Overview | Queries | ✔ |
| 6 | Creating Visualizations | Tables and charts | ✔ |
| 7 | Creating Dashboards | Combining views | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Beats, Logstash, Elasticsearch, Kibana
- Index patterns and fields
- Time filtering
- Free text and field based search
- Visualisation and dashboards

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand how ELK is used for investigations.

---

### Key Learning

- ELK is used for search and investigation over large log sets
- It combines storage, search and visualisation
- Data arrives through Beats or Logstash

---

### Insight

> Not a traditional SIEM by origin, but widely used as one

---

### Common Struggles

- Treating Elastic and Kibana as the same part

---

## Task 2: Elastic Stack Overview

**Room Objective:**  
Learn what each component does.

---

### Key Learning

- **Beats** ship, **Logstash** processes, **Elasticsearch** stores and searches, **Kibana** visualises
- Beats are lightweight shippers
- Kibana is the interface analysts use

---

| Component | Role |
|----------|-----|
| Beats | Single purpose agents that ship data (Winlogbeat, Packetbeat) |
| Logstash | Takes input, filters and normalises, sends output |
| Elasticsearch | Search and analytics engine for JSON documents, REST API |
| Kibana | Web interface to analyse and visualise |

```text
Beats -> Logstash -> Elasticsearch -> Kibana
```

A Logstash configuration has three parts: **input**, **filter**, **output**.

---

```text
Beats -> Logstash -> Elasticsearch -> Kibana
```

Elasticsearch stores documents as JSON, which is why data of many formats can be brought in once Logstash or Beats has converted it.

---

### Q1: Logstash is used to visualize the data. (yay / nay)

`nay`

**Explanation:**  
Kibana visualises. Logstash processes.

---

### Q2: Elasticsearch supports all data formats apart from JSON. (yay / nay)

`nay`

**Explanation:**  
It works with JSON formatted documents.

---

### Insight

> Kibana only shows what Elasticsearch holds

---

### Common Struggles

- Swapping the roles of Logstash and Kibana

---

## Task 4: Discover Tab

**Room Objective:**  
Explore and filter the `vpn_connections` logs.

---

### Key Learning

- Set the **time filter** first
- Use fields on the left to see top values and filter in or out

---

| Element | Use |
|--------|----|
| Index pattern | Chooses which data to explore |
| Fields pane | Parsed fields and their top values, + and - to filter |
| Search bar | Queries |
| Time filter | Limits the period |
| Timeline | Event counts over time, shows spikes |
| Create table | Keeps only the useful columns |

Set the time range from 31 December 2021 to 2 February 2022 before answering.

---

### Q1: How many hits are returned for that period?

`2861`

**Explanation:**  
Read from the hit count above the chart.

---

### Q2: Excluding failed attempts, which source IP has the most connections?

`238.163.231.224`

**Explanation:**  
Used `NOT action: failed` and visualised Source_ip.

---

### Q3: Excluding failed attempts, which user has the most connections?

`James`

**Explanation:**  
Same query, visualised by UserName.

---

### Q4: For UserName Emanda, which SourceIP has the most hits?

`107.14.1.247`

**Explanation:**  
Filtered on the user and checked the field's top value.

---

### Q5: Which IP caused the spike on 11 January?

`172.201.60.191`

**Explanation:**  
Selected the spike in the timeline.

---

### Q6: How many connections came from 238.163.231.224 excluding New York state?

`48`

**Explanation:**  
Filtered the IP and added a negative filter on the state.

---

### Insight

> A spike on the timeline is the quickest place to start

---

### Common Struggles

- Leaving an earlier filter applied to the next question

---

## Task 5: KQL Overview

**Room Objective:**  
Search logs with Kibana Query Language.

---

### Key Learning

- KQL supports free text and `field : value` with `AND`, `OR`, `NOT`
- Wildcards help partial matches
- Parentheses control the logic

---

### Search Types

| Type | Example |
|-----|--------|
| Free text | `security` |
| Wildcard | `United*` |
| AND | `"United States" AND "Virginia"` |
| OR | `"United States" OR "England"` |
| NOT | `"United States" AND NOT ("Florida")` |
| Field based | `Source_ip : 238.163.231.224 AND UserName : Suleman` |

KQL matches whole terms, so `United` alone returns nothing without the wildcard.

---

```text
Source_Country : "United States" and (UserName : "James" or UserName : "Albert")
UserName : "Johny Brown"
action : "failed"
```

Brackets matter, because without them the `or` can pull in results from other countries.

---

### Q1: Source_Country is the United States and the user is James or Albert. How many records?

`161`

**Explanation:**  
Combined the country condition with an OR on the two users.

---

### Q2: Johny Brown was terminated on 1 January 2022. How many VPN connections were seen afterwards?

`1`

**Explanation:**  
Searched the user within dates after termination.

---

### Common Struggles

- Forgetting brackets around OR conditions
- Searching part of a word without a wildcard

---

### Insight

> Account activity after a leaving date is a finding on its own

---

## Task 6: Creating Visualizations

**Room Objective:**  
Turn fields into tables and charts.

---

### Key Learning

- Turn fields into tables, bars and pie charts
- Filter before counting

---

- Start from a field in Discover or from the Visualize tab
- Drag a second field in to correlate, e.g. Source_ip with Source_Country
- Save with a title and add to the library
- For failed attempts: filter `action: failed` and tabulate UserName and Source_ip

---

### Q1: Which user had the greatest number of failed attempts?

`Simon`

**Explanation:**  
Top row of the failed attempts table.

---

### Q2: How many wrong VPN connection attempts were observed in January?

`274`

**Explanation:**  
Count of failed events in the month.

---

### Insight

> A chart makes the outlier obvious

---

### Common Struggles

- Visualising all events when only failures matter

---

## Task 7: Creating Dashboards

**Room Objective:**  
Combine saved searches and visualisations.

---

### Key Learning

- Dashboards combine saved searches and visualisations
- Saved searches feed dashboard panels
- Panels should answer common questions

---

1. Dashboard tab, create dashboard
2. Add from library
3. Arrange the panels
4. Save

---

### Insight

> A dashboard is for monitoring, Discover is for investigating

---

### Common Struggles

- Forgetting to save a visualisation before adding it

---

## Task 8: Conclusion

### Key Learning

- Discover, KQL, visualise, dashboard
- Filter the time range first
- Build visuals from filtered data

---

- ELK collects, searches and visualises large volumes of logs

---

### Insight

> Splunk and Elastic differ in syntax far more than in method

---

### Common Struggles

- Writing SPL habits into KQL

---

# Tools / Technologies Introduced

- Elasticsearch, Logstash, Beats, Kibana
- KQL

---

# KQL Cheat Sheet

```text
action: failed
NOT action: failed
UserName: "Emanda"
Source_Country: "United States" AND (UserName: "James" OR UserName: "Albert")
```

---

# Reflection

Same goal as Splunk with a different query language.

> **Filter → Visualise → Spot the anomaly**

### From a SOC / DFIR POV

- A login after termination is a serious finding
- Failed attempt tables expose brute force quickly
