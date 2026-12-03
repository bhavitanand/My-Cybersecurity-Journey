# TryHackMe Room: Virtualization and Containers

**Path:** Security Engineer  
**Module Type:** Concept + Practical (Docker, Kubernetes)  
**Difficulty:** Beginner  
**Status:** Completed  

---

# Summary

This room covers how one machine is shared: **hypervisors, containers and orchestration**.

It covers:

- Why virtualise
- Type 1 and type 2 hypervisors
- Containers compared with VMs
- Docker and Kubernetes basics

> A VM brings its own operating system; a container **shares** the host's

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|--------|--------------|--------|
| 1 | Introduction | Objectives | ✔ |
| 2 | What is Virtualization | Abstraction and benefits | ✔ |
| 3 | Hypervisors | Type 1 and type 2 | ✔ |
| 4 | Containers | Shared kernel isolation | ✔ |
| 5 | Docker | Images and containers | ✔ |
| 6 | Kubernetes | Orchestration | ✔ |
| 7 | Conclusion | Uses | ✔ |

---

# Key Concepts Covered

- Guest and host operating systems
- Bare metal against hosted
- Images, containers, pods and deployments
- Horizontal scaling and self-healing

---

# Room Notes & Task Breakdown

---

## Task 2: What is Virtualization

**Room Objective:**  
Understand the abstraction layer and why it is used.

---

### Key Learning

- Virtualisation runs many guests on one host
- Better use of hardware and easy snapshots
- Guests share physical resources

---

Virtualisation puts a layer over hardware so one device runs several virtual machines. It cuts cost, makes scaling easier and allocates resources efficiently. The OS inside a VM is the **guest**; the one running the virtualisation is the **host**.

---

Virtualisation puts an **abstraction layer** over hardware so one machine can act as many. It is used to cut hardware cost, to scale and to give each workload only the resources it needs. The software creating the layer runs on the **host**; the operating system inside a virtual machine is the **guest**.

---

### Q1: Is scalability a primary benefit of virtualization? (Y/N)

`Y`

**Explanation:**  
Resources can be added or machines created quickly.

---

### Q2: What is the operating system of a lab machine often referred to as?

`guest OS`

**Explanation:**  
It runs on top of the host.

---

### Insight

> Isolation between guests is the security property to protect

---

### Common Struggles

- Mixing up host and guest

---

## Task 3: Hypervisors

**Room Objective:**  
Tell the two types apart.

---

### Key Learning

- Type 1 runs on hardware, type 2 on an operating system
- Bare metal hypervisors suit servers
- Hosted ones suit desktops and labs

---

| Type | Runs on | Examples |
|------|---------|----------|
| Type 1 (bare metal) | Directly on hardware | VMware ESXi, Proxmox, Xen, KVM |
| Type 2 (hosted) | An application on an OS | VirtualBox, VMware Workstation and Fusion, Parallels |

Type 1 is for servers at scale, often headless with web management. Type 2 suits individual users.

---

| | Type 1, bare metal | Type 2, hosted |
|-|-------------------|----------------|
| Sits on | The hardware directly | An existing operating system |
| Managed | Often headless, through a web portal | A desktop application |
| Built for | Many machines at scale | Individuals and developers |
| Examples | VMware ESXi, Proxmox, Xen, KVM | VMware Workstation and Fusion, VirtualBox, Parallels, QEMU |

---

### Q1: What type of hypervisor is VirtualBox considered?

`type 2`

**Explanation:**  
It is installed on an existing operating system.

---

### Q2: What are type 1 hypervisors also known as?

`bare metal hypervisors`

**Explanation:**  
Nothing sits between them and the hardware.

---

### Insight

> The hypervisor is the most valuable target

---

### Common Struggles

- Swapping the two types

---

## Task 4: Containers

**Room Objective:**  
Compare containers with virtual machines.

---

### Key Learning

- Containers share the host kernel
- They start quickly and are easy to move
- A kernel flaw can affect every container

---

Running a full VM per microservice wastes resources. A **container** has its own filesystem, process space and resource share but uses the host kernel, run by a **container engine**. That makes it light and portable, with weaker isolation than a VM.

---

**Microservices** split an application into many small services. Giving each one a full virtual machine wastes resources. A **container** has its own filesystem, process space and share of CPU and memory, while sharing parts of the host operating system. That makes it light and portable, and a **container engine** does the job a hypervisor does for machines.

---

### Q1: Are containers completely abstracted from the host operating system? (Y/N)

`N`

