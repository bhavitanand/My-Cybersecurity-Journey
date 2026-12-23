<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-01-ai-fundamentals-01-the-building-blocks-of-ai.svg" alt="The Building Blocks of AI banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: The Building Blocks of AI

**Path:** AI Security  
**Module Type:** Concept + Practical (AI / ML Foundations)  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/aimlsecuritythreats"><img src="https://cdn-images.tryhackme.com/room-icons/6228f0d4ca8e57005149c3e3-1784893485639" width="110" alt="The Building Blocks of AI room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/aimlsecuritythreats"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

This room explains the technology that the rest of the path attacks and defends: **Machine Learning, neural networks and Large Language Models**.

It covers:

- How AI, ML, Deep Learning and LLMs relate to each other
- The ML lifecycle and overfitting
- The four categories of ML algorithm
- How a neural network passes data through its layers
- How an LLM is trained and refined

> Know what the system learned from before asking how it can be **broken**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Room goals | ✔ |
| 2 | AI Agent Platform | The chat agent used in the exercises | ✔ |
| 3 | What is AI and ML | Definitions, lifecycle | ✔ |
| 4 | ML Algorithms | Four learning types | ✔ |
| 5 | Neural Networks and Deep Learning | Layers and weights | ✔ |
| 6 | Large Language Models | Transformers, RLHF | ✔ |
| 7 | Practical | Operating a network | ✔ |
| 8 | Conclusion | Recap | ✔ |

---

# Key Concepts Covered

- AI ⊃ Machine Learning ⊃ Deep Learning ⊃ LLMs
- Supervised, unsupervised, semi-supervised and reinforcement learning
- Input, hidden and output layers
- Parameters, backpropagation and attention

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart LR
    n0("Artificial intelligence")
    n1("Machine learning")
    n2("Deep learning")
    n3("Large language models")
    n0 --> n1
    n1 --> n2
    n2 --> n3
    classDef c0 fill:#8250df,stroke:#4c2889,stroke-width:2px,color:#ffffff
    classDef c1 fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#ffffff
    classDef c2 fill:#0e8a8a,stroke:#075e5e,stroke-width:2px,color:#ffffff
    classDef c3 fill:#2ea44f,stroke:#165c2b,stroke-width:2px,color:#ffffff
    classDef c4 fill:#bf8700,stroke:#7d5800,stroke-width:2px,color:#ffffff
    classDef c5 fill:#d1242f,stroke:#82071e,stroke-width:2px,color:#ffffff
    class n0 c0
    class n1 c2
    class n2 c3
    class n3 c5
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((The Building Blocks of AI))
    Introduction
      Room goals
    AI Agent Platform
      The chat agent used in the exercises
    What is AI and ML
      Definitions, lifecycle
    ML Algorithms
      Four learning types
    Neural Networks and Deep Learning
      Layers and weights
    Large Language Models
      Transformers, RLHF
    Practical
      Operating a network
    Conclusion
      Recap
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: Introducing TryHackMe's AI Agent Platform

**Room Objective:**  
Get used to the chat agent that replaces a terminal or VM in several tasks.

---

### Key Learning

- The path uses an AI agent inside the platform for exercises
- Exercises run against an agent in the room
- Answers from it should be checked against the room theory

---

Each agent is configured with its own role and behaviour, and sometimes with information it protects or a goal it pursues. Depending on the task, the work is either **with** the agent or **against** it. How a message is phrased changes how the agent responds, which is already a first lesson about this technology. This task has a sandbox agent with no objective, and no scored question.

---

### Insight

> [!TIP]
> The tool I practise with is also the kind of system I am learning to secure

---

### Common Struggles

> [!WARNING]
> - Treating an agent's answer as checked fact

---

## Task 3: What is AI and Machine Learning?

**Room Objective:**  
Separate the broad field (AI) from the method driving it (ML).

---

### Key Learning

- AI is the broad field, ML learns from data
- **Overfitting** means memorising instead of generalising

---

**Artificial Intelligence** is a machine carrying out work that would normally need human reasoning, comprehension, problem solving or creativity. Research started in the 1950s and stayed largely academic until Machine Learning matured.

**Machine Learning** is the subfield where a system learns patterns from data instead of being given explicit instructions. It follows a loop:

```text
Define problem → Collect and clean data → Train → Evaluate and tune
      → Deploy → Monitor → Retrain
```

The loop does not end at deployment, because the world the model describes keeps changing.

**Overfitting** is when a model learns its training examples so closely that it memorises them and fails on new data. It matters for security later, because memorised data can sometimes be pulled back out.

