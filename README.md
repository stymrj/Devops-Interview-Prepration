<div align="center">

# 🚀 DevOps Interview Preparation

### 112 deep-dive guides · 1,300+ interview questions · 111 hands-on labs · 111 cheat sheets

**DevOps & SRE interview questions with answers written exactly how you should speak them in the room** — Kubernetes, AWS, Terraform, Docker, CI/CD, Linux, GitOps, Prometheus, system design and production debugging.

[![GitHub stars](https://img.shields.io/github/stars/stymrj/Devops-Interview-Prepration?style=for-the-badge&logo=github&color=yellow)](https://github.com/stymrj/Devops-Interview-Prepration/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/stymrj/Devops-Interview-Prepration?style=for-the-badge&logo=github&color=blue)](https://github.com/stymrj/Devops-Interview-Prepration/forks)
[![Last commit](https://img.shields.io/github/last-commit/stymrj/Devops-Interview-Prepration?style=for-the-badge&color=green)](https://github.com/stymrj/Devops-Interview-Prepration/commits/main)
[![Guides](https://img.shields.io/badge/guides-112-orange?style=for-the-badge)](#-full-index--all-112-guides)

**⭐ Star this repo to bookmark it for your interview prep — a new guide is published every day.**

</div>

---

## 🎯 Why this repo?

Most interview prep gives you one-line definitions. Interviews don't work like that — the interviewer asks a follow-up, then a production scenario, then *"what would you do if this breaks at 3 AM?"*

Every guide here is built for that reality:

| | |
|---|---|
| 🗣️ **Spoken answers** | Each question has a **"How to Answer"** section — 3–6 conversational sentences you can say out loud, not memorise from a textbook |
| 💻 **Real commands & code** | Short, practical snippets for every concept — the exact commands you'd run in production |
| 🧪 **Hands-on lab** | 111 labs with 8–10 exercises each, so you *do* it instead of just reading it |
| 📋 **Cheat sheet** | One-page revision sheet per topic for the night before your interview |
| 🔥 **Production scenarios** | Outage triage, incident response, scaling failures, cost blow-ups — the rounds that actually decide offers |

## 🗺️ Start here — pick your path

**🌱 Fresher / 0–1 year** → [Linux Fundamentals](linux-system-admin/01-linux-fundamentals-for-devops.md) → [Git Fundamentals](version-control/07-git-fundamentals-daily-workflow.md) → [Docker Deep Dive](containers/15-docker-deep-dive.md) → [Kubernetes Architecture](kubernetes/20-kubernetes-architecture.md) → [CI/CD Concepts](ci-cd/28-cicd-concepts-pipeline-design.md) → [Terraform Basics](infrastructure-as-code/33-terraform-basics.md) → [AWS Fundamentals & IAM](cloud-aws/38-aws-fundamentals-iam-deep-dive.md)

**⚙️ 1–3 years / switching jobs** → [Troubleshooting Kubernetes](kubernetes/27-troubleshooting-kubernetes.md) → [ArgoCD & GitOps](ci-cd/32-argocd-gitops-principles.md) → [Prometheus & PromQL](monitoring-logging/45-prometheus-promql.md) → [VPC Deep Dive](cloud-aws/40-vpc-subnets-route-tables-nat-security-groups.md) → [DevSecOps](networking-security/50-devsecops.md) → [Live Outage Triage](mock-interviews/57-live-outage-triage-scenarios.md)

**🏆 Senior / SRE / platform roles** → [Service Mesh](advanced-topics/59-service-mesh-deep-dive.md) → [GitOps at Scale](advanced-topics/65-gitops-at-scale.md) → [Kubernetes Scheduler](advanced-topics/87-kubernetes-scheduler-deep-dive.md) → [eBPF Observability](advanced-topics/89-ebpf-kernel-level-observability.md) → [Zero-Downtime DB Migrations](advanced-topics/92-zero-downtime-database-migrations.md) → [DevOps System Design](mock-interviews/58-devops-system-design-round.md)

## ⏱️ 7-day crash plan

| Day | Focus | Guides |
|---|---|---|
| 1 | Linux + Git | 01–10 |
| 2 | Docker + Kubernetes basics | 15–23 |
| 3 | Kubernetes advanced + Helm | 24–27, 76, 78, 87 |
| 4 | CI/CD + GitOps | 28–32, 60, 65, 85 |
| 5 | Terraform + AWS | 33–44, 66 |
| 6 | Monitoring, security, networking | 45–53, 62, 70, 72 |
| 7 | Scenarios + system design + behavioural | 54–58, 69, 73 |

## 📚 Subjects

| # | Subject | Guides |
|---|---------|--------|
| 1 | [Linux & System Administration](linux-system-admin/) | 6/6 |
| 2 | [Git & Version Control](version-control/) | 4/4 |
| 3 | [Core Concepts (DevOps/SRE)](core-concepts/) | 4/4 |
| 4 | [Containers (Docker)](containers/) | 5/5 |
| 5 | [Kubernetes](kubernetes/) | 8/8 |
| 6 | [CI/CD](ci-cd/) | 5/5 |
| 7 | [Infrastructure as Code](infrastructure-as-code/) | 5/5 |
| 8 | [Cloud (AWS)](cloud-aws/) | 7/7 |
| 9 | [Monitoring & Logging](monitoring-logging/) | 4/4 |
| 10 | [Networking & Security](networking-security/) | 5/5 |
| 11 | [Best Practices](best-practices/) | 3/3 |
| 12 | [Mock Interviews](mock-interviews/) | 2/2 |
| 13 | [Advanced Topics](advanced-topics/) | 54/54 |


## 📖 Full index — all 112 guides

<details>
<summary><b>Click to expand the complete list (guide + lab + cheat sheet for every topic)</b></summary>

A new guide lands here every day. Progress so far:

- [x] 01 — [Linux Fundamentals for DevOps](linux-system-admin/01-linux-fundamentals-for-devops.md)
- [x] 02 — [Filesystem Hierarchy & Permissions](linux-system-admin/02-filesystem-hierarchy-permissions.md) (+ [hands-on lab](linux-system-admin/labs/02-filesystem-permissions-lab.md), [cheat sheet](linux-system-admin/cheat-sheets/02-filesystem-permissions-cheatsheet.md))
- [x] 03 — [Process Management & systemd](linux-system-admin/03-process-management-systemd.md) (+ [hands-on lab](linux-system-admin/labs/03-process-management-systemd-lab.md), [cheat sheet](linux-system-admin/cheat-sheets/03-process-management-systemd-cheatsheet.md))
- [x] 04 — [Networking on Linux](linux-system-admin/04-networking-on-linux.md) (+ [hands-on lab](linux-system-admin/labs/04-networking-on-linux-lab.md), [cheat sheet](linux-system-admin/cheat-sheets/04-networking-on-linux-cheatsheet.md))
- [x] 05 — [Bash Scripting for DevOps](linux-system-admin/05-bash-scripting-for-devops.md) (+ [hands-on lab](linux-system-admin/labs/05-bash-scripting-for-devops-lab.md), [cheat sheet](linux-system-admin/cheat-sheets/05-bash-scripting-for-devops-cheatsheet.md))
- [x] 06 — [Text Processing & Log Analysis](linux-system-admin/06-text-processing-log-analysis.md) (+ [hands-on lab](linux-system-admin/labs/06-text-processing-log-analysis-lab.md), [cheat sheet](linux-system-admin/cheat-sheets/06-text-processing-log-analysis-cheatsheet.md))
- [x] 07 — [Git Fundamentals & Daily Workflow](version-control/07-git-fundamentals-daily-workflow.md) (+ [hands-on lab](version-control/labs/07-git-fundamentals-lab.md), [cheat sheet](version-control/cheat-sheets/07-git-fundamentals-cheatsheet.md))
- [x] 08 — [Branching Strategies](version-control/08-git-branching-strategies.md) (+ [hands-on lab](version-control/labs/08-git-branching-strategies-lab.md), [cheat sheet](version-control/cheat-sheets/08-git-branching-strategies-cheatsheet.md))
- [x] 09 — [Git Internals](version-control/09-git-internals.md) (+ [hands-on lab](version-control/labs/09-git-internals-lab.md), [cheat sheet](version-control/cheat-sheets/09-git-internals-cheatsheet.md))
- [x] 10 — [Advanced Git](version-control/10-advanced-git.md) (+ [hands-on lab](version-control/labs/10-advanced-git-lab.md), [cheat sheet](version-control/cheat-sheets/10-advanced-git-cheatsheet.md))
- [x] 11 — [DevOps & SRE Fundamentals](core-concepts/11-devops-sre-fundamentals.md) (+ [hands-on lab](core-concepts/labs/11-devops-sre-fundamentals-lab.md), [cheat sheet](core-concepts/cheat-sheets/11-devops-sre-fundamentals-cheatsheet.md))
- [x] 12 — [SLI, SLO, SLA & Error Budgets](core-concepts/12-sli-slo-sla-error-budgets.md) (+ [hands-on lab](core-concepts/labs/12-sli-slo-sla-error-budgets-lab.md), [cheat sheet](core-concepts/cheat-sheets/12-sli-slo-sla-error-budgets-cheatsheet.md))
- [x] 13 — [DORA Metrics & Platform Engineering](core-concepts/13-dora-metrics-and-platform-engineering.md) (+ [hands-on lab](core-concepts/labs/13-dora-metrics-and-platform-engineering-lab.md), [cheat sheet](core-concepts/cheat-sheets/13-dora-metrics-and-platform-engineering-cheatsheet.md))
- [x] 14 — [12-Factor App Methodology](core-concepts/14-twelve-factor-app-methodology.md) (+ [hands-on lab](core-concepts/labs/14-twelve-factor-app-methodology-lab.md), [cheat sheet](core-concepts/cheat-sheets/14-twelve-factor-app-methodology-cheatsheet.md))
- [x] 15 — [Docker Deep Dive](containers/15-docker-deep-dive.md) (+ [hands-on lab](containers/labs/15-docker-deep-dive-lab.md), [cheat sheet](containers/cheat-sheets/15-docker-deep-dive-cheatsheet.md))
- [x] 16 — [Dockerfile Best Practices & Multi-Stage Builds](containers/16-dockerfile-best-practices.md) (+ [hands-on lab](containers/labs/16-dockerfile-best-practices-lab.md), [cheat sheet](containers/cheat-sheets/16-dockerfile-best-practices-cheatsheet.md))
- [x] 17 — [Docker Networking](containers/17-docker-networking.md) (+ [hands-on lab](containers/labs/17-docker-networking-lab.md), [cheat sheet](containers/cheat-sheets/17-docker-networking-cheatsheet.md))
- [x] 18 — [Docker Storage & Volumes](containers/18-docker-storage-volumes.md) (+ [hands-on lab](containers/labs/18-docker-storage-volumes-lab.md), [cheat sheet](containers/cheat-sheets/18-docker-storage-volumes-cheatsheet.md))
- [x] 19 — [Docker Compose](containers/19-docker-compose.md) (+ [hands-on lab](containers/labs/19-docker-compose-lab.md), [cheat sheet](containers/cheat-sheets/19-docker-compose-cheatsheet.md))
- [x] 20 — [Kubernetes Architecture](kubernetes/20-kubernetes-architecture.md) (+ [hands-on lab](kubernetes/labs/20-kubernetes-architecture-lab.md), [cheat sheet](kubernetes/cheat-sheets/20-kubernetes-architecture-cheatsheet.md))
- [x] 21 — [Pods, ReplicaSets & Workload Controllers](kubernetes/21-pods-replicasets-workload-controllers.md) (+ [hands-on lab](kubernetes/labs/21-pods-replicasets-workload-controllers-lab.md), [cheat sheet](kubernetes/cheat-sheets/21-pods-replicasets-workload-controllers-cheatsheet.md))
- [x] 22 — [Deployments and Rollout Strategies](kubernetes/22-deployments-rollout-strategies.md) (+ [hands-on lab](kubernetes/labs/22-deployments-rollout-strategies-lab.md), [cheat sheet](kubernetes/cheat-sheets/22-deployments-rollout-strategies-cheatsheet.md))
- [x] 23 — [Services, Ingress & Gateway API](kubernetes/23-services-ingress-gateway-api.md) (+ [hands-on lab](kubernetes/labs/23-services-ingress-gateway-api-lab.md), [cheat sheet](kubernetes/cheat-sheets/23-services-ingress-gateway-api-cheatsheet.md))
- [x] 24 — [ConfigMaps, Secrets & Environment Management](kubernetes/24-configmaps-secrets-environment-management.md) (+ [hands-on lab](kubernetes/labs/24-configmaps-secrets-environment-management-lab.md), [cheat sheet](kubernetes/cheat-sheets/24-configmaps-secrets-environment-management-cheatsheet.md))
- [x] 25 — [Persistent Storage in Kubernetes](kubernetes/25-persistent-storage-in-kubernetes.md) (+ [hands-on lab](kubernetes/labs/25-persistent-storage-in-kubernetes-lab.md), [cheat sheet](kubernetes/cheat-sheets/25-persistent-storage-in-kubernetes-cheatsheet.md))
- [x] 26 — [Helm Charts](kubernetes/26-helm-charts.md) (+ [hands-on lab](kubernetes/labs/26-helm-charts-lab.md), [cheat sheet](kubernetes/cheat-sheets/26-helm-charts-cheatsheet.md))
- [x] 27 — [Troubleshooting Kubernetes](kubernetes/27-troubleshooting-kubernetes.md) (+ [hands-on lab](kubernetes/labs/27-troubleshooting-kubernetes-lab.md), [cheat sheet](kubernetes/cheat-sheets/27-troubleshooting-kubernetes-cheatsheet.md))
- [x] 28 — [CI/CD Concepts & Pipeline Design](ci-cd/28-cicd-concepts-pipeline-design.md) (+ [hands-on lab](ci-cd/labs/28-cicd-concepts-lab.md), [cheat sheet](ci-cd/cheat-sheets/28-cicd-concepts-cheatsheet.md))
- [x] 29 — [Jenkins: Pipelines, Agents & Shared Libraries](ci-cd/29-jenkins-pipelines-agents-shared-libraries.md) (+ [hands-on lab](ci-cd/labs/29-jenkins-lab.md), [cheat sheet](ci-cd/cheat-sheets/29-jenkins-cheatsheet.md))
- [x] 30 — [GitHub Actions](ci-cd/30-github-actions.md) (+ [hands-on lab](ci-cd/labs/30-github-actions-lab.md), [cheat sheet](ci-cd/cheat-sheets/30-github-actions-cheatsheet.md))
- [x] 31 — [GitLab CI](ci-cd/31-gitlab-ci.md) (+ [hands-on lab](ci-cd/labs/31-gitlab-ci-lab.md), [cheat sheet](ci-cd/cheat-sheets/31-gitlab-ci-cheatsheet.md))
- [x] 32 — [ArgoCD & GitOps Principles](ci-cd/32-argocd-gitops-principles.md) (+ [hands-on lab](ci-cd/labs/32-argocd-gitops-principles-lab.md), [cheat sheet](ci-cd/cheat-sheets/32-argocd-gitops-principles-cheatsheet.md))
- [x] 33 — [Terraform Basics](infrastructure-as-code/33-terraform-basics.md) (+ [hands-on lab](infrastructure-as-code/labs/33-terraform-basics-lab.md), [cheat sheet](infrastructure-as-code/cheat-sheets/33-terraform-basics-cheatsheet.md))
- [x] 34 — [Terraform State Management](infrastructure-as-code/34-terraform-state-management.md) (+ [hands-on lab](infrastructure-as-code/labs/34-terraform-state-management-lab.md), [cheat sheet](infrastructure-as-code/cheat-sheets/34-terraform-state-management-cheatsheet.md))
- [x] 35 — [Terraform Modules, Workspaces & Best Practices](infrastructure-as-code/35-terraform-modules-workspaces-best-practices.md) (+ [hands-on lab](infrastructure-as-code/labs/35-terraform-modules-workspaces-best-practices-lab.md), [cheat sheet](infrastructure-as-code/cheat-sheets/35-terraform-modules-workspaces-best-practices-cheatsheet.md))
- [x] 36 — [Ansible (Playbooks, Roles, Inventory)](infrastructure-as-code/36-ansible-playbooks-roles-inventory.md) (+ [hands-on lab](infrastructure-as-code/labs/36-ansible-playbooks-roles-inventory-lab.md), [cheat sheet](infrastructure-as-code/cheat-sheets/36-ansible-playbooks-roles-inventory-cheatsheet.md))
- [x] 37 — [Terragrunt & OpenTofu](infrastructure-as-code/37-terragrunt-opentofu.md) (+ [hands-on lab](infrastructure-as-code/labs/37-terragrunt-opentofu-lab.md), [cheat sheet](infrastructure-as-code/cheat-sheets/37-terragrunt-opentofu-cheatsheet.md))
- [x] 38 — [AWS Fundamentals & IAM Deep Dive](cloud-aws/38-aws-fundamentals-iam-deep-dive.md) (+ [hands-on lab](cloud-aws/labs/38-aws-fundamentals-iam-deep-dive-lab.md), [cheat sheet](cloud-aws/cheat-sheets/38-aws-fundamentals-iam-deep-dive-cheatsheet.md))
- [x] 39 — [EC2 (Instances, AMIs, User Data)](cloud-aws/39-ec2-instances-amis-user-data.md) (+ [hands-on lab](cloud-aws/labs/39-ec2-instances-amis-user-data-lab.md), [cheat sheet](cloud-aws/cheat-sheets/39-ec2-instances-amis-user-data-cheatsheet.md))
- [x] 40 — [VPC (Subnets, Route Tables, NAT, Security Groups)](cloud-aws/40-vpc-subnets-route-tables-nat-security-groups.md) (+ [hands-on lab](cloud-aws/labs/40-vpc-subnets-route-tables-nat-security-groups-lab.md), [cheat sheet](cloud-aws/cheat-sheets/40-vpc-subnets-route-tables-nat-security-groups-cheatsheet.md))
- [x] 41 — [S3 (Storage Classes, Lifecycle, Versioning)](cloud-aws/41-s3-storage-classes-lifecycle-versioning.md) (+ [hands-on lab](cloud-aws/labs/41-s3-storage-classes-lifecycle-versioning-lab.md), [cheat sheet](cloud-aws/cheat-sheets/41-s3-storage-classes-lifecycle-versioning-cheatsheet.md))
- [x] 42 — [RDS & Database Decisions on AWS](cloud-aws/42-rds-database-decisions-aws.md) (+ [hands-on lab](cloud-aws/labs/42-rds-database-decisions-aws-lab.md), [cheat sheet](cloud-aws/cheat-sheets/42-rds-database-decisions-aws-cheatsheet.md))
- [x] 43 — [Load Balancing & Autoscaling on AWS](cloud-aws/43-load-balancing-autoscaling.md) (+ [hands-on lab](cloud-aws/labs/43-load-balancing-autoscaling-lab.md), [cheat sheet](cloud-aws/cheat-sheets/43-load-balancing-autoscaling-cheatsheet.md))
- [x] 44 — [ECS & EKS](cloud-aws/44-ecs-eks.md) (+ [hands-on lab](cloud-aws/labs/44-ecs-eks-lab.md), [cheat sheet](cloud-aws/cheat-sheets/44-ecs-eks-cheatsheet.md))
- [x] 45 — [Prometheus & PromQL](monitoring-logging/45-prometheus-promql.md) (+ [hands-on lab](monitoring-logging/labs/45-prometheus-promql-lab.md), [cheat sheet](monitoring-logging/cheat-sheets/45-prometheus-promql-cheatsheet.md))
- [x] 46 — [Grafana Dashboards & Alerting](monitoring-logging/46-grafana-dashboards-alerting.md) (+ [hands-on lab](monitoring-logging/labs/46-grafana-dashboards-alerting-lab.md), [cheat sheet](monitoring-logging/cheat-sheets/46-grafana-dashboards-alerting-cheatsheet.md))
- [x] 47 — [Centralized Logging (ELK / Loki + Promtail)](monitoring-logging/47-centralized-logging-elk-loki.md) (+ [hands-on lab](monitoring-logging/labs/47-centralized-logging-elk-loki-lab.md), [cheat sheet](monitoring-logging/cheat-sheets/47-centralized-logging-elk-loki-cheatsheet.md))
- [x] 48 — [OpenTelemetry & Distributed Tracing](monitoring-logging/48-opentelemetry-distributed-tracing.md) (+ [hands-on lab](monitoring-logging/labs/48-opentelemetry-distributed-tracing-lab.md), [cheat sheet](monitoring-logging/cheat-sheets/48-opentelemetry-distributed-tracing-cheatsheet.md))
- [x] 49 — [DNS & TLS/SSL in Depth](networking-security/49-dns-tls-ssl-in-depth.md) (+ [hands-on lab](networking-security/labs/49-dns-tls-ssl-in-depth-lab.md), [cheat sheet](networking-security/cheat-sheets/49-dns-tls-ssl-in-depth-cheatsheet.md))
- [x] 50 — [DevSecOps](networking-security/50-devsecops.md) (+ [hands-on lab](networking-security/labs/50-devsecops-lab.md), [cheat sheet](networking-security/cheat-sheets/50-devsecops-cheatsheet.md))
- [x] 51 — [Secrets Management](networking-security/51-secrets-management.md) (+ [hands-on lab](networking-security/labs/51-secrets-management-lab.md), [cheat sheet](networking-security/cheat-sheets/51-secrets-management-cheatsheet.md))
- [x] 52 — [Kubernetes NetworkPolicies](networking-security/52-kubernetes-networkpolicies.md) (+ [hands-on lab](networking-security/labs/52-kubernetes-networkpolicies-lab.md), [cheat sheet](networking-security/cheat-sheets/52-kubernetes-networkpolicies-cheatsheet.md))
- [x] 53 — [Zero Trust & mTLS Basics](networking-security/53-zero-trust-mtls-basics.md) (+ [hands-on lab](networking-security/labs/53-zero-trust-mtls-basics-lab.md), [cheat sheet](networking-security/cheat-sheets/53-zero-trust-mtls-basics-cheatsheet.md))
- [x] 54 — [High Availability & Disaster Recovery](best-practices/54-ha-dr-rto-rpo.md) (+ [hands-on lab](best-practices/labs/54-ha-dr-rto-rpo-lab.md), [cheat sheet](best-practices/cheat-sheets/54-ha-dr-rto-rpo-cheatsheet.md))
- [x] 55 — [FinOps & Cloud Cost Optimization](best-practices/55-finops-cloud-cost-optimization.md) (+ [hands-on lab](best-practices/labs/55-finops-cloud-cost-optimization-lab.md), [cheat sheet](best-practices/cheat-sheets/55-finops-cloud-cost-optimization-cheatsheet.md))
- [x] 56 — [Incident Management & Blameless Postmortems](best-practices/56-incident-management-and-blameless-postmortems.md) (+ [hands-on lab](best-practices/labs/56-incident-management-and-blameless-postmortems-lab.md), [cheat sheet](best-practices/cheat-sheets/56-incident-management-and-blameless-postmortems-cheatsheet.md))
- [x] 57 — [Live Outage Triage Scenarios](mock-interviews/57-live-outage-triage-scenarios.md) (+ [hands-on lab](mock-interviews/labs/57-live-outage-triage-scenarios-lab.md), [cheat sheet](mock-interviews/cheat-sheets/57-live-outage-triage-scenarios-cheatsheet.md))
- [x] 58 — [DevOps System Design Round](mock-interviews/58-devops-system-design-round.md) (+ [hands-on lab](mock-interviews/labs/58-devops-system-design-round-lab.md), [cheat sheet](mock-interviews/cheat-sheets/58-devops-system-design-round-cheatsheet.md))
- [x] 59 — [Service Mesh Deep Dive](advanced-topics/59-service-mesh-deep-dive.md) (+ [hands-on lab](advanced-topics/labs/59-service-mesh-lab.md), [cheat sheet](advanced-topics/cheat-sheets/59-service-mesh-cheatsheet.md))
- [x] 60 — [Progressive Delivery (Argo Rollouts & Flagger)](advanced-topics/60-progressive-delivery.md) (+ [hands-on lab](advanced-topics/labs/60-progressive-delivery-lab.md), [cheat sheet](advanced-topics/cheat-sheets/60-progressive-delivery-cheatsheet.md))
- [x] 61 — [Kubernetes Operators & CRDs](advanced-topics/61-kubernetes-operators-crds.md) (+ [hands-on lab](advanced-topics/labs/61-kubernetes-operators-crds-lab.md), [cheat sheet](advanced-topics/cheat-sheets/61-kubernetes-operators-crds-cheatsheet.md))
- [x] 62 — [Policy as Code (OPA & Kyverno)](advanced-topics/62-policy-as-code.md) (+ [hands-on lab](advanced-topics/labs/62-policy-as-code-lab.md), [cheat sheet](advanced-topics/cheat-sheets/62-policy-as-code-cheatsheet.md))
- [x] 63 — [Chaos Engineering in Practice](advanced-topics/63-chaos-engineering-in-practice.md) (+ [hands-on lab](advanced-topics/labs/63-chaos-engineering-lab.md), [cheat sheet](advanced-topics/cheat-sheets/63-chaos-engineering-cheatsheet.md))
- [x] 64 — [Platform Engineering & IDPs](advanced-topics/64-platform-engineering-idps.md) (+ [hands-on lab](advanced-topics/labs/64-platform-engineering-idps-lab.md), [cheat sheet](advanced-topics/cheat-sheets/64-platform-engineering-idps-cheatsheet.md))
- [x] 65 — [GitOps at Scale (ArgoCD ApplicationSets)](advanced-topics/65-gitops-at-scale.md) (+ [hands-on lab](advanced-topics/labs/65-gitops-at-scale-lab.md), [cheat sheet](advanced-topics/cheat-sheets/65-gitops-at-scale-cheatsheet.md))
- [x] 66 — [AWS EKS Production Deep Dive](advanced-topics/66-aws-eks-production-deep-dive.md) (+ [hands-on lab](advanced-topics/labs/66-aws-eks-production-deep-dive-lab.md), [cheat sheet](advanced-topics/cheat-sheets/66-aws-eks-production-deep-dive-cheatsheet.md))
- [x] 67 — [Observability Cost & Cardinality](advanced-topics/67-observability-cost-cardinality.md) (+ [hands-on lab](advanced-topics/labs/67-observability-cost-cardinality-lab.md), [cheat sheet](advanced-topics/cheat-sheets/67-observability-cost-cardinality-cheatsheet.md))
- [x] 68 — [Database Reliability for DevOps](advanced-topics/68-database-reliability-for-devops.md) (+ [hands-on lab](advanced-topics/labs/68-database-reliability-for-devops-lab.md), [cheat sheet](advanced-topics/cheat-sheets/68-database-reliability-for-devops-cheatsheet.md))
- [x] 69 — [DevOps Career & Behavioral Round](advanced-topics/69-devops-career-behavioral-round.md) (+ [hands-on lab](advanced-topics/labs/69-devops-career-behavioral-round-lab.md), [cheat sheet](advanced-topics/cheat-sheets/69-devops-career-behavioral-round-cheatsheet.md))
- [x] 70 — [Supply Chain Security (SLSA, Sigstore & SBOM)](advanced-topics/70-supply-chain-security.md) (+ [hands-on lab](advanced-topics/labs/70-supply-chain-security-lab.md), [cheat sheet](advanced-topics/cheat-sheets/70-supply-chain-security-cheatsheet.md))
- [x] 71 — [Infrastructure Testing & Drift Detection](advanced-topics/71-infrastructure-testing-drift-detection.md) (+ [hands-on lab](advanced-topics/labs/71-infrastructure-testing-drift-detection-lab.md), [cheat sheet](advanced-topics/cheat-sheets/71-infrastructure-testing-drift-detection-cheatsheet.md))
- [x] 72 — [Secrets Management at Scale: Rotation, Dynamic Secrets & Workload Identity](advanced-topics/72-secrets-management-at-scale.md) (+ [hands-on lab](advanced-topics/labs/72-secrets-management-at-scale-lab.md), [cheat sheet](advanced-topics/cheat-sheets/72-secrets-management-at-scale-cheatsheet.md))
- [x] 73 — [Incident Response & On-Call Engineering: Paging, Incident Command & Sustainable Rotations](advanced-topics/73-incident-response-on-call-engineering.md) (+ [hands-on lab](advanced-topics/labs/73-incident-response-on-call-engineering-lab.md), [cheat sheet](advanced-topics/cheat-sheets/73-incident-response-on-call-engineering-cheatsheet.md))
- [x] 74 — [Multi-Cloud & Hybrid Cloud Operations: Networking, Identity & Day-2 Reality](advanced-topics/74-multi-cloud-hybrid-cloud-operations.md) (+ [hands-on lab](advanced-topics/labs/74-multi-cloud-hybrid-cloud-operations-lab.md), [cheat sheet](advanced-topics/cheat-sheets/74-multi-cloud-hybrid-cloud-operations-cheatsheet.md))
- [x] 75 — [Disaster Recovery & Business Continuity for DevOps](advanced-topics/75-disaster-recovery-business-continuity.md) (+ [hands-on lab](advanced-topics/labs/75-disaster-recovery-business-continuity-lab.md), [cheat sheet](advanced-topics/cheat-sheets/75-disaster-recovery-business-continuity-cheatsheet.md))
- [x] 76 — [Kubernetes Networking Deep Dive: CNI, Ingress & Gateway API in Production](advanced-topics/76-kubernetes-networking-deep-dive.md) (+ [hands-on lab](advanced-topics/labs/76-kubernetes-networking-deep-dive-lab.md), [cheat sheet](advanced-topics/cheat-sheets/76-kubernetes-networking-deep-dive-cheatsheet.md))
- [x] 77 — [Load Testing & Performance Engineering at Scale](advanced-topics/77-load-testing-performance-engineering.md) (+ [hands-on lab](advanced-topics/labs/77-load-testing-performance-engineering-lab.md), [cheat sheet](advanced-topics/cheat-sheets/77-load-testing-performance-engineering-cheatsheet.md))
- [x] 78 — [Kubernetes Autoscaling Deep Dive (HPA, VPA, KEDA & Cluster Autoscaler)](advanced-topics/78-kubernetes-autoscaling-deep-dive.md) (+ [hands-on lab](advanced-topics/labs/78-kubernetes-autoscaling-deep-dive-lab.md), [cheat sheet](advanced-topics/cheat-sheets/78-kubernetes-autoscaling-deep-dive-cheatsheet.md))
- [x] 79 — [Cloud Migration Strategies for DevOps (6 Rs, Strangler Fig & Zero-Downtime Cutover)](advanced-topics/79-cloud-migration-strategies.md) (+ [hands-on lab](advanced-topics/labs/79-cloud-migration-strategies-lab.md), [cheat sheet](advanced-topics/cheat-sheets/79-cloud-migration-strategies-cheatsheet.md))
- [x] 80 — [Feature Flags & Progressive Experimentation at Scale](advanced-topics/80-feature-flags-progressive-experimentation.md) (+ [hands-on lab](advanced-topics/labs/80-feature-flags-progressive-experimentation-lab.md), [cheat sheet](advanced-topics/cheat-sheets/80-feature-flags-progressive-experimentation-cheatsheet.md))
- [x] 81 — [DataOps & Operating Data Pipelines at Scale](advanced-topics/81-dataops-operating-data-pipelines.md) (+ [hands-on lab](advanced-topics/labs/81-dataops-operating-data-pipelines-lab.md), [cheat sheet](advanced-topics/cheat-sheets/81-dataops-operating-data-pipelines-cheatsheet.md))
- [x] 82 — [Kubernetes Upgrades & Cluster Lifecycle Management](advanced-topics/82-kubernetes-upgrades-cluster-lifecycle.md) (+ [hands-on lab](advanced-topics/labs/82-kubernetes-upgrades-cluster-lifecycle-lab.md), [cheat sheet](advanced-topics/cheat-sheets/82-kubernetes-upgrades-cluster-lifecycle-cheatsheet.md))
- [x] 83 — [Kubernetes Multi-Tenancy & Resource Governance](advanced-topics/83-kubernetes-multi-tenancy-resource-governance.md) (+ [hands-on lab](advanced-topics/labs/83-kubernetes-multi-tenancy-resource-governance-lab.md), [cheat sheet](advanced-topics/cheat-sheets/83-kubernetes-multi-tenancy-resource-governance-cheatsheet.md))
- [x] 84 — [Kubernetes Multi-Cluster Management & Fleet Operations](advanced-topics/84-kubernetes-multi-cluster-management-fleet-operations.md) (+ [hands-on lab](advanced-topics/labs/84-kubernetes-multi-cluster-management-fleet-operations-lab.md), [cheat sheet](advanced-topics/cheat-sheets/84-kubernetes-multi-cluster-management-fleet-operations-cheatsheet.md))
- [x] 85 — [CI/CD at Scale: Pipeline Engineering for Large Teams](advanced-topics/85-cicd-at-scale-pipeline-engineering.md) (+ [hands-on lab](advanced-topics/labs/85-cicd-at-scale-pipeline-engineering-lab.md), [cheat sheet](advanced-topics/cheat-sheets/85-cicd-at-scale-pipeline-engineering-cheatsheet.md))
- [x] 86 — [MLOps: Deploying & Operating Machine Learning Systems](advanced-topics/86-mlops-deploying-operating-machine-learning-systems.md) (+ [hands-on lab](advanced-topics/labs/86-mlops-deploying-operating-machine-learning-systems-lab.md), [cheat sheet](advanced-topics/cheat-sheets/86-mlops-deploying-operating-machine-learning-systems-cheatsheet.md))
- [x] 87 — [Kubernetes Scheduler Deep Dive](advanced-topics/87-kubernetes-scheduler-deep-dive.md) (+ [hands-on lab](advanced-topics/labs/87-kubernetes-scheduler-deep-dive-lab.md), [cheat sheet](advanced-topics/cheat-sheets/87-kubernetes-scheduler-deep-dive-cheatsheet.md))
- [x] 88 — [Mobile CI/CD & App Delivery](advanced-topics/88-mobile-cicd-app-delivery.md) (+ [hands-on lab](advanced-topics/labs/88-mobile-cicd-app-delivery-lab.md), [cheat sheet](advanced-topics/cheat-sheets/88-mobile-cicd-app-delivery-cheatsheet.md))
- [x] 89 — [eBPF & Kernel-Level Observability](advanced-topics/89-ebpf-kernel-level-observability.md) (+ [hands-on lab](advanced-topics/labs/89-ebpf-kernel-level-observability-lab.md), [cheat sheet](advanced-topics/cheat-sheets/89-ebpf-kernel-level-observability-cheatsheet.md))
- [x] 90 — [Release Engineering at Scale](advanced-topics/90-release-engineering-at-scale.md) (+ [hands-on lab](advanced-topics/labs/90-release-engineering-at-scale-lab.md), [cheat sheet](advanced-topics/cheat-sheets/90-release-engineering-at-scale-cheatsheet.md))
- [x] 91 — [Compliance as Code & DevOps in Regulated Industries](advanced-topics/91-compliance-as-code-regulated-industries.md) (+ [hands-on lab](advanced-topics/labs/91-compliance-as-code-regulated-industries-lab.md), [cheat sheet](advanced-topics/cheat-sheets/91-compliance-as-code-regulated-industries-cheatsheet.md))
- [x] 92 — [Zero-Downtime Database Migrations & Schema Changes](advanced-topics/92-zero-downtime-database-migrations.md) (+ [hands-on lab](advanced-topics/labs/92-zero-downtime-database-migrations-lab.md), [cheat sheet](advanced-topics/cheat-sheets/92-zero-downtime-database-migrations-cheatsheet.md))
- [x] 93 — [Message Queues & Event-Driven Systems](advanced-topics/93-message-queues-event-driven-systems.md) (+ [hands-on lab](advanced-topics/labs/93-message-queues-event-driven-systems-lab.md), [cheat sheet](advanced-topics/cheat-sheets/93-message-queues-event-driven-systems-cheatsheet.md))
- [x] 94 — [Caching Strategies & Redis in Production](advanced-topics/94-caching-strategies-redis-production.md) (+ [hands-on lab](advanced-topics/labs/94-caching-strategies-redis-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/94-caching-strategies-redis-production-cheatsheet.md))
- [x] 95 — [API Gateway & Rate Limiting in Production](advanced-topics/95-api-gateway-rate-limiting-production.md) (+ [hands-on lab](advanced-topics/labs/95-api-gateway-rate-limiting-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/95-api-gateway-rate-limiting-production-cheatsheet.md))
- [x] 96 — [WebSockets & Realtime Systems in Production](advanced-topics/96-websockets-realtime-systems-production.md) (+ [hands-on lab](advanced-topics/labs/96-websockets-realtime-systems-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/96-websockets-realtime-systems-production-cheatsheet.md))
- [x] 97 — [gRPC & Service-to-Service Communication in Production](advanced-topics/97-grpc-service-communication-production.md) (+ [hands-on lab](advanced-topics/labs/97-grpc-service-communication-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/97-grpc-service-communication-production-cheatsheet.md))
- [x] 98 — [Contract Testing & Consumer-Driven Contracts in Production](advanced-topics/98-contract-testing-consumer-driven-contracts-production.md) (+ [hands-on lab](advanced-topics/labs/98-contract-testing-consumer-driven-contracts-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/98-contract-testing-consumer-driven-contracts-production-cheatsheet.md))
- [x] 99 — [HAProxy & Load Balancing in Production](advanced-topics/99-haproxy-load-balancing-production.md) (+ [hands-on lab](advanced-topics/labs/99-haproxy-load-balancing-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/99-haproxy-load-balancing-production-cheatsheet.md))
- [x] 100 — [Golden Images & Immutable Infrastructure with Packer](advanced-topics/100-golden-images-immutable-infrastructure-packer.md) (+ [hands-on lab](advanced-topics/labs/100-golden-images-immutable-infrastructure-packer-lab.md), [cheat sheet](advanced-topics/cheat-sheets/100-golden-images-immutable-infrastructure-packer-cheatsheet.md))
- [x] 101 — [Linux Performance Tuning & Kernel Parameters in Production](advanced-topics/101-linux-performance-tuning-kernel-parameters-production.md) (+ [hands-on lab](advanced-topics/labs/101-linux-performance-tuning-kernel-parameters-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/101-linux-performance-tuning-kernel-parameters-production-cheatsheet.md))
- [x] 102 — [Certificate & PKI Automation in Production](advanced-topics/102-certificate-pki-automation-production.md) (+ [hands-on lab](advanced-topics/labs/102-certificate-pki-automation-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/102-certificate-pki-automation-production-cheatsheet.md))
- [x] 103 — [Artifact Management & Binary Repositories in Production](advanced-topics/103-artifact-management-binary-repositories-production.md) (+ [hands-on lab](advanced-topics/labs/103-artifact-management-binary-repositories-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/103-artifact-management-binary-repositories-production-cheatsheet.md))
- [x] 104 — [Database Connection Pooling & PgBouncer in Production](advanced-topics/104-database-connection-pooling-pgbouncer-production.md) (+ [hands-on lab](advanced-topics/labs/104-database-connection-pooling-pgbouncer-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/104-database-connection-pooling-pgbouncer-production-cheatsheet.md))
- [x] 105 — [etcd Operations in Production](advanced-topics/105-etcd-operations-production.md) (+ [hands-on lab](advanced-topics/labs/105-etcd-operations-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/105-etcd-operations-production-cheatsheet.md))
- [x] 106 — [Build Caching & Monorepo Tooling in Production](advanced-topics/106-build-caching-monorepo-tooling-production.md) (+ [hands-on lab](advanced-topics/labs/106-build-caching-monorepo-tooling-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/106-build-caching-monorepo-tooling-production-cheatsheet.md))
- [x] 107 — [Time Synchronisation & NTP in Production](advanced-topics/107-time-synchronisation-ntp-production.md) (+ [hands-on lab](advanced-topics/labs/107-time-synchronisation-ntp-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/107-time-synchronisation-ntp-production-cheatsheet.md))
- [x] 108 — [PostgreSQL Autovacuum, Bloat & Transaction ID Wraparound in Production](advanced-topics/108-postgresql-autovacuum-bloat-wraparound-production.md) (+ [hands-on lab](advanced-topics/labs/108-postgresql-autovacuum-bloat-wraparound-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/108-postgresql-autovacuum-bloat-wraparound-production-cheatsheet.md))
- [x] 109 — [IPv6 Dual-Stack Networking in Production](advanced-topics/109-ipv6-dual-stack-networking-production.md) (+ [hands-on lab](advanced-topics/labs/109-ipv6-dual-stack-networking-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/109-ipv6-dual-stack-networking-production-cheatsheet.md))
- [x] 110 — [HTTP/2, HTTP/3 & QUIC in Production](advanced-topics/110-http2-http3-quic-production.md) (+ [hands-on lab](advanced-topics/labs/110-http2-http3-quic-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/110-http2-http3-quic-production-cheatsheet.md))
- [x] 111 — [OAuth 2.0, OIDC & Identity Federation in Production](advanced-topics/111-oauth-oidc-identity-federation-production.md) (+ [hands-on lab](advanced-topics/labs/111-oauth-oidc-identity-federation-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/111-oauth-oidc-identity-federation-production-cheatsheet.md))
- [x] 112 — [BGP, Anycast & Internet Routing in Production](advanced-topics/112-bgp-anycast-internet-routing-production.md) (+ [hands-on lab](advanced-topics/labs/112-bgp-anycast-internet-routing-production-lab.md), [cheat sheet](advanced-topics/cheat-sheets/112-bgp-anycast-internet-routing-production-cheatsheet.md))

</details>

---

## 🤝 Contribute

Found a mistake, a missing follow-up question, or a topic that should be here? Open an issue or a pull request — corrections and real interview questions you've faced are especially welcome.

## ⭐ Support

If this repo helps you crack an interview, **give it a star** — it helps other DevOps engineers find it, and it keeps the daily guides coming.

<div align="center">

**Built one deep-dive at a time. New guide every day.** 🚀

</div>
