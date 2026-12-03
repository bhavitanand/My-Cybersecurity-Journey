# TryHackMe Room: Auditing and Monitoring

**Path:** Security Engineer  
**Module Type:** Concept + Practical (auditd, Event Viewer)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room separates **logging, monitoring and auditing**, then reads audit logs on Linux and Windows.

It covers:

- Audit objectives and types
- Frameworks such as COBIT, ISO 27001 and PCI DSS
- The audit process
- `aureport`, `ausearch` and Windows logon events
- Monitoring and SIEM

> Logging records, monitoring watches, auditing **judges**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Definitions | ✔ |
| 2 | Audit Objectives and Types | Internal, external, third party | ✔ |
| 3 | Audit Frameworks | Common frameworks | ✔ |
| 4 | Auditing IT Infrastructure | Stages | ✔ |
| 5 | Logs | Purposes | ✔ |
| 6 | Log Management on Linux | auditd | ✔ |
| 7 | Log Management on MS Windows | Event IDs | ✔ |
| 8 | Monitoring | Real-time observation | ✔ |
| 9 | SIEM Basics | Central analysis | ✔ |
| 10 | Conclusion | Comparison | ✔ |

---

# Key Concepts Covered

- Evidence-based, independent review
- Failed logon analysis
- Windows event IDs 4624 and 4625
- SIEM aggregation and correlation

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Distinguish auditing from monitoring.

---

### Key Learning

- Auditing checks against a standard, monitoring watches continuously
- Auditing is periodic, monitoring is ongoing
- Both rely on records that can be trusted

---

Training staff does not prove they comply. An **audit** is a systematic, independent and objective gathering of evidence to check compliance. **Monitoring** is the continual watching of systems and behaviour.

---

The room's example is a hospital that has trained its staff on the Data Protection Act. Training does not prove compliance: records may still be copied to USB sticks, thrown away unshredded or photographed from screens. **Auditing** is the check-up that shows whether processes and controls are really followed, and it builds trust.

---

### Q1: What do you call the systematic review of an organisation's technological infrastructure, policies and operations?

`Auditing`

**Explanation:**  
A periodic, evidence-based examination.

---

### Q2: What do you call the continuous observation of an organisation's computer technologies and related resources?

`Monitoring`

**Explanation:**  
It is ongoing.

---

### Insight

> One is a snapshot, the other a stream

---

### Common Struggles

- Using the two words as synonyms

---

## Task 2: Audit Objectives and Types

**Room Objective:**  
Know why audits happen and who runs them.

---

### Key Learning

- Internal and external audits serve different purposes
- Internal audits find issues early
- External audits give independent assurance

---

Objectives include checking controls, assessing risk, compliance, governance, data management, continuity and fraud detection.

| Type | Performed by |
|------|--------------|
| Internal | The organisation's own audit staff |
| External | Independent auditors |
| Third-party | Assessment of vendors and providers |

Doing an internal audit first reduces the cost of external ones.

---

An information systems audit is a systematic, independent and objective examination of infrastructure, processes and controls. It aims to assess internal controls, identify risks, judge efficiency and confirm compliance with law.

---

### Q1: Which type of audit is conducted by independent auditors?

`External Audit`

**Explanation:**  
They are not employed by the organisation.

---

### Q2: Which type of audit is conducted by an organisation's own personnel?

`Internal Audit`

**Explanation:**  
Done by staff in the audit function.

---

### Insight

> Independence gives an external audit its weight

---

### Common Struggles

- Preparing only when an audit is due

---

## Task 3: Audit Frameworks

**Room Objective:**  
Recognise the main frameworks.

---

### Key Learning

- Frameworks give the criteria to audit against
- PCI DSS applies to card data
- Frameworks define scope and evidence

---

| Framework | Focus |
|-----------|-------|
| COSO | Internal control and enterprise risk |
| COBIT | IT governance (ISACA) |
| ISAE 3402 | Assurance on service organisation controls |
| ISO 27001 | Information security management system |
| ITIL | IT service management (originally CCTA) |
| PCI DSS | Cardholder data |
| SOX | Financial reporting of public companies |

