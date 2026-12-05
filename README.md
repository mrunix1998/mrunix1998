# MR.UNIX / Engineering Workspace

**Mohammadhossein Salehinejad** · DevOps & Platform Engineer

I build the infrastructure behind software: delivery pipelines, Kubernetes platforms and the monitoring that tells us when things go wrong.

`GERMANY` · `OPEN TO RELOCATION` · `M.SC. DIGITAL BUSINESS MANAGEMENT`

[**🇩🇪 Lebenslauf · PDF**](cv/Lebenslauf_DE.pdf) · [**🇬🇧 Resume · PDF**](cv/Resume_EN.pdf) · [**LinkedIn ↗**](https://de.linkedin.com/in/mrunix1998)

| [Overview](#overview) | [Experience](#experience) | [Stack](#technology-stack) | [Lab](#engineering-lab) | [Projects](#education-and-projects) | [Recruiter](#recruiter-desk) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 01 | 02 | 03 | 04 | 05 | 06 |

---

## Overview

#### Production footprint

| **~18M** | **~300** | **~700** | **~20** |
| :---: | :---: | :---: | :---: |
| Platform users | APIs directly supported | Agents directly supported | Bank integrations |
| Vista | Vista | Vista | Zibal |

*Approximate figures from my professional experience. The Vista platform served around 18 million users; the direct support figures describe my own scope within that platform, not the entire system.*

| Engineering focus | What I bring |
| :--- | :--- |
| **Platform engineering** | Kubernetes, container orchestration and infrastructure automation |
| **Delivery engineering** | Repeatable CI/CD pipelines and standardized deployments |
| **Production reliability** | Monitoring, distributed tracing, alerting and incident response |
| **Business perspective** | Connecting technical decisions with operational and business requirements |

> [!NOTE]
> **For recruiters:** start with [Experience](#experience) or download my [German CV](cv/Lebenslauf_DE.pdf) / [English CV](cv/Resume_EN.pdf). For a technical discussion, try the [Incident Challenge](#incident-challenge).

[Back to workspace](#mrunix--engineering-workspace)

---

## Experience

| Period | Role / Company | Focus |
| :--- | :--- | :--- |
| Jul 2026 – present | [Quality Hotel Hof](#quality-hotel-hof) · Reception & IT Support, part-time | Application support |
| Jul 2023 – Dec 2025 | [Vista Samaneh Asa](#vista-samaneh-asa) · Senior DevOps Engineer | Microservices & reliability |
| Sep 2022 – Jun 2023 | [Zibal](#zibal) · DevOps Engineer | Payment infrastructure |
| Feb 2021 – Sep 2022 | [Mahsan](#mahsan) · DevOps Engineer | Automation & tooling |
| Apr 2020 – Feb 2021 | [MTYN](#mtyn) · DevOps Engineer | Kubernetes & CI/CD |

### Vista Samaneh Asa

**Senior DevOps Engineer** · Iran · Jul 2023 – Dec 2025

**Scale:** ~500 APIs and ~1,200 agents across the platform; direct support for ~300 APIs and ~700 agents.

- Developed and automated end-to-end Azure DevOps pipelines and standardized deployment processes.
- Operated Kafka and Redis; implemented monitoring and distributed tracing with Prometheus, VictoriaMetrics and OpenTelemetry.
- Supported SLA-oriented incident handling, structured alerting and a highly available Sentry cluster.

`Azure DevOps` `Kafka` `Redis` `Prometheus` `VictoriaMetrics` `OpenTelemetry` `Sentry`

### Zibal

**DevOps Engineer** · Iran · Sep 2022 – Jun 2023

Designed and built payment-platform infrastructure with approximately 20 bank integrations. Automated Jenkins and Ansible pipelines for Python and JavaScript applications, migrated a monolith into a Docker-based environment, and implemented monitoring and production alerting.

`Jenkins` `Ansible` `Docker` `Prometheus` `PromQL` `Alertmanager` `Mattermost`

### Mahsan

**DevOps Engineer** · Iran · Feb 2021 – Sep 2022

Automated Jira, Confluence and Jenkins installation and configuration with Bash and Python. Developed modular CLI tools and provisioning scripts, wrote technical documentation and supported new team members during onboarding.

`Linux` `Bash` `Python` `Jira` `Confluence` `Jenkins`

### MTYN

**DevOps Engineer** · Iran · Apr 2020 – Feb 2021

Built and operated a Kubernetes cluster for Java and Angular applications, implemented self-hosted GitLab CI/CD, supported container migration and built monitoring with Prometheus and Grafana. Developed a Django tool for SMS notifications.

`Kubernetes` `GitLab CI` `Prometheus` `Grafana` `Django` `Angular`

### Quality Hotel Hof

**Reception & IT Support (part-time)** · Germany · Jul 2026 – present

Support Protel troubleshooting and IT application questions, process digital bookings and inquiries using Protel and Outlook, and prepare operational data in Excel and Word.

[Return to career index](#experience) · [Explore technical stack](#technology-stack)

---

## Technology Stack

Choose an area: [Platform](#platform-and-cloud) · [Delivery](#delivery-and-automation) · [Reliability](#observability-and-reliability) · [Data](#data-and-security) · [Development](#development-and-business)

### Platform and Cloud

| Area | Technologies |
| :--- | :--- |
| Orchestration | `Kubernetes` `EKS` `AKS` `GKE` `Docker` `Helm` `Argo CD` |
| Cloud | `AWS` `Microsoft Azure` `Google Cloud` `OpenStack` |
| Systems | `Linux` `Networking` `High Availability` |
| Storage | `Ceph` `MinIO` |

### Delivery and Automation

| Area | Technologies |
| :--- | :--- |
| CI/CD | `GitLab CI` `Jenkins` `GitHub Actions` `Azure DevOps` |
| IaC | `Terraform` (modules, remote state) · `Ansible` · `CloudFormation` (basic) |
| Scripting | `Bash` `Python` |
| Artifacts | `Nexus` `JFrog Artifactory` |

### Observability and Reliability

| Signals | Technologies |
| :--- | :--- |
| Metrics | `Prometheus` `VictoriaMetrics` `Grafana` `PromQL` |
| Logs | `ELK` `Loki` `Promtail` |
| Traces | `OpenTelemetry` `Jaeger` |
| Alerts & errors | `Alertmanager` `Sentry` |

### Data and Security

| Area | Technologies |
| :--- | :--- |
| Data stores | `PostgreSQL` `MySQL` `MongoDB` `Redis` |
| Messaging | `Apache Kafka` |
| Identity | `Keycloak` `Active Directory` `IAM` |
| Security practices | `Secrets Management` `SSL/TLS` |

### Development and Business

| Area | Technologies |
| :--- | :--- |
| Application development | `C#` `.NET Framework 4.x` `.NET 6/7/8` `REST APIs` `Django` |
| Web | `Angular` `JavaScript` `HTML5` `CSS` `Bootstrap` |
| Workflow & analytics | `n8n` `Make` `Qdrant` `Metabase` `Jupyter` |
| Process management | `BPMN 2.0` `Signavio` `Celonis` |
| Collaboration | Architecture guidelines, technical standards, mentoring, stakeholder management |

*Tools listed reflect experience, training or familiarity; they are not self-assigned proficiency percentages or claims of certification.*

[Return to workspace](#mrunix--engineering-workspace)

---

## Engineering Lab

**A small, native GitHub playground.** Choose a route, inspect an architecture or work through a production incident. Everything below is an illustrative engineering example, not a live system or a reproduction of confidential employer infrastructure.

| [Architecture](#reference-architecture) | [Pipeline](#delivery-pipeline) | [Incident game](#incident-challenge) | [Runbook](#terminal-runbook) |
| :---: | :---: | :---: | :---: |
| System map | Release gates | Choose a response | Copy commands |

### Reference Architecture

```mermaid
flowchart TD
    DEV[Developer] --> GIT[Git repository]
    GIT --> CI[CI pipeline]
    CI --> CHECK{Quality gates pass?}
    CHECK -->|No| FIX[Fix and retest]
    FIX --> GIT
    CHECK -->|Yes| REG[Container registry]
    REG --> CD[GitOps delivery]
    CD --> K8S
    subgraph K8S [Kubernetes workload]
        IN[Ingress] --> SVC[API services]
        SVC --> WORK[Workers]
    end
    SVC --> DATA[(Data store)]
    SVC --> QUEUE[Event stream]
    WORK --> QUEUE
    SVC --> TEL[Telemetry]
    WORK --> TEL
    TEL --> OBS[Metrics / logs / traces]
    OBS --> ALERT[Alerting and incident response]
    ALERT --> DEV
```

**Design rationale:** separate build and deployment, keep infrastructure declarative, and connect telemetry to a response process. The exact design would depend on service requirements and the failure modes of the workload.

### Delivery Pipeline

```mermaid
flowchart LR
    A[Commit] --> B[Build]
    B --> C[Test]
    C --> D{Gate}
    D -->|Pass| E[Publish]
    E --> F[Deploy]
    F --> G[Verify]
    D -->|Fail| H[Stop]
    G -->|Unhealthy| I[Rollback]
    G -->|Healthy| J[Release]
    classDef good fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef bad fill:#ffe4e6,stroke:#e11d48,color:#881337
    class J good
    class H,I bad
```

**Explore the failure path:** [A test fails before deployment](#failed-quality-gate) · [A release becomes unhealthy](#incident-challenge)

### Failed Quality Gate

`OUTCOME: RELEASE BLOCKED`

Preserve the running version. Inspect the failed test, correct the regression, rerun the pipeline and proceed only after the required gates pass.

[Back to pipeline](#delivery-pipeline) · [Try the production incident](#incident-challenge)

### Incident Challenge

`SIMULATION / INC-001` · `SEVERITY: HIGH` · `ENVIRONMENT: DEMO`

A deployment has completed, but the new application version is unhealthy. Some requests return HTTP 5xx and pods repeatedly restart. The previous version was stable.

| Signal | Baseline | Incident |
| :--- | ---: | ---: |
| HTTP 5xx | 0.2% | 12% |
| P95 latency | 180 ms | 1,450 ms |
| Ready replicas | 6/6 | 3/6 |

*All incident numbers are fictional and used only to illustrate troubleshooting.*

**Your move:**

| Decision | Open outcome |
| :--- | :--- |
| Add more replicas immediately | [Scale now](#scale-now) |
| Inspect rollout status, events and logs | [Inspect the release](#inspect-the-release) |
| Ignore the alert and continue deployment | [Continue deployment](#continue-deployment) |

### Scale Now

`OUTCOME: INCONCLUSIVE`

Scaling may help capacity pressure, but a crash loop or bad release can simply create more unhealthy pods. First check whether CPU/memory saturation, failed probes or application errors explain the symptoms.

[Inspect the release](#inspect-the-release) · [Restart challenge](#incident-challenge)

### Continue Deployment

`OUTCOME: RISK INCREASED`

Continuing without investigating can expose more traffic to the unhealthy version. Stop the rollout or limit exposure according to the deployment strategy and incident procedure.

[Inspect the release](#inspect-the-release) · [Restart challenge](#incident-challenge)

### Inspect the Release

`OUTCOME: DIAGNOSIS STARTED`

Check rollout status, recent events, container logs and health probes. In this example, assume the new version is confirmed as the cause and rollback is safe (including database/schema compatibility).

What next? [Restore service](#restore-service) · [Restart challenge](#incident-challenge)

### Restore Service

`OUTCOME: RECOVERY PATH`

Stop further exposure, restore the known-good version through the authorized delivery process, verify error rate, latency and replica readiness, then capture the root cause and improve the release checks. In a GitOps-managed environment, reconcile the rollback with the desired state in Git.

[Play again](#incident-challenge) · [Open the runbook](#terminal-runbook) · [Back to lab](#engineering-lab)

### Terminal Runbook

Read-only examples for a hypothetical Kubernetes deployment named `api` in namespace `demo`. GitHub renders these as copyable code blocks; commands are not executed here.

```bash
# 01 / Inspect workload and recent rollout
kubectl -n demo get deployments,pods
kubectl -n demo rollout status deployment/api
kubectl -n demo describe deployment api
```

```bash
# 02 / Inspect events and application logs
kubectl -n demo get events --sort-by=.lastTimestamp
kubectl -n demo logs deployment/api --all-containers=true --tail=100
```

```promql
# 03 / Example HTTP 5xx ratio (metric names vary by application)
100 * sum(rate(http_requests_total{status=~"5.."}[5m]))
/ sum(rate(http_requests_total[5m]))
```

**Engineering rule:** observe before changing production; verify after recovery.

[Back to lab](#engineering-lab) · [Back to workspace](#mrunix--engineering-workspace)

---

## Education and Projects

| Degree | Institution | Period |
| :--- | :--- | :--- |
| M.Sc. Digital Business Management | Hochschule Hof, Germany | Oct 2025 – present |
| M.Sc. Computer Engineering | Iran University of Science & Technology | Oct 2021 – Sep 2024 |
| B.Sc. Computer Engineering | Qom University | Oct 2017 – Sep 2021 |

### Applied projects

| Project | Contribution |
| :--- | :--- |
| **F.EE · AI training & compliance** | Reviewed an internal AI training concept against EU AI Act and data protection requirements; identified improvements and coordinated tasks with Trello and Teams. Ongoing, WS 2026/27. |
| **BPMN&O · AI for process digitalization** | Contributed to an AI assistant project, including business model, pricing and marketing strategy within the market and sales team. WS 2025/26. |

### Professional development

| Training | Period |
| :--- | :--- |
| LPIC-1 course · Laitec | 2018 |
| LPIC-2 course · Arjang | 2019 |
| Kubernetes online training · Kubedemy | 2020 |
| OpenStack fundamentals · Anisa | 2021 |

---

## Recruiter Desk

**DevOps Engineer mit Erfahrung im Betrieb cloud-nativer Plattformen, in der Automatisierung von CI/CD-Prozessen und im Monitoring verteilter Systeme.** Aktuell studiere ich Digital Business Management an der Hochschule Hof. Ich verbinde technische Erfahrung mit einem Verständnis für Geschäftsprozesse und betriebliche Anforderungen. Innerhalb Deutschlands bin ich umzugsbereit.

| Document | Language | Open / download |
| :--- | :--- | :--- |
| Lebenslauf | Deutsch | [**PDF öffnen ↗**](cv/Lebenslauf_DE.pdf) |
| Resume | English | [**Open PDF ↗**](cv/Resume_EN.pdf) |

The PDFs open in GitHub's file viewer, where they can be downloaded. Public versions omit private contact details; please reach me via LinkedIn.

| Language | Level (self-reported) |
| :--- | :--- |
| German | C1 |
| English | B2 |
| Persian | Native |

[**LinkedIn**](https://de.linkedin.com/in/mrunix1998) · [**GitHub repositories**](https://github.com/mrunix1998?tab=repositories) · [**XING**](https://www.xing.com/profile/Mohammadhossein_Salehinejad) · [Telegram](https://t.me/mrunix1998) · [Instagram](https://www.instagram.com/mohammad331saleh)

---

`AUTOMATE THE REPEATABLE` · `MONITOR WHAT MATTERS` · `RECOVER SAFELY`

[↑ Return to workspace](#mrunix--engineering-workspace)
