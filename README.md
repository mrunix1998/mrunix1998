<!-- MR.UNIX / Engineering Workspace. GitHub-native profile; no Pages, JavaScript or external hosting. -->
<p align="center">
  <img src="./assets/hero.png" alt="MR.UNIX — Mohammadhossein Salehinejad, DevOps and Platform Engineer based in Germany. Building reliable systems, one deployment at a time." width="100%" />
</p>

<h1 align="center">Mohammadhossein Salehinejad</h1>
<p align="center"><strong>DevOps Engineer · Kubernetes · CI/CD · Cloud-Native Infrastructure</strong><br/>Germany · Open to nationwide relocation</p>

<p align="center">
  <a href="./cv/Lebenslauf_DE.pdf?raw=true"><strong>↓ Lebenslauf (DE)</strong></a> &nbsp;·&nbsp;
  <a href="./cv/Resume_EN.pdf?raw=true"><strong>↓ Resume (EN)</strong></a> &nbsp;·&nbsp;
  <a href="https://de.linkedin.com/in/mrunix1998">LinkedIn ↗</a> &nbsp;·&nbsp;
  <a href="https://github.com/mrunix1998?tab=repositories">Repositories ↗</a>
</p>

<p align="center">
  <a href="#01--overview">Overview</a> &nbsp; / &nbsp;
  <a href="#02--experience">Experience</a> &nbsp; / &nbsp;
  <a href="#03--engineering-lab">Engineering Lab</a> &nbsp; / &nbsp;
  <a href="#04--technology-stack">Stack</a> &nbsp; / &nbsp;
  <a href="#05--education--projects">Education</a> &nbsp; / &nbsp;
  <a href="#06--recruiter-desk">Contact</a>
</p>

---

## 01 / Overview

**I build the infrastructure that makes software dependable.** My experience spans production microservices, automated delivery, monitoring and incident response. I am currently studying Digital Business Management at Hof University of Applied Sciences, bringing a business perspective to technical decisions.

<table>
  <tr>
    <td width="25%" align="center"><h2>~18M</h2><strong>Platform users</strong><br/><sub>Vista ecosystem</sub></td>
    <td width="25%" align="center"><h2>~300</h2><strong>APIs</strong><br/><sub>Directly supported</sub></td>
    <td width="25%" align="center"><h2>~700</h2><strong>Agents</strong><br/><sub>Directly supported</sub></td>
    <td width="25%" align="center"><h2>~20</h2><strong>Bank integrations</strong><br/><sub>Zibal platform</sub></td>
  </tr>
</table>

<sub>Approximate historical figures from my CV. The 18M figure describes the overall platform, not my individual user base.</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Platform engineering</h3>
      Build and operate containerized applications, Kubernetes environments and repeatable infrastructure.
    </td>
    <td width="50%" valign="top">
      <h3>Delivery &amp; automation</h3>
      Design CI/CD workflows, standardize deployment processes and remove repetitive operational work.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Observability</h3>
      Connect metrics, logs, traces and alerts to make production failures easier to understand.
    </td>
    <td valign="top">
      <h3>Business &amp; engineering</h3>
      Connect infrastructure choices to reliability, process improvement and practical business needs.
    </td>
  </tr>
</table>

<details>
<summary><strong>Open my engineering profile as YAML</strong></summary>

```yaml
engineer: Mohammadhossein Salehinejad
alias: mrunix1998
base: Germany
focus:
  - Cloud-native platforms
  - CI/CD and infrastructure automation
  - Observability and reliability
  - Application integration
currently_exploring:
  - Advanced platform engineering
  - Python and Django
  - AI-enabled business process digitalization
principles:
  - Automate repeatable work
  - Monitor what matters
  - Deploy in small, verifiable steps
  - Recover safely and learn from incidents
```

</details>

---

## 02 / Experience

A selection of the systems and operational challenges I have worked on. Expand any role to explore the details.

| Period | Organization | Role / focus |
| :--- | :--- | :--- |
| Jul 2026 – Present | Quality Hotel Hof · Germany | Reception & IT support, part-time |
| Jul 2023 – Dec 2025 | Vista Samaneh Asa | Senior DevOps Engineer |
| Sep 2022 – Jun 2023 | Zibal | DevOps Engineer · Payments |
| Feb 2021 – Sep 2022 | Mahsan | DevOps Engineer · Automation |
| Apr 2020 – Feb 2021 | MTYN | DevOps Engineer · Kubernetes |

<details open>
<summary><strong>Vista Samaneh Asa · Operating microservices at scale</strong> <sub> / 2023–2025</sub></summary>

**The environment:** A microservices platform of approximately 500 APIs and 1,200 agents serving around 18 million users.

