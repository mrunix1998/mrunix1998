
<p align="center">
  <a href="#profile-systems">
    <img src="images/header-motion.gif" width="920" alt="MR.UNIX — animated cloud-native infrastructure network"/>
  </a>
</p>

<h1 align="center">
  Hi 👋, I'm Mohammadhossein Salehinejad
</h1>

<h3 align="center">
  DevOps Engineer | Kubernetes | CI/CD | Cloud-Native Infrastructure
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Platform_Engineering-174C49?style=for-the-badge&logo=kubernetes&logoColor=8DE1D9" alt="Platform Engineering"/>
  <img src="https://img.shields.io/badge/Automation_First-172B35?style=for-the-badge&logo=ansible&logoColor=8DE1D9" alt="Automation First"/>
  <img src="https://img.shields.io/badge/Cloud_Native-263954?style=for-the-badge&logo=docker&logoColor=8DE1D9" alt="Cloud Native"/>
</p>

<p align="center">
  <a href="#profile-connect"><b>🌐 Connect With Me</b></a> &nbsp;·&nbsp;
  <a href="#profile-about"><b>🚀 About Me</b></a> &nbsp;·&nbsp;
  <a href="#profile-skills"><b>⚡ Skill Matrix</b></a>
  <br/>
  <a href="#profile-certifications"><b>🏅 Certifications</b></a> &nbsp;·&nbsp;
  <a href="#profile-systems"><b>🏗️ Systems I Like To Build</b></a>
  <br/>
  <a href="#profile-principles"><b>🎯 DevOps Principles</b></a> &nbsp;·&nbsp;
  <a href="#profile-stats"><b>📊 GitHub Stats</b></a>
</p>

<a name="profile-connect"></a>

## 🌐 Connect With Me

<p align="center">
  <a href="https://github.com/mrunix1998" target="_blank"><img src="https://skillicons.dev/icons?i=github" width="48" height="48" alt="GitHub"/></a>
  &nbsp;&nbsp;
  <a href="https://de.linkedin.com/in/mrunix1998" target="_blank"><img src="https://skillicons.dev/icons?i=linkedin" width="48" height="48" alt="LinkedIn"/></a>
  &nbsp;&nbsp;
  <a href="https://t.me/mrunix1998" target="_blank"><img src="https://cdn.simpleicons.org/telegram/26A5E4" width="48" height="48" alt="Telegram"/></a>
  &nbsp;&nbsp;
  <a href="https://www.instagram.com/mohammad331saleh" target="_blank"><img src="https://skillicons.dev/icons?i=instagram" width="48" height="48" alt="Instagram"/></a>
</p>

<a name="profile-about"></a>

## 🚀 About Me

<details>
<summary><b>About Me · YAML</b></summary>

```yaml
name: Mohammadhossein Salehinejad
role: DevOps Engineer
location: Germany

focus:
  - Kubernetes
  - CI/CD Pipelines
  - Cloud-Native Infrastructure
  - Infrastructure Automation
  - Observability & Monitoring

currently_learning:
  - Python
  - Django
  - Advanced Platform Engineering

mindset:
  - automate everything
  - monitor what matters
  - build reliable systems
```

</details>

<p align="center">
  <a href="https://github.com/mrunix1998/Mo_Sa-Lebenslauf">
    <img src="images/resume-motion.gif" width="860" alt="Looking for my resume? Explore my professional journey! Available in English &amp; German. 🔎 EXPLORE MY CV"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/mrunix1998/Mo_Sa-Lebenslauf"><kbd><b>🔎 Explore my CV — English | German →</b></kbd></a>
</p>

<a name="profile-skills"></a>

## ⚡ Skill Matrix

