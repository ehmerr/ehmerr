<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;height=210&amp;color=0:0B1120,100:155E75&amp;text=Ahmar%20Rahmani&amp;fontColor=F8FAFC&amp;fontSize=48&amp;fontAlignY=38&amp;desc=DevOps%20%7C%20Platform%20Engineering%20%7C%20SRE&amp;descSize=17&amp;descAlignY=60&amp;animation=fadeIn" alt="Ahmar Rahmani — DevOps, Platform Engineering and SRE" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;size=17&amp;pause=1300&amp;color=14B8A6&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=I+move+apps+onto+Kubernetes%2C+then+keep+them+awake.;Production+infrastructure+%C2%B7+CI%2FCD+%C2%B7+Observability;Cloud+optimization+%C2%B7+AI+and+data+infrastructure" alt="DevOps, Kubernetes, cloud optimization and AI infrastructure" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ahmarrahmani)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-0B1120?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ahmarrahmanicse@gmail.com)

</div>

## About me

I work on DevOps at **BytePe**, a fintech startup, where I help move workloads onto Kubernetes, make deployments safer, troubleshoot production issues and reduce unnecessary cloud spend.

I like infrastructure that's boring in production: reproducible with Terraform, shipped through pipelines and visible when something goes wrong.

I'm also working around GPU workloads, self-hosted LLMs and data engineering.

## Production impact

<div align="center">

<table>
<tr align="center">
<td><h2>10</h2>Services migrated<br/>to GKE</td>
<td><h2>~54%</h2>Production cost<br/>reduction</td>
<td><h2>~64%</h2>Fewer non-prod<br/>compute hours</td>
</tr>
<tr align="center">
<td><h2>11</h2>Grafana dashboards</td>
<td><h2>50+</h2>Actionable alerts</td>
<td><h2>3</h2>Deployment environments</td>
</tr>
</table>

</div>

<sub>Contributions from my work alongside the engineering team at BytePe.</sub>

## What I work on

- **Kubernetes:** Migrating services from VMs to GKE Autopilot with my lead, maintaining Helm charts, configuring HPA and health probes, and troubleshooting production workloads.
- **Delivery:** GitLab CI/CD across dev, staging and production, with migration jobs, immutable image tags, manual production approvals and automatic rollback.
- **Infrastructure:** Terraform, GKE Gateway, Cloud Armor, IAM and Workload Identity.
- **Observability:** Contributed to replacing Datadog with Prometheus, Grafana and OpenTelemetry; building dashboards and actionable alerts.
- **FinOps & reliability:** Right-sizing Kubernetes resources, scheduling non-production scaling and load testing with k6.
- **AI & data:** Self-hosted NVIDIA Nemotron with vLLM on a GKE GPU node, worked on a RAG proof of concept and gained exposure to data engineering.

### From commit to cluster

```mermaid
flowchart LR
    A["Git push"] --> B["Build & test"]
    B --> C[("Image registry")]
    C --> D["Staging"]
    D --> E{"Approval"}
    E -->|Approved| F["Production"]
    F --> G{"Health checks"}
    G -->|Healthy| H["Live"]
    G -->|Failure| I["Rollback"]
    F -.-> J["Metrics & alerts"]
    K["Terraform"] -.-> F
    classDef primary fill:#134E4A,stroke:#14B8A6,color:#FFFFFF
    classDef decision fill:#713F12,stroke:#F59E0B,color:#FFFFFF
    classDef failure fill:#7F1D1D,stroke:#EF4444,color:#FFFFFF
    class A,B,C,D,F,H,J,K primary
    class E,G decision
    class I failure
```

<sub>Generic deployment workflow. Internal company code and configurations remain private.</sub>

## Tech stack

<div align="center">

**Cloud, Infrastructure & Containers**

<img src="https://skillicons.dev/icons?i=gcp,terraform,kubernetes,docker,linux,ubuntu,nginx&amp;theme=dark&amp;perline=7" alt="GCP, Terraform, Kubernetes, Docker, Linux, Ubuntu, Nginx" />

**Delivery, Monitoring & Automation**

<img src="https://skillicons.dev/icons?i=gitlab,githubactions,git,prometheus,grafana,bash,py&amp;theme=dark&amp;perline=7" alt="GitLab, GitHub Actions, Git, Prometheus, Grafana, Bash, Python" />

![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F46800?style=flat-square)
![Alloy](https://img.shields.io/badge/Grafana%20Alloy-F46800?style=flat-square)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)

**Databases & AI Infrastructure**

<img src="https://skillicons.dev/icons?i=postgres,mysql,redis,mongodb&amp;theme=dark" alt="PostgreSQL, MySQL, Redis, MongoDB" />

![NVIDIA](https://img.shields.io/badge/NVIDIA%20GPU-76B900?style=flat-square&logo=nvidia&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-0891B2?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square)
![Open WebUI](https://img.shields.io/badge/Open%20WebUI-111827?style=flat-square)

</div>

<details>
<summary><strong>More infrastructure experience</strong></summary>

- GKE Autopilot, Compute Engine, Managed Instance Groups, Cloud SQL, Memorystore, Cloud Storage, Artifact Registry.
- Cloud Load Balancing, Cloud Armor, VPC, IAM, Workload Identity, Secret Manager.
- Linux, SSH, DNS, TCP/IP, TLS, Docker Compose, k9s, Postman, Playwright.

</details>

## Featured project

### [docker-logging-stack](https://github.com/ehmerr/docker-logging-stack)

Centralized logging for Docker workloads, built with Grafana Alloy, Loki and Grafana.

```mermaid
flowchart LR
    A["Docker containers"] --> B["Grafana Alloy"]
    B --> C[("Loki")]
    C --> D["Grafana / LogQL"]
    classDef node fill:#134E4A,stroke:#14B8A6,color:#FFFFFF
    class A,B,C,D node
```

Alloy discovers containers and labels log streams so they can be searched from a single dashboard.

[![Stars](https://img.shields.io/github/stars/ehmerr/docker-logging-stack?style=flat-square&color=14B8A6)](https://github.com/ehmerr/docker-logging-stack)
[![Last commit](https://img.shields.io/github/last-commit/ehmerr/docker-logging-stack?style=flat-square&color=14B8A6)](https://github.com/ehmerr/docker-logging-stack/commits)

## Currently exploring

<img src="https://skillicons.dev/icons?i=aws&amp;theme=dark" alt="AWS" />

- **AWS:** Foundational knowledge, building on hands-on GCP experience.
- **GitOps:** Argo CD and declarative delivery.
- **AI & data platforms:** GPU workloads, model serving and data engineering.

## Public GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com/?user=ehmerr&amp;theme=dark&amp;hide_border=true&amp;background=0B1120&amp;ring=14B8A6&amp;fire=14B8A6&amp;currStreakLabel=14B8A6" alt="GitHub contribution streak" />

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=ehmerr&amp;bg_color=0B1120&amp;color=CBD5E1&amp;line=14B8A6&amp;point=5EEAD4&amp;area=true&amp;hide_border=true" alt="Public GitHub contribution graph" />

</div>

<sub>Most of my professional work takes place in private GitLab repositories; this graph reflects my public GitHub activity.</sub>

---

<div align="center">

**Open to DevOps, Platform Engineering, Cloud Engineering and SRE opportunities.**

Nagpur · Nashik · Vidarbha · Remote

[LinkedIn](https://linkedin.com/in/ahmarrahmani) · [Email](mailto:ahmarrahmanicse@gmail.com)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;height=100&amp;section=footer&amp;color=0:0B1120,100:155E75" alt="" />

</div>
