<h1 align="center">Hi, I'm Ahmar Rahmani</h1>

<p align="center">
  <b>DevOps · Platform Engineering · SRE · AI Infrastructure</b>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1500&center=true&vCenter=true&width=640&lines=Building+and+operating+production+infrastructure;Kubernetes+%C2%B7+Terraform+%C2%B7+Helm;CI%2FCD+%C2%B7+Observability+%C2%B7+Reliability;Exploring+AI+and+data+infrastructure" alt="Building and operating production infrastructure with Kubernetes, Terraform, Helm, CI/CD, observability and AI infrastructure" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/ahmarrahmani"><img src="https://img.shields.io/badge/LinkedIn-Ahmar%20Rahmani-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ahmarrahmanicse@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

I work on DevOps at **BytePe**, a fintech startup, where I help run production infrastructure on Google Cloud. Most of my work involves Kubernetes, deployment automation, infrastructure as code, observability and figuring out where we're spending more on cloud resources than we need to.

I like infrastructure that's boring in production: reproducible, easy to deploy, and visible when something goes wrong.

I'm also exploring data engineering and self-hosted AI infrastructure.

## Production impact

| **10** | **~54%** | **~64%** | **11** | **50+** |
| :---: | :---: | :---: | :---: | :---: |
| Backend services migrated to GKE | Production infrastructure cost reduction | Fewer non-production compute hours | Grafana dashboards | Actionable alerts |

These are contributions from my work alongside the engineering team at BytePe.

## What I work on

| Area | Experience |
| --- | --- |
| Kubernetes | Helped migrate a 10-service backend from VMs to GKE Autopilot with my DevOps lead. Worked with shared Helm charts, autoscaling, requests and limits, probes and production troubleshooting. |
| CI/CD | Built and maintained GitLab pipelines across development, staging and production, including migration jobs, immutable image tags, manual production approvals and automatic rollback. |
| Infrastructure as code | Terraform for cloud infrastructure, networking, GKE Gateway, Cloud Armor, IAM and Workload Identity. |
| Observability | Contributed to replacing Datadog with Prometheus, Grafana and OpenTelemetry. Built dashboards and actionable alerts for platform health and application reliability. |
| FinOps | Right-sized Kubernetes workloads and automated non-production scaling schedules to reduce infrastructure spend. |
| Reliability | Troubleshoot production issues, tune HPA and health checks, and use k6 to validate performance. |
| AI & data infrastructure | Worked on self-hosting NVIDIA Nemotron with vLLM on a GKE GPU node and a RAG proof of concept, alongside exposure to data engineering. |

### How a change reaches production

A generic, simplified deployment workflow inspired by my work:

```mermaid
flowchart LR
    A["Git push"] --> B["CI/CD"]
    B --> C["Build & test"]
    C --> D[("Container registry")]
    D --> E["Deploy to staging"]
    E --> F{"Manual approval"}
    F -->|Approved| G["Production Kubernetes"]
    G --> H["Health checks"]
    H -->|Failure| I["Rollback"]
    G --> J["Metrics, logs & alerts"]
    T["Terraform"] -.-> G
```

Company code and internal implementation details remain private. The projects below are my own.

## Tech stack

**Cloud & Infrastructure**

![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![GKE](https://img.shields.io/badge/GKE%20Autopilot-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

Compute Engine · Managed Instance Groups · Cloud SQL · Memorystore · Cloud Storage · Artifact Registry · Load Balancing · Cloud Armor · IAM · Workload Identity · Secret Manager · VPC networking

**Containers & Delivery**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

Docker Compose · Helm charts · Git-based workflows · Deployment automation · Kubernetes troubleshooting

**Observability & Reliability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F46800?style=flat-square)
![Grafana Alloy](https://img.shields.io/badge/Grafana%20Alloy-F46800?style=flat-square)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)

Metrics · Logging · Alerting · Load testing · Incident troubleshooting · Resource optimization

**AI & Data Infrastructure**

![NVIDIA](https://img.shields.io/badge/NVIDIA%20GPUs-76B900?style=flat-square&logo=nvidia&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Open WebUI](https://img.shields.io/badge/Open%20WebUI-111111?style=flat-square)

GPU workloads · Self-hosted LLMs · RAG proof of concept

**Languages, databases & tooling**

Python · Bash · JavaScript · Java · C++ · MySQL · PostgreSQL · Redis · MongoDB · SSH · k9s · Postman · Playwright

## Featured project

### [docker-logging-stack](https://github.com/ehmerr/docker-logging-stack)

A centralized logging stack for Docker workloads. Grafana Alloy discovers containers, labels their log streams and forwards them to Loki. Grafana is used to search and explore logs with LogQL.

`Docker Compose` `Grafana Alloy` `Loki` `Grafana` `LogQL`

## Other projects

- [Strandly](https://github.com/ehmerr/Strandly-Your-Friendly-Hair-Fall-Tracker) — MERN application for tracking hair fall and visualizing trends.
- [Cure Connect](https://github.com/ehmerr/DoctorAppointmentBookingSystem) — Doctor appointment booking system · [Live demo](https://cure-connect-nine.vercel.app).
- [MovieRecSystem](https://github.com/ehmerr/MovieRecSystem) — Content-based movie recommendations using cosine similarity.
- [DSA_QUESTIONS](https://github.com/ehmerr/DSA_QUESTIONS) — Data structures and algorithms practice in C++.

## Currently exploring

- AWS architecture and services, with a focus on translating my GCP experience into AWS.
- Argo CD and GitOps.
- Data engineering, GPU workloads and AI infrastructure.

## Let's connect

I'm open to opportunities in **DevOps, Platform Engineering, Cloud Engineering and SRE**, particularly in Nagpur, Nashik and Vidarbha, as well as remote roles.

[LinkedIn](https://linkedin.com/in/ahmarrahmani) · [Email](mailto:ahmarrahmanicse@gmail.com)

