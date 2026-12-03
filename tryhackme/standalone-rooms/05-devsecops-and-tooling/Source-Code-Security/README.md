# TryHackMe Room: Source Code Security

**Path:** Stand-alone room (DevSecOps)  
**Module Type:** Hands-on with GitLab  
**Difficulty:** Medium  
**Status:** Completed  

---

# Summary

Version control and Git, hosted platforms with CI/CD, and the most common failure around them: credentials left in code. The exercise replaces hard-coded secrets in a Go project with environment variables managed by the platform.

---

# Rooms in This Module

| Order | Section | Primary Focus | Status |
|------|---------|---------------|--------|
| 1-2 | Introduction, Git history | Background | ✔ |
| 3 | Version control | Centralised vs distributed | ✔ |
| 4 | Cloud version control | GitHub, GitLab | ✔ |
| 5 | Credential hygiene | Risks and fixes | ✔ |
| 6 | Branching | Commands | ✔ |
| 7 | USCSS Nostromo | Remove hard-coded secrets | ✔ |
| 8 | Secret management | Platform variables | ✔ |

---

# Key Concepts Covered (Module-Level)

- Repository and working copy
- Snapshots, commits and branches
- CI/CD pipelines and runners
- Secret sprawl
- Environment variables and secret managers

---

# Room Notes & Task Breakdown

---

## Tasks 1-2: Introduction and Git

### Key Learning

Linus Torvalds wrote Git in 2005 after the kernel lost access to BitKeeper. It is fast, open-source and protects history with hashing.

---

### Aim of the Room

Understand version control, why it matters in DevSecOps, practise Git and protect the codebase. Other systems exist, but Git is the focus because of its adoption.

---

### Git History

Linux kernel work from 1991 to 2002 passed around patches and archive files, then used the BitKeeper distributed system from 2002. In 2005 the relationship with its creator broke down and the community lost access, so Torvalds began Git and released it in April 2005. It aimed at large distributed development with easy merging, drawing on BitKeeper, Subversion and Monotone. The room lists its benefits as open source, performance from tracking content rather than file names, hashing that protects code and history, and wide adoption.

---

### Q1: When was Git released?

2005

### Q2: Kernel's earlier DVCS?

BitKeeper

---

## Task 3: Version Control Concepts

### Key Learning

Developers edit a working copy and commit to a repository. Centralised systems have one repository; distributed ones give each user a full copy to push from.

---

### Trade-offs

Centralised control makes updates immediately visible. Distributed systems are faster, tolerate failures better and are harder to learn.

---

### Working Copy and Repository

The repository is the record of changes; the working copy is a private place to edit. Nothing affects colleagues until it is committed and, in a distributed system, pushed.

---

### Q1: What type is Git?

Distributed

---

## Task 4: Cloud Based Version Control

### Key Learning

GitHub (Actions workflows) and GitLab (built-in CI/CD with runners) host code and automate build, test and deploy.

---

### Pipelines Live Beside the Code

Both platforms can build and deploy automatically from events such as a push. GitLab uses runners to execute jobs, which makes the runner and its permissions part of the attack surface.

---

### Choosing a Platform

GitHub is described as the dominant host with code review and Actions workflows; GitLab as an all-in-one product with built-in CI/CD, container registry and Kubernetes deployment, which is the one used through this path.

---

### Platform Features That Carry Risk

GitHub Actions workflows react to events such as a push, a new issue or a release. GitLab includes CI/CD, a container registry, Kubernetes deployment and static page hosting. Each convenience is something that runs or publishes automatically, so permission to trigger it matters.

---

### Q1: When was GitHub founded?

2007

### Q2: Where is code stored?

Repositories

---

## Task 5: Insufficient Credential Hygiene

### Key Learning

Secrets leak through repositories, build logs, container layers and lack of rotation. Apply least privilege, do not share credentials across contexts, prefer temporary ones, restrict where they work, scan commits and keep them out of output and artefacts.

---

### Environment Variables Are a Start

They keep values out of source, but anyone who can read the process environment or print it in a build log can still obtain them. Limit access, rotate, monitor changes and consider a secrets manager.

---

### Where Secrets Hide

Beyond source files: console output of builds, image layers, compiled artefacts and stale credentials nobody rotated. Detection can sit in the editor, at commit time and in periodic repository scans.

---

### Rules for a Credential's Whole Life

Create it with only the rights it needs, use it in one context, restrict where it works, prefer short lifetimes, rotate what must be static and find stale ones. Sharing one credential across contexts destroys accountability, since logs can no longer say who used it.

---

### Q1: Solution to use secrets without revealing them?

Environment variables

### Q2: Do environment variables make you safe from compromise?

No

---

## Task 6: Git Branches

### Key Learning

```bash
git clone <url>
git branch -a
git checkout -b <branch>
git add <file>
git commit -m "message"
git push -u origin <branch>
```

Git stores snapshots; branches are lightweight lines of development.

---

### How Git Stores Work

Each commit records a snapshot with author, message and parent pointers. Branches are cheap pointers, so frequent branching and merging is normal, and old commits remain reachable.

---

### Local and Remote Branches

Fetching updates your view of the remote without changing your work. Listing with the `-r` option shows remote-tracking branches and `-a` shows both. Staging selects what goes into the next commit, the commit records it with a message, and the push publishes it.

---

### Q1: Isolated lines of development?

Branches

### Q2: Name for the repository cloned from?

origin

### Q3: Command to copy a remote repository?

git clone

---

## Task 7: USCSS Nostromo

**Room Objective:** Credentials were hard-coded in `nostromo.go`. Replace them with `os.Getenv` reads, on a branch, and push.

---

### The Change Made

The program reads names such as the API URL, user name and password from the environment, so rotating them needs no code change.

---

### Doing the Change Safely

The exercise works on a separate branch, so the fix can be reviewed before it is merged. An SSH key pair is the alternative to password login for cloning; only the public half is added to the platform, and a passphrase protects the private half.

---

### Q1: Package needed for os.getenv?

os

### Q2: Hidden flag?

THM-3LL3N-RIPL3Y

### Insight

Removing a secret in a new commit leaves it in history. The credential must also be rotated.

---

## Task 8: Secret Management

### Key Learning

In GitLab, add variables under Settings, CI/CD, Variables and mark them protected (and masked where supported). `.gitlab-ci.yml` defines pipeline jobs.

---

### Why a Manager and Not Only Variables

Central secret management adds controlled storage, access restriction and auditability. Protected variables are only exposed to protected branches or tags, which stops an arbitrary branch pipeline from printing them.

---

### Auditing Secrets

Poor secret management leaves both security gaps and no reliable record of who holds what. The pipeline definition file in the project describes jobs even though none run in this exercise.

---

### Q1: Hidden flag?

THM_S3CUr3_4L13NS

### Q2: What else is needed besides environment variables?

Secret management

### Q3: File configuring CI/CD jobs?

.gitlab-ci.yml

---

# Tools / Technologies Introduced

- Git, GitHub Actions, GitLab CI/CD

---

# Cheat Sheet

| Leak point | Control |
|------------|---------|
| Source | Pre-commit and repository scanning |
| Logs | Masking |
| Images | Never bake secrets into layers |
| Age | Rotation |

---

# Reflection

The CI configuration is code that runs with secrets, so who can edit it matters as much as the secrets.

### From a SOC / DFIR POV

- On a leaked key: revoke first, then review its usage logs
- Alert on pipeline definition changes and new runners
