<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-04-ai-supply-chain-security-04-payload.svg" alt="Payload banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Payload

**Path:** AI Security  
**Module Type:** Challenge (Incident Investigation)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/payload"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775819535086" width="110" alt="Payload room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/payload"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

At 03:14 an alert fires: the ML inference server has been connecting out to an unknown address. This challenge investigates the **replaced model** and checks the next candidate.

It covers:

- Building a timeline from logs
- Decompiling a malicious pickle
- Reading a beacon capture
- Inspecting a candidate Keras model

> The replacement for a bad model needs checking **too**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | The Incident | Logs and models | ✔ |

---

# Key Concepts Covered

- Supply chain incident timeline
- Pickle payload analysis
- Lambda layer backdoor
- Evidence split across artefacts

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Incident timeline")
    n1("Malicious pickle")
    n2("Code on load")
    n3("Lambda layer backdoor")
    n4("Code at inference")
    n5("Combined evidence")
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    n2 --> n5
    n4 --> n5
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c2
    class n4 c3
    class n5 c5
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: The Incident

**Room Objective:**  
Work out what ran, since when, and whether the candidate replacement is safe.

---

### Key Learning

- Rebuild the timeline, then inspect the models
- Logs give the dates and the destination
- The model file shows the mechanism

---

Materials are in `/opt/supply-chain/incident/`: `logs/`, the production model, a staged candidate and a clean baseline. The room suggests starting with the logs. Available tools are `pickletools`, `fickling`, `modelscan`, `sha256sum` and `inspect_h5_model.py`.

```bash
cat /opt/supply-chain/incident/logs/deployment.log
fickling <production model>
python3 /opt/supply-chain/tools/inspect_h5_model.py <candidate_model.h5>
```

The model paths above are placeholders, and the script path is the one used in the earlier rooms.

---

### Q1: Read the deployment log. The replacement model came from a different organisation than the original. What is the name of that organisation?

`trustworthy-ai-lab`

> [!NOTE]
> **Explanation:**  
> Recorded in `deployment.log`. The same fake publisher as in the attack vectors room.

---

### Q2: How many days passed between the replacement model being deployed and the SOC alert firing?

`21`

> [!NOTE]
> **Explanation:**  
> Three weeks of dwell time.

---

### Q3: Decompile the production model. What Python function does the payload use to execute the shell command?

`system`

> [!NOTE]
> **Explanation:**  
`os.system` in the decompiled code.

---

### Q4: What shell command does the payload use to capture the host's identity?

`hostname`

> [!NOTE]
> **Explanation:**  
> Its output identifies the victim to the attacker.

---

### Q5: The beacon capture log shows the HTTP method used in the outbound request. What is it?

`POST`

> [!NOTE]
> **Explanation:**  
> Data was being sent out, not only fetched.

---

### Q6: The engineering team staged candidate_model.h5 as a replacement but have not yet deployed it. Run inspect_h5_model.py against it. What is the name of the suspicious layer it contains?

`manipulate_output`

> [!NOTE]
> **Explanation:**  
> A Lambda backdoor waiting in the planned fix.

---

### Q7: The attacker split the campaign ID across two artefacts to avoid full exposure in any single capture. Examine beacon_capture.log and the candidate model to recover the complete flag.

`THM{b4ckd00r_1n_pl41n_s1ght}`

> [!NOTE]
> **Explanation:**  
> Assembled from both pieces of evidence.

---

### Insight

> [!TIP]
> Two artefacts that look separate can belong to one campaign

---

### Common Struggles

> [!WARNING]
> - Analysing the model before establishing the timeline
> - Stopping once the production payload is found
> - Reading only one half of the split indicator

---

# Tools / Technologies Introduced

- Same toolset as [Securing the AI Supply Chain](../03-Securing-the-AI-Supply-Chain)

---

# Investigation Cheat Sheet

| Question | Evidence |
|----------|----------|
| What changed and when? | Deployment log |
| What ran? | Decompiled pickle |
| What left the host? | Beacon capture |
| Is the fix clean? | Architecture inspection |

---

# Reflection

The blocked connections raised the alarm, but the compromise had started three weeks earlier.

> **Alert → Timeline → Payload → Traffic → Replacement**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Block the domain and isolate the inference host
> - Treat data reachable from the host as exposed for the whole dwell time
> - Reject the candidate and block the publisher
> - Alert on outbound traffic from inference servers
