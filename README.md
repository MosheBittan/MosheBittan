# Moshe Bittan · DevOps Project Portfolio

Final end-to-end project for the John Bryce DevOps course (June 2026 cohort):
**Docker → CI/CD → GitOps with Argo CD → Terraform on AWS**

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)
![Kubernetes](https://img.shields.io/badge/K3s-FFC61C?logo=k3s&logoColor=black)
![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?logo=argo&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)

A self-contained CI/CD, GitOps and observability lab on AWS that comes up with a **single `terraform apply`**.
Terraform creates an EC2 instance whose user data installs K3s, Argo CD, Jenkins (configured as code) and a
Prometheus / Grafana / Loki / Alloy monitoring stack. Tokens and admin passwords stay in AWS SSM Parameter Store,
never in the Terraform state.

A push to the application repo is built with rootless BuildKit, pushed to Docker Hub with a git-SHA tag,
and written as the new `image.tag` in the GitOps repo, where Argo CD deploys it through a generic Helm chart.

![Architecture](https://raw.githubusercontent.com/MosheBittan/terraform-k3s-cicd-lab/main/docs/architecture.svg)

---

## Repositories

| Repo | What it holds |
|---|---|
| [hello-app](https://github.com/MosheBittan/hello-app) | Application: `index.html`, `Dockerfile`, `Jenkinsfile` |
| [hello-app-gitops](https://github.com/MosheBittan/hello-app-gitops) | Desired state: a generic Helm chart (`charts/web-app`) + one values file per app |
| [terraform-k3s-cicd-lab](https://github.com/MosheBittan/terraform-k3s-cicd-lab) | Infrastructure: EC2, IAM, SSM, security group and the cluster bootstrap |

**Why a separate GitOps repo?** Jenkins commits the new image tag there. If the manifests lived in the app repo,
every Jenkins commit would trigger another build. It also limits Jenkins' write access to the GitOps repo only.

---

## The four parts

### 01 · Containerization
- A static "Who Am I · Network Info" page (Hebrew, RTL) showing the visitor's IP, location, browser and connection details.
- Served by a **pinned, non-root** `nginx-unprivileged` image on port 8080.
- Two-line Dockerfile and an allowlist `.dockerignore` (only `index.html` reaches the build context).

```bash
docker build -t hello-app:dev .
docker run --rm -p 8080:8080 hello-app:dev
```

### 02 · CI/CD with Jenkins
- Declarative `Jenkinsfile`; every build runs in an **ephemeral Kubernetes agent pod**.
- Images built with **rootless BuildKit**: no Docker daemon, no privileged container.
- Tagged with the **short git SHA**, so every running image traces back to its commit.
- The pipeline updates only `apps/$APP_NAME/values.yaml` in the GitOps repo and fails the build if the tag was not written.
- Job defined as code (Job DSL + `pollSCM`); credentials defined as code (JCasC) from Kubernetes Secrets fed by SSM.
- Reusable: the image name, values file and commit message all derive from one `APP_NAME` variable.

### 03 · GitOps with Argo CD
- `charts/web-app`: a generic chart for any stateless web app, with a security baseline apps cannot override
  (`runAsNonRoot`, no privilege escalation, all capabilities dropped, `RuntimeDefault` seccomp, probes, resource limits).
- `apps/hello-app/values.yaml`: only the overrides (3 replicas, image, NodePort 30082).
- An Argo CD `Application`, applied by the Terraform bootstrap, syncs it automatically with **prune** and **selfHeal**.
- Rollback = `git revert`.

### 04 · Terraform on AWS
- EC2 `builder` (`m7i-flex.large`, us-east-1) with an IAM role that can read only the token parameters and write only the admin passwords.
- Security group: SSH and NodePorts **only from my current IP** (looked up at plan time).
- Admin passwords in SSM SecureString with `ignore_changes`, so the real values never enter the state.
- Outputs: public IP, SSH command, service URLs and the commands that read the passwords.

| Service | Port |
|---|---|
| Argo CD | 30443 |
| Jenkins | 30081 |
| hello-app | 30082 |
| Grafana | 30083 |

---

## Quick start

```bash
git clone https://github.com/MosheBittan/terraform-k3s-cicd-lab.git
cd terraform-k3s-cicd-lab
# Prerequisites (Docker Hub / GitHub tokens in SSM, SSH key) are in the repo README
terraform init
terraform apply
terraform output urls
```

Release flow: push to `hello-app` → Jenkins builds within about 2 minutes → Argo CD deploys the new tag.

---

## Highlights

- ✅ One `terraform apply` bootstraps K3s, Argo CD, Jenkins and monitoring, with pinned Helm chart versions
- ✅ Secrets flow SSM → Kubernetes Secrets → JCasC; generated passwords go back to SSM, never to state
- ✅ Rootless builds, non-root containers, hardened pod security baseline
- ✅ Custom Grafana "Lab Overview" dashboard provisioned as code, logs collected by Alloy into Loki
