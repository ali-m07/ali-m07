<p align="center">
  <img src="assets/banner_am.svg" width="100%" alt="Ali Mansouri — Solutions Architect, cloud-native engineer, and Futures Studies researcher" />
</p>

<p align="center">
  <a href="https://ali-m07.github.io/resume/"><img src="https://img.shields.io/badge/RESUME-View%20my%20CV-13BFA1?style=for-the-badge" alt="Resume" /></a>
  <a href="https://www.linkedin.com/in/ali-mansouri-a7984215b/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ali.mansouri1998@gmail.com"><img src="https://img.shields.io/badge/EMAIL-Say%20hello-7568E8?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<h1 align="center">Hi, I'm Ali Mansouri 👋</h1>

<p align="center"><strong>Solutions Architect</strong> · Cloud-Native Systems · Enterprise AI · Strategic Foresight</p>

<p align="center"><strong>Location: Türkiye · Actively seeking opportunities · Open to international offers</strong></p>

<p align="center"><a href="https://gist.github.com/ali-m07/1f9a5f09b3aee750af767914b3872075"><strong>Hiring a Solutions Architect? Read and share my job search post</strong></a></p>

**I am actively seeking my next Solutions Architect role.** I welcome opportunities in **Türkiye**, international remote roles, and offers in other countries with visa sponsorship or relocation support. Relocation remains a firm priority, and I am ready to discuss next steps with employers for a suitable job offer. For opportunities or recruiter enquiries, please [contact me directly](mailto:ali.mansouri1998@gmail.com).

I am a **Solutions Architect** with **5+ years** of experience spanning discovery and systems modeling, Python services, enterprise integrations, Kubernetes deployments, and production AI automation. I turn business goals and constraints into architecture that teams can build, operate, and evolve.

My PhD work in **Futures Studies** adds a longer horizon to those decisions. I study technology megatrends, uncertainty, and the forces shaping future organizations, then use scenario thinking to test architectural choices before they become expensive commitments. The goal is practical: build for today's constraints while keeping tomorrow's options open.

<p align="center">
  <img src="assets/future-map.svg" width="100%" alt="My approach: observe signals, model scenarios, and build adaptable systems" />
</p>

## Architecture example · Document triage with human review

