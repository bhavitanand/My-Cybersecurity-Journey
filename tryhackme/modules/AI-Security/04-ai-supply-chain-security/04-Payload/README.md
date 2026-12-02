# TryHackMe Room: Payload

**Path:** AI Security  
**Module Type:** Challenge (Incident Investigation)  
**Difficulty:** Easy  
**Status:** Completed  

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

**Explanation:**  
Recorded in `deployment.log`. The same fake publisher as in the attack vectors room.

---

### Q2: How many days passed between the replacement model being deployed and the SOC alert firing?

`21`

**Explanation:**  
Three weeks of dwell time.

---

### Q3: Decompile the production model. What Python function does the payload use to execute the shell command?

`system`

**Explanation:**  
`os.system` in the decompiled code.

---

### Q4: What shell command does the payload use to capture the host's identity?

`hostname`

**Explanation:**  
Its output identifies the victim to the attacker.

---

### Q5: The beacon capture log shows the HTTP method used in the outbound request. What is it?

`POST`

**Explanation:**  
Data was being sent out, not only fetched.

---

### Q6: The engineering team staged candidate_model.h5 as a replacement but have not yet deployed it. Run inspect_h5_model.py against it. What is the name of the suspicious layer it contains?

`manipulate_output`

**Explanation:**  
A Lambda backdoor waiting in the planned fix.

---

### Q7: The attacker split the campaign ID across two artefacts to avoid full exposure in any single capture. Examine beacon_capture.log and the candidate model to recover the complete flag.

`THM{b4ckd00r_1n_pl41n_s1ght}`

**Explanation:**  
Assembled from both pieces of evidence.

---

### Insight

> Two artefacts that look separate can belong to one campaign

---

### Common Struggles

- Analysing the model before establishing the timeline
- Stopping once the production payload is found
- Reading only one half of the split indicator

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

- Block the domain and isolate the inference host
- Treat data reachable from the host as exposed for the whole dwell time
- Reject the candidate and block the publisher
- Alert on outbound traffic from inference servers
