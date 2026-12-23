<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-01-ai-fundamentals-05-ai-forensics.svg" alt="AI Forensics banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: AI Forensics

**Path:** AI Security  
**Module Type:** Concept + Practical (AI-Assisted DFIR)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/aiforensics"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775756737657" width="110" alt="AI Forensics room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/aiforensics"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room asks where AI helps a forensic investigation, where it fails, and then uses ML scripts on a breached Linux host.

It covers:

- AI uses and limits in DFIR
- Accuracy, precision and recall
- Image, communication, timeline and malware analysis
- Explainability, bias, chain of custody and privacy
- An intrusion investigation at RobbCo

> AI points at evidence, and the analyst has to **prove it**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | AI Forensics Landscape | Uses and limits | ✔ |
| 3 | AI & DFIR | Four application areas | ✔ |
| 4 | Legal and Ethical | Admissibility | ✔ |
| 5 | The Digital Trail | Investigation | ✔ |
| 6 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Anomaly detection and UEBA
- Probabilistic versus deterministic behaviour
- Black box models and courtroom evidence
- Reconstructing an attack from flagged artefacts

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Raw telemetry")
    n1("Anomaly model")
    n2("Flagged events")
    n3("Analyst verifies")
    n4("Reconstructed attack")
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
  root((AI Forensics))
    Introduction
      Room goals
    AI Forensics Landscape
      Uses and limits
    AI & DFIR
      Four application areas
    Legal and Ethical
      Admissibility
    The Digital Trail
      Investigation
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: The AI Forensics Landscape

**Room Objective:**  
Weigh what AI adds against what it gets wrong.

---

### Key Learning

- AI helps find anomalies and correlate large evidence sets
- Large volumes can be triaged faster
- False positives and missed items both remain possible

---

AI helps with data processing, anomaly detection and scale across cloud, remote and hybrid estates.

| DFIR task | AI contribution |
|-----------|-----------------|
| Anomaly detection / UEBA | Learns normal behaviour and flags deviation |
| Phishing and communications | Classifies messages by language and structure |
| Malware classification | Judges files from static and dynamic features |
| Alert triage | Ranks alerts by likely importance |
| Timeline correlation | Clusters and links events across sources |

**Limits:** models are probabilistic, so the same input can produce different results, which clashes with forensic repeatability.

| Metric | Question it answers | Alone it misleads because |
|--------|--------------------|---------------------------|
| Accuracy | How often is it right? | 99 benign + 1 malicious: calling all benign scores 99% |
| Precision | Of the positives flagged, how many were real? | Flagging only obvious cases scores well |
| Recall | Of the real positives, how many were found? | Flagging everything scores 100% |

**Garbage in, garbage out** also applies: poor training data produces confident wrong answers.

---

### Q1: What ability of AI helps turn a DFIR investigator by recognising patterns they might not have been able to comprehend?

`Anomaly Detection`

> [!NOTE]
> **Explanation:**  
> It reduces a very large dataset to a few things worth checking.

---

### Q2: Which metric tells you the proportion of positively flagged results that were actually correct?

`Precision`

> [!NOTE]
> **Explanation:**  
> Higher precision means fewer false positives.

---

### Q3: What term describes the AI characteristic where the same input may yield different outputs across different runs?

`non-determinism`

> [!NOTE]
> **Explanation:**  
> Two runs may build two different timelines from the same data.

---

### Insight

> [!TIP]
> Precision decides how much time false alarms cost

---

### Common Struggles

> [!WARNING]
> - Treating a model's flag as evidence

---

## Task 3: AI & DFIR

**Room Objective:**  
See the techniques used in four areas.

---

### Key Learning

- Different models suit images, text and logs
- Image models suit pictures, language models suit text
- Output is a lead to verify

---

