<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-container-hardening.svg" alt="Container Hardening banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Container Hardening

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Concept + Practical  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/containerhardening"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574600054" width="110" alt="Container Hardening room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/containerhardening"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

The defensive follow-up to the Docker rooms. It works through the layers that limit what a container can do to its host: protecting the daemon, capping resources, removing privileges, filtering behaviour with Seccomp and AppArmor, reviewing images and benchmarking against standards. The practical uses **Grype** to scan images.

It covers:

- Remote daemon access over SSH and TLS
- Control groups (cgroups)
- Privileged containers and Linux capabilities
- Seccomp and AppArmor profiles
- Image review, compliance and vulnerability scanning

> Isolation is a set of settings, and most of them can be switched off with one flag

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | Protecting the Docker Daemon | SSH contexts and TLS | ✔ |
| 3 | Implementing Control Groups | Resource limits | ✔ |
| 4 | Preventing Over-Privileged Containers | Capabilities | ✔ |
| 5 | Seccomp and AppArmor | Behaviour profiles | ✔ |
| 6 | Reviewing Docker Images | Layers and source | ✔ |
| 7 | Compliance and Benchmarking | Standards and tools | ✔ |
| 8 | Practical | Grype scans | ✔ |

---

# Key Concepts Covered (Module-Level)

- The daemon as a high-value target
- Resource exhaustion and cgroups
- Least privilege with capabilities
- System call filtering and mandatory access control
- Supply chain checks on images

---

# The Big Picture

```mermaid
flowchart TB
    A["Image review and scanning<br/>what goes in"] --> B["Daemon protection<br/>who can start it"]
    B --> C["Capabilities<br/>what root may do"]
    C --> D["Seccomp and AppArmor<br/>which actions are allowed"]
    D --> E["cgroups<br/>how much it may consume"]
    E --> H[("Host")]
    classDef supply fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef access fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef priv fill:#bf8700,stroke:#7d5800,color:#ffffff
    classDef filter fill:#d1242f,stroke:#82071e,color:#ffffff
    classDef res fill:#2ea44f,stroke:#165c2b,color:#ffffff
    class A supply
    class B access
    class C priv
    class D filter
    class E res
```

No single layer is enough. Each one limits the damage if the one above it fails.

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Container Hardening))
    Introduction
      Objectives
    Protecting the Docker Daemon
      SSH contexts and TLS
    Implementing Control Groups
      Resource limits
    Preventing Over-Privileged Containers
      Capabilities
    Seccomp and AppArmor
      Behaviour profiles
    Reviewing Docker Images
      Layers and source
    Compliance and Benchmarking
      Standards and tools
    Practical
      Grype scans
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Secure containers from the daemon down to the image. Intro to Docker is the expected background.

---

### Q1: Read and continue

No answer needed.

---

## Task 2: Protecting the Docker Daemon

**Room Objective:**  
Stop unauthorised use of the Docker API.

---

### Key Learning

Whoever can talk to the daemon controls the containers and images, and can start their own. It is not exposed to the network by default, but CI/CD pipelines and cloud setups often turn that on.

---

### Two Safer Ways to Reach It

| Method | How it works | Remaining risk |
|--------|--------------|----------------|
| **SSH contexts** | `docker context create` saves a profile for a remote host, `docker context use` switches to it, and commands travel over SSH | A weak SSH password still lets an attacker in |
| **TLS** | The daemon only accepts clients holding a certificate signed by its authority (CA certificate, device certificate, private key) | Anyone holding a valid certificate and key is trusted |

`docker context use default` returns to the local engine.

---

### Q1: Command that creates a Docker profile?

docker context create

### Q2: Command that switches to one?

docker context use

---

### Insight

> [!TIP]
> Encrypting the channel is not the same as limiting who holds the key

---

### Common Struggles

> [!WARNING]
> - Exposing the daemon over plain TCP for a quick pipeline fix and leaving it that way

