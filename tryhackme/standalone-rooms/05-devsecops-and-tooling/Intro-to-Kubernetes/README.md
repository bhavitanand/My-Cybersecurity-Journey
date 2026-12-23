<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-intro-to-kubernetes.svg" alt="Intro to Kubernetes banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to Kubernetes

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Concept + Practical  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtok8s"><img src="https://cdn-images.tryhackme.com/room-icons/c0f390dc2315196fbf10ae2eddb2b2f4.png" width="110" alt="Intro to Kubernetes room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introtok8s"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

Why container orchestration exists, what a Kubernetes cluster is made of, the objects you work with every day, how they are declared in YAML, how `kubectl` talks to the cluster, and how to harden it. The practical deploys a web app, reads a Kubernetes Secret and then locks that Secret down with **RBAC**.

It covers:

- Monoliths, microservices and orchestration
- Control plane and worker node components
- Pods, deployments, services, ingress and namespaces
- YAML manifests and desired state
- Secrets, RBAC and Pod Security Standards

> Kubernetes keeps making reality match what you declared, including your mistakes

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Kubernetes 101 | Why orchestration | ✔ |
| 3 | Architecture | Cluster components | ✔ |
| 4 | Landscape | Everyday objects | ✔ |
| 5 | Configuration | YAML manifests | ✔ |
| 6 | Kubectl | Talking to the cluster | ✔ |
| 7 | Kubernetes and DevSecOps | Hardening | ✔ |
| 8 | Hands-on | Deploy, read, restrict | ✔ |

---

# Key Concepts Covered (Module-Level)

- Pods, nodes and clusters
- API server, etcd, scheduler and controllers
- Declarative configuration
- Service accounts, roles and role bindings
- Secrets are encoded, not encrypted, by default

---

# Cluster at a Glance

```mermaid
flowchart TB
    K([kubectl]) --> API
    subgraph CP["Control plane"]
        API["kube-apiserver"] <--> ETCD[("etcd")]
        SCH["kube-scheduler"] --> API
        CM["controller-manager"] --> API
        CCM["cloud-controller-manager"] --> API
    end
    subgraph WN["Worker node"]
        KL["kubelet"] --> RT["container runtime"]
        KP["kube-proxy"]
        RT --> POD(["Pods"])
        KP --> POD
    end
    API <--> KL
    API <--> KP
    classDef cp fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef store fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef node fill:#2ea44f,stroke:#165c2b,color:#ffffff
    classDef user fill:#bf8700,stroke:#7d5800,color:#ffffff
    class API,SCH,CM,CCM cp
    class ETCD store
    class KL,RT,KP,POD node
    class K user
```

Everything goes through the API server, which is why its access controls matter so much.

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Intro to Kubernetes))
    Introduction
      Objectives
    Kubernetes 101
      Why orchestration
    Architecture
      Cluster components
    Landscape
      Everyday objects
    Configuration
      YAML manifests
    Kubectl
      Talking to the cluster
    Kubernetes and DevSecOps
      Hardening
    Hands-on
      Deploy, read, restrict
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Understand why Kubernetes is used, its architecture and objects, and basic security practice. Intro to Containerisation and Intro to Docker are the background.

**K8s** is a numeronym: K, eight letters, s.

---

### Q1: Let's go

No answer needed.

---

## Task 2: Kubernetes 101

**Room Objective:**  
Understand the problem orchestration solves.

---

### Key Learning