**My contribution:** Direct support for approximately 300 APIs and 700 agents; end-to-end CI/CD automation in Azure DevOps; Kafka and Redis operations; monitoring and distributed tracing with Prometheus, VictoriaMetrics and OpenTelemetry; SLA-oriented incident handling and operation of a highly available Sentry cluster.

**Tools:** `Azure DevOps` `Kafka` `Redis` `Prometheus` `VictoriaMetrics` `OpenTelemetry` `Sentry`

</details>

<details>
<summary><strong>Zibal · Reliable payment infrastructure</strong> <sub> / 2022–2023</sub></summary>

**The environment:** A payment platform connected to approximately 20 banks.

**My contribution:** Designed and built platform infrastructure, automated CI/CD with Jenkins and Ansible, containerized a monolithic application, and implemented monitoring, alerting and production incident handling.

**Tools:** `Jenkins` `Ansible` `Docker` `Prometheus` `Alertmanager` `PromQL` `Mattermost`

</details>

<details>
<summary><strong>Mahsan · Turning manual operations into automation</strong> <sub> / 2021–2022</sub></summary>

Automated installation and configuration of Jira, Confluence and Jenkins with Bash and Python. Built modular CLI tools and provisioning scripts to standardize server operations, wrote technical documentation and supported team onboarding.

**Tools:** `Linux` `Bash` `Python` `Jira` `Confluence` `Jenkins`

</details>

<details>
<summary><strong>MTYN · Building containerized application platforms</strong> <sub> / 2020–2021</sub></summary>

Built and operated a Kubernetes cluster for Java and Angular applications. Implemented self-hosted GitLab CI/CD, supported migration to containers, established Prometheus/Grafana monitoring and developed a Django SMS notification tool.

**Tools:** `Kubernetes` `GitLab CI` `Docker` `Prometheus` `Grafana` `Django`

</details>

<details>
<summary><strong>Quality Hotel Hof · IT support in Germany</strong> <sub> / Since July 2026</sub></summary>

Part-time reception and application support alongside my master's studies: troubleshooting Protel and IT application questions, handling digital bookings with Protel and Outlook, and maintaining operational data with Excel and Word.

</details>

---

## 03 / Engineering Lab

**From a commit to a healthy deployment.** The visual below is an illustrative CI/CD simulation, not live infrastructure or a former employer's system.

<p align="center">
  <img src="./assets/pipeline.gif" alt="Simulated CI/CD workflow: commit, build, test, deploy and monitor. A failed test blocks a deployment before a successful retry." width="100%" />
</p>

<details open>
<summary><strong>Inspect the reference architecture</strong></summary>

```mermaid
flowchart TD
    A[Git commit] --> B[CI build]
    B --> C{Quality gates pass?}
    C -->|No| D[Inspect logs and fix]
    D --> A
    C -->|Yes| E[Container registry]
    E --> F[GitOps deployment]
    F --> G[Kubernetes workloads]
    G --> H[Metrics, logs and traces]
    H --> I[Alerts and incident response]
    I --> D
```

<sub>Conceptual architecture illustrating engineering practices, not a reconstruction of any confidential production system.</sub>

</details>

### Incident challenge / what would you do?

A regression test fails during CI. The currently deployed version is still healthy. Choose a response and expand it.

<details>
<summary><strong>A / Deploy anyway and investigate later</strong></summary>

A failed quality gate signals a known risk. Bypassing it can introduce a regression into production. The safer default is to keep the healthy deployment running and investigate the failure first.

</details>

<details>
<summary><strong>B / Stop the pipeline and inspect the failing test</strong></summary>

Preserve the healthy version, inspect the logs, reproduce and correct the regression, then rerun the gates before promoting the new artifact. Verify the deployment with health checks and telemetry. This is the preferred default in this scenario.

</details>

<details>
<summary><strong>C / Roll back production immediately</strong></summary>

In this scenario the failed build was not deployed and production is healthy, so a rollback would be unnecessary. Rollback becomes relevant when a release has already caused a production regression.

</details>

<details>
<summary><strong>Open a sample Kubernetes diagnostic runbook</strong></summary>

```bash
# Example commands for an authorized, non-production lab.
kubectl get pods -n demo
kubectl get events -n demo --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name> -n demo
kubectl logs <pod-name> -n demo --previous
kubectl rollout status deployment/demo -n demo
```

These are example diagnostics, not a live terminal. Check the context and namespace before running any command.

</details>

---

## 04 / Technology Stack

Technologies I have worked with or studied, organized by engineering problem rather than unmeasurable skill percentages.

