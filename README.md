<!-- GitHub-native adaptation of the original V3 Engineering Workspace; no Pages or HTML application. -->
<div align="center">

# Mohammadhossein Salehinejad

**DevOps Engineer · Kubernetes · CI/CD · Cloud-Native Infrastructure**

Germany · Open to nationwide relocation · M.Sc. Digital Business Management (ongoing)

[![Lebenslauf Deutsch (PDF)](assets/cv-de.png)](cv/Lebenslauf_DE.pdf?raw=true) &nbsp; [![Resume English (PDF)](assets/cv-en.png)](cv/Resume_EN.pdf?raw=true)

**[Overview](#production-footprint) · [Experience](#experience) · [Engineering Lab](#engineering-lab) · [Toolkit](#toolkit) · [Education](#education--projects) · [Contact](#kurzprofil-für-recruiter-in-deutschland)**

<img src="assets/dashboard.png" width="100%" alt="Original V3 Engineering Workspace: green and white dashboard, production footprint, support scope, career timeline and recruiter desk" />

<sub>Original dashboard design, embedded unchanged. The visual controls in this image are illustrative; use the actual navigation and PDF links above.</sub>

**[Lebenslauf DE (PDF)](cv/Lebenslauf_DE.pdf?raw=true) · [Resume EN (PDF)](cv/Resume_EN.pdf?raw=true) · [LinkedIn](https://de.linkedin.com/in/mrunix1998) · [Repositories](https://github.com/mrunix1998?tab=repositories)**

</div>

I build cloud-native platforms and make software delivery repeatable. From Kubernetes and CI/CD to monitoring and distributed tracing, I care about what happens **after** the deployment.

## Production footprint

| ~18M | ~300 | ~700 | ~20 |
| :---: | :---: | :---: | :---: |
| Vista platform users | APIs directly supported | Agents directly supported | Zibal bank integrations |

<sub>Approximate historical résumé figures. The Vista platform comprised around 500 APIs and 1,200 agents in total. These are not live metrics.</sub>

## Experience

| Organization | Role | Period |
| :-- | :-- | :-- |
| Quality Hotel Hof, Germany | Reception & IT Support (part-time) | Jul 2026 – present |
| Vista Samaneh Asa, Iran | Senior DevOps Engineer | Jul 2023 – Dec 2025 |
| Zibal Co., Iran | DevOps Engineer | Sep 2022 – Jun 2023 |
| Mahsan Co., Iran | DevOps Engineer | Feb 2021 – Sep 2022 |
| MTYN Co., Iran | DevOps Engineer | Apr 2020 – Feb 2021 |

<details open>
<summary><strong>Vista / Operating a microservices platform at scale</strong></summary>

- Supported around 300 APIs and 700 agents directly within a larger microservices platform serving around 18 million users.
- Developed end-to-end Azure DevOps CI/CD pipelines and standardized deployment processes.
- Operated Kafka and Redis; implemented monitoring and distributed tracing with Prometheus, VictoriaMetrics and OpenTelemetry.
- Supported SLA-oriented incident handling, structured alerting and a highly available Sentry cluster.

`Azure DevOps` `Microservices` `Kafka` `Redis` `Prometheus` `VictoriaMetrics` `OpenTelemetry` `Sentry`

</details>

<details>
<summary><strong>Zibal / Payment infrastructure and container migration</strong></summary>

- Built Jenkins and Ansible CI/CD pipelines for Python backend and JavaScript frontend applications.
- Containerized and migrated a monolithic application into a Docker-based environment.
- Designed and built payment-platform infrastructure with approximately 20 bank integrations.
- Implemented monitoring and alerting with Prometheus, Alertmanager, PromQL and Mattermost; handled production incidents.

`Jenkins` `Ansible` `Docker` `Python` `JavaScript` `Prometheus` `Alertmanager`

</details>

<details>
<summary><strong>Mahsan / Automation and internal developer tooling</strong></summary>

- Automated Jira, Confluence and Jenkins installation and configuration with Bash and Python.
- Developed modular CLI tools and script-based provisioning to standardize server and operational processes.
- Created technical documentation and supported onboarding.

`Bash` `Python` `Jira` `Confluence` `Jenkins` `CLI`

</details>

<details>
<summary><strong>MTYN / Kubernetes, CI/CD and monitoring</strong></summary>

- Built and operated a Kubernetes cluster for Java backend and Angular frontend applications.
- Implemented self-hosted GitLab CI/CD and supported container migration.
- Set up Prometheus and Grafana monitoring; developed a Django tool for SMS notifications.

`Kubernetes` `GitLab CI` `Java` `Angular` `Prometheus` `Grafana` `Django`

</details>

<details>
<summary><strong>Quality Hotel Hof / IT support in Germany</strong></summary>

- Assist with Protel hotel-management software troubleshooting and IT application questions.
- Handle approximately 20 digital bookings and inquiries per shift through Protel and cloud-based Outlook.
- Maintain operational data using Excel and Word.

`Protel` `Outlook` `Excel` `Word` `Application support`

</details>

## Engineering lab

A visual demonstration of delivery and incident handling, with an expandable troubleshooting challenge. All telemetry is simulated.

<img src="assets/lab.png" width="100%" alt="Interactive lab demonstrating a blocked release, synthetic incident metrics and simulated Kubernetes terminal" />

<sub>Original screenshot of the interactive local V3 lab. The terminal and simulation controls in the screenshot do not execute in GitHub; the animated example and expandable incident challenge below are the native README alternatives.</sub>

<p align="center"><img src="assets/pipeline.gif" alt="Animated example of a simulated CI/CD pipeline" width="100%" /></p>

<details>
<summary><strong>Try an incident: regression test failed</strong></summary>

A container builds successfully but a regression test fails. What should happen next?

<details>
<summary>Deploy anyway</summary>

A failed quality gate should normally block a release. Introducing a known risk to production is not the default.

</details>

<details>
<summary>Stop, inspect logs, fix and re-run</summary>

Preserve the running version, investigate the failure and verify the pipeline before deploying again.

</details>
</details>

<details>
<summary><strong>Delivery architecture / reference design</strong></summary>

```mermaid
flowchart LR
    A[Git commit] --> B[CI build]
    B --> C{Tests pass?}
    C -->|No| D[Stop and fix]
    D --> A
    C -->|Yes| E[Container registry]
    E --> F[GitOps]
    F --> G[Kubernetes]
    G --> H[Metrics / logs / traces]
    H --> I[Alerts and feedback]
    I --> A
```

Conceptual architecture, not a reconstruction of an employer system. The original lab used synthetic telemetry and a mock shell; this README displays its visual demonstration.

</details>

## Toolkit

My stack is organized by what each technology helps me do, rather than self-assigned skill percentages.

| Discipline | Technologies |
| :-- | :-- |
| Platform & containers | Kubernetes (EKS, AKS, GKE), Docker, Helm, Argo CD |
| CI/CD & automation | Azure DevOps, GitLab CI, Jenkins, GitHub Actions |
| Cloud & infrastructure | AWS, Azure, GCP, OpenStack, Terraform (modules, remote state), Ansible, CloudFormation (basic) |
| Observability | Prometheus, Grafana, ELK Stack, Loki, Promtail, VictoriaMetrics, OpenTelemetry, Jaeger, Alertmanager, Sentry |
| Data & messaging | PostgreSQL, MySQL, MongoDB, Redis, Apache Kafka |
| Systems & networking | Linux administration, Bash, Python, networking, high availability |
| Identity & security | Keycloak, Active Directory, IAM, secrets management, SSL/TLS |
| Storage & platform tools | Ceph, MinIO, Nexus, JFrog Artifactory, n8n, Make, Qdrant, Metabase, self-hosted Jupyter Notebook |
| Application development | Python, Django, C#, .NET Framework 4.x, .NET 6/7/8, REST APIs, Angular, JavaScript, HTML5, CSS, Bootstrap |
| Engineering & collaboration | CI/CD design, microservices, containerization, technical standards, architecture guidelines, mentoring, stakeholder management |
| Business process management | BPMN 2.0, Signavio, Celonis, Make, process modeling, analysis & optimization |

<details>
<summary><strong>Visual stack / the toolbox</strong></summary>

**Platform and cloud**

<img alt="Linux, Kubernetes, Docker, Helm, AWS, Azure, Google Cloud, Terraform, Ansible" src="https://skillicons.dev/icons?i=linux,kubernetes,docker,aws,azure,gcp,terraform,ansible&amp;perline=8" />

**Delivery and development**

<img alt="Git, GitHub, GitLab, Jenkins, Bash, Python, Django, Angular, JavaScript, HTML, CSS, .NET" src="https://skillicons.dev/icons?i=git,github,gitlab,jenkins,bash,py,django,angular,js,html,css,dotnet&amp;perline=6" />

**Observability and data**

<img alt="Prometheus, Grafana, Elasticsearch, PostgreSQL, MySQL, MongoDB, Redis, Kafka" src="https://skillicons.dev/icons?i=prometheus,grafana,elasticsearch,postgres,mysql,mongodb,redis,kafka&amp;perline=8" />

</details>

## Education & projects

**M.Sc. Digital Business Management** · Hochschule Hof, Germany · Since Oct 2025

<details open>
<summary><strong>F.EE / AI training & compliance review (WS 2026/27)</strong></summary>

Contributing to a structured review of an internal AI training concept against EU AI Act and data protection requirements. Reviewing documentation, identifying improvements and coordinating team tasks using Trello and Microsoft Teams. Ongoing university practice project; not a legal certification.

</details>

<details>
<summary><strong>BPMN&O / AI assistant for process digitalization (WS 2025/26)</strong></summary>

Contributed to an AI assistant project supporting business-process digitalization, with a focus on business model, pricing and marketing strategy in the Market & Sales team.

</details>

**M.Sc. Computer Engineering** · Iran University of Science & Technology · Oct 2021 – Sep 2024 · ZAB-evaluated

**B.Sc. Computer Engineering** · Qom University · Oct 2017 – Sep 2021 · recognized as equivalent (ZAB)

<details>
<summary><strong>Further training & languages</strong></summary>

| Training | Period |
| :-- | :-- |
| LPIC-1 training, Laitec Akademie | Jun–Sep 2018 |
| LPIC-2 training, Arjang Akademie | Feb–Jul 2019 |
| Kubernetes online training, Kubedemy.io | May–Sep 2020 |
| OpenStack fundamentals, Anisa Akademie | Jun–Aug 2021 |

Training is listed separately from confirmed certification status. Kubernetes exam status is not stated as a completed certification.

German C1 · English B2 · Persian native (as stated in my résumé).

</details>

## About me, as configuration

```yaml
name: Mohammadhossein Salehinejad
role: DevOps Engineer
location: Germany
focus:
  - Kubernetes & cloud-native infrastructure
  - CI/CD & infrastructure automation
  - Observability & reliability
currently_learning:
  - Python and Django
  - Advanced platform engineering
principles:
  - automate everything repeatable
  - monitor what matters
  - deploy small, deploy often
  - recover fast
  - improve continuously
```

## Design archive

<details>
<summary><strong>Original dark DevOps dashboard (V1)</strong></summary>

<img src="assets/first-dashboard.png" alt="Original dark DevOps control center" width="100%" />

</details>

<details>
<summary><strong>Original portfolio design (V2)</strong></summary>

<img src="assets/v2-dashboard.png" alt="Original V2 portfolio design preview" width="100%" />

</details>

## GitHub activity

[Repositories](https://github.com/mrunix1998?tab=repositories) · [Contribution overview](https://github.com/mrunix1998)

<details>
<summary>Optional contribution streak card</summary>

<p align="center"><img alt="GitHub contribution streak from a third-party service" src="https://streak-stats.demolab.com/?user=mrunix1998&amp;theme=default&amp;hide_border=true&amp;background=F5F8F3&amp;stroke=277B5D&amp;ring=277B5D&amp;fire=277B5D" width="480" /></p>

The card is provided by an external service. Public contribution activity does not represent confidential employer work.

</details>

## Kurzprofil für Recruiter in Deutschland

DevOps Engineer mit praktischer Erfahrung im Betrieb cloud-nativer Plattformen, in der Automatisierung von CI/CD-Pipelines sowie im Monitoring und Incident Management. Derzeit studiere ich Digital Business Management (M.Sc.) an der Hochschule Hof. Mein Hintergrund verbindet Computer Engineering, DevOps und digitale Geschäftsprozesse. Ich bin bundesweit umzugsbereit.

**[Lebenslauf DE (PDF)](cv/Lebenslauf_DE.pdf) · [Resume EN (PDF)](cv/Resume_EN.pdf) · [LinkedIn](https://de.linkedin.com/in/mrunix1998) · [XING](https://www.xing.com/profile/Mohammadhossein_Salehinejad)**

<details>
<summary>Other ways to connect</summary>

[GitHub](https://github.com/mrunix1998) · [Telegram](https://t.me/mrunix1998) · [Instagram](https://www.instagram.com/mohammad331saleh)

</details>

---

<p align="center"><code>$ echo "Reliable systems. Small releases. Fewer surprises."</code></p>