A **monolith** is one code base deployed as one unit. **Microservices** split it into components that scale separately (the room uses Netflix's move from 2009 as the example). That can mean hundreds or thousands of containers, which need something to place, replace and connect them.

| Benefit | Meaning |
|---------|---------|
| High availability | Replicas and load balancing remove single points of failure |
| Scalability | Workloads grow and shrink with demand |
| Portability | Runs on almost any infrastructure, one cloud or several |
| Ecosystem | Many tools work with it |

---

### Q1: Benefit meaning it runs on any infrastructure?

highly portable

### Q2: Kubernetes is a ... system?

container orchestration

---

### Insight

> [!TIP]
> Orchestration is for the day when starting containers by hand stops being possible

---

### Common Struggles

> [!WARNING]
> - Reaching for Kubernetes when one container and a restart policy would do

---

## Task 3: Kubernetes Architecture

**Room Objective:**  
Name the parts of a cluster and their jobs.

---

### Key Learning

A **pod** is the smallest deployable unit: one or more containers sharing network and storage, and the unit that gets replicated. Pods run on **nodes** (physical or virtual machines), and a set of nodes is a **cluster**.

---

### Control Plane

| Component | Job |
|-----------|-----|
| `kube-apiserver` | Front end that exposes the Kubernetes API, can run as several instances |
| `etcd` | Highly available key/value store holding cluster state |
| `kube-scheduler` | Assigns new pods to nodes using resource needs and availability |
| `kube-controller-manager` | Runs controllers, such as the one that notices a dead node |
| `cloud-controller-manager` | Connects the cluster to a cloud provider's API |

---

### Worker Node

| Component | Job |
|-----------|-----|
| `kubelet` | Agent that makes sure the containers described for its pods are running and healthy |
| `kube-proxy` | Network rules that direct traffic to pods |
| Container runtime | Actually runs the containers (Docker, rkt, runC in the room's examples) |

---

### Q1: Smallest deployable unit?

pod

### Q2: Key/value store for cluster state?

etcd

### Q3: Node component for network communication?

kube-proxy

---

### Insight

> [!TIP]
> etcd holds the whole cluster's state, Secrets included, so reading it is as good as owning the cluster

---

### Common Struggles

> [!WARNING]
> - Mixing up the scheduler (where a pod goes) with the kubelet (keeping it running there)

---

## Task 4: Kubernetes Landscape

**Room Objective:**  
Learn the objects used day to day.

---

### Key Learning

| Object | Purpose |
|--------|---------|
| **Namespace** | Groups and separates resources in one cluster, names are unique inside it |
| **ReplicaSet** | Keeps a set number of identical pods running |
| **Deployment** | Declares a desired state and updates pods and ReplicaSets to match |
| **StatefulSet** | For stateful apps: pods get stable identities and are not interchangeable |
| **Service** | A stable address in front of short-lived pods, with load balancing |
| **Ingress** | One entry point that routes outside requests to different services |

Service types named: `ClusterIP`, `NodePort`, `LoadBalancer` and `ExternalName`.

---

### Stateless or Stateful

A search query carries no history, so any replica will do (Deployment). A mailbox remembers what was read, so copies of its database must stay in step: one primary accepts writes and the others replicate it (StatefulSet).

```mermaid
flowchart LR
    U([Request]) --> ING["Ingress<br/>routing rules"]
    ING --> SA["Service A"]
    ING --> SB["Service B"]
    SA --> P1([pod]) & P2([pod]) & P3([pod])
    SB --> P4([pod]) & P5([pod])
    D["Deployment"] -.manages.-> RS["ReplicaSet"] -.keeps 3.-> P1
    classDef route fill:#bf8700,stroke:#7d5800,color:#ffffff
    classDef svc fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef pod fill:#2ea44f,stroke:#165c2b,color:#ffffff
    classDef ctl fill:#8250df,stroke:#4c2889,color:#ffffff
    class ING route
    class SA,SB svc
    class P1,P2,P3,P4,P5 pod
    class D,RS ctl
```

The room splits the work as DevOps building the cluster and DevSecOps securing it, with overlap.

---

### Q1: Component that exposes pods?

service

### Q2: Component that guarantees a number of pods?

ReplicaSet

### Q3: Component that defines a desired state?

Deployments

---

### Insight

> [!TIP]
> Pod addresses change constantly, so anything that depends on a pod IP will break

---

### Common Struggles

> [!WARNING]
> - Writing ReplicaSets directly instead of letting a Deployment manage them

---

## Task 5: Kubernetes Configuration

**Room Objective:**  
Read a manifest for a Deployment and its Service.

---

### Key Learning

Manifests are usually YAML (JSON also works). Four fields are required.

| Field | Contents |
|-------|----------|
| `apiVersion` | API version for this type of object |
| `kind` | Object type, such as `Deployment` or `Service` |
| `metadata` | Name and optional namespace |
| `spec` | Desired state |

---

### How the Two Files Fit

The Service selects pods labelled `app: nginx`. `port` is where the Service listens and `targetPort` is where it sends traffic, which must match the pod's `containerPort`. The Deployment asks for three replicas, and its `template` describes the pods to create. `selector.matchLabels` ties them together.

The room advises applying the Service first, so containers started afterwards receive environment variables pointing at it. Kubernetes then compares desired state with current state (from etcd) continuously: ask for three pods, lose one, and it starts another.

---

### Q1: Field declaring that 4 pods are wanted?

spec

### Q2: Field declaring that it is a Deployment?

kind

### Q3: `containerPort` when the target port is 80?

80

---

### Insight

> [!TIP]
> Labels and selectors are the wiring: one typo and a Service points at nothing

---

### Common Struggles

> [!WARNING]
> - YAML indentation
> - Confusing `port` with `targetPort`

---

## Task 6: Kubectl

**Room Objective:**  
Apply manifests and inspect a running cluster.

---

### Key Learning

`kubectl` talks to the API server from the command line.

| Command | Use |
|---------|-----|
| `kubectl apply -f file.yaml` | Make the cluster match a manifest |
| `kubectl get pods -n namespace` | Status of resources |
| `kubectl describe pod name` | Details and recent events |
| `kubectl logs name` | Container logs |
| `kubectl exec -it name -- sh` | Shell inside a container, `-c` picks one of several |
| `kubectl port-forward service/name 8090:8080` | Tunnel a local port to the cluster |

---

### Q1: Gather details to troubleshoot a pod?

describe

### Q2: Access a container's shell?

exec

### Q3: Check the status of running pods?

get

### Q4: Turn a YAML file into a running process?

apply

---

### Insight

> [!TIP]
> `describe` shows what Kubernetes thinks happened, `logs` shows what the application says happened

---

### Common Struggles

> [!WARNING]
> - Forgetting `-n` and concluding that a resource does not exist

---

## Task 7: Kubernetes and DevSecOps

**Room Objective:**  
Apply hardening practice to a cluster.

---

### Key Learning

By default any pod can talk to any other, so a lot of the work is restricting what is open.

| Area | Practices |
|------|-----------|
| Pods | No root, immutable filesystem where possible, scan images, block privileged containers |
| Network | Firewall the control plane, TLS between components, explicit deny policy |
| Secrets | No plain text credentials in manifests |
| Access | No anonymous access, strong authentication, RBAC for teams and service accounts |
| Monitoring | Audit logging, log monitoring and alerts |
| Upkeep | Patch quickly, scan and test regularly, remove obsolete components |

---

### Three in Detail

- **RBAC:** permissions (resources and verbs such as `get` or `create`) granted to users, groups and service accounts
- **Secrets:** objects for credentials, tokens and keys. They are **base64 encoded and unencrypted by default**, so enable encryption at rest and limit who can read them
- **Pod Security Standards** (levels `privileged`, `baseline`, `restricted`), enforced by **Pod Security Admission** at the API server. Pod Security Policies were removed in v1.25

| Level | Meaning |
|-------|---------|
| Privileged | Almost unrestricted, allows known privilege escalations |
| Baseline | Minimal restrictions that block known escalations |
| Restricted | Current hardening best practice |

---

### Q1: Practice that regulates access to the cluster?

RBAC

### Q2: What defines security policies at 3 levels?

Pod Security Standards

### Q3: What enforces them?

Pod Security Admission

### Q4: Object for sensitive information?

Secret

---

### Insight

> [!TIP]
> Base64 is a format, not protection

---

### Common Struggles

> [!WARNING]
> - Believing a Secret is encrypted because it looks unreadable

---

## Task 8: Hands-on with Kubernetes

**Room Objective:**  
Deploy an app, recover its login from a Secret, then restrict that Secret.

---

### Key Learning

The work runs on a Minikube cluster in three phases.

1. **Explore:** start the cluster, list pods in all namespaces, apply the nginx Service and Deployment
2. **Interact:** port-forward to the login page, find the `terminal-creds` Secret, describe it and decode its two values
3. **Secure:** create the `terminal-user` and `terminal-admin` service accounts, define a Role that allows `get` on that one Secret, bind it to the admin account and test both with `kubectl auth can-i`

```mermaid
flowchart LR
    AD["ServiceAccount<br/>terminal-admin"] --> RB["RoleBinding"] --> R["Role: secret-admin<br/>get terminal-creds"] --> S[("Secret<br/>terminal-creds")]
    US["ServiceAccount<br/>terminal-user"] -. no binding .-x S
    classDef ok fill:#2ea44f,stroke:#165c2b,color:#ffffff
    classDef no fill:#d1242f,stroke:#82071e,color:#ffffff
    classDef obj fill:#8250df,stroke:#4c2889,color:#ffffff
    class AD ok
    class US no
    class RB,R,S obj
```

> [!CAUTION]
> **Study note:** the room calls the Role's verbs the actions being restricted. RBAC only ever grants: the user account is refused because nothing gives it access.

---

### Q1: Flag from the web application?

THM{k8s_k3nno1ssarus}

> [!NOTE]
> **Explanation:** The login credentials were in a Secret that only needed decoding.

### Q2: `apiVersion` of the RoleBinding?

rbac.authorization.k8s.io/v1

---

# Tools / Technologies Introduced

- Kubernetes, Minikube
- `kubectl`
- RBAC, Secrets, Pod Security Admission

---

# Cheat Sheet

| Goal | Command |
|------|---------|
| All pods | `kubectl get pods -A` |
| Apply a manifest | `kubectl apply -f file.yaml` |
| List secrets | `kubectl get secrets` |
| New service account | `kubectl create sa name` |
| Test a permission | `kubectl auth can-i get secret/name --as=system:serviceaccount:default:name` |

---

# Reflection

The secret was readable by default, and fixing that took two small files. Most of the risk sits in defaults that nobody revisits.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Turn on API server audit logs, they record who read which Secret
> - Alert on `exec` into pods and on new role bindings
> - Review service accounts with broad roles
> - Pods are short lived, so ship logs off the node
