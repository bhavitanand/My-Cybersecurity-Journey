# TryHackMe Room: Understanding AI Supply Chains

**Path:** AI Security  
**Module Type:** Concept + Practical (Supply Chain Foundations)  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

This room explains what an AI system depends on and **where each dependency can be attacked**.

It covers:

- Software and AI supply chains
- Models, datasets, frameworks and dependencies
- Downloading models versus calling an API
- Four attack layers and real incidents
- Judging a model repository page

> A supply chain attack exploits **trust**, it does not need to break in

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Why it matters | ✔ |
| 2 | What Is a Supply Chain? | Transitive trust | ✔ |
| 3 | The AI Supply Chain | Four components | ✔ |
| 4 | Two Ways to Consume AI | Files and APIs | ✔ |
| 5 | Four Attack Layers | Where attacks land | ✔ |
| 6 | Real-World Incidents | Five cases | ✔ |
| 7 | Practical | Model page review | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Transitive dependencies
- Serialised model files
- Model, dependency, data and infrastructure layers
- OWASP LLM03 and MITRE ATLAS AML.T0010

---

# Room Notes & Task Breakdown

---

## Task 2: What Is a Supply Chain?

**Room Objective:**  
Understand upstream trust in ordinary software.

---

### Key Learning

- A supply chain is everything used to build and ship a product
- It includes suppliers of suppliers
- One weak link affects everyone downstream

---

`pip install` trusts the packages you name and every package they pull in, the **transitive dependencies**.

| Incident | What happened |
|----------|---------------|
| SolarWinds (2020) | Code injected in the Orion build, shipped as a normal update to about 18,000 organisations |
| Log4Shell (2021) | Remote code execution in a very widely used logging library |

---

A supply chain is the network of dependencies behind a product, and the product is only as safe as its weakest part. Installing one Python package also trusts every **transitive dependency** it pulls in.

---

### Q1: In the SolarWinds attack, where in the supply chain was the malicious code injected?

`Build Process`

**Explanation:**  
The source looked fine to customers; the build added the backdoor.

---

### Q2: While installing torch Pip also pulls in filelock, which you never listed. What type of dependency is filelock?

`Transitive Dependency`

**Explanation:**  
It arrives because something else needs it.

---

### Insight

> Transitive dependencies are trust I never chose directly

---

### Common Struggles

- Counting only direct dependencies

---

## Task 3: The AI Supply Chain

**Room Objective:**  
See what a trained model adds to the chain.

---

### Key Learning

- Data, models, code and infrastructure all enter the chain
- Serialised model files can carry code
- Frameworks and datasets are dependencies too

---

A model is the product of architecture, training data, training process and **serialised weights**. Pickle-based files can run code on load. Most teams adapt someone else's model (**transfer learning**), backdoors can survive fine-tuning, and small **LoRA** adapters add a second thing to trust.

| Component | Example sources |
|-----------|-----------------|
| Models | Hugging Face, PyTorch Hub |
| Datasets | Hugging Face Datasets, Kaggle |
| Frameworks | PyTorch, TensorFlow, scikit-learn |
| Dependencies | NumPy, SciPy, tokenizers |

---

A trained model is more than code: it is an **architecture**, **training data**, a **training process** and **serialised weights** saved to a file. The room likens the weights file to a game save from a stranger: it can behave correctly while carrying something extra.

---

### Q1: What are the four key components of an AI supply chain? (listed alphabetically)

`datasets, dependencies, frameworks, models`

**Explanation:**  
Each has its own publishers and risks.

---

### Q2: What do model files contain that allows them to run code when loaded?

`Serialised Objects`

**Explanation:**  
Deserialising them can execute instructions.

---

### Insight

> A model file is a dependency like any library

---

### Common Struggles

- Leaving models out of inventories

---

## Task 4: Two Ways to Consume AI

**Room Objective:**  
Compare the risks of hosting a model and calling one.

---

### Key Learning

- Hosted API or self-run model file
- An API keeps the weights with the provider
- A downloaded file puts loading risk on me

---

| Format | Note |
|--------|------|
| `.pkl`, `.pt`, `.bin` | Pickle based, can execute code on load |
| `.safetensors` | Raw tensors only |
| `.h5` | Keras, can carry code inside layers |
| `.gguf` | Common for local LLMs, usually quantised, no pickle |

With a **downloaded** model you can scan and pin the file. With an **API** you cannot inspect weights or training data, and the provider may change the model behind the same endpoint.

---

| Format | Risk at load |
|-------|--------------|
| Pickle based formats | Can run code on loading |
| SafeTensors | Raw weights only, no code |
| Keras native | Not pickle, but architecture can hold code |
| GGUF (local LLMs) | No serialisation exploit; weight level backdoors still apply |

The other way to consume AI is a hosted API, which has a different risk profile.

---

### Q1: What is the dominant file format for running local large language models such as LLaMA, Mistral, and Qwen?

`gguf`

**Explanation:**  
Safe from pickle execution, but weight backdoors remain possible.

