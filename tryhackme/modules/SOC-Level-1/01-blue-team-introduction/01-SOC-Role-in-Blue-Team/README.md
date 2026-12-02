# TryHackMe Room: SOC Role in Blue Team

**Path:** SOC Level 1  
**Module Type:** Concept + Practical (SOC Structure & Careers)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room explains **where the SOC sits inside a company**, what other teams surround it, and where a SOC L1 analyst can go next.

It covers:

- Security team hierarchy
- Blue Team departments
- SOC roles and CIRT
- Internal SOC vs MSSP
- Career progression from L1

> SOC L1 = **first line of defence, not the only line**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Security Hierarchy | Company structure | ✔ |
| 3 | Meet the Blue Team | SOC, CIRT, specialists | ✔ |
| 4 | Advancing SOC Career | Career path | ✔ |
| 5 | Final Challenge | Assigning roles to incidents | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Role of the CISO
- Red Team, Blue Team, GRC
- SOC hierarchy (L1 → L2 → Engineer → Manager)
- CIRT / CSIRT / CERT
- Specialised Blue Team roles
- Internal SOC vs MSSP

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand where the SOC L1 role fits and what surrounds it.

---

### Key Learning

- Builds on the Junior Security Analyst Intro room
- Moves from *"what do I do?"* to *"where do I belong, and who do I escalate to?"*

---

### Insight

> The SOC is one part of a larger security organisation

---

### Common Struggles

- Assuming the SOC owns every security task

---

## Task 2: Security Hierarchy

**Room Objective:**  
Understand who makes security decisions and how teams are divided.

---

### Key Learning

- Security decisions sit with senior leadership, usually the **CISO**
- Work is split between defensive, offensive and governance teams
- SOC analysts and engineers belong to the **Blue Team**

---

### Security Priorities Differ by Business

| Business | What matters most |
|----------|------------------|
| Law firm | Privacy of legal documents |
| Factory | Availability of production lines |
| Hospital | Patient safety |

Because of this, every company builds its security team differently.

---

### Who Decides?

Executives such as the CEO focus on business goals, not technical detail. They hire a **CISO** who understands the business and creates the right security departments.

| Company Size | How security is usually handled |
|-------------|--------------------------------|
| Tiny | The IT department |
| Small to medium | One generic Information Security team |
| Large | A CISO overseeing several specialised teams |

---

### Security Departments

| Team | Responsibility |
|------|---------------|
| Red Team | Offensive testing, finding weaknesses |
| GRC | Policies and compliance (e.g. PCI DSS) |
| Blue Team | Defence: analysts, engineers, responders |

---

### Q1: Which senior role typically makes key cyber security decisions?

`CISO`

**Explanation:**  
The Chief Information Security Officer translates business needs into security teams and priorities.

---

### Q2: What is the common name for roles like SOC analysts and engineers?

`Blue Team`

**Explanation:**  
These are the defensive roles: they monitor, detect and respond.

---

### Insight

> Security is built around what the business cannot afford to lose

---

### Common Struggles

- Assuming the CEO handles technical security decisions
- Thinking every company has the same team structure
- Forgetting GRC is part of security too

---

## Task 3: Meet the Blue Team

**Room Objective:**  
Learn the departments that make up the Blue Team and how they differ.

---

### Key Learning

- The Blue Team is **defensive**
- The **SOC** watches continuously, the **CIRT** steps in for serious incidents
- Specialist roles support both

---

### Security Operations Center (SOC)

The central hub of an organisation's cyber security. It works the alerts and handles most attacks.

| Role | Responsibility |
|------|---------------|
| L1 Analyst | Triage alerts, pass complex cases to L2 |
| L2 Analyst | Investigate more advanced attacks |
| Engineer | Configure tools like EDR and SIEM |
| Manager | Manage the whole SOC team |

---

### Cyber Incident Response Team (CIRT)

Called in when SOC expertise is not enough or an incident gets out of control. Also known as **CSIRT** or **CERT**.

CIRT members need broad threat knowledge and must handle breaches **without depending on EDR or SIEM**.

| Example | What they do |
|---------|-------------|
| JPCERT | Handles nation-wide breaches in Japan |
| Mandiant | Private team responding to global incidents |
| AWS CIRT | Investigates incidents for AWS customers |

---

### Specialised Defensive Roles

Usually found in large companies, tech startups and government agencies:

| Role | Focus |
|------|------|
| Digital Forensics Analyst | Finding hidden threats in disk and memory |
| Threat Intelligence Analyst | Tracking emerging threat groups |
| AppSec Engineer | Secure software development lifecycle |
| AI Researcher | AI threats and how to defend against them |

