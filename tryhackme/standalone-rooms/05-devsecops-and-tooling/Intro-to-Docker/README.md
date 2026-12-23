<!-- viz:banner -->
<p align="center">
  <img src="../../../../assets/banners/tryhackme-standalone-rooms-05-devsecops-and-tooling-intro-to-docker.svg" alt="Intro to Docker banner" width="100%">
</p>
<!-- /viz:banner -->

# TryHackMe Room: Intro to Docker

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Concept + Practical  
**Difficulty:** Easy  
**Status:** Completed  

<!-- viz:icons -->
<p align="center">
  <a href="https://tryhackme.com/room/introtodockerk8pdqk"><img src="https://cdn-images.tryhackme.com/room-icons/66704dd0e54a1f39bff7b1a1-1735574684594" width="110" alt="Intro to Docker room icon"></a>
</p>
<p align="center">
  <a href="https://tryhackme.com/room/introtodockerk8pdqk"><img src="https://img.shields.io/badge/TryHackMe-Open%20room-c11111?style=for-the-badge" alt="TryHackMe: Open room"></a>
  <img src="https://img.shields.io/badge/Difficulty-Easy-2ea44f?style=for-the-badge" alt="Difficulty: Easy">
</p>
<!-- /viz:icons -->

---

# Summary

The first hands-on Docker room. It moves from the command line syntax to running a container, writing a Dockerfile, orchestrating several containers with Docker Compose, and finally the **Docker socket**, which is where the security story begins.

It covers:

- Pulling, listing and removing images
- `docker run` and the options that change how a container behaves
- Dockerfile instructions, building and keeping images small
- Multi-container applications with Compose
- The client and server model behind every Docker command

> A container is only as trustworthy as the image it came from and the options it was started with

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1 | Introduction | Outcomes | ✔ |
| 2 | Basic Docker Syntax | Images and tags | ✔ |
| 3 | Running Your First Container | `docker run` and `docker ps` | ✔ |
| 4 | Intro to Dockerfiles | Building images | ✔ |
| 5 | Intro to Docker Compose | Several containers as one service | ✔ |
| 6 | Intro to the Docker Socket | Client, server and API | ✔ |
| 7 | Practical | Lab machine | ✔ |

---

# Key Concepts Covered (Module-Level)

- Images, tags and containers
- Ports, volumes and detached mode
- Layers and image size
- Compose services and networks
- The Docker daemon as an API

---

# The Big Picture

```mermaid
flowchart LR
    DF["Dockerfile<br/>instructions"] -->|docker build| IMG["Image<br/>read-only layers"]
    REG[("Registry<br/>Docker Hub")] -->|docker pull| IMG
    IMG -->|docker run| C1["Container<br/>running process"]
    IMG -->|docker run| C2["Container<br/>second instance"]
    classDef build fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef store fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef run fill:#2ea44f,stroke:#165c2b,color:#ffffff
    class DF build
    class IMG,REG store
    class C1,C2 run
```

One image can start any number of containers. The image does not change while they run.

---

<!-- viz:diagram -->
# At a Glance

```mermaid
%%{init: {"theme": "base", "themeVariables": {"git0": "#111827", "gitBranchLabel0": "#ffffff", "cScale0": "#6d28d9", "cScaleLabel0": "#ffffff", "cScaleInv0": "#6d28d9", "cScale1": "#1d4ed8", "cScaleLabel1": "#ffffff", "cScaleInv1": "#1d4ed8", "cScale2": "#0f766e", "cScaleLabel2": "#ffffff", "cScaleInv2": "#0f766e", "cScale3": "#15803d", "cScaleLabel3": "#ffffff", "cScaleInv3": "#15803d", "cScale4": "#a16207", "cScaleLabel4": "#ffffff", "cScaleInv4": "#a16207", "cScale5": "#c2410c", "cScaleLabel5": "#ffffff", "cScaleInv5": "#c2410c", "cScale6": "#b91c1c", "cScaleLabel6": "#ffffff", "cScaleInv6": "#b91c1c", "cScale7": "#be185d", "cScaleLabel7": "#ffffff", "cScaleInv7": "#be185d", "cScale8": "#7e22ce", "cScaleLabel8": "#ffffff", "cScaleInv8": "#7e22ce", "cScale9": "#4338ca", "cScaleLabel9": "#ffffff", "cScaleInv9": "#4338ca", "cScale10": "#0369a1", "cScaleLabel10": "#ffffff", "cScaleInv10": "#0369a1", "cScale11": "#4d7c0f", "cScaleLabel11": "#ffffff", "cScaleInv11": "#4d7c0f"}}}%%
mindmap
  root((Intro to Docker))
    Introduction
      Outcomes
    Basic Docker Syntax
      Images and tags
    Running Your First Container
      docker run and docker ps
    Intro to Dockerfiles
      Building images
    Intro to Docker Compose
      Several containers as one service
    Intro to the Docker Socket
      Client, server and API
    Practical
      Lab machine
```

---
<!-- /viz:diagram -->

# Room Notes & Task Breakdown

---

## Task 1: Introduction

