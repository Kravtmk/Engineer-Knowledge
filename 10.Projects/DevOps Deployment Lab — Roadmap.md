## 🎯 What We Are Building in Proxmox

We are not simply practicing Proxmox.

We are building a small production-like pipeline:

```text
Developer
    │
    │ git push
    ▼
GitHub
    │
    ▼
GitHub Actions       ← CI/CD
    │
    │ build/test
    ▼
Docker Image
    │
    ▼
Our infrastructure
    │
    ▼
whoami-app
    │
    ├── reachable
    ├── logs
    ├── healthcheck
    └── monitoring
```

The underlying infrastructure gradually evolves into:

```text
Proxmox
   │
Terraform
   │
   ▼
Linux VM
   │
Ansible
   │
   ▼
Configuration
   │
   ▼
K3s
   │
   ▼
whoami-app
```

## Learning Objectives

The goal is not to learn Proxmox alone.

The goal is to master the complete application lifecycle:

> Code → Build → Deploy → Run → Observe → Break → Troubleshoot → Recover

This is practical DevOps engineering.

## CI/CD #1 — whoami-app

The initial objective is to achieve the following:

```text
git push
   ↓
GitHub Actions
   ↓
Workflow starts
   ↓
Application is tested/built
   ↓
🟢 SUCCESS
```

**STOP.**

No deployment at this stage.

---

## Project Milestones

- M1 — Configure GitHub Actions
    
- M2 — Build a Docker image
    
- M3 — Push the image to a container registry
    
- M4 — Deploy whoami-app
    
- M5 — Deploy to K3s
    
- M6 — Configure health checks
    
- M7 — Implement Prometheus and Grafana
    
- M8 — Simulate a failure
    
- M9 — Diagnose and recover
    
- M10 — Document the architecture
    

## Core Engineering Principle

Do not simply deploy applications.

Learn how to build, operate, observe, troubleshoot, and recover infrastructure.