---

**AI** is a system doing tasks that would otherwise need human reasoning; research began in the 1950s. **Machine learning** is the subfield that learns from data without explicit instructions. Its lifecycle is: define the problem, collect and clean data, train, evaluate and tune, deploy, then monitor and retrain. **Overfitting** means memorising the training data and failing on new data.

---

### Q1: What is the term for when a model becomes too familiar with its training data and fails to generalise to new data?

`Overfitting`

> [!NOTE]
> **Explanation:**  
> The model has learned the examples rather than the underlying pattern.

---

### Q2: What is the subfield of AI that enables systems to learn from data without being explicitly programmed?

`Machine Learning`

> [!NOTE]
> **Explanation:**  
> Behaviour comes from patterns in data, not from hand-written rules.

---

### Insight

> [!TIP]
> A model reflects the data it was given

---

### Common Struggles

> [!WARNING]
> - Using AI and ML as the same word

---

## Task 4: Machine Learning Algorithms

**Room Objective:**  
Match a problem to the type of learning that solves it.

---

### Key Learning

- Supervised, unsupervised, semi-supervised and reinforcement learning
- Reinforcement learning is driven by rewards
- Semi-supervised mixes a little labelled data with much unlabelled data

---

Every algorithm repeats three steps: a **decision process** makes a prediction, an **error function** measures how wrong it was, and an **optimisation process** adjusts the model.

| Type | Data | Example use |
|------|------|-------------|
| Supervised | Labelled | Spam classification, house prices |
| Unsupervised | Unlabelled | Clustering, network anomaly detection |
| Semi-supervised | A little labelled, a lot unlabelled | Where labelling is expensive |
| Reinforcement | Rewards and penalties from an environment | Game playing, autonomous systems |

The exercise was four mission scenarios in a chat agent, each needing the correct type and a one-line reason.

---

Every algorithm loops through a decision process, an error function and an optimisation step.

| Type | Learns from | Example |
|------|------------|---------|
| Supervised | Labelled data | Spam classification, house prices |
| Unsupervised | Unlabelled data | Customer groups, traffic anomalies |
| Semi supervised | A little labelled, a lot unlabelled | When labelling is costly |
| Reinforcement | Rewards and penalties from actions | Game playing |

---

### Q1: Which category of ML algorithm learns by receiving rewards or penalties based on actions taken in an environment?

`Reinforcement learning`

> [!NOTE]
> **Explanation:**  
> There is no fixed dataset. The agent improves from the outcomes of its own actions.

---

### Q2: Which category of ML algorithm uses a small amount of labelled data to guide learning across a larger unlabelled dataset?

`Semi-supervised learning`

> [!NOTE]
> **Explanation:**  
> It sits between supervised and unsupervised learning.

---

### Q3: What's the flag?

`THM{4lg0r1thm_4g3nt}`

> [!NOTE]
> **Explanation:**  
> Returned by the agent after all four scenarios were classified correctly.

---

### Insight

> [!TIP]
> The type of learning decides where the data can be attacked

---

### Common Struggles

> [!WARNING]
> - Mixing up supervised and unsupervised

---

## Task 5: Neural Networks and Deep Learning

**Room Objective:**  
Follow data through the layers of a network.

---

### Key Learning

- Layers of connected nodes with adjustable weights
- Deep learning means many layers

---

A neural network copies the idea of neurons joined by **synapses**. It is built from layers of nodes:

- **Input layer** receives the raw data (a 4x4 pixel image needs 16 input nodes)
- **Hidden layers** extract increasingly complex features
- **Output layer** gives the prediction

Each connection has a **weight** that sets how strongly it influences the next layer. In digit recognition, early layers pick up edges and curves, deeper layers combine them into shapes, and the output node with the highest score wins.

The room calls a network with more than three layers **Deep Learning**. Its main distinction from classic supervised ML is that it can take raw, unstructured input and work out useful features itself, so it scales to much larger datasets.

The exercise walks an input of your choice through NEURON-1: raw features, then the patterns they form, then the classification.

---

A network has an **input** layer, **hidden** layers and an **output** layer, with a weight on each connection. A 4x4 image needs 16 input nodes. Early layers find edges and curves and deeper ones combine them. More than three layers is **deep learning**, which the room presents as not needing labelled data because it works out features itself (deep networks can also be trained with labels).

---

### Q1: What is the first layer in a neural network that receives raw input data?

`Input layer`

> [!NOTE]
> **Explanation:**  
> Data enters here before any processing.

---

### Q2: What term describes the weighted connections between nodes in a neural network?