---

## Task 3: Implementing Control Groups

**Room Objective:**  
Stop one container from starving the whole system.

---

### Key Learning

**cgroups** are a Linux kernel feature that restricts and prioritises the resources a process may use. Docker does not set limits by default, so they are given per container.

| Resource | Option | Example |
|----------|--------|---------|
| CPU cores | `--cpus` | `--cpus="1"` |
| Memory | `--memory` | `--memory="20m"` |

`docker update --memory="40m" name` changes a running container, and `docker inspect name` shows the settings. A limit of `0` means there is none.

---

### cgroups and Namespaces

The two are often mentioned together. **Namespaces** decide what a process can see. **cgroups** decide how much it can use.

---

### Q1: Argument that limits CPU cores?

--cpus

### Q2: Command to inspect a container named Apache?

docker inspect apache

---

### Insight

> [!TIP]
> Resource limits turn a crashed host into a crashed container

---

### Common Struggles

> [!WARNING]
> - Assuming containers have limits without setting them

---

## Task 4: Preventing Over-Privileged Containers

**Room Objective:**  
Give a container only the powers it needs.

---

### Key Learning

A **privileged** container is given every capability and can reach host devices and filesystems, which removes the isolation that containers are meant to provide. It has uses such as Docker-in-Docker and debugging, and it is a well-known escape route.

---

### Capabilities

Linux splits root's power into separate **capabilities**.

| Capability | Allows | Example use |
|------------|--------|-------------|
| `CAP_NET_BIND_SERVICE` | Binding ports below 1024 | A web server on port 80 without full root |
| `CAP_SYS_ADMIN` | A very broad set of administration actions, including mounting filesystems | Automating administration |
| `CAP_SYS_RESOURCE` | Changing resource limits | Controlling resource use |

Add only what is needed with `--cap-add=NET_BIND_SERVICE`, and check what a process has with `capsh --print`.

```mermaid
flowchart LR
    subgraph P["--privileged"]
        direction TB
        p1[All capabilities] --> p2[Host devices] --> p3[Escape is easy]
    end
    subgraph L["Least privilege"]
        direction TB
        l1["--cap-drop=ALL"] --> l2["--cap-add only what is needed"] --> l3[Small blast radius]
    end
    classDef bad fill:#d1242f,stroke:#82071e,color:#ffffff
    classDef good fill:#2ea44f,stroke:#165c2b,color:#ffffff
    class p1,p2,p3 bad
    class l1,l2,l3 good
```

> [!CAUTION]
> **Study note:** `--cap-drop=ALL` is not shown in the room. It is the usual starting point before adding capabilities back. `CAP_SYS_ADMIN` is broad enough to treat as close to full privilege.

---

### Q1: Capability for binding ports below 1024?

CAP_NET_BIND_SERVICE

### Q2: Argument that adds a capability?

--cap-add

### Q3: Command that prints a process's capabilities?

capsh --print

---

### Insight

> [!TIP]
> `--privileged` is usually a shortcut around finding out which single capability was missing

---

### Common Struggles

> [!WARNING]
> - Treating root inside a container as harmless

---

## Task 5: Seccomp and AppArmor

**Room Objective:**  
Restrict what a containerised program may do.

---

### Key Learning

| | Seccomp | AppArmor |
|---|---------|----------|
| Controls | Which **system calls** a process may make | Which **files, network access and capabilities** a program may use |
| Type | Kernel system call filter | Mandatory Access Control (MAC) |
| Applied with | `--security-opt seccomp=profile.json` | `--security-opt apparmor=profile-name` |
| Example rule | Block `clock_adjtime` | Only read under `/home/tryhackme` |

Docker already applies default profiles of both. Custom ones tighten further. `aa-status` shows whether AppArmor is loaded and which profiles are active.

