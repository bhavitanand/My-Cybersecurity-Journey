# TryHackMe Room: Securing the AI Supply Chain

**Path:** AI Security  
**Module Type:** Concept + Practical (Supply Chain Defence)  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

Following the TryTrainMe breach, this room builds **SupplySecLab**, a set of checks a model must pass before production.

It covers:

- SafeTensors and `weights_only=True`
- Checksums, model cards and an acquisition process
- Load telemetry, Fickling and ModelScan
- Architecture inspection
- Dependency auditing, SBOMs and API providers

> Passing one check does not mean passing **all of them**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Gaps to close | ✔ |
| 2 | Safe Serialisation | File formats | ✔ |
| 3 | Verification and Provenance | Integrity | ✔ |
| 4 | Behavioural Analysis | Load telemetry | ✔ |
| 5 | Scanning Models | Static tools | ✔ |
| 6 | Architecture Threats | Telemetry | ✔ |
| 7 | Architecture Inspection | Finding the layer | ✔ |
| 8 | Dependencies and SBOMs | Packages | ✔ |
| 9 | API Provider Assessment | Hosted models | ✔ |
| 10 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Quarantine before use
- Static and behavioural checks
- Lockfiles and private indexes
- Behavioural baselines for APIs

---

# Room Notes & Task Breakdown

---

## Task 2: Safe Serialisation Formats

**Room Objective:**  
Remove code execution at load time.

---

### Key Learning

- Prefer SafeTensors; restrict loading with `weights_only=True`
- SafeTensors stores weights without executable content
- Loading options limit what pickle may do

---

**SafeTensors** holds a JSON header and raw tensor data and cannot encode instructions. For pickle-based files, `weights_only=True` limits loading to tensor reconstruction (the default from PyTorch 2.6).

```python
weights = torch.load("model.pkl", weights_only=True)
save_file(weights, "model.safetensors")
```

Converting means loading the original first, so verify it before that. A file extension can also lie, and architecture logic is not addressed.

---

| | Pickle | SafeTensors |
|-|-------|-------------|
| Contents | Any Python object | Tensor data only |
| Code on load | Possible | Not possible by design |
| Structure | Instruction stream | JSON header and raw data, validated first |

---

### Q1: What serialisation format was created by Hugging Face to replace pickle for ML models?

`SafeTensors`

**Explanation:**  
It stores data only.

---

### Q2: What PyTorch parameter prevents code execution when loading pickle-based models?

`weights_only=True`

**Explanation:**  
Imports and calls are refused.

---

### Insight

> A safer format removes a whole class of attack

---

### Common Struggles

- Converting formats and skipping verification

---

## Task 3: Model Verification and Provenance

**Room Objective:**  
Prove the file is the one that was published.

---

### Key Learning

- Quarantine, verify, check integrity, scan, approve
- Hashes show the file is the one reviewed
- Provenance shows who produced it

---

```bash
cat /opt/supply-chain/models/checksums.json
sha256sum /opt/supply-chain/models/product_recommender.safetensors \
  /opt/supply-chain/models/model_review_v2.pkl \
  /opt/supply-chain/models/product_recommender.pkl
```

A checksum shows the file has not changed; a signature also shows who published it. Check the model card for author, licence, intended use, training data, metrics and limitations. Adapters and converted files count as new artefacts.

```text
Quarantine → Verify source → Check integrity → Scan → Approve or reject
```

---

A safe format does not show whether the file is the one the author published. A **SHA-256 checksum** changes if one byte changes, but it only proves a match with the published value, so provenance matters too.

---

### Q1: What is the first step in the Model Acquisition Framework when a new model is received?

`Quarantine`

**Explanation:**  
Nothing untested touches production.

---

### Q2: Examine the checksums on the VM. Which model file does not match its expected hash?

`model_review_v2.pkl`

**Explanation:**  
Its computed hash differs from the recorded value.

---

### Insight

> Nothing reaches production without a recorded decision

---

### Common Struggles

- Downloading straight into production

---

## Task 4: Behavioural Analysis

**Room Objective:**  
Watch what happens when a model loads.

---