---

### Insight

> The choice decides which risks are mine

---

### Common Struggles

- Assuming an API removes supply chain risk

---

## Task 5: The Four Attack Layers

**Room Objective:**  
Place each attack in a layer.

---

### Key Learning

- Attacks can hit separate layers
- Data, model, dependency and infrastructure layers
- Each needs its own check

---

| Layer | Attacks |
|-------|---------|
| Model | Code in the file (serialisation), logic in layers (architecture), altered weights |
| Dependency | Dependency confusion, typosquatting, malicious packages |
| Data | Poisoned training data (as little as 0.1% for a backdoor) |
| Infrastructure | Stolen credentials, compromised repositories and CI/CD |

Removing executable code only deals with the serialisation level.

---

The four layers for downloaded models are **model**, **dependency**, **data** and **infrastructure**, each needing different defences and leaving different forensic traces.

---

### Q1: At which layer of the AI supply chain do pickle-based attacks occur?

`Model Layer`

**Explanation:**  
The payload lives in the model file.

---

### Q2: Which level of model attack is eliminated by converting to SafeTensors format?

`Serialisation-level`

**Explanation:**  
Architecture and weight attacks are untouched.

---

### Q3: Researchers find that 0.1% of a public training dataset has been replaced with crafted samples designed to introduce a backdoor. Which attack layer does this represent?

`Data Layer`

**Explanation:**  
The training data is what was changed.

---

### Insight

> A clean library does not mean a clean model

---

### Common Struggles

- Defending one layer only

---

## Task 6: Real-World Incidents

**Room Objective:**  
Tie the layers to real events.

---

### Key Learning

- Incidents show each layer being abused
- Compromised packages and poisoned models are both seen
- The impact reaches every consumer

---

| Incident | Summary |
|----------|---------|
| `torchtriton` (Dec 2022) | Public package beat PyTorch's internal one and stole keys and files over DNS |
| Hugging Face (2023-2024) | Exposed API tokens and about 100 malicious pickle models |
| Ultralytics (Dec 2024) | Build workflow compromised, cryptominer shipped to PyPI |
| `@solana/web3.js` (Dec 2024) | Stolen maintainer credentials, wallet keys exfiltrated |
| NullifAI (Feb 2025) | Malformed pickles slipped past platform scanners |

---

The incidents include the December 2022 **PyTorch nightly** dependency confusion, where a public package shadowed an internal one and stole keys and files over encrypted DNS for five days, and **Hugging Face** token exposure found in late 2023 (over 1,500 tokens, 655 able to write).

---

### Q1: The torchtriton package exploited pip's version resolution to install a public package over an internal one. Which of the four attack layers does this target?

`Dependency Layer`

**Explanation:**  
The attack came through package resolution.

---

### Q2: The @solana/web3.js attacker stole a maintainer's credentials to push malicious updates to a legitimate, high-trust repository. Which attack layer does this represent?

`Infrastructure Layer`

**Explanation:**  
The distribution channel itself was taken over.

---

### Insight

> These attacks work by exploiting trust

---

### Common Struggles

- Treating popular as safe

---

## Task 7: Practical

**Room Objective:**  
Compare a suspicious model page with a verified one.

---

### Key Learning

- Judge the model's source and format
- Check the publisher and the file format
- Prefer formats that cannot execute code

---

Check the model card, file formats, security scan, publisher, downloads, age and community warnings, then compare with `google-bert/bert-base-uncased`.

---

Signals to compare on a repository page: the model card's depth, file format, scanner results, the organisation's verification and age, download counts and community warnings. A model that performs its advertised task can still be malicious.

---

### Q1: In the static site, what is the name of the unverified organisation that uploaded the model?

`trustworthy-ai-models`

**Explanation:**  
A reassuring name with no verification behind it.

---

### Q2: How many downloads does this model have (last month)?

`127`

**Explanation:**  
Very low for something heading to production.

---

### Q3: What file format does the verified model (google-bert/bert-base-uncased) use for its weights?

`SafeTensors`

**Explanation:**  
No executable content on load.

---

### Insight

> A model can do its advertised job perfectly and still be malicious

---

### Common Struggles

- Treating download counts or a polished card as proof
- Forgetting transitive dependencies
- Thinking an API removes supply chain risk
- Assuming a passed platform scan means safe

---

# Tools / Technologies Introduced

- Hugging Face Hub
- pip and PyPI
- Pickle, SafeTensors, GGUF

---

# Supply Chain Layer Cheat Sheet

| Layer | Ask |
|-------|-----|
| Model | What format, who made it? |
| Dependency | Which packages, from which index? |
| Data | Where did it come from? |
| Infrastructure | Who can publish or build? |

---

# Reflection

The layers are useful because each one leaves different evidence.

> **Publisher → File → Dependencies → Data → Pipeline**

### From a SOC / DFIR POV

- Watch for outbound connections right after a model is loaded
- Record which models and versions each service uses
- Treat a leaked write token as a possible tampered release
- Restrict egress from build and inference hosts
