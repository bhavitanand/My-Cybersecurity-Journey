# TryHackMe Room: AI Models & Data

**Path:** AI Security  
**Module Type:** Concept + Practical (Model and Data Supply Chain)  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

This room follows a model **before** deployment: where its data came from, how it was built, and what is inherited when someone else's model is reused.

It covers:

- Training data sources and provenance
- PII and secrets ending up inside models
- Overfitting, pruning, quantisation and federated learning
- Pre-trained models and fine-tuning
- Model cards

> Fine-tuning a model does not clean **what is underneath it**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | Training Data | Sources and provenance | ✔ |
| 3 | Building the Model | Training choices | ✔ |
| 4 | The Inheritance Problem | Fine-tuning risk | ✔ |
| 5 | The Black Box Problem | Model cards | ✔ |
| 6 | Practical | Model audit | ✔ |
| 7 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- Data provenance and ML-BOM
- Memorisation of sensitive data
- Inherited bias, behaviour and backdoors
- Opacity of model weights

---

# Room Notes & Task Breakdown

---

## Task 2: Training Data

**Room Objective:**  
Ask where training data came from and who checked it.

---

### Key Learning

- Provenance records where data came from
- An ML-BOM lists sources, licences and filtering
- Sensitive information can be swept into training data

---

| Source | What it is | Trust |
|--------|-----------|-------|
| Web scraping | Crawled public content | Low: no curator, content changes |
| Licensed datasets | Bought or agreed with platforms | Medium: consent often unclear |
| Synthetic data | AI output used to train AI | Variable |
| Internal corpora | Company documents and transcripts | Higher control, direct liability |

**Common Crawl**, a free web archive, underpins essentially every major model family.

**Data provenance** answers three questions: where did the data come from, when was it collected, and has it changed since? Often nobody knows. The Data Provenance Initiative audited over 1,800 datasets and found more than 70% of licences on popular hosting platforms listed as "Unspecified".

The software world answers this with an SBOM. The AI version is the **ML-BOM**: sources, licences, PII categories and filtering decisions.

**PII and secrets:** Truffle Security found nearly 12,000 live API keys and passwords in the December 2024 Common Crawl archive. A model trained on such data can sometimes be coaxed into repeating it, and no patch removes it afterwards.

---

### Q1: What term describes the ability to answer where data came from, when it was collected, and whether it has been modified?

`Data Provenance`

**Explanation:**  
It is the audit trail for training data.

---

### Q2: What is the name of the most widely used public corpus that underpins essentially every major model family?

`Common Crawl`

**Explanation:**  
GPT-3, DeepSeek and LLaMA pipelines all draw on it.

---

### Q3: What is the AI equivalent of a Software Bill of Materials (SBOM), used to document dataset sources, licenses, and filtering decisions?

`ML-BOM`

**Explanation:**  
A Machine Learning Bill of Materials.

---

### Insight

> Unknown data means unknown behaviour

---

### Common Struggles

- Assuming public data is clean

---

## Task 3: Building the Model

**Room Objective:**  
See the security cost of ordinary training decisions.

---

### Key Learning

- Training, then often compression
- Overfitting hurts performance on new data
- Federated learning shares updates instead of raw data

---

- **Epoch:** one full pass through the dataset
- **Overfitting:** too many passes and the model memorises, which can include sensitive details
- **Validation set:** data held back from training. If training accuracy climbs while validation accuracy stalls or falls, the model is overfitting
- **Pruning:** removes low-value parameters, changing behaviour with little documentation
- **Quantisation:** lowers numeric precision (for example 32-bit to 8-bit). It can weaken safety behaviour, and backdoor checks that worked at full precision may miss things afterwards
- **Federated learning:** participants train locally and send only weight updates. Raw data stays put, but a participant can send **poisoned updates** that are hard to spot at aggregation

---

An **epoch** is one full pass over the dataset. Too many and the model **overfits**: it memorises the training data, does worse on new data and becomes more likely to reproduce sensitive details. A **validation set** is held back and tested at intervals; training accuracy rising while validation accuracy stalls or falls is the sign. The room also covers quantisation and federated learning as choices with security trade offs that are rarely documented.

---

### Q1: What term describes one complete pass of the training algorithm through the entire dataset?

`Epoch`

**Explanation:**  
Models are normally trained over many of them.

---

### Q2: What problem occurs when a model memorises training data rather than learning general patterns?

`Overfitting`

**Explanation:**  
Strong on training data, weak elsewhere.

---

### Q3: What post-training optimisation technique reduces the numerical precision of model weights to cut memory and compute requirements?

`Quantisation`

**Explanation:**  
Smaller and cheaper to run, but behaviour can shift.

---

### Q4: What training approach trains a model across decentralised devices, sending only weight updates rather than raw data to a central server?

`Federated Learning`

**Explanation:**  
It helps privacy while making training integrity harder to verify.

---

### Insight

> Making a model smaller can change how it behaves

---

### Common Struggles

- Testing only the model before quantisation

---

## Task 4: The Inheritance Problem

**Room Objective:**  
Understand what comes with a borrowed model.

---

### Key Learning