**Explanation:**  
They share the host kernel.

---

### Insight

> Lighter than VMs, with weaker isolation

---

### Common Struggles

- Treating a container as a full VM

---

## Task 5: Docker

**Room Objective:**  
Run an application in a container.

---

### Key Learning

- Docker builds and runs images
- Images are built from layers
- Pull images from trusted publishers

---

An image is built from a base image (such as Alpine) using a **Dockerfile**; **Docker Hub** is the public registry.

```bash
docker pull <user>/<image>
docker run -p 5000:5000 -d cryillic/thm_example_app
docker ps
```

`-d` runs in the background and `-p` publishes a port.

---

A **Dockerfile** names a base image (such as Alpine or Ubuntu) and the commands that build the image. **Docker Hub** is the public repository.

```bash
docker pull <user>/<image>
docker run -p 5000:5000 -d <user>/<image>
docker ps
```

`-d` detaches from the terminal and `-p` publishes a port. `docker run` pulls the image first if it is not cached locally.

---

### Q1: What flag is obtained at MACHINE_IP:5000 after running the container?

`THM{this_is_running_in_docker}`

**Explanation:**  
Served by the Flask application in the container.

---

### Insight

> An image carries whatever vulnerabilities were built into it

---

### Common Struggles

- Running containers as root

---

## Task 6: Kubernetes

**Room Objective:**  
Inspect an orchestrated cluster.

---

### Key Learning

- Kubernetes orchestrates containers into pods and services
- Pods are the smallest unit
- The control plane keeps the declared state

---

Kubernetes adds **horizontal scaling** (more instances), extensibility, **self-healing** and automated rollouts and rollbacks. A **deployment** manages a **replica set**, which keeps the wanted number of **pods** running, and a **service** exposes them.

```bash
minikube start
kubectl get pods
kubectl get pods -n kube-system
kubectl get deployments,services,replicasets
kubectl delete deployment <name>
```

---

**Kubernetes (K8s)** is an orchestration platform that manages containers across machines.

| Feature | Meaning |
|--------|---------|
| Horizontal scaling | Add instances or machines rather than making one bigger |
| Extensibility | Change a cluster without affecting unrelated containers |
| Self healing | Restart or replace containers that fail health checks |
| Rollouts and rollbacks | Change gradually and reverse if health drops |

Virtual machines are also valued for snapshots and golden images, which make testing and recovery easy.

---

### Q1: How many pods are running on the provided cluster?

`1`

**Explanation:**  
One application pod is listed.

---

### Q2: How many system pods are running on the provided cluster?

`7`

**Explanation:**  
Counted in the `kube-system` namespace.

---

### Q3: What is the pod name on the provided cluster?

`hello-tryhackme-66c4d4d69d-gb9nz`

**Explanation:**  
Deployment name, replica set hash and pod suffix.

---

### Q4: What is the deployment name on the provided cluster?

`hello-tryhackme`

**Explanation:**  
Listed under deployments.

---

### Q5: What port is exposed by the service for that deployment?

`443`

**Explanation:**  
Shown in the service listing.

---

### Q6: How many replica sets are deployed on the provided cluster?

`1`

**Explanation:**  
One belongs to the deployment.

---

### Q7: What is the replica set name on the provided cluster?

`hello-tryhackme-66c4d4d69d`

**Explanation:**  
The pod name without its final suffix.

---

### Q8: What command would be used to delete the deployment?

`kubectl delete deployment hello-tryhackme`

**Explanation:**  
Deleting the deployment also removes its pods.

---

### Insight

> Deleting a pod in a deployment does not remove it for long; the controller makes a new one

---

### Common Struggles

- Treating containers as small VMs
- Mixing up pod, replica set and deployment
- Forgetting to publish the port

---

# Tools / Technologies Introduced

- VirtualBox, VMware, Proxmox
- Docker, Kubernetes, minikube, kubectl

---

# Virtualization Cheat Sheet

| Term | Meaning |
|------|---------|
| Type 1 / type 2 | On hardware / on an OS |
| Image / container | Template / running instance |
| Pod | Smallest unit Kubernetes runs |
| Deployment | Desired state for pods |

---

# Reflection

The naming of the pod made the ownership chain from deployment to pod easy to see.

> **Image → Container → Pod → Deployment**

### From a SOC / DFIR POV

- Containers are short-lived, so their logs must be shipped out before they disappear
- Snapshots are useful for preserving a compromised VM
- Exposed Docker or Kubernetes management interfaces are high-priority findings