| Domain | Tools & Technologies |
| :--- | :--- |
| **Platform & Containers** | ![Kubernetes, Docker, Helm](https://skillicons.dev/icons?i=kubernetes,docker,helm&theme=dark) <br> `Kubernetes` `Docker` `Helm` `Argo CD` |
| **Cloud Infrastructure** | ![AWS, Azure, Google Cloud, OpenStack](https://skillicons.dev/icons?i=aws,azure,gcp,openstack&theme=dark) <br> `AWS` `Azure` `GCP` `OpenStack` |
| **CI/CD & Delivery** | ![GitLab, Jenkins, GitHub Actions](https://skillicons.dev/icons?i=gitlab,jenkins,githubactions&theme=dark) <br> `GitLab CI` `Jenkins` `GitHub Actions` `Azure DevOps` |
| **Infrastructure as Code** | ![Terraform, Ansible](https://skillicons.dev/icons?i=terraform,ansible&theme=dark) <br> `Terraform` `Ansible` |
| **Observability** | ![Prometheus, Grafana, Elasticsearch](https://skillicons.dev/icons?i=prometheus,grafana,elasticsearch&theme=dark) <br> `Prometheus` `Grafana` `ELK Stack` `OpenTelemetry` `Alertmanager` |
| **Data & Messaging** | ![PostgreSQL, MySQL, Redis, Kafka](https://skillicons.dev/icons?i=postgres,mysql,redis,kafka&theme=dark) <br> `PostgreSQL` `MySQL` `Redis` `Apache Kafka` |
| **Systems & Backend** | ![Linux, Bash, Python, Django](https://skillicons.dev/icons?i=linux,bash,python,django&theme=dark) <br> `Linux` `Bash` `Python` `Django` |

<a name="profile-certifications"></a>

## 🏅 Certifications & Digital Badges

Professional certifications and verified digital badges reflecting my commitment to continuous learning and technical development.

<p align="center">
  <a href="https://www.credly.com/badges/3c171994-3588-40dc-acea-d5fc2cc3e69f/public_url">
    <img src="images/professional-scrum-maste.png" width="150" alt="Verified Credly Digital Badge"/>
  </a>
</p>

<p align="center">
  <a href="https://www.credly.com/badges/3c171994-3588-40dc-acea-d5fc2cc3e69f/public_url">
    <kbd><b>✓ Verify Credential on Credly →</b></kbd>
  </a>
</p>

<a name="profile-systems"></a>

## 🏗️ Systems I Like To Build

The kind of delivery and operations workflow I like to build: automated, observable and recoverable.

<p align="center">
  <img src="images/pipeline-motion.gif" width="920" alt="Animated conceptual delivery flow from Git commit to observability"/>
</p>

<details>
<summary><b>Quality gate · GitOps deployment · Observability</b></summary>

```mermaid
flowchart TD
    A[Git commit] --> B[CI build and tests]
    B --> C{Quality gate}

    C -->|Pass| D[Container registry]
    C -->|Fail| E[Fix and retest]
    E --> A

    D --> F[GitOps deployment]
    F --> G[Kubernetes workloads]
    G --> H[Metrics, logs and traces]
    H --> I[Alerts and incident response]
    I -->|Feedback| A

    classDef delivery fill:#174c49,stroke:#36BEB6,color:#ffffff
    classDef check fill:#493924,stroke:#d9a85b,color:#ffffff
    classDef ops fill:#263954,stroke:#7297ce,color:#ffffff

    class A,B,D,F,G delivery
    class C,E check
    class H,I ops
```

</details>

*Conceptual reference architecture, not a live production system.*

<a name="profile-principles"></a>

## 🎯 DevOps Principles

<details open>
<summary><b>my engineering playbook</b></summary>

```bash
# my engineering playbook

$ automate --everything
$ monitor  --what-matters
$ deploy   --small --often
$ recover  --safely
$ improve  --continuously
```

</details>

> A good platform makes the right thing easy: ship changes, understand failures, and recover with confidence.

<a name="profile-stats"></a>

## 📊 GitHub Stats

<p align="center">
  <a href="https://github.com/mrunix1998">
    <img width="520" alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=mrunix1998&amp;theme=dark&amp;hide_border=true&amp;background=0D1117&amp;ring=36BEB6&amp;fire=36BEB6&amp;currStreakLabel=36BEB6&amp;currStreakNum=EAF5F3&amp;sideNums=EAF5F3&amp;sideLabels=36BEB6&amp;dates=A2BBBE&amp;stroke=28515A"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/mrunix1998?tab=repositories">
    <kbd><b>Explore my repositories →</b></kbd>
  </a>
</p>

---

<p align="center">
  <b>Build with intent. Automate the repeatable. Keep systems reliable.</b>
</p>
