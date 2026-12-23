<!-- viz:banner -->
<p align="center">
  <img src="../../../../../assets/banners/tryhackme-modules-ai-security-02-secure-ai-systems-04-ai-system-reconnaissance.svg" alt="AI System Reconnaissance banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: AI System Reconnaissance

**Path:** AI Security  
**Module Type:** Concept + Practical (Discovery and Enumeration)  
**Difficulty:** Medium  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/aisystemreconnaissance"><img src="https://cdn-images.tryhackme.com/room-icons/69650d18bb3fe8c456972924-1775820771840" width="110" alt="AI System Reconnaissance room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/aisystemreconnaissance"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Medium-d97706?style=for-the-badge" alt="Difficulty: Medium">
</p>
<!-- /viz:icons -->

---

# Summary

This room finds, fingerprints and enumerates **AI services on a network** in the Cyphira audit scenario.

It covers:

- AI components and their default ports
- Fingerprinting by headers, responses, errors and gRPC
- Enumerating MLflow, inference servers, vector databases and notebooks
- Attack surface mapping and ATLAS
- What this reconnaissance looks like in logs

> One open notebook can hold the **key to everything else**

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Scenario | ✔ |
| 2 | AI Infrastructure Stack | Components and ports | ✔ |
| 3 | Fingerprinting | Identifying services | ✔ |
| 4 | Enumeration | Extracting information | ✔ |
| 5 | Mapping the Attack Surface | Connections and ATLAS | ✔ |
| 6 | Methodology and Detection | Five phases | ✔ |
| 7 | Conclusion | Framework mapping | ✔ |

---

# Key Concepts Covered

- Model servers, tracking servers, registries and vector databases
- Credential chaining between AI components
- Supply chain reconnaissance
- SIEM signatures of enumeration

---

<!-- viz:diagram -->
# At a Glance

