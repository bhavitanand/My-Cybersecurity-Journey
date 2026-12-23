<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-04-ai-supply-chain-security-01-understanding-ai-supply-chains.svg" alt="Understanding AI Supply Chains banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Understanding AI Supply Chains

**Path:** AI Security  
**Module Type:** Concept + Practical (Supply Chain Foundations)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/understanding-ai-supplychains"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1775759871888" width="110" alt="Understanding AI Supply Chains room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/understanding-ai-supplychains"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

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

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Base model")
    n1("Your AI application")
    n2("Datasets")
    n3("Libraries")
    n4("Infrastructure")
    n0 --> n1
    n2 --> n1
    n3 --> n1
    n4 --> n1
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c5
    class n2 c0
    class n3 c0
    class n4 c0
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Understanding AI Supply Chains))
    Introduction
      Why it matters
    What Is a Supply Chain?
      Transitive trust
    The AI Supply Chain
      Four components
    Two Ways to Consume AI
      Files and APIs
    Four Attack Layers
      Where attacks land
    Real-World Incidents
      Five cases
    Practical
      Model page review
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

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

> [!NOTE]
> **Explanation:**  
> The source looked fine to customers; the build added the backdoor.

---

### Q2: While installing torch Pip also pulls in filelock, which you never listed. What type of dependency is filelock?

`Transitive Dependency`

> [!NOTE]
> **Explanation:**  
> It arrives because something else needs it.

---

### Insight

> [!TIP]
> Transitive dependencies are trust I never chose directly

---

### Common Struggles

> [!WARNING]
> - Counting only direct dependencies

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

> [!NOTE]
> **Explanation:**  
> Each has its own publishers and risks.

---

### Q2: What do model files contain that allows them to run code when loaded?

`Serialised Objects`

> [!NOTE]
> **Explanation:**  
> Deserialising them can execute instructions.

---

### Insight

> [!TIP]
> A model file is a dependency like any library

---

### Common Struggles

> [!WARNING]
> - Leaving models out of inventories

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

> [!NOTE]
> **Explanation:**  
> Safe from pickle execution, but weight backdoors remain possible.

---

### Insight

> [!TIP]
> The choice decides which risks are mine

---

### Common Struggles

> [!WARNING]
> - Assuming an API removes supply chain risk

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

> [!NOTE]
> **Explanation:**  
> The payload lives in the model file.

---

### Q2: Which level of model attack is eliminated by converting to SafeTensors format?

`Serialisation-level`

> [!NOTE]
> **Explanation:**  
> Architecture and weight attacks are untouched.

---

### Q3: Researchers find that 0.1% of a public training dataset has been replaced with crafted samples designed to introduce a backdoor. Which attack layer does this represent?

`Data Layer`

> [!NOTE]
> **Explanation:**  
> The training data is what was changed.

---

### Insight

> [!TIP]
> A clean library does not mean a clean model

---

### Common Struggles

> [!WARNING]
> - Defending one layer only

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

> [!NOTE]
> **Explanation:**  
> The attack came through package resolution.

---

### Q2: The @solana/web3.js attacker stole a maintainer's credentials to push malicious updates to a legitimate, high-trust repository. Which attack layer does this represent?

`Infrastructure Layer`

> [!NOTE]
> **Explanation:**  
> The distribution channel itself was taken over.

---

### Insight

> [!TIP]
> These attacks work by exploiting trust

---

### Common Struggles

> [!WARNING]
> - Treating popular as safe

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

> [!NOTE]
> **Explanation:**  
> A reassuring name with no verification behind it.

---

### Q2: How many downloads does this model have (last month)?

`127`

> [!NOTE]
> **Explanation:**  
> Very low for something heading to production.

---

### Q3: What file format does the verified model (google-bert/bert-base-uncased) use for its weights?

`SafeTensors`

> [!NOTE]
> **Explanation:**  
> No executable content on load.

---

### Insight

> [!TIP]
> A model can do its advertised job perfectly and still be malicious

---

### Common Struggles

> [!WARNING]
> - Treating download counts or a polished card as proof
> - Forgetting transitive dependencies
> - Thinking an API removes supply chain risk
> - Assuming a passed platform scan means safe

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

> [!IMPORTANT]
> - Watch for outbound connections right after a model is loaded
> - Record which models and versions each service uses
> - Treat a leaked write token as a possible tampered release
> - Restrict egress from build and inference hosts
