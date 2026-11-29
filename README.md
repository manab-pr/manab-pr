<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=140&section=header&text=Manab%20Pratim%20Maity&fontSize=48&fontColor=ffffff&fontAlignY=55&desc=Backend%20%26%20DevOps%20Engineer%20%C2%B7%20Go%20%C2%B7%20Kubernetes%20%C2%B7%20AWS&descAlignY=75&descSize=16&animation=fadeIn" width="100%"/>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Open%20to-Remote%20roles%20worldwide-3fb950?style=for-the-badge" />
  &nbsp;
  <img src="https://img.shields.io/badge/OpenLane-22%20merged%20PRs-7c3aed?style=for-the-badge&logo=github&logoColor=white" />
  &nbsp;
  <img src="https://komarev.com/ghpvc/?username=manab-pr&style=for-the-badge&color=0d1117&label=PROFILE+VIEWS" />
</div>

<br/>

Backend & DevOps engineer with 2.5+ years of experience building and running Go microservices on AWS. I like owning a feature end to end: the service code, the database schema, the Docker image, the Kubernetes manifests and the pipeline that ships it.

Most of my day-to-day work is in private repositories at Evtaar, which is why my contribution graph is busy and my public repos are quieter.

### `$ whoami`

```go
manab := Engineer{
    Role:     "Backend & DevOps Engineer",
    Location: "Kolkata, India 🇮🇳",
    Now:      "Go microservices on AWS EKS @ Evtaar (Dubai, UAE · remote)",
    Stack:    []string{"Go", "PostgreSQL", "Redis", "Docker", "Kubernetes", "AWS", "GitHub Actions"},
    OSS:      "22 merged PRs in OpenLane core",
    OpenTo:   "Remote Backend / DevOps / Platform roles, worldwide 🌍",
    Contact:  "manab2001maity@gmail.com",
}
```

---

### 💼 Experience

| Role | Company | Period |
|:---|:---|:---|
| **Go Developer** (backend & DevOps) | Evtaar Software Solutions, Dubai, UAE (remote) | Nov 2025 – Present |
| **Development Team Lead** | Fordel Studios, Siliguri, India | May 2025 – Nov 2025 |
| **Associate Developer** | Fordel Studios, Siliguri, India | Jan 2025 – Apr 2025 |
| **Software Engineer Intern** | Vyoma Innovus Global, Kolkata, India | Aug 2024 – Dec 2024 |

**At Evtaar.** A multi-tenant HR and business platform built as 20+ Go microservices on AWS EKS.
- Multi-country payroll: UAE WPS/SIF and India PF/ESI/TDS, with per-bank payment file formats
- Storage subscriptions across payments, a quota ledger and documents, linked with SNS/SQS events and backed by S3
- Real-time updates with Redis Pub/Sub fan-out and WebSockets, replacing polling without adding Kafka
- CI/CD with GitHub Actions: Docker builds pushed to ECR and deployed to EKS, with separate dev and prod pipelines
- Kubernetes manifests and secrets, PgBouncer in front of RDS, and one migration system for every service's schema

**At Fordel Studios.** Built the Sparto B2B spare-parts eCommerce backend from scratch (MongoDB, REST, Razorpay, Redis, Docker + Nginx on a VPS, S3), then led backend development for the We Care Packages travel marketplace (Go, Gin).

---

### 🌱 Open source

**[OpenLane](https://github.com/theopenlane/core)**, a security-compliance platform written in Go. **22 merged PRs**, including:
- Directory sync integrations: [Authentik](https://github.com/theopenlane/core/pull/2347), [Keycloak](https://github.com/theopenlane/core/pull/2402), [Zitadel](https://github.com/theopenlane/core/pull/2466)
- The notifications system, from the [schema foundation](https://github.com/theopenlane/core/pull/1560) to [GraphQL subscriptions over WebSockets](https://github.com/theopenlane/core/pull/1506), [mentions](https://github.com/theopenlane/core/pull/1758) and [bulk mark-as-read](https://github.com/theopenlane/core/pull/1993)
- Fixes for a [race condition on shared config](https://github.com/theopenlane/core/pull/2022) and a [ticker that never stopped](https://github.com/theopenlane/core/pull/2005)
- [Authentication](https://github.com/theopenlane/core/pull/1423) and [GraphQL complexity](https://github.com/theopenlane/core/pull/1429) metrics, and [organization ownership transfer](https://github.com/theopenlane/core/pull/1447)
- A session fix in [theopenlane/iam](https://github.com/theopenlane/iam/pull/494)

**In review**
- Grafana Loki: [extend congestion control to object-store writes](https://github.com/grafana/loki/pull/24515), [support the S3 Express One Zone storage class](https://github.com/grafana/loki/pull/24301)
- Grafana Pyroscope: [configurable minimum step duration](https://github.com/grafana/pyroscope/pull/4536)

**Also merged:** [dynamic crafting recipes](https://github.com/df-mc/dragonfly/pull/1130) in Dragonfly, a Minecraft Bedrock server written in Go

---

### 🔭 Building now

**[dolphin](https://github.com/manab-pr/dolphin)**: a self-hosted context hub that keeps every developer's AI agents in sync. It stores shared, versioned, human-approved engineering context that Claude Code, Codex, Cursor or any MCP client can use. One Go binary plus PostgreSQL.

---

### 🧩 Tech stack

<div>
  <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/GraphQL-E10098?logo=graphql&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/gRPC-4285F4?logo=google&logoColor=white&style=for-the-badge" height="28"/>
  <br/>
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white&style=for-the-badge" height="28"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge" height="28"/>
</div>

**AWS:** EKS · ECR · RDS · S3 · SNS/SQS · SES · Cognito

---

### 🎓 Education

MCA, University of North Bengal (2022–2024) · BSc Physics, Panskura Banamali College (2019–2022)

---

### 🌐 Find me

<a href="https://linkedin.com/in/manab-pratim"><img src="https://img.shields.io/badge/LinkedIn-manab--pratim-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://www.manabpratim.online/"><img src="https://img.shields.io/badge/Website-manabpratim.online-111827?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
<a href="https://twitter.com/pratim_manab"><img src="https://img.shields.io/badge/Twitter-pratim__manab-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white"/></a>
<a href="mailto:manab2001maity@gmail.com"><img src="https://img.shields.io/badge/Email-manab2001maity%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>

<br/>

<div align="center">
  <img height="160" src="https://streak-stats.demolab.com?user=manab-pr&hide_border=true&background=0d1117&ring=7c3aed&fire=f59e0b&currStreakLabel=06b6d4&sideLabels=7d8590&dates=7d8590&stroke=21262d&currStreakNum=f0f6fc&sideNums=c9d1d9" />
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/manab-pr/manab-pr/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/manab-pr/manab-pr/output/github-snake.svg"/>
    <img alt="contribution snake" src="https://raw.githubusercontent.com/manab-pr/manab-pr/output/github-snake-dark.svg" width="97%"/>
  </picture>
</div>