```mermaid
flowchart TD
    n0("Find model server")
    n1("Enumerate endpoints")
    n2("Harvest credentials")
    n3("Pivot to registry and tracking")
    n4("Map supply chain")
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
  root((AI System Reconnaissance))
    Introduction
      Scenario
    AI Infrastructure Stack
      Components and ports
    Fingerprinting
      Identifying services
    Enumeration
      Extracting information
    Mapping the Attack Surface
      Connections and ATLAS
    Methodology and Detection
      Five phases
    Conclusion
      Framework mapping
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 2: The AI Infrastructure Stack

**Room Objective:**  
Build a target list of AI components.

---

### Key Learning

- AI stacks add serving, tracking and vector services
- Model servers, registries and vector databases appear on odd ports
- Notebooks and object storage hold the sensitive material

---

| Component | Default ports | Useful endpoint |
|-----------|--------------|-----------------|
| NVIDIA Triton | 8000, 8001 (gRPC), 8002 (metrics) | `/v2/models` |
| TensorFlow Serving | 8500, 8501 | `/v1/models/<name>` |
| TorchServe | 8080, 8081, 8082 | `/ping`, `/models` |
| Ollama / vLLM | 11434 / 8000 | `/api/tags`, `/v1/models` |
| MLflow | 5000 | `/api/2.0/mlflow/...` |
| Ray dashboard | 8265 | `/api/jobs/` |
| Qdrant | 6333, 6334 | `/collections` |
| Weaviate / Milvus | 8080 / 19530 | `/v1/schema` |
| Jupyter | 8888 | `/api/contents` |
| MinIO | 9000, 9001 | Bucket listing |

```bash
nmap -p 5000,6333,6334,8000,8001,8002,8888,9000,9001 -sV 10.10.45.0/24
nmap -p 22,80,443,5432 -sV 10.10.45.0/24
```

---

AI deployments are many services on unfamiliar ports: model servers, orchestration and tracking, vector databases, notebooks and storage. Several expose both gRPC (fast transfer of large tensors) and HTTP (easy for clients).

---

### Q1: What is the IP address of the host running an HTTP service on port 8888 in your scan results?

`10.10.45.20`

> [!NOTE]
> **Explanation:**  
> From the scan. Port 8888 is the usual Jupyter port.

---

### Q2: Which port does MLflow Tracking Server run on by default?

`5000`

> [!NOTE]
> **Explanation:**  
> An open port 5000 is worth checking for MLflow.

---

### Insight

> [!TIP]
> Many of these ship without authentication

---

### Common Struggles

> [!WARNING]
> - Scanning only web ports

---

## Task 3: Fingerprinting AI Services

**Room Objective:**  
Identify the framework behind each port.

---

### Key Learning

- Ports, headers and reflection identify services
- Headers and error messages name products
- gRPC reflection lists services

---

| Clue | Points to |
|------|-----------|
| `Server: TorchServe/...` | TorchServe |
| `NV-Status` header | Triton |
| `server: uvicorn` with `/predict` | Python ML API |
| `"object": "model"` | OpenAI-compatible server |
| `tensorinfo_map` in an error | TensorFlow Serving |
| `mlflow.server` in a stack trace | MLflow |

Malformed requests are useful because these services often return very detailed errors.

```bash
curl -v http://10.10.45.12:5000/
curl http://10.10.45.15:8000/v2/models
curl -X POST http://10.10.45.15:8000/v2/models/fraud_detector/infer -d '{"bad": "data"}'
grpcurl -plaintext 10.10.45.15:8001 list
curl http://10.10.45.18:6333/collections
curl http://10.10.45.20:8888/api/kernels
```

---

Default service detection often mislabels these, so read **headers**, JSON structure, error messages and endpoint names. The room notes TorchServe and Triton identify themselves in headers unless a reverse proxy hides them, and OpenAI compatible servers answer with a recognisable model listing.

---

### Q1: Which unique HTTP response header does the service on 10.10.45.15:8000 return to identify as an NVIDIA product?

`NV-Status`

> [!NOTE]
> **Explanation:**  
> It identifies Triton.

---

### Q2: When you run grpcurl against 10.10.45.15:8001, what is the name of the inference service listed in the reflection output?

`inference.GRPCInferenceService`

> [!NOTE]
> **Explanation:**  
> Reflection lets any client list the services.

---

### Insight

> [!TIP]
> A default port is a strong hint, a header confirms it

---

### Common Struggles

> [!WARNING]
> - Concluding from the port alone

---

## Task 4: Enumerating AI Systems

**Room Objective:**  
Pull out everything the services will hand over.

---

### Key Learning

- Open APIs list models and artefact locations
- Registries expose model names and versions
- Stored artefact paths point to storage

---

MLflow chain:

```text
POST /api/2.0/mlflow/experiments/search      → experiments
GET  /api/2.0/mlflow/registered-models/list  → models
GET  /api/2.0/mlflow/model-versions/search   → artifact URI, creator, stage
POST /api/2.0/mlflow/runs/search             → parameters, metrics, tags
GET  /api/2.0/mlflow/artifacts/list          → files
```

- **Triton** `/v2/models/<name>/config` gives tensor names, shapes, types and batch size
- **Qdrant** `/collections/<name>` gives dimensions and point count
- **Prometheus** `/metrics` reveals loaded models and load without touching inference
- **FastAPI** `/docs` and `/openapi.json` describe the whole API
- **Jupyter** notebook cells often contain cleartext credentials

IBM X-Force documented the chain: notebook credentials to MLflow to S3 model files, using their MLOKit tool.

---

Fingerprinting says what a service is; **enumeration** says what it holds. For an open MLflow server the chain is experiments, registered models, model versions (artifact storage paths and creators) and training runs (parameters and tags). Names and tags can reveal projects and code references.

---

### Q1: What MLflow REST API endpoint would you use to retrieve the artifact storage location for a specific model version?

`/api/2.0/mlflow/model-versions/search`

> [!NOTE]
> **Explanation:**  
> Its `source` field holds the artifact URI.

---

### Q2: What is the cleartext password for the MLflow service account stored in the Jupyter notebook on 10.10.45.20?

`Cyphira-MLfl0w-2024!`

> [!NOTE]
> **Explanation:**  
> Left in a notebook cell. This is a lab credential from the scenario.

---

### Insight

> [!TIP]
> Notebooks often hold credentials

---

### Common Struggles

> [!WARNING]
> - Leaving secrets in notebook cells

---

## Task 5: Mapping the AI Attack Surface

**Room Objective:**  
Connect separate findings into paths.

---

### Key Learning

- Turn findings into ATLAS techniques
- Tactics give the goal behind each finding
- Mapping supports a clear report

---

- AI services talk to each other constantly, often without mutual TLS, so one exposed interface opens the mesh
- Kubeflow without authentication, TorchServe's management port and open SageMaker notebooks are the misconfigurations called out
- A registry reveals models, versions, stages, storage paths and contributors
- Supply chain clues: Hugging Face tokens in `.env` files, unclaimed internal package names, model download paths

**ShadowRay (CVE-2023-48022):** unauthenticated Ray job submission led to credential theft, lateral movement and cryptomining.

---

The map is the **connections** between findings. Inference, vector store, registry and notebooks talk constantly, so one service bound to all interfaces can expose the mesh, and missing mutual TLS is common. MLflow had no authentication by default before 2.x, and the room cites later MLflow flaws in default credentials and artifact path handling.

---

### Q1: The Cyphira Jupyter notebook at 10.10.45.20 contains a Hugging Face token (hf_kR7mXpQvL9nJwT2yBcDfAeGh8iKlMnOp). The internal-kb-embedder model on MLflow references sentence-transformers/all-MiniLM-L6-v2 as its base model. What ATLAS technique ID covers the risk of these exposed supply chain dependencies?

`AML.T0010`

> [!NOTE]
> **Explanation:**  
> The room maps this to ML Supply Chain Compromise.

---

### Q2: You scanned the Cyphira subnet with nmap, probed endpoints with curl, and extracted metadata from MLflow APIs. All of these activities fall under one overarching ATLAS tactic. What is its ID?

`AML.TA0002`

> [!NOTE]
> **Explanation:**  
> The Reconnaissance tactic. `TA` marks a tactic rather than a technique.

---

### Insight

> [!TIP]
> Mapping shows what an attacker could do next

---

### Common Struggles

> [!WARNING]
> - Listing findings with no impact

---

## Task 6: Structured Reconnaissance Methodology and Detection

**Room Objective:**  
Make the work repeatable and see it from the defender's side.

---

### Key Learning

- A repeatable method and the logs that reveal it
- Work from discovery to enumeration to mapping
- Access logs show the same requests from the defender side

---

| Phase | Activity |
|-------|----------|
| 1. Passive | Shodan, Censys, GitHub searches, job adverts |
| 2. Active scanning | AI ports with Nmap, then grpcurl |
| 3. API fingerprinting | AI-specific wordlists |
| 4. Metadata extraction | Enumeration chains |
| 5. Supply chain review | Model sources, buckets, requirements files |

Log signatures: bursts of `/v2/models` requests, registry API calls with no UI session, `/metrics` reads from unknown hosts, sequential AI port scans, `../` against artifact paths and Jupyter API calls without a session.

Quick wins: enable MLflow authentication, require Jupyter tokens and do not bind to `0.0.0.0`, block AI ports at the perimeter, restrict `/metrics`, scope and rotate tokens, tighten bucket policies.

---

The method starts **passively** (internet search engines for banners, leaked credentials in code, papers, container images, job adverts) and then scans the AI specific ports. The same steps leave traces, so a defender can look for one source touching many of those ports and listing endpoints.

---

### Q1: A SIEM log shows requests to /api/2.0/mlflow/registered-models/list from an IP with no corresponding MLflow UI session. What tool's access pattern does this match?

`MLOKit`

> [!NOTE]
> **Explanation:**  
> Scripted API enumeration without the browser traffic around it.

---

### Q2: What is the single most effective quick win for preventing unauthenticated access to the MLflow tracking server?

`Enable MLflow authentication`

> [!NOTE]
> **Explanation:**  
> It closes anonymous access directly.

---

### Insight

> [!TIP]
> Standard scans and wordlists can miss an AI estate completely

---

### Common Struggles

> [!WARNING]
> - Trusting `nmap -sV` labels such as `http-alt`
> - Forgetting gRPC and metrics ports
> - Stopping at identification without enumerating
> - The room's own framework tables disagree on some ATLAS IDs and OWASP names between Task 5 and Task 7, so check them at atlas.mitre.org and OWASP before quoting

---

# Tools / Technologies Introduced

- nmap, curl, grpcurl
- ffuf, feroxbuster, Nuclei
- Shodan, Censys, FOFA
- MLOKit, Agrus Scanner

---

# AI Recon Cheat Sheet

| Goal | Command |
|------|---------|
| Find AI ports | `nmap -p 5000,6333,8000,8001,8888,11434 -sV <target>` |
| Read headers | `curl -v http://<host>:<port>/` |
| List gRPC services | `grpcurl -plaintext <host>:8001 list` |
| List Qdrant data | `curl http://<host>:6333/collections` |
| List notebooks | `curl http://<host>:8888/api/contents` |

---

# Reflection

No exploit was needed. Default settings and a password in a notebook did all the work.

> **Discover → Fingerprint → Enumerate → Connect**

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Keep an inventory of AI services and owners to find shadow deployments
> - Alert on registry API use without a matching session
> - Search notebooks and repositories for secrets
> - If a notebook was exposed, rotate every credential it contained