---

| Framework | Focus |
|----------|-------|
| COSO | Enterprise risk, internal control and fraud deterrence |
| COBIT | Governance and management of IT |
| ISAE 3402 | Assurance over controls affecting financial reporting |
| ISO 27001 | Information security management |
| ITIL | IT service management |

---

### Q1: What is the standard used by organisations that process card payments?

`PCI DSS`

**Explanation:**  
It protects cardholder data.

---

### Q2: Who developed ITIL?

`CCTA`

**Explanation:**  
The UK government agency that created it.

---

### Q3: Who developed COBIT?

`ISACA`

**Explanation:**  
The professional association behind it.

---

### Insight

> Choose by industry and obligation

---

### Common Struggles

- Auditing with no agreed criteria

---

## Task 4: Auditing IT Infrastructure and Operations

**Room Objective:**  
Follow an audit from scope to follow-up.

---

### Key Learning

- Audits examine infrastructure and operations
- Scope, plan, examine and report
- Findings need owners and dates

---

The general work is planning, information gathering, risk and control evaluation, testing, analysis, reporting and follow-up. The questions use five stages:

1. Planning
2. Execution (gather and assess evidence)
3. Assessment (identify gaps)
4. Reporting
5. Follow-up

---

| Stage | Work |
|------|------|
| Planning | Scope, objectives, timeline |
| Information gathering | Interviews and documents |
| Risk and control evaluation | Where it is weak and whether controls work |
| Testing | Data analysis, scanning, penetration testing, sampling |
| Analysis and findings | Deviations and their implications |
| Reporting | Conclusions and recommendations |
| Follow up | Were corrective actions done? |

---

### Q1: In which step do we present findings about non-conformities, weaknesses and issues?

`4`

**Explanation:**  
Reporting.

---

### Q2: At which stage does an organisation review the recommendations for proper implementation?

`5`

**Explanation:**  
Follow-up.

---

### Q3: At which stage do auditors establish the scope and objectives?

`1`

**Explanation:**  
Planning.

---

### Insight

> Evidence matters more than assurances

---

### Common Struggles

- Accepting a policy as proof it is followed

---

## Task 5: Logs

**Room Objective:**  
Know why systems record events.

---

### Key Learning

- Logs record problems and information about operations
- Used for troubleshooting, monitoring, auditing and compliance

---

| Purpose | Example |
|--------|---------|
| Troubleshooting | Why a server failed to start |
| Monitoring | Memory or CPU causing slowness |
| Auditing | Who logged in, what they accessed and changed |
| Compliance | Financial institutions logging all transactions |

---

### Insight

> The same record serves the engineer fixing a fault and the auditor asking who did what

---

### Common Struggles

- Turning logging on only after something has gone wrong

---

## Task 6: Log Management on Linux

**Room Objective:**  
Query audit logs for failed logins.

---

### Key Learning

- Linux logs can be filtered for audit questions
- `auth.log` and `kern.log` answer different questions
- Counting with `grep -c` and `wc -l` is quick

---

Logs (Task 5) serve troubleshooting, performance monitoring, auditing and compliance. On Linux they sit in `/var/log`, handled by rsyslog, syslog-ng or journald. Centralise them, parse them and alert on them.

```bash
aureport --summary
aureport --failed
ausearch -m USER_LOGIN -sv no -i
ausearch -m USER_LOGIN -sv no -i | grep ct=root | wc -l
```

`-m` is the message type, `-sv` the success value and `-i` translates IDs into names.

---

Most distributions keep logs in `/var/log` and manage them with **rsyslog, syslog-ng or journald**. The room groups them as system, application and security logs, and gives three habits for managing them: **centralise**, use a tool to **filter and parse**, and set up **alerts**.

---

### Q1: Using aureport, how many failed logins have occurred so far?

`263`

**Explanation:**  
Read from the summary.

---

### Q2: Using ausearch, how many failed logins are related to the username mike?

