# MyApp CI/CD Deployment Lab

A hands-on DevOps project demonstrating different deployment approaches for the same containerized application.

The goal is to understand and implement the complete application delivery lifecycle:

```text
code
→ build
→ artifact
→ authenticate
→ deploy
→ verify
→ rollback
```

---

## Deployment Paths

### 1. AWS EC2 + Docker Compose ✅

A complete CI/CD pipeline for deploying the application to AWS EC2.

```text
Developer
   │
   │ git push
   ▼
GitHub Repository
   │
   ▼
GitHub Actions
   │
   ├── Build Docker image
   ├── Tag image with Git commit SHA
   └── Push image to GHCR
   │
   ▼
GitHub OIDC
   │
   ▼
AWS IAM / STS
   │
   ▼
AWS Systems Manager
   │
   ▼
AWS EC2
   │
   ▼
Docker Compose
   │
   ▼
MyApp
```

The complete deployment lifecycle was tested:

```text
MyApp v1
    ↓
code change
    ↓
git push
    ↓
automatic CI/CD
    ↓
MyApp v2
    ↓
rollback by image SHA
    ↓
MyApp v1
```

### 2. Proxmox + K3s + Argo CD 🚧

The second deployment path uses Kubernetes and GitOps.

```text
Developer
   │
   │ git push
   ▼
GitHub Actions
   │
   ├── Build Docker image
   └── Push image to GHCR
   │
   ▼
Git Repository
   │
   ▼
Argo CD
   │
   ▼
K3s Cluster
   │
   ▼
Proxmox
   │
   ▼
MyApp
```

This deployment path is currently being developed and documented.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Demo application |
| Docker | Application container |
| Docker Compose | Application runtime on EC2 |
| GitHub Actions | CI/CD automation |
| GitHub Container Registry | Docker image registry |
| GitHub OIDC | GitHub → AWS authentication |
| AWS IAM / STS | Temporary AWS authorization |
| AWS Systems Manager | Remote deployment execution |
| AWS EC2 | Cloud deployment server |
| Kubernetes / K3s | Kubernetes deployment path |
| Argo CD | GitOps continuous delivery |
| Proxmox | K3s infrastructure |

---

## Repository Structure

```text
.
├── app.py
├── Dockerfile
├── compose.yaml
├── .github/
│   └── workflows/
│       ├── deploy-compose.yml
│       └── deploy-k3s.yml
└── k8s/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

The AWS EC2 + Docker Compose deployment path is complete.

The K3s manifests and workflow belong to the Kubernetes deployment path.

---

# AWS EC2 + Docker Compose CI/CD

## CI — Build and Publish

Every push to `main` starts GitHub Actions.

The CI stage:

```text
GitHub Repository
      ↓
Dockerfile
      ↓
Docker build
      ↓
Docker image
      ↓
latest + Git SHA
      ↓
GHCR
```

GitHub Actions:

1. Checks out the repository
2. Authenticates to GHCR
3. Builds the Docker image
4. Tags the image with `latest` and the Git commit SHA
5. Pushes both tags to GHCR

Example:

```text
ghcr.io/kravtmk/myapp-deploy-lab:latest
ghcr.io/kravtmk/myapp-deploy-lab:<git-sha>
```

The Docker image is the artifact produced by CI.

---

## CD — Deploy to AWS

After the image is published, GitHub Actions authenticates to AWS using OIDC.

```text
GitHub Actions
      ↓
OIDC token
      ↓
AWS STS
      ↓
temporary credentials
      ↓
AWS Systems Manager
      ↓
EC2
```

AWS Systems Manager executes the deployment on EC2:

```bash
docker compose pull
docker compose up -d
```

The EC2 server does not build the application.

It pulls and runs the artifact produced by CI.

No SSH connection from the GitHub-hosted runner to EC2 is required.

---

## Image Versioning

Every build creates an immutable image tagged with the Git commit SHA.

Deployment uses:

```env
IMAGE_TAG=<git-sha>
```

This creates a direct relationship:

```text
Git commit SHA
      =
Docker image tag
      =
Deployed version
```

`latest` identifies the newest image, while the Git SHA identifies one exact application version.

---

## Rollback

Previous Docker images remain available in GHCR.

Rollback selects an already existing image:

```env
IMAGE_TAG=<previous-git-sha>
```

Then Docker Compose deploys it:

```bash
docker compose pull
docker compose up -d
```

Flow:

```text
MyApp v2
    ↓
select previous Git SHA
    ↓
Docker Compose
    ↓
existing GHCR artifact
    ↓
MyApp v1
```

The application does not need to be rebuilt during rollback.

---

## Security Decisions

### GitHub OIDC

GitHub Actions authenticates to AWS using:

```text
GitHub OIDC
      ↓
AWS STS
      ↓
temporary credentials
```

No long-lived:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

is required in GitHub Secrets.

### Restricted IAM Trust

The AWS deployment role is restricted to the expected GitHub repository and `main` branch.

### Least Privilege

The GitHub deployment role receives only the AWS permissions required for the SSM deployment.

The EC2 instance uses a separate IAM role for Systems Manager.

```text
GitHub Deployment Role
        ↓
send SSM deployment command

EC2 SSM Role
        ↓
communicate with Systems Manager
```

### No Public SSH for CI/CD

GitHub Actions does not require SSH access to EC2.

Administrative SSH can remain restricted to:

```text
MY_IP/32
```

instead of:

```text
0.0.0.0/0
```

### Immutable Deployments

Git SHA image tags provide:

```text
traceability
+
repeatability
+
predictable rollback
```

---

## Verification

The deployed application can be verified on EC2:

```bash
docker compose ps
curl http://localhost:8000
```

The deployed image can also be checked against the current `.env`:

```bash
cat .env
docker compose ps
```

Expected relationship:

```text
Git SHA
   ↓
GHCR image
   ↓
IMAGE_TAG
   ↓
running container
```

The complete v1 → v2 → rollback cycle was tested:

```text
MyApp Docker v1
        ↓
     git push
        ↓
MyApp Docker v2
        ↓
 rollback by SHA
        ↓
MyApp Docker v1
```

---

## Detailed Engineering Notes

The complete step-by-step implementation is documented in my **Engineer-Knowledge** repository.

It includes:

- AWS EC2 preparation
- manual and Ansible server configuration paths
- Docker and Docker Compose
- GitHub Actions
- GHCR
- GitHub OIDC
- AWS IAM and least privilege
- AWS Systems Manager
- OIDC troubleshooting
- deployment verification
- rollback by Git SHA

**AWS EC2 + Docker Compose CI/CD runbook:**

https://github.com/Kravtmk/Engineer-Knowledge/tree/main/10.Projects/deploy_CI_CD_AWS_GitHub_Actions_docker-compose

---

## Project Result

Completed AWS deployment path:

```text
Application        ✅
Docker             ✅
Docker Compose     ✅
GitHub Actions CI  ✅
GHCR               ✅
GitHub OIDC        ✅
AWS IAM / STS      ✅
AWS SSM            ✅
EC2 deployment     ✅
v1 → v2            ✅
Rollback by SHA    ✅
```

Kubernetes / GitOps path:

```text
K3s + Argo CD      🚧
```

The main goal of this lab is not only to make the application run.

It is to understand how the complete delivery system connects:

```text
application
→ container
→ registry
→ CI
→ authentication
→ infrastructure
→ CD
→ verification
→ rollback
```