| Engineering area | Technologies |
| :--- | :--- |
| **Platform & GitOps** | Kubernetes (EKS, AKS, GKE), Docker, Helm, Argo CD |
| **Delivery & automation** | Azure DevOps, GitLab CI, Jenkins, GitHub Actions |
| **Cloud & IaC** | AWS, Microsoft Azure, GCP, Terraform, Ansible, CloudFormation (basics), OpenStack (foundations) |
| **Observability** | Prometheus, Grafana, OpenTelemetry, VictoriaMetrics, ELK, Loki, Promtail, Jaeger, Alertmanager, Sentry |
| **Data & messaging** | PostgreSQL, MySQL, MongoDB, Redis, Apache Kafka |
| **Systems & backend** | Linux, Bash, Python, Django, C#, .NET Framework / .NET 6–8, REST APIs |
| **Web technologies** | Angular, JavaScript, HTML5, CSS, Bootstrap |

<details>
<summary><strong>Explore additional technologies and engineering practices</strong></summary>

| Area | Tools / practices |
| :--- | :--- |
| Identity & security | Keycloak, Active Directory, IAM, secrets management, TLS |
| Storage | Ceph, MinIO |
| Artifact management | Nexus, JFrog Artifactory |
| Data & workflow tools | n8n, Make, Qdrant, Metabase, self-hosted Jupyter Notebook |
| Engineering | Microservices, networking, high availability, deployment standardization, technical documentation, mentoring |
| Business processes | BPMN 2.0, Signavio, Celonis, process modeling and optimization |

</details>

<details>
<summary><strong>Professional development</strong></summary>

- LPIC-1 course / Laitec Academy, 2018
- LPIC-2 course / Arjang Academy, 2019
- Kubernetes training / Kubedemy.io, 2020
- OpenStack foundations / Anisa Academy, 2021

Training is listed separately from verified certifications; see my CV for details.

</details>

---

## 05 / Education & Projects

| Degree | Institution | Period |
| :--- | :--- | :--- |
| M.Sc. Digital Business Management | Hof University of Applied Sciences, Germany | Since Oct 2025 |
| M.Sc. Computer Engineering | Iran University of Science & Technology | 2021–2024 |
| B.Sc. Computer Engineering | Qom University | 2017–2021 |

The Iranian university degrees have ZAB evaluation / recognition as described in my CV.

<details>
<summary><strong>F.EE · AI training and compliance</strong> <sub> / University practice project, WS 2026/27</sub></summary>

Review an internal AI training concept against EU AI Act and data protection requirements. Contribute to document reviews, identify improvement opportunities and coordinate team tasks using Trello and Microsoft Teams. This is a university project, not a formal legal compliance certification.

</details>

<details>
<summary><strong>BPMN&O · AI-assisted process digitalization</strong> <sub> / University practice project, WS 2025/26</sub></summary>

Contribute to an AI assistant concept for business process digitalization, including the business model, pricing and marketing strategy in the market and sales team.

</details>

<p><a href="https://github.com/mrunix1998?tab=repositories"><strong>Explore my public repositories ↗</strong></a></p>

---

## 06 / Recruiter Desk

**Für Recruiterinnen und Recruiter in Deutschland**

Ich bin DevOps Engineer mit praktischer Erfahrung im Betrieb cloud-nativer Plattformen, in der Automatisierung von CI/CD-Pipelines sowie im Monitoring und Incident Management. Derzeit studiere ich Digital Business Management an der Hochschule Hof. Ich bin bundesweit umzugsbereit und interessiere mich für Aufgaben in DevOps, Cloud-Infrastruktur und Platform Engineering.

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <h3>DE / Lebenslauf</h3>
      <p>Berufserfahrung, Ausbildung und technische Kompetenzen.</p>
      <a href="./cv/Lebenslauf_DE.pdf?raw=true"><strong>↓ PDF herunterladen</strong></a><br/>
      <a href="./cv/Lebenslauf_DE.pdf">PDF auf GitHub ansehen</a>
    </td>
    <td width="50%" valign="top" align="center">
      <h3>EN / Resume</h3>
      <p>Professional experience, education and technical skills.</p>
      <a href="./cv/Resume_EN.pdf?raw=true"><strong>↓ Download PDF</strong></a><br/>
      <a href="./cv/Resume_EN.pdf">View PDF on GitHub</a>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://de.linkedin.com/in/mrunix1998"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="https://www.xing.com/profile/Mohammadhossein_Salehinejad">XING</a> &nbsp;·&nbsp;
  <a href="https://github.com/mrunix1998">GitHub</a> &nbsp;·&nbsp;
  <a href="https://t.me/mrunix1998">Telegram</a> &nbsp;·&nbsp;
  <a href="https://www.instagram.com/mohammad331saleh">Instagram</a>
</p>

<details>
<summary>Languages / Sprachen</summary>

German (C1), English (B2), Persian (native), as stated in my CV.

</details>

---

<p align="center"><strong>MR.UNIX</strong> / Build. Observe. Improve.<br/><sub>GitHub-native portfolio · No separate website · Illustrative lab, real career history.</sub></p>
