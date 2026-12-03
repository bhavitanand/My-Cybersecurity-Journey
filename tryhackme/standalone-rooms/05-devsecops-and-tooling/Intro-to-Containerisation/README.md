# TryHackMe Room: Intro to Containerisation

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Theory with a static exercise  
**Difficulty:** Easy  
**Status:** Completed  

---

# Summary

What containers are, why applications are packaged this way, what Docker adds, and how kernel namespaces provide the isolation.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Outcomes | ✔ |
| 2 | Containerisation | Packaging and isolation | ✔ |
| 3-4 | Docker and history | Platform | ✔ |
| 5 | Benefits | Efficiency | ✔ |
| 6 | How it works | Namespaces | ✔ |
| 7 | Practical | Containerise apps | ✔ |

---

# Key Concepts Covered (Module-Level)

- Dependencies packaged with the application
- Engine, images, containers
- Namespaces and PIDs
- Containers versus virtual machines

---

# Room Notes & Task Breakdown

---

## Task 1: Introduction

---

### Where the Series Starts

This is the first of several rooms: what containers are, where they are used, why Docker is popular and how the mechanism works.

---

### Q1: Progress on

No answer needed.

---

## Task 2: What is Containerisation

### Key Learning

An application and its libraries are packed into a container, avoiding hard installs, "works on my machine" faults and version conflicts. Containers use kernel **namespaces** to isolate processes; compromise of one normally does not affect others unless namespaces are shared. This is not the same strength of isolation as a VM, since the kernel is shared.

---

### Problems Solved

Dependencies can be hard to install, may not be supported on a system, can conflict (two versions of one language) and make faults hard to reproduce. Packaging them with the application gives the same behaviour wherever the engine runs. A lab or virtual machine solves it too, at the cost of a whole operating system each.

---

### Two Meanings of Isolation

The room distinguishes separating an application's environment (so its libraries do not clash with others) from security isolation. Namespaces give some of the latter, since a compromised application usually cannot reach other containers, but only while they do not share namespaces.

---

### Q1: Kernel feature isolating processes?

namespace

### Q2: Can other containers normally interact?

nay

---

## Task 3: Introducing Docker

### Key Learning

The Docker Engine sits between containers and the host OS. Applications are distributed as images, build and run instructions are declarative, and containers can be connected and orchestrated.

---

### What the Engine Does

It is the layer through which containers reach CPU, memory, network and disk. It can connect containers to each other, export and import images and move files between host and container. Groups of containers (a web server and its database) can be run together.

---

### Q1: A published application becomes?

An image

### Q2: Language abbreviation Docker uses?

YAML

**Study note:** The room's answer is YAML, which describes multi-container setups (Compose). Individual images are built from a Dockerfile.

---

## Task 4: History

### Key Learning

Solomon Hykes, 2013, from an internal dotCloud project shown at PyCon. Container ideas go back to Unix V7 in 1979.

---

### Adoption

The room's figures from April 2022 (millions of developers and images, billions of monthly downloads from the official registry) explain why defenders meet containers so often.

---

### Q1: Year created?

2013

### Q2: Where first showcased?

PyCon

### Q3: Unix version with first concepts?

V7

---

## Task 5: Benefits and Features

### Key Learning

Free, cross-platform, light (no full OS per container, shared base layers, an Ubuntu image around 100MB), easy to share through registries, minimal contents (smaller attack surface) and cheaper to run than VMs.

---

### Minimal Means Fewer Surprises

Many familiar tools are absent from an image. That limits what a developer relies on and what an intruder finds, and reduces the number of packages that need patching. It also means investigators may not have their usual commands inside a container.

---

### Images as Shareable Instructions

An image carries what is needed to build and run the container and can be pushed to public or private registries. That portability also means a bad image spreads easily. Containers are cheaper than virtual machines partly because they need no hardware virtualisation support, which some cloud tiers lack.

---

### Q1: Read

No answer needed.

---

## Task 6: How Containerisation Works

### Key Learning

Every Linux process has a PID and namespaces, and sees only processes in its own. A container shows far fewer processes than its host. If a container shares the host's namespaces, that boundary can be crossed, which is a container escape path.

---

### Seeing Isolation

Comparing process lists shows it: the host has many processes under its init, the container only its own few.

---

### How Escape Becomes Possible

Process 1 is the host's init system and everything descends from it. A container that can reach the namespace of the host's process 1 is no longer separated from the host, which is why access to host namespaces is treated as a serious misconfiguration.

---

### Q1: Command to list running processes?

ps aux

---

## Task 7: Practical

### Q1: Flag after containerising the applications?

THM{APPLICATION_SHIPPED}

---

# Tools / Technologies Introduced

- Docker, DockerHub, namespaces

---

# Cheat Sheet

| Risk | Control |
|------|---------|
| Privileged containers | Avoid |
| Shared host namespaces or sockets | Avoid |
| Untrusted images | Use trusted, scanned, pinned images |

---

# Reflection

Containers change where evidence lives and how long it lasts.

### From a SOC / DFIR POV

- Collect container logs off the host before containers are removed
- Alert on privileged containers and host mounts