### Key Learning

- Watch what a model does while loading and running
- Unexpected file or network access is a red flag
- Run in an isolated sandbox

---

A clean load reads the file and returns a model object. The bad one imports `os`, makes system calls to send `/etc/passwd` out and returns an integer. The assistant still answers normally, so only telemetry shows it. Python's `sys.addaudithook()` and an instrumented unpickler can record this inside a sandbox.

---

A clean load only reads a file and returns a model. Imports of system modules, command execution, connection attempts or a return value that is not a model are the warning signs, and the harm happens at load even if a connection fails.

---

### Q1: What object type does the compromised model's telemetry show on load completion, instead of a model?

`int`

**Explanation:**  
The result of the command, not a model.

---

### Insight

> Behaviour catches what a scan misses

---

### Common Struggles

- Testing outside a sandbox

---

## Task 5: Scanning Models Before Use

**Room Objective:**  
Detect the payload without running it.

---

### Key Learning

- Scanners flag dangerous operations
- Tools such as Fickling report severity
- Review findings rather than relying on the label

---

```bash
fickling /opt/supply-chain/models/model_review_v2.pkl
fickling --check-safety -p /opt/supply-chain/models/model_review_v2.pkl
modelscan -p /opt/supply-chain/models/model_review_v2.pkl
```

**Fickling** (Trail of Bits) decompiles pickle to readable Python. **ModelScan** (Protect AI) covers more formats and grades findings.

| Severity | Action |
|----------|--------|
| CRITICAL | Quarantine |
| HIGH | Thorough review |
| MEDIUM | Review |
| LOW | Note |

Obfuscated payloads can still slip through.

---

**Fickling** (Trail of Bits) decompiles pickle to readable Python without running it and can give a safety verdict; **ModelScan** also scans models. Scan between download and load.

---

### Q1: Which Trail of Bits tool performs static analysis of pickle files?

`Fickling`

**Explanation:**  
It does not execute the file.

---

### Q2: What severity level does ModelScan assign to an `os.system` call in a model file?

`CRITICAL`

**Explanation:**  
A confirmed dangerous operation.

---

### Insight

> A clean scan lowers risk but does not prove safety

---

### Common Struggles

- Treating scan results as final

---

## Task 6: Architecture-Level Threats

**Room Objective:**  
Find logic that runs at prediction time.

---

### Key Learning

- A backdoor can live in the architecture itself
- Custom layers can contain logic
- Compare against the expected design

---

A Keras **Lambda** layer runs arbitrary Python on each inference, so the model loads cleanly and passes its checksum. The clean image classifier has four layers; the candidate's telemetry shows an extra Lambda.

---

A Keras **Lambda layer** runs a Python function at **inference** time. The model loads cleanly and passes its checksum, and the logic survives conversion between formats because it belongs to the architecture.

---

### Q1: Open the Telemetry terminal. How many layers does the compromised model's architecture contain?

`5`

**Explanation:**  
One more than the baseline.

---

### Insight

> A safe file format does not make a safe model

---

### Common Struggles

- Checking only serialisation

---

## Task 7: Architecture Inspection

**Room Objective:**  
Identify the suspicious layer on the VM.

---

### Key Learning

- Inspect layers for custom code
- List layers and their types
- Investigate anything that runs custom code

---

```bash
modelscan -p /opt/supply-chain/models/image_classifier_v2.h5
python3 /opt/supply-chain/tools/inspect_h5_model.py /opt/supply-chain/models/image_classifier.h5
python3 /opt/supply-chain/tools/inspect_h5_model.py /opt/supply-chain/models/image_classifier_v2.h5
```

ModelScan rates the Lambda as MEDIUM because such layers can be legitimate. The inspection script reads the `.h5` structure without loading it.

---

A Lambda finding is rated lower than overt code in a pickle because it has legitimate uses, so it is a prompt to read the layer. Inspect the structure without loading the model and compare with a known good one.

---

### Q1: Run inspect_h5_model.py on image_classifier_v2.h5. What is the name of the suspicious Lambda layer?

`manipulate_output`

**Explanation:**  
Marked with a warning in the script output.