[Try my Enterprise AI Architecture demo](https://github.com/ali-m07/enterprise-ai-architecture) · A Python API that retrieves handbook policies, checks quotes in AI drafts and flags ambiguous requests for review. Includes Docker and Kubernetes deployment files.

How should a document pipeline behave when a model suggests a destination but cannot cite supporting evidence? In this reference design, the model proposes a route and a separate policy check decides whether to use it.

```mermaid
flowchart LR
    A[Document] --> B[Retrieve permitted sources]
    B --> C[Propose route and cite evidence]
    C --> D{Evidence valid and route allowed?}
    D -->|Yes| E[Route once]
    D -->|No or uncertain| F[Human review]
    F -->|Approved or corrected| E
    F -->|Rejected| G[Record rejection]
```

**What if the ticketing service creates a ticket but the response times out?**

| Event | Expected behavior |
|---|---|
| An approved invoice reaches the routing worker | The worker sends the key `invoice-42:v3` with the request. |
| The service creates ticket `FIN-814`, but the worker times out | The worker retries with the same key. |
| The service receives the retry | It returns `FIN-814` using the key it stored atomically with the ticket. |
| A corrected invoice arrives as revision 4 | The worker sends it through review again before using `invoice-42:v4`. |

This depends on the ticketing service enforcing unique keys. If it cannot, I would check for an existing ticket by external reference and flag uncertain outcomes for review before retrying.

## What I build

| Architecture lens | In practice |
| :-- | :-- |
| **Cloud-native delivery** | Docker, production Kubernetes, Helm, Terraform, GitHub Actions CI/CD |
| **Enterprise integration** | Jira, GitLab, Confluence, SQL systems, n8n, APIs, identity and access |
| **AI in operations** | LLM workflows, RAG, vector databases, LangChain, document triage |
| **Systems & foresight** | Root-cause analysis, system dynamics, scenario planning, decision pathways |

## How I work as a Solutions Architect

- **Discover before designing:** clarify the business outcome, users, constraints, risks, and measurable definition of success.
- **Translate across boundaries:** connect product, engineering, security, operations, data, and leadership through shared models and explicit trade-offs.
- **Design for change:** choose modular boundaries, integration contracts, observability, and deployment patterns that keep future options open.
- **Make architecture executable:** turn principles into diagrams, ADRs, roadmaps, proof-of-concepts, implementation guidance, and operational ownership.
- **Stay close to production:** validate assumptions with working services, delivery metrics, feedback loops, and post-launch learning.

I am especially interested in roles where architecture sits close to **cloud platforms, distributed systems, enterprise integration, AI enablement, and digital transformation**. I can contribute across the full path from problem framing and target architecture to delivery, adoption, and continuous improvement.

## Futures-oriented perspective

Futures research helps me ask better architecture questions: Which signals should we monitor? Which assumptions are fragile? What happens if regulation, customer behavior, infrastructure cost, or AI capability changes faster than expected? I use horizon scanning, systems mapping, scenario planning, and backcasting to create resilient decision pathways rather than a single brittle forecast.

That perspective complements engineering discipline. A future-ready architecture is not one that predicts the future perfectly; it is one that can sense change early, absorb uncertainty, and adapt without forcing the organization to start over.

## Experience

### Snapp! · Tehran, Iran

**Solutions Architect — Cloud, Systems & AI** · Sep 2025 – Present

- Architect cloud-native internal services on Docker and Kubernetes with Helm, with attention to resilience and repeatable deployment.
- Build Python/SQL services and enterprise identity and authorization flows for a platform serving **1,000+ internal users**.
- Deliver production LLM and RAG automations for document triage; deploy **10+ services** through GitHub Actions CI/CD.
- Lead discovery, architecture, and rollout for digital LMS and HR infrastructure across business units.

**Solutions Architect — Workflow, Systems & Integration** · Nov 2023 – Sep 2025

- Designed Jira workflow automations, data models, and leadership dashboards using ScriptRunner and Jira Assets.
- Connected Jira, GitLab, Confluence, SQL Server, and Recruitee through an integration ecosystem orchestrated with n8n across **6+ APIs**.
- Scoped helpdesk, process, and data platform extensions through fit-gap analysis.

**Solutions Architect — Organizational Systems & P&OD** · Jun 2023 – Jan 2024

- Diagnosed recurring process failures with analytics and systems modeling, then turned onboarding and administrative work into reproducible digital workflows.

### Earlier roles

| Organization | Role | Period | Focus |
| :-- | :-- | :-- | :-- |
| **Bodyspinner** | Data & Systems Analyst · part-time | Nov 2022 – Sep 2023 | Power BI monitoring, ML pricing with CNN/MLflow, ticketing reliability, Jira data quality |
| **Shahrzaad** | Digital Transformation Specialist | Dec 2021 – Dec 2022 | Initial product roadmap, HR workflow digitization, OKRs and KPIs |
| **KarenCrowd** | Business Evaluator & Investment Analyst | Dec 2020 – Dec 2021 | Startup due diligence, valuation, forward-looking risk analysis |

## Selected architecture work

<p align="center">
  <img src="assets/panda-coding.gif" width="580" alt="Animated panda coding in a terminal" />
</p>

- **Cloud-native infrastructure:** production Docker/Kubernetes services with Helm and automated GitHub Actions delivery.
- **AI document triage:** LLM, RAG, vector database, and LangChain components orchestrated inside an operational workflow.
- **Enterprise integration:** Jira, GitLab, Confluence, SQL, and n8n connected through governed APIs.
- **Decision support:** Power BI monitoring and CNN/MLflow experiments for pricing optimization.
- **Open work:** [real-time subtitle translator](https://github.com/ali-m07/real-time-subtitle-translator), [Jira MCP guide](https://github.com/ali-m07/jira-mcp-guide), and [Python automation](https://github.com/ali-m07/python-automation).

## Education & research

| Degree | Institution | Years |
| :-- | :-- | :-- |
| **Ph.D. in Futures Studies** · in progress | University of Tehran | 2024 – Present |
| **MBA in Human Resources Management** | Kharazmi University | 2020 – 2023 |
| **B.Sc. in Electrical Engineering** | Qom University of Technology | 2016 – 2020 |

My research covers **technology megatrends, digital entrepreneurship, system dynamics, and future-ready organizations**. The MBA thesis focused on HR technology trends and entrepreneurial opportunities; my electrical engineering project was a GPS design with Arduino.

<details>
<summary><strong>Selected publications and books</strong></summary>

**Articles**

- *Foresight of Entrepreneurial Opportunities in HR in Iran Based on Technology Trends*
- *Challenges in Collaboration Between Accelerators and Digital Startups*
- *Expert vs. Novice: How Experience Influences Startup Evaluation* — final revision
- *The Impact of Perceived Meritocracy and Nepotism on Employee Turnover* — under peer review

**Books**

- *Understanding Entrepreneurial Failure* (co-author, 2023)
- *The Entrepreneurial Journey: From Failure to Success* (co-author, 2024)
- *Digital Entrepreneurship: Management, Systems, and Practice* (co-translator, 2024)

More on [Google Scholar](https://scholar.google.com/citations?user=eM8iwwkAAAAJ&hl=en) and [ResearchGate](https://www.researchgate.net/profile/Ali-Mansouri-33).

</details>

## A little motion from the build log 🐍

<p align="center">
  <img src="assets/contribution-snake.svg" width="100%" alt="Animated snake moving through Ali's GitHub contributions" />
</p>

<p align="center"><strong>Location: Türkiye · Actively seeking a Solutions Architect role</strong> · Open to international relocation and remote roles · <a href="https://ali-m07.github.io/resume/">Full résumé</a> · <a href="mailto:ali.mansouri1998@gmail.com">Contact me about an opportunity</a></p>

<p align="center"><sub>Signals → scenarios → architecture → systems that adapt.</sub></p>