- Fine-tuned models inherit from their base
- Pre-trained weights bring their unknowns with them
- Document the base model and its source

---

A **pre-trained model** has already learned from a large general dataset. **Fine-tuning** continues training it on a smaller task-specific set. Training from scratch is too expensive for most organisations, so this is the normal route.

Fine-tuning changes tone and domain behaviour. It does not undo what was learned underneath:

- Biases and unexpected behaviours carry through
- **Safety alignment wears down.** Stanford and Princeton research broke aligned models with as few as 10 adversarial examples, for under $0.20, and benign fine-tuning also weakened safety
- **Attack surface grows.** Cisco found fine-tuned models more susceptible to prompt injection than their base models
- **Versions matter.** If a base checkpoint turns out to be backdoored, every derivative inherits it, and without the version on record exposure cannot be assessed

---

Most organisations start from a **pre-trained** model (open weights such as LLaMA, or an API such as GPT) and **fine-tune** it on their own data.

| Fine-tuning changes | Fine-tuning does not change |
|--------------------|-----------------------------|
| Task behaviour, tone, domain knowledge | What pre-training put into the base model, which the user never saw |

Biases and other hidden properties are inherited. The room adds that safety alignment can erode with as few as ten adversarial examples and that fine-tuned models are more open to prompt injection than their base.

---

### Q1: What is the process of taking a pre-trained model and continuing to train it on a smaller, task-specific dataset?

`Fine-tuning`

**Explanation:**  
It specialises an existing model rather than building a new one.

---

### Q2: What term describes a model that has already been trained on a large general-purpose dataset?

`Pre-trained Model`

**Explanation:**  
The base that others build on.

---

### Insight

> A flaw in a base model travels downstream

---

### Common Struggles

- Reviewing only my own fine-tuning

---

## Task 5: The Black Box Problem

**Room Objective:**  
Know what documentation can and cannot tell you about a model.

---

### Key Learning

- Weights do not explain behaviour, model cards document it
- Behaviour is only sampled by testing
- Documentation states intended use and known gaps

---

Source code can be read and binaries disassembled, but billions of **weights** do not explain how a model behaves. Testing and red teaming only **sample** behaviour: they say nothing about inputs nobody tried.

A **model card** (proposed by Google researchers in 2019) fills part of the gap:

| Section | Tells you |
|---------|-----------|
| Training data | Sources, filtering, known gaps |
| Intended use | What it is and is not for |
| Evaluation results | Performance across conditions |
| Known limitations | Where it fails |
| Bias assessment | Where skew may exist |
| Licence | What you may legally do |

Cards are mostly voluntary and often thin or missing. A sparse card is a warning sign in itself.

---

Weights are billions of numbers with no readable record of why the model behaves as it does. Benchmarking and red teaming **sample** behaviour; they do not audit it. A **model card** (introduced by Google researchers in 2019) should state training data and known gaps, intended and unintended uses and evaluation results. Cards are voluntary, often incomplete and sometimes missing.

---

### Q1: What documentation artifact accompanies a model to describe what it is, how it was built, and where it falls short?

`Model Card`

**Explanation:**  
It is the nearest thing to a label on the model.

---

### Q2: What are the billions of floating-point numbers that make up a trained model collectively referred to as?

`Weights`

**Explanation:**  
They hold the learned behaviour but cannot be read as logic.

---

### Insight

> Testing samples behaviour, it cannot prove it

---

### Common Struggles

- Treating a model card as verification

---

## Task 6: Practical

**Room Objective:**  
Audit a model before it gets near production.

---

### Key Learning

- Apply the checks to a model before deployment
- Check provenance, documentation and format
- Record why a model was accepted or rejected

---

A simulated model repository, similar to Hugging Face, has red flags spread across the model card, metadata, file list and training details. Each submitted finding came back with its severity and meaning.

---

### Q1: Complete the exercise to get the flag!

`THM{A_m0del_Stud3nt}`

**Explanation:**  
Awarded for completing the model audit.

---

### Insight

> Trusting a model means trusting a process you usually did not see

---

### Common Struggles

- Thinking fine-tuning replaces the base model's knowledge
- Assuming a compressed model behaves like the original
- Treating a model card as proof rather than a claim
- Believing federated learning solves integrity as well as privacy

---

# Tools / Technologies Introduced

- Common Crawl
- ML-BOM
- Model cards
- Hugging Face style model repositories

---

# Third-Party Model Audit Cheat Sheet

| Check | Question |
|-------|----------|
| Publisher | Who uploaded it, and are they verified? |
| Provenance | What data, from where, when? |
| Base model | Which checkpoint was it built on? |
| Compression | Was it pruned or quantised, and re-tested? |
| Model card | Are limitations and licence stated? |
| Files | Is anything there that should not be? |

---

# Reflection

This room made model choice look like a supply chain decision rather than a download.

> **Source → Training → Compression → Documentation → Deployment**

### From a SOC / DFIR POV

- Keep an inventory of models with their versions and base checkpoints
- Assume secrets found in training data are compromised and rotate them
- Re-test security behaviour after fine-tuning or quantising
- Without provenance, investigating odd model behaviour has no starting point
