# TryHackMe Room: Virtualization and Containers

**Path:** Security Engineer  
**Status:** Completed  

---

# Summary

Hypervisors, Docker and Kubernetes.

---

## Tasks 2-4: Concepts

**Q:** Is scalability a main benefit?  
**Answer:** `Y`  
**Why:** Easy to add VMs.

**Q:** Name for a lab machine's OS?  
**Answer:** `guest OS`  
**Why:** Runs on a host.

**Q:** VirtualBox hypervisor type?  
**Answer:** `type 2`  
**Why:** Runs on an OS.

**Q:** Other name for type 1?  
**Answer:** `bare metal hypervisors`  
**Why:** Runs on hardware.

**Q:** Are containers fully abstracted from the host?  
**Answer:** `N`  
**Why:** They share the kernel.

---

## Tasks 5-6: Docker and Kubernetes

**Q:** Container flag?  
**Answer:** `THM{this_is_running_in_docker}`  
**Why:** Web page.

**Q:** Running pods?  
**Answer:** `1`  
**Why:** kubectl.

**Q:** System pods?  
**Answer:** `7`  
**Why:** kubectl.

**Q:** Pod name?  
**Answer:** `hello-tryhackme-66c4d4d69d-gb9nz`  
**Why:** kubectl.

**Q:** Deployment name?  
**Answer:** `hello-tryhackme`  
**Why:** kubectl.

**Q:** Service port?  
**Answer:** `443`  
**Why:** kubectl.

**Q:** Replica sets?  
**Answer:** `1`  
**Why:** kubectl.

**Q:** Replica set name?  
**Answer:** `hello-tryhackme-66c4d4d69d`  
**Why:** kubectl.

**Q:** Delete the deployment?  
**Answer:** `kubectl delete deployment hello-tryhackme`  
**Why:** Command.