The room's examples are a Seccomp profile that allows file reads and writes but no network connections or program execution, and an AppArmor profile for Apache that limits readable paths and only binds TCP port 80.

> [!CAUTION]
> **Study note:** the room describes Seccomp as part of the program and AppArmor as part of the operating system. Both are enforced by the Linux kernel. The practical difference is system calls against named resources, and they can be used together.

---

### Q1: Profile type to allow reading only `/home/tryhackme`?

AppArmor

### Q2: Profile type to block a system call?

Seccomp

### Q3: Command that lists AppArmor status?

aa-status

---

### Insight

> [!TIP]
> Seccomp limits the verbs, AppArmor limits the objects

---

### Common Struggles

> [!WARNING]
> - Turning the default profiles off (`unconfined`) to make an error go away

---

## Task 6: Reviewing Docker Images

**Room Objective:**  
Know what you are running before you run it.

---

### Key Learning

An image is someone else's code. The room cites 2020 research from Palo Alto about cryptomining images pulled more than two million times.

- Read the layer history on Docker Hub
- Read the Dockerfile in the linked source repository
- Use **Dive** to see what each layer changes

---

### Q1: I can review Dockerfiles and images

No answer needed.

---

### Insight

> [!TIP]
> Download counts measure popularity, not safety

---

### Common Struggles

> [!WARNING]
> - Reviewing the Dockerfile but not checking that the published image was built from it

---

## Task 7: Compliance and Benchmarking

**Room Objective:**  
Measure containers against recognised standards.

---

### Key Learning

**Compliance** is following regulations and standards. **Benchmarking** measures how closely you follow best practice.

| Framework | Covers |
|-----------|--------|
| NIST SP 800-190 | Container security concerns and recommendations |
| ISO 27001 | Information security management |
| Sector rules (for example HIPAA) | Specific data such as medical records |

| Tool | Purpose |
|------|---------|
| CIS Docker Benchmark tooling | Checks configuration against CIS |
| OpenSCAP | Assesses against several frameworks |
| Docker Scout | Scans images and libraries and suggests fixes |
| Grype | Fast vulnerability scanner for images and filesystems |

---

### Q1: NIST's container security publication?

NIST SP 800-190

### Q2: Docker's own analysis tool?

Docker Scout

---

### Insight

> [!TIP]
> A benchmark score shows configuration, not whether anyone is watching the container

---

### Common Struggles

> [!WARNING]
> - Treating a clean scan as proof an image is safe

---

## Task 8: Practical

**Room Objective:**  
Scan images and an exported filesystem with Grype.

---

### Key Learning

Grype scans an image by name (`grype image-name`) or an exported container filesystem (`grype file.tar`). The room says the database update warning can be ignored in the lab.

---

### Q1: Name of the running container?

couchdb

### Q2: Critical library in the struts2 image?

struts2-core

### Q3: Severity of CVE-2023-45853 in `/root/container.tar`?

Critical

---

# Tools / Technologies Introduced

- Docker contexts, TLS mode
- cgroups, Linux capabilities, `capsh`
- Seccomp, AppArmor
- Dive, Docker Scout, Grype, OpenSCAP

---

# Cheat Sheet

| Goal | Command or option |
|------|-------------------|
| Remote daemon over SSH | `docker context create`, `docker context use` |
| Limit CPU and memory | `--cpus`, `--memory` |
| Add one capability | `--cap-add` |
| Apply profiles | `--security-opt seccomp=...`, `--security-opt apparmor=...` |
| Inspect settings | `docker inspect name` |
| Scan | `grype name` |

---

# Reflection

Each control here is cheap to add and easy to remove, so hardening only holds if someone checks that the running containers still match what was intended.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Alert on containers started with `--privileged`, added capabilities or unconfined profiles
> - Log daemon API access, locally and remote
> - Use `docker inspect` as evidence of how a compromised container was configured
> - Keep scan results by image digest so an incident can be matched to a known vulnerability