**Room Objective:**  
Deploy and interact with Docker containers for the first time.

---

### Key Learning

- The room assumes basic Linux command line comfort
- Pulling images needs internet access, so some commands must be practised on your own machine

---

### Q1: Progress on

No answer needed.

---

## Task 2: Basic Docker Syntax

**Room Objective:**  
Learn the commands that manage images.

---

### Key Learning

Docker commands fall into four groups: **running** containers, **managing and inspecting** containers, **managing images**, and **daemon information**.

---

### Images and Tags

An image is the set of instructions and files a container starts from. It is fetched with `docker pull <name>`. A **tag** after a colon picks a version, and leaving it off means `latest`.

| Command | Result |
|---------|--------|
| `docker pull ubuntu` | Same as `ubuntu:latest` |
| `docker pull ubuntu:22.04` | Ubuntu 22.04 (Jammy) |
| `docker pull ubuntu:20.04` | Ubuntu 20.04 (Focal) |
| `docker image ls` | Lists local images with repository, tag, ID, age and size |
| `docker image rm ubuntu:22.04` | Removes that image, the tag included |

`latest` only means the newest thing published. It can change underneath you and break a build, or bring in code nobody reviewed, so production builds pin a version.

---

### Q1: Command shape for downloading an image?

docker pull

### Q2: Command to list all images?

docker image ls

### Q3: Command to pull an image called tryhackme?

docker pull tryhackme

### Q4: Command to pull it with the tag 1337?

docker pull tryhackme:1337

> [!NOTE]
> **Explanation:** The colon separates the image name from the tag.

---

### Insight

> [!TIP]
> A tag is a movable label. Only a digest (`@sha256:...`) names exactly one image

---

### Common Struggles

> [!WARNING]
> - Forgetting the tag when removing an image
> - Assuming `latest` means stable

---

## Task 3: Running Your First Container

**Room Objective:**  
Start containers and see what is running.

---

### Key Learning

`docker run [OPTIONS] IMAGE [COMMAND]` creates a container from an image. Options and the command are optional. Running with `-it` and a shell as the command drops you inside the container, and the prompt changes to show the container ID as the hostname.

---

### Options Worth Knowing

| Option | Meaning | Related Dockerfile instruction |
|--------|---------|--------------------------------|
| `-d` | Detached, runs in the background | |
| `-it` | Interactive with a terminal | |
| `-v` | Mounts a host file or directory into the container | `VOLUME` |
| `-p host:container` | Publishes a container port on the host | `EXPOSE` |
| `--rm` | Deletes the container when it finishes | |
| `--name` | A readable name instead of two random words | |

Other options choose the network, set environment variables and add or remove Linux capabilities.

---

### Listing Containers

`docker ps` shows running containers with their ID, command, creation time, uptime, ports and name. `docker ps -a` includes stopped ones.

---

### Q1: Run a container interactively?

docker run -it

### Q2: Run a container detached?

docker run -d

### Q3: Run a web server bound to port 80?

docker run -p 80:80

> [!NOTE]
> **Explanation:** The first number is the host port and the second is the port inside the container.

### Q4: List running containers?

docker ps

### Q5: List all containers, stopped included?

docker ps -a

---

### Insight

> [!TIP]
> The run options decide how far a container can reach into its host

---

### Common Struggles

> [!WARNING]
> - Swapping the two sides of `-p`
> - Looking for a finished container with `docker ps` and no `-a`

---

## Task 4: Intro to Dockerfiles

**Room Objective:**  
Build your own image from a text file of instructions.

---

### Key Learning

A **Dockerfile** is an instruction manual that `docker build` turns into an image.

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Base image, the first instruction |
| `RUN` | Runs a command during the build, creating a layer |
| `COPY` | Copies files from the host into the image |
| `WORKDIR` | Sets the working directory |
| `CMD` | Command run when the container starts |
| `EXPOSE` | Documents which port should be published |

---

### Building

`docker build -t helloworld .` names the image with `-t` and takes the Dockerfile from the current directory, which is what the dot means. The base image is downloaded too, so both appear in `docker image ls`.

The room then grows the file into an Apache web server: start from Ubuntu 22.04, install `apache2`, expose port 80 and start the service. Containers have no service manager by design, because one container should run one application.

---

### Keeping Images Small

- Install only what is needed
- Delete package caches and documentation
- Start from a minimal base such as Alpine (a few megabytes)
- Reduce layers by chaining related commands in one `RUN`

```mermaid
flowchart TB
    subgraph Before["Five layers"]
        direction TB
        a1[FROM] --> a2[RUN update] --> a3[RUN upgrade] --> a4[RUN install] --> a5[RUN clean]
    end
    subgraph After["Two layers"]
        direction TB
        b1[FROM] --> b2["RUN update && upgrade && install && clean"]
    end
    classDef slow fill:#d1242f,stroke:#82071e,color:#ffffff
    classDef fast fill:#2ea44f,stroke:#165c2b,color:#ffffff
    class a1,a2,a3,a4,a5 slow
    class b1,b2 fast
```

---

### Q1: Instruction for the base image?

FROM