These need deep topic knowledge, normally built on experience in broader fields like SOC or IT.

---

### Q1: Does Blue Team focus on defensive or offensive security?

`Defensive`

**Explanation:**  
It constantly monitors for attacks and tries to respond quickly.

---

### Q2: Which department handles active or urgent cyber incidents?

`CIRT`

**Explanation:**  
CIRT are the "firefighters" for serious or uncontrolled incidents.

---

### Insight

> SOC watches and triages, CIRT takes over when the building is on fire

---

### Common Struggles

- Treating SOC and CIRT as the same team
- Not recognising CIRT, CSIRT and CERT as the same idea
- Aiming straight for a specialised role without the basics

---

## Task 4: Advancing SOC Career

**Room Objective:**  
Understand how to get into SOC L1 and how to grow from there.

---

### Key Learning

- Common route: L1, then L2, then L3 or a specialism
- An **MSSP** provides SOC services to many clients
- Internal SOCs go deep on one environment, MSSPs go wide

---

### Getting Started

1. Gain core SOC skills and practise them (red teaming and general IT help too)
2. Be proactive: CTFs, cyber news, consider the SAL1 certification
3. Prepare for interviews and apply
4. Work in a junior role, then prepare for senior ones

---

### Internal SOC vs MSSP

An **MSSP (Managed Security Services Provider)** delivers outsourced security services, most commonly SOC, to its clients.

| Topic | Internal SOC | MSSP |
|------|-------------|------|
| Scenario | A bank's SOC protecting the bank | A global provider protecting many customers |
| Working pace | Usually calmer shifts | Often starts with a queue of urgent alerts |
| Security tools | A few, known very well | Many different tools and platforms |
| Incident practice | Few major attacks a year | Attacks and breaches every week |

---

### Career Paths After L1

- **SOC L2 Analyst** (most natural step)
- Security Engineer, if SIEM and tooling interest you
- CIRT, if live incidents pull you in
- Management, building towards CISO

---

### Q1: How would you call a cyber security company providing SOC services?

`MSSP`

**Explanation:**  
A Managed Security Services Provider runs security operations for other organisations.

---

### Q2: Which role naturally continues your SOC L1 analyst journey?

`SOC L2 Analyst`

**Explanation:**  
L2 handles the investigations that L1 escalates.

---

### Insight

> The first year or two is about getting real experience

---

### Common Struggles

- Holding out for the "perfect" first SOC job
- Underestimating the pressure of MSSP work
- Not knowing the internal vs MSSP difference in interviews

---

## Task 5: Final Challenge

**Room Objective:**  
Apply the roles to real situations.

---

### Key Learning

- Knowing who owns what is part of handling an incident
- Different teams own different problems
- Escalate to the right one with facts

---

### Scenario

You are the CISO of **TrySecureMe**, a large multinational. **Seven incidents** are happening at once, and each needs the right people assigned through a drag-and-drop exercise.

---

### Q1: What flag did you claim after completing the final challenge?

`THM{trysecureme_is_secured!}`

**Explanation:**  
Awarded once every role was matched to the correct incident.

---

### Insight

> Knowing who should handle an incident is part of handling it

---

### Common Struggles

- Sending every problem to the SOC when another team owns it

---

## Task 6: Conclusion

### Key Learning

- L1 is the entry point, with clear paths onward
- L2 and L3 take deeper investigation and hunting
- Specialisms include forensics, detection engineering and threat intelligence

---

- The SOC is one part of a wider security structure
- The Blue Team includes SOC, CIRT and specialist roles
- Next: what the SOC actually protects, **humans** and **systems**

---

### Insight

> Understanding the organisation around the SOC makes escalation easier

---

### Common Struggles

- Learning tools without learning who to talk to

---

# Tools / Technologies Introduced

- SIEM
- EDR

---

# Escalation Cheat Sheet

1. Alert arrives in the SOC
2. L1 triages it
3. Complex case → L2
4. Out of control → CIRT
5. Business impact → management / CISO

---

# Reflection

This room maps the road I am trying to walk:

> **SOC L1 → SOC L2 → DFIR / Threat Analysis**

Key takeaways:

- Escalation only works if you know the structure
- Internal SOC and MSSP give very different experience
- Specialist roles like forensics are built on SOC fundamentals

### From a SOC / DFIR POV

- CIRT work is where DFIR skills matter most
- Clear ownership reduces response time