- **Image and video:** Convolutional Neural Networks learn spatial patterns. One study combined Error Level Analysis with a CNN to spot tampering (94% accuracy). CNNs and GANs are also used against deepfakes
- **Communications:** transformer models such as BERT and RoBERTa detect phishing, and chat logs can be scanned for keywords and sentiment
- **Timelines and behaviour:** correlating time-stamped data from logs, filesystems and network records, and flagging impossible logins
- **Malware:** deep learning on file representations (Microsoft and Intel's STAMINA) and classification of behaviour such as API call sequences

---

For images and video, **convolutional neural networks** learn patterns with small filters. The room cites a 2024 study that ran **Error Level Analysis** (which highlights compression inconsistencies) before a CNN to classify forged regions, reaching 94% accuracy, and notes CNNs are also used against deepfakes.

---

### Q1: What type of neural network is commonly used in image and video forensics due to its ability to learn spatial patterns in visual data?

`Convolutional Neural Network`

> [!NOTE]
> **Explanation:**  
> Small filters pick out local patterns.

---

### Q2: What kind of analysis can be performed on social media or chat logs to assess the emotional tone of messages?

`Sentiment Analysis`

> [!NOTE]
> **Explanation:**  
> It helps surface hostile or threatening conversations.

---

### Q3: What type of data do AI systems correlate to reconstruct the timeline of an incident automatically?

`Time-Sequenced`

> [!NOTE]
> **Explanation:**  
> Timestamps are what allow events to be ordered across sources.

---

### Q4: What type of analysis observes how a program behaves to determine whether it is malicious, e.g., using its API call sequence?

`Dynamic Analysis`

> [!NOTE]
> **Explanation:**  
> The program is judged by what it does when run.

---

### Insight

> [!TIP]
> Choose the model for the evidence type

---

### Common Struggles

> [!WARNING]
> - Using a general chatbot for everything

---

## Task 4: AI Legal & Ethical Implications

**Room Objective:**  
Know when AI-derived findings can be challenged.

---

### Key Learning

- Findings must be explainable and admissible
- Courts expect a reliable, explainable method
- Privacy and bias duties still apply

---

| Issue | Problem | Practice |
|-------|---------|----------|
| Explainability | A black box verdict cannot be defended | Expert validation |
| Bias | Skewed data skews conclusions | Test and correct |
| Chain of custody | Unlogged intermediate AI output | Log and preserve every step |
| Privacy | Evidence sent to public cloud tools | Offline or controlled systems |

The room's examples: AI-flagged emails excluded because nobody could explain why they were flagged, wrongful arrests linked to biased facial recognition, and findings challenged because an LLM summary of phone data broke the chain of custody.

---

**Explainability** is central: forensic findings must be defensible. The room gives a civil case where emails flagged "suspicious" by an LLM were excluded because nobody could explain the reasoning, and mentions the US **Daubert** test for expert evidence. Bias and chain of custody matter too. AI output is a lead for a human expert to verify.

---

### Q1: What legal test used in the U.S. assesses whether expert or scientific testimony is admissible in court?

`Daubert`

> [!NOTE]
> **Explanation:**  
> Evidence that cannot be explained may fail it.

---

### Q2: What term describes AI models whose internal decision-making processes are difficult to interpret?

`Black Box`

> [!NOTE]
> **Explanation:**  
> The output is visible, the reasoning is not.

---

### Q3: What real-world technology used by law enforcement has been shown to produce racially biased results in identifying suspects?

`Facial Recognition`

> [!NOTE]
> **Explanation:**  
> Higher misidentification rates for some groups.

---

### Q4: What technique allows machine learning to be performed without transferring sensitive data to a central server, helping preserve privacy?

`Federated Learning`

> [!NOTE]
> **Explanation:**  
> Training happens where the data already is.

---

### Insight

> [!TIP]
> If I cannot explain how a result was reached, it is weak in court

---

### Common Struggles

> [!WARNING]
> - Ignoring bias and privacy limits

---

## Task 5: Practical - The Digital Trail

**Room Objective:**  
Use ML output to direct a manual investigation of RobbCo's server.

---

### Key Learning

- Verify every AI flag against the files and timestamps
- Order events by timestamp
- Check suspect files directly rather than trusting a label

---

A SOC member reported an off-hours login, and proprietary code for RETROS BIOS, MF Boot Agent and UOS may have been accessed.

```bash
source /opt/dfir-env/bin/activate
python3 /opt/dfir-lab/classify_logs.py /var/log/auth.log
python3 /opt/dfir-lab/file_anomalies.py
```

The first script flagged a failed `admin` login, a successful `j.morgan` login and a move to `r.house`. The second flagged files, which then had to be checked by hand:

| Phase | Artefact | Meaning |
|-------|----------|---------|
| Initial access | `invoice_Q1_2075.ods` in `j.morgan`'s Invoices folder | Macro harvesting history, keys and `/etc/passwd` |
| Collection | `/tmp/invoice_dump.txt` | Recon data sent out |
| Tooling | `/tmp/.syncd`, `/tmp/.x` | Downloader and reverse shell |
| Privilege escalation | `j.morgan`'s `.bash_history` | `sudo` used to plant an SSH key for `r.house` |
| Persistence | `/usr/local/bin/sysmon`, `boot_monitor.log` | Reverse shell posing as monitoring, with a fake log to justify it |
| Theft | `/dev/shm/.core_dump_2025.tgz.enc` | Base64-encoded source code archive |

The model also flagged genuine source files (`mfboot_main.c`, `core.asm`) as suspicious, which was wrong.

```bash
base64 -d /dev/shm/.core_dump_2025.tgz.enc > /tmp/stolen.tar.gz
tar -xzvf /tmp/stolen.tar.gz -C /tmp/stolen_source
```

---

### Q1: At what time does the attacker successfully log in as j.morgan?

`03:01:02`

> [!NOTE]
> **Explanation:**  
> From the successful login in `auth.log`, well outside working hours.

---

### Q2: What attack method was used to gain initial access?

`Phishing`

> [!NOTE]
> **Explanation:**  
> The malicious invoice arrived by email.

---

### Q3: Can you find the attacker's email address?

`akeane@poseidonenergy.net`

> [!NOTE]
> **Explanation:**  
> The sender of the email carrying the invoice.

---

### Q4: What command did the attacker run as j.morgan to gain access to the r.house account?

`sudo nano /home/r.house/.ssh/authorized_keys`

> [!NOTE]
> **Explanation:**  
> Adding a key allowed SSH login as `r.house` without any exploit.

---

### Q5: What is the full path of the archive used to steal RobbCo's source code?

`/dev/shm/.core_dump_2025.tgz.enc`

> [!NOTE]
> **Explanation:**  
> A hidden file in shared memory, disguised as a core dump.

---

### Insight

> [!TIP]
> The anomaly model found the trail and also flagged innocent files, which shows both sides of it

---

### Common Struggles

> [!WARNING]
> - Confusing precision with recall
> - Taking a flagged file as proof of compromise
> - Forgetting to look in `/dev/shm` and hidden files in `/tmp`
> - Not recording what the AI tool was given and what it returned

---

# Tools / Technologies Introduced

- scikit-learn
- Splunk UEBA, Elastic ML, Exabeam
- Timesketch, Velociraptor
- STAMINA, BERT, RoBERTa

---

# AI Forensics Cheat Sheet

| Step | Action |
|------|--------|
| Isolate | Work from a separate environment |
| Triage | Run models over logs and files |
| Validate | Open every flagged artefact |
| Timeline | Order access, execution, escalation, theft |
| Document | Keep tool output with the case notes |

---

# Reflection

The scripts narrow down where to look, but every conclusion still has to come from reading the files.

> **Flag → Verify → Correlate → Conclude**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Alert on `authorized_keys` changes made through another account
> - Treat macro-enabled attachments as code
> - Log AI tool input and output to protect the chain of custody
> - Do not upload evidence to public AI services
