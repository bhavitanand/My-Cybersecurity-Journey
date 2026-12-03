# TryHackMe Room: Intro to Detection Engineering

**Path:** Stand-alone room (Detection Engineering)  
**Module Type:** Theory with a guided scenario  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

Alerts do not appear by themselves: someone decided what to detect and what to ignore. This room introduces Detection Engineering as the systematic work of designing, building, testing and maintaining detections, with its life cycle, mindset, performance measures and practical problems.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | What is Detection Engineering? | Role, tools, pillars | ✔ |
| 3 | Life Cycle | Stages and frameworks | ✔ |
| 4 | Mentality | Detection gap, precision, recall | ✔ |
| 5 | Challenges | What goes wrong | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered (Module-Level)

- Proactive versus reactive work
- Creation, tuning and management
- CREDO and ADS
- The detection gap and kill chain advantage
- Durable, behaviour-based detections
- Precision, recall and false negatives

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

### Q1: Ready to dive in

No answer needed.

---

## Task 2: What is Detection Engineering?

**Room Objective:**  
Define the discipline and where it sits.

### Key Learning

It combines threat intelligence, data engineering and security analysis. Placement varies with budget and maturity: a dedicated team, or L2 and L3 analysts.

| Tool type | Examples |
|-----------|----------|
| SIEM | Splunk, Sentinel, Elastic |
| EDR | CrowdStrike, SentinelOne, Defender |
| Intelligence | MISP, OpenCTI, The DFIR Report |
| Automation | Python, SOAR |
| Version control | Git |
| Testing | Atomic Red Team, VMs, breach and attack simulation |

| Pillar | Meaning |
|--------|---------|
| Creation | Research a technique, write logic, deploy |
| Tuning | Reduce false positives without creating blind spots |
| Management | Document, version, retire |

### Q1: First flag?

THM{PR0ACT1V3_D3T3CT10N_3NG1N33R}

### Q2: Second flag?

THM{V3RS10N_C0NTR0L_1S_K3Y}

---

## Task 3: Detection Engineering Life Cycle

**Room Objective:**  
Treat detections as products.

### Key Learning

The cycle runs from prioritisation and threat research through data review, design, testing, deployment and maintenance. A failed test returns to design; a significant change in attacker behaviour restarts from research.

- **CREDO:** Creation, Review, Evaluation, Deployment, Operations
- **ADS (Alerting and Detection Strategy):** a template recording goal, ATT&CK technique, data sources and expected false positives

### Q1: Third flag?

THM{D4T4_R3V13W_B3F0R3_D3S1GN}

### Q2: Fourth flag?

THM{P33R_R3V13W_B3F0R3_D3PL0Y}

### Insight

The flags summarise two cheap gates that prevent most broken rules: check the data first, and have someone review before deploying.

---

## Task 4: Mentality of a Detection Engineer

**Room Objective:**  
Decide what is worth detecting.

### Key Learning

- **Detection gap:** attackers move first, so defenders narrow the gap but never close it
- You do not need to detect everything: an attack chains many techniques, and catching one step starts the response
- Attackers study published detections, test against EDRs and blend into normal activity
- **Durable detections** target what an attacker must do. Higher on the Pyramid of Pain (behaviour and TTPs) costs more to evade than hashes and IPs

| Measure | Question | Failure |
|---------|----------|---------|
| Precision | Of alerts fired, how many were real? | Analyst fatigue |
| Recall | Of real attacks, how many fired? | Silent false negatives |

### Q1: Fifth flag?

THM{PR3C1S10N_PR0BL3M_D3T3CT3D}

### Q2: Sixth flag?

THM{B3HAV10UR_0V3R_10CS}

### Insight

False negatives are the worst case because nothing tells you they happened. Only testing or later discovery reveals them.

### Common Struggles

- Tuning for precision until recall disappears

---

## Task 5: Detection Engineering Challenges

**Room Objective:**  
Anticipate failure modes.

### Key Learning

| Challenge | Effect | Stage |
|-----------|--------|-------|
| Missing log sources | Rule never fires, silently | Data review |
| Parsing problems | Logic breaks on field names or timestamps | Design |
| Data volume trade-offs | Cost and speed | Data review |
| No test environment | Production is the test | Testing |
| Library decay | Obsolete noisy rules | Maintenance |
| Alert fatigue | Real alerts dismissed | Testing |
| TTP drift | Rules go blind to new variants | Research |
| Adjacent duties | Less time for detection | All |

Remedies: a data inventory mapping each detection to its log source, and a named owner and review date per rule.

### Q1: Seventh flag?

THM{D3_G03S_B3Y0ND_RUL3S}

### Q2: Eighth flag?

THM{D3T3CT10N_L1BR4RY_D3GR4D3S}

---

## Task 6: Conclusion

### Q1: Ready to create detections

No answer needed.

---

# Tools / Technologies Introduced

- SIEM, EDR, MISP, OpenCTI, Atomic Red Team, Git

---

# Cheat Sheet

| Before shipping a rule | Check |
|------------------------|-------|
| Data | Is the source collected and parsed? |
| Intent | Which technique does it cover? |
| Test | Did a simulation trigger it? |
| Noise | What are the expected false positives? |
| Ownership | Who reviews it, and when? |

---

# Reflection

This changed how I see an alert: as a design decision that can be wrong and can be improved.

### From a SOC / DFIR POV

- Report noisy rules with evidence instead of silently closing
- Turn post-incident misses into new test cases