`4`

**Explanation:**  
Failed login events filtered to that account.

---

### Q3: Using ausearch, how many failed logins are related to the username root?

`227`

**Explanation:**  
Most of the failures target root, which suggests guessing.

---

### Insight

> Counting events often answers the question

---

### Common Struggles

- Searching only the current log file

---

## Task 7: Log Management on MS Windows

**Room Objective:**  
Read logon events.

---

### Key Learning

- Windows event IDs identify actions such as failed logons
- 4625 marks failed logons
- Filtering by ID narrows Event Viewer quickly

---

Windows has System, Application, Security and Forwarded Events logs, and audit policy decides what is recorded.

| Event ID | Meaning |
|----------|---------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4647 | User-initiated logoff |
| 4779 | Remote session disconnected |

---

| Windows log | Records |
|------------|---------|
| System | Components, drivers, hardware |
| Application | Individual programs |
| Security | Logons, rights, policy changes |
| Forwarded Events | Events collected from other machines |

| | Linux | Windows |
|-|-------|---------|
| Format | Syslog text | Event log |
| View with | `tail`, `grep`, `less` | Event Viewer |
| Strength | Flexible, easy to parse | Integrated and user friendly |

Audit policy decides what is recorded, for example account logon, account management, privilege use, directory access, policy change and system events.

---

### Q1: What is the event ID for a failed login attempt?

`4625`

**Explanation:**  
The Security log's failed logon event.

---

### Q2: How many failed login attempts do you have under the security events?

`2`

**Explanation:**  
Count after filtering the Security log.

---

### Q3: How many failed login attempts took place in 2021?

`1`

**Explanation:**  
Narrowed by date.

---

### Insight

> Logs nobody reviews only help after the damage

---

### Common Struggles

- Confusing logging with monitoring
- Counting `aureport` failed authentications as failed logins
- Forgetting audit policy controls what Windows records

---

## Task 8: Monitoring

**Room Objective:**  
Tell monitoring apart from logging.

---

### Key Learning

- **Logging** keeps history for later
- **Monitoring** watches in real time

---

Monitoring helps with troubleshooting, performance, preventing failures such as a server nearing capacity, spotting unauthorised access and proving compliance.

| | Logging | Monitoring | Auditing |
|-|---------|-----------|----------|
| What it is | Recording activity | Watching live state | Reviewing against standards |
| When useful | After the fact | As it happens | Periodically or after events |
| Role | Data and accountability | Early warning | Compliance and verification |

---

### Insight

> A log nobody watches only helps after the damage

---

### Common Struggles

- Calling log collection "monitoring" when nothing is watched

---

## Task 9: SIEM Basics

**Room Objective:**  
See what brings the logs together.

---

### Key Learning

- A **SIEM** aggregates, correlates, alerts and keeps history
- Wazuh and Splunk are examples

---

| Capability | Use |
|-----------|-----|
| Aggregation | Network, security tools, servers, databases |
| Correlation | Patterns across events |
| Alerting and reporting | Notifications and dashboards |
| Forensic analysis | Searching historical events |
| Threat intelligence | Spotting known external threats |
| Automation | For example blocking an address |

---

### Insight

> The SIEM is where logging, monitoring and auditing meet

---

### Common Struggles

- Expecting a SIEM to help with sources that were never connected

---

# Tools / Technologies Introduced

- aureport, ausearch (auditd)
- Windows Event Viewer
- Wazuh, Splunk

---

# Audit Cheat Sheet

| Task | Command or ID |
|------|---------------|
| Audit summary | `aureport --summary` |
| Failed logins | `ausearch -m USER_LOGIN -sv no -i` |
| Windows failure | 4625 |
| Windows success | 4624 |

---

# Reflection

Counting failures per account turned a large log into one clear observation about root.

> **Record → Watch → Review → Follow up**

### From a SOC / DFIR POV

- Many 4625 events followed by a 4624 from one source should be escalated
- Disable direct root login where it is the main target
- Confirm audit policy and retention before relying on the logs