`Synapses`

> [!NOTE]
> **Explanation:**  
> The room borrows the biological name. Their weights are what training adjusts.

---

### Q3: What's the flag?

`THM{n3ur0n_1_0nl1n3}`

> [!NOTE]
> **Explanation:**  
> Given once the three layer stages were described correctly.

---

### Insight

> [!TIP]
> The knowledge sits in weights, which cannot simply be read

---

### Common Struggles

> [!WARNING]
> - Taking the brain comparison too literally

---

## Task 6: Large Language Models

**Room Objective:**  
Understand how a model that predicts the next word becomes an assistant.

---

### Key Learning

- LLMs predict the next token
- Transformers use attention, RLHF refines behaviour

---

An LLM generates text by repeatedly **predicting the next word**.

1. **Pre-training:** the model sees huge amounts of text with the final word removed, guesses it, and compares the guess with the real word. **Backpropagation** then adjusts billions of **parameters** so the right word becomes more likely.
2. **Transformers:** introduced in Google's 2017 paper *Attention Is All You Need*, they process text in parallel instead of one word at a time.
3. **Attention:** each word is weighted by its relevance to the others. In "The bank approved the loan because it was financially stable", attention links *it* to *the bank*.
4. **RLHF:** human reviewers rate and flag outputs, and the model is adjusted. This turns a raw model into a usable assistant.

GPUs made the parallel processing practical at this scale.

---

An LLM predicts the next word repeatedly. In **pre-training** it guesses a hidden word, compares and adjusts billions of parameters by **backpropagation**. This is possible because of GPUs and the **transformer** (the 2017 paper "Attention Is All You Need"). Human feedback (RLHF) then shapes it into a useful assistant.

---

### Q1: What type of neural network, introduced by Google in 2017, powers modern LLMs?

`Transformer neural networks`

> [!NOTE]
> **Explanation:**  
> Parallel processing is what made training on web-scale text possible.

---

### Q2: What is the name of the process where humans review and flag model outputs to refine its behaviour after pre-training?

`RLHF`

> [!NOTE]
> **Explanation:**  
> Reinforcement Learning from Human Feedback.

---

### Q3: What mechanism do transformer networks use to assign different levels of importance to different words in a sequence?

`Attention`

> [!NOTE]
> **Explanation:**  
> It lets the model resolve meaning from the context of the whole sentence.

---

### Q4: What algorithm is used to adjust a model's parameters based on the difference between its prediction and the correct answer?

*No saved answer on my account for this question.* The task text names **backpropagation** as the algorithm that does this.

---

### Insight

> [!TIP]
> Fluent output is prediction, not verification

---

### Common Struggles

> [!WARNING]
> - Assuming the model looks facts up

---

## Task 7: Practical

**Room Objective:**  
Operate the whole network, from input to classification.

---

### Key Learning

- Put the pieces together by running a network
- Data passes from input through hidden layers to output
- Training adjusts weights to reduce error

---

A static site presents NEURON-1: feed the input, work through the hidden layer and read the output correctly, using only the material above.

---

### Q1: What's the flag?

`THM{y0u_tr41n3d_th3_n3tw0rk}`

> [!NOTE]
> **Explanation:**  
> Awarded for completing the classification on the practical site.

---

### Insight

> [!TIP]
> A model is the product of its data, its training loop and the humans who rated it, and each of those is something an attacker can aim at

---

### Common Struggles

> [!WARNING]
> - Using AI, ML and LLM as if they mean the same thing
> - Mixing up unsupervised and semi-supervised learning
> - Assuming more training always gives a better model
> - Thinking an LLM looks up answers, when it predicts them

---

# Tools / Technologies Introduced

- TryHackMe AI Agent platform
- Neural networks and transformers
- LLMs such as ChatGPT, LLaMA and DeepSeek

---

# AI Foundations Cheat Sheet

| Term | Meaning |
|------|---------|
| ML | Learning from data without explicit programming |
| Overfitting | Memorising instead of generalising |
| Parameters / weights | Numbers adjusted during training |
| Backpropagation | Adjusts parameters from the error |
| Attention | Weighs words against their context |
| RLHF | Human feedback after pre-training |

---

# Reflection

The useful shift for me is that nobody writes the rules inside a model. They are learned, which means they cannot be reviewed line by line like code.

> **Data → Training → Parameters → Behaviour**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Anomaly detection tools rest on unsupervised learning, so their idea of "normal" depends on what they were shown
> - A model needs monitoring after deployment, like any other production service
> - Overfitting is worth remembering when sensitive data goes into training