### Q2: Instruction that runs a command?

RUN

### Q3: Docker command that builds from a Dockerfile?

build

### Q4: Argument that names the image?

-t

> [!NOTE]
> **Explanation:** `-t` stands for tag, so `-t name:version` sets both.

---

### Insight

> [!TIP]
> Deleting a file in a later layer does not remove it from the earlier one, so a secret copied into an image stays in it

---

### Common Struggles

> [!WARNING]
> - Expecting commands like `ping` or `curl` in a minimal base image
> - Cleaning caches in a separate `RUN`, which saves no space

---

## Task 5: Intro to Docker Compose

**Room Objective:**  
Run several containers that work together.

---

### Key Learning

Real applications need more than one service, for example a web server and a database. **Docker Compose** describes them in one `docker-compose.yml` file and starts them as a single service. It is installed separately in the room's setup.

---

### Commands

| Command | Effect |
|---------|--------|
| `up` | Creates, builds and starts the containers |
| `start` | Starts containers that are already built |
| `stop` | Stops without deleting |
| `down` | Stops and deletes |
| `build` | Builds without starting |

---

### The Example Application

An online shop: an Apache web server built from a local Dockerfile and a MySQL database from a published image, joined by a network called `ecommerce`.

```mermaid
flowchart LR
    U([Visitor]) -->|port 80| W
    subgraph NET["network: ecommerce"]
        W["web<br/>built from ./web"] <-->|private| D[("database<br/>mysql image")]
    end
    classDef edge fill:#bf8700,stroke:#7d5800,color:#ffffff
    classDef app fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    class U edge
    class W,D app
```

Only the web server publishes a port. The database is reachable by its neighbour and not from outside.

---

### The Compose File

YAML depends on consistent indentation. The main keys are `services`, then per service `build` or `image`, `ports`, `volumes`, `environment` and `networks`. The room notes that `environment` is not a safe place for secrets, since the values are readable by anyone who can read the file or inspect the container.

> [!CAUTION]
> **Study note:** the room's file starts with a `version` line. Current Compose releases ignore it and warn that it is obsolete.

---

### Q1: Argument that starts the containers?

up

### Q2: Argument that deletes them?

down

### Q3: Name of the file Compose reads?

docker-compose.yml

---

### Insight

> [!TIP]
> A Compose file is also documentation: it shows every port, mount and secret a stack uses

---

### Common Struggles

> [!WARNING]
> - Mixing tabs and spaces in YAML
> - Confusing `stop` with `down`

---

## Task 6: Intro to the Docker Socket

**Room Objective:**  
Understand what happens when you type a Docker command.

---

### Key Learning

Docker installs a **client** and a **server** (the daemon). They talk over a **socket**, a form of **Inter-Process Communication (IPC)**, which can be a file or a network connection. The server is effectively an **API**.

```mermaid
sequenceDiagram
    participant You
    participant CLI as Docker client
    participant Sock as Socket
    participant D as Docker daemon
    You->>CLI: docker run helloworld
    CLI->>Sock: API request
    Sock->>D: create and start container
    D-->>CLI: container ID and output
    CLI-->>You: result
```

---

### Why This Matters

Because it is an API, other tools can send it requests too (the room shows an API client listing images). The daemon can also be set to accept commands over the network. If that is badly configured, a stranger can start, stop and enter containers, and the daemon normally runs as root.

---

### Q1: What does IPC stand for?

Interprocess Communication

### Q2: What technology is the Docker server equivalent to?

API

---

### Insight

> [!TIP]
> Access to the Docker socket is access to the host

---

### Common Struggles

> [!WARNING]
> - Treating membership of the `docker` group as a minor permission

---

## Task 7: Practical

**Room Objective:**  
Use the commands on the lab machine.

---

### Key Learning

Find what is already running with `docker ps`, then start the supplied web server image with port 80 published and browse to it.

---

### Q1: Name of the running container?

CloudIsland

### Q2: Flag from the web server?

THM{WEBSERVER_CONTAINER}

> [!NOTE]
> **Explanation:** The page is only reachable once the container's port is published with `-p 80:80`.

---

# Tools / Technologies Introduced

- Docker Engine, Docker CLI
- Dockerfile
- Docker Compose
- Docker Hub

---

# Cheat Sheet

| Goal | Command |
|------|---------|
| Download an image | `docker pull name:tag` |
| List / remove images | `docker image ls`, `docker image rm name:tag` |
| Run in background on port 80 | `docker run -d -p 80:80 name` |
| Shell in a new container | `docker run -it name /bin/sh` |
| All containers | `docker ps -a` |
| Build | `docker build -t name .` |
| Start / remove a stack | `docker compose up`, `docker compose down` |

---

# Reflection

The commands are short, and each option widens or narrows what a container can touch. That is the part to carry into the hardening room.

### From a SOC / DFIR POV

> [!IMPORTANT]
> - Record who can reach the Docker socket or is in the `docker` group
> - Alert on a daemon listening on a network port
> - Note image digests during an investigation, since tags can be moved
> - Collect `docker ps -a` output early, as stopped containers still hold evidence until removed