---

### Insight

> An unexplained layer needs an explanation

---

### Common Struggles

- Not knowing the expected architecture

---

## Task 8: Dependency Auditing and SBOMs

**Room Objective:**  
Control and record what ships with the model.

---

### Key Learning

- Pin versions, audit dependencies, keep an SBOM
- Pinning stops silent upgrades
- `pip-audit` finds known vulnerable versions

---

- Pin exact versions (`numpy==1.24.3`)
- Use lockfiles with hashes (`pip-compile --generate-hashes`, `poetry lock`)
- Resolve internal names from a private index
- Audit and generate an SBOM:

```bash
pip-audit -r /opt/supply-chain/project/requirements.txt
syft /opt/supply-chain/project/ --exclude './venv/**' -o cyclonedx-json > /tmp/sbom.json
```

SPDX leans to licence compliance and CycloneDX to security. Models and datasets need their own records on top.

---

Pin exact versions, and go further with a **lockfile** that records hashes, so a replaced package with the same version number fails to install. An **SBOM** lists what ships with the model.

---

### Q1: What is the recommended practice for specifying package versions in requirements.txt?

`Version Pinning`

**Explanation:**  
A new upload cannot slip in unnoticed.

---

### Q2: What tool scans Python dependencies against known vulnerability databases?

`pip-audit`

**Explanation:**  
It lists advisories and fixed versions.

---

### Q3: Which SBOM format is maintained by OWASP and focuses on security?

`CycloneDX`

**Explanation:**  
SPDX is the Linux Foundation's.

---

### Insight

> An SBOM answers "are we affected?" quickly

---

### Common Struggles

- Generating one once and never updating it

---

## Task 9: API Provider Assessment

**Room Objective:**  
Apply the same gates when there is no file.

---

### Key Learning

- Assess hosted providers and baseline their behaviour
- Ask about data handling, changes and incidents
- Compare outputs with a saved baseline

---

1. Due diligence: data handling, versioning, certifications, incident response
2. Behaviour monitoring with fixed test prompts
3. System prompt governance
4. Sandboxed evaluation: load, fixed prompts, adversarial probes, comparison

The hands-on compared an internal prompt (Config A) with a public template (Config B) on the same model. Config B gave the wrong return policy, the wrong company name and no refusal for an access question.

---

For a provider, check data retention and training opt out, versioned endpoints and change notices, and certifications such as SOC 2 or ISO 27001. A policy allowing training on your data with no opt out is a red flag.

---

### Q1: What should you establish to detect when an API provider silently updates their model?

`Behavioural Baseline`

**Explanation:**  
The nearest thing to a checksum for a hosted model.

---

### Q2: What type of artefact should be version-controlled and reviewed like code, to prevent untrusted content from altering LLM behaviour?

`System Prompts`

**Explanation:**  
They steer behaviour directly.

---

### Q3: What company name does Config B identify as the service provider?

`TryTrainML`

**Explanation:**  
Not TryTrainMe, which shows the prompt came from elsewhere.

---

### Insight

> Each tool answers a different question, so none replaces another

---

### Common Struggles

- Trusting a checksum published by the attacker
- Converting a pickle before checking it
- Reading a MEDIUM Lambda finding as safe to ignore
- Having an SBOM and never consulting it

---

# Tools / Technologies Introduced

- SafeTensors
- Fickling, ModelScan
- pip-audit, pip-tools, Poetry
- Syft, CycloneDX, SPDX

---

# Model Intake Cheat Sheet

```bash
sha256sum model.pkl
fickling --check-safety -p model.pkl
modelscan -p model.h5
pip-audit -r requirements.txt
syft . -o cyclonedx-json > sbom.json
```

---

# Reflection

This is a pipeline gate more than a set of tools: nothing is promoted until each check has been answered.

> **Quarantine → Verify → Scan → Inspect → Approve**

### From a SOC / DFIR POV

- Keep hashes of approved models for comparison during incidents
- Keep scan results and approvals as evidence
- Load unknown models only in an isolated sandbox without egress
- Use the SBOM to scope exposure quickly
