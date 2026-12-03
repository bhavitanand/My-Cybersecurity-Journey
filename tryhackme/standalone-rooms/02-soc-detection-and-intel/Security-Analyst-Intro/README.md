# TryHackMe Room: Security Analyst Intro

**Path:** Stand-alone room (SOC introduction)  
**Module Type:** Theory with short interactive exercises  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

An introduction to the Security Operations Centre: who is on the team, what a security analyst does during a shift, and a small exercise that takes an alert from discovery to containment.

> Note: TryHackMe returned no saved answers for this room, so the question answers and flags are not recorded here.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Meet the SOC | Roles and duties | ✔ |
| 2 | A Day in the Life | Analyst routine | ✔ |
| 3 | Become a Security Analyst | Alert handling exercise | ✔ |

---

# Key Concepts Covered (Module-Level)

- What a SOC is
- Analyst, engineer, manager and responder roles
- Alert queue work
- Investigate, escalate, block

---

# Room Notes & Task Breakdown

---

## Task 1: Meet the Security Operations Centre

**Room Objective:**  
Understand the team around an analyst.

### Key Learning

A SOC watches an organisation's systems and steps in when something is wrong.

| Role | Responsibility |
|------|----------------|
| Security analyst | First line: monitors and investigates suspicious activity; has seniority levels |
| SOC engineer | Keeps security tools running and configured so alerts are useful |
| SOC manager | Runs the team, reports to senior management, unblocks problems |
| Incident responder | Brought in for major incidents |

Typical duties: stopping malware on a laptop, investigating phishing against finance, helping with large data theft incidents, building detection rules, and training staff. Defensive roles usually begin with analyst experience.

---

### The Roles Together

The roles depend on each other. The engineer's configuration decides what the analyst can see, the manager unblocks problems and carries information upward, and the responder takes over when an incident is too large for the shift.

---

### Q1: True or false: when the SOC detects hackers, they hack them back.

Answer not saved.

**Study note:** The task text describes the SOC as monitoring, investigating and responding; attacking an intruder's systems is not among the duties and would generally be unlawful.

### Insight

Detection quality depends on the engineer as much as the analyst.

### Common Struggles

- Thinking the analyst role is the whole SOC

---

## Task 2: A Day in the Life of a Security Analyst

**Room Objective:**  
Picture a normal shift.

### Key Learning

The analyst watches system activity, decides whether something is malicious and reports it. A shift often starts with security news. Daily work: reviewing alerts, team discussions, working with other departments and keeping up with new techniques. The exercise walks through a colleague's journal for one Monday.

---

### Awareness as Part of the Job

Besides alerts, the analyst keeps up with breaches, campaigns and new vulnerabilities, because any of them may concern the organisation that day, and works with other teams when something affects them.

---

### Q1: Flag after retracing the working day?

Answer not saved.

### Insight

Reading about other organisations' breaches is practical preparation: those techniques may arrive in your queue.

---

## Task 3: Become a Security Analyst

**Room Objective:**  
Handle an alert.

### Key Learning

Alerts are tickets describing activity in the organisation. The exercise sequence is:

1. Find the important alert and copy the IP address
2. Check the IP with the lookup tool
3. Escalate to the correct person
4. Block the IP while the investigation continues

### Q1: Flag at the end of the investigation?

Answer not saved.

### Insight

The order matters: enrich before escalating so the escalation carries evidence.

### Common Struggles

- Blocking first and losing the context of what the address was doing

---

# Tools / Technologies Introduced

- Alert queue, IP reputation lookup, blocking control

---

# Cheat Sheet

| Step | Question |
|------|----------|
| Triage | Which alert matters most? |
| Enrich | What is known about the indicator? |
| Escalate | Who owns the decision? |
| Contain | What stops it for now? |

---

# Reflection

A simple loop, expanded by the SOC Level 1 path into triage, reporting and workbooks.

### From a SOC / DFIR POV

- Know the escalation contacts before the first shift
- Write down what the lookup showed, not only the verdict
