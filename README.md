# X9 AI · 达人采集、智能匹配与自动化客户开发

**[查看合并后的案例与互动演示 ↗](https://alexlxy1201.github.io/engineering-portfolio/zh/leads.html)** · [English demo](https://alexlxy1201.github.io/engineering-portfolio/leads.html) · [GitHub 设计文档](https://github.com/Alexlxy1201/engineering-portfolio/tree/main/x9)

该项目已并入工程作品集。原始设计资料和旧链接保留在下方，后续更新统一在作品集维护。

X9 now lives in the engineering portfolio. The original documentation remains available below for existing links.

<details>
<summary>原始产品介绍与设计资料 · Original showcase</summary>

<div align="center">
  <img src="assets/x9-logo.svg" width="76" alt="X9 logo">
  <h1>X9 AI Creator &amp; Lead Operations System</h1>
  <p><strong>AI-powered discovery, qualification, outreach, and relationship operations</strong></p>
</div>

![X9 system workflow concept](assets/x9-system-hero.png)

> This public repository is a product showcase only. It contains no application
> source code, credentials, production configuration, customer data, or internal
> operating details.

## Overview

X9 is an end-to-end operations platform designed for cross-border e-commerce
creator collaboration and business lead development. It brings fragmented
discovery, qualification, assignment, outreach, follow-up, and performance
tracking into one governed workflow.

The system combines AI-assisted decision support with explicit human review.
Teams can work faster without giving up ownership, traceability, or operational
control.

**中文简介：** X9 面向跨境电商达人合作与外贸线索运营，将采集、去重、
AI 评估、人工审核、分配、触达、回复同步和数据分析整合为一个完整工作流。

## Detailed design case study

The private implementation and its internal documentation were reviewed to
produce the public design views below. The diagrams reflect the real product
structure and workflows, while implementation details, endpoints, field-level
schemas, operating data, and private rules remain redacted.

| Design view | What it explains |
| --- | --- |
| [System architecture](docs/system-architecture.md) | Actors, product surfaces, service boundaries, background processing, shared capabilities, and technology choices |
| [Workflow design](docs/workflow-design.md) | Acquisition command loop, AI decision pipeline, human review, outreach lifecycle, campaign automation, and business-lead flow |
| [Experience design](docs/experience-design.md) | Role-based information architecture, page inventory, key screen anatomy, interaction patterns, and visual language |
| [Domain design](docs/domain-design.md) | Conceptual entities, relationships, ownership, lifecycle state, deduplication, events, and metric contracts |
| [Product overview](docs/product-overview.md) | Product context, goals, capability model, and design rationale |

## Product at a glance

| Business need | X9 response |
| --- | --- |
| Information is scattered across channels | Unified creator and lead records |
| Manual qualification is slow and inconsistent | AI-assisted scoring, tagging, and prioritization |
| Team ownership is difficult to track | Claiming, assignment, and role-based workflows |
| Outreach is repetitive | Assisted content preparation and follow-up orchestration |
| Replies and next actions are easily missed | Response synchronization and lifecycle tracking |
| Managers lack a complete operating view | Dashboards, history, and governance controls |

## End-to-end workflow

```mermaid
flowchart LR
    A["Multi-source discovery"] --> B["Intake & normalization"]
    B --> C["Unified records & deduplication"]
    C --> D["AI qualification"]
    D --> E["Human review gate"]
    E --> F["Claiming & assignment"]
    F --> G["Personalized outreach"]
    G --> H["Reply & follow-up tracking"]
    H --> I["Analytics & lifecycle decisions"]
    I -. "feedback" .-> D
```

## Core capabilities

### Discover and organize

- Multi-source creator and business-lead acquisition
- Standardized records with duplicate detection
- Search, filtering, tagging, and saved working views

### Qualify with AI

- AI-assisted fit assessment and prioritization
- Structured tags, summaries, and next-action recommendations
- Human approval checkpoints before sensitive actions

### Operate as a team

- Claiming, assignment, ownership history, and status transitions
- Role-based experiences for operators, managers, and administrators
- Shared queues that reduce collision and duplicated outreach

### Engage and learn

- Assisted outreach preparation and reusable knowledge
- Follow-up and reply synchronization
- Operational dashboards and lifecycle analysis

## High-level system design

```mermaid
flowchart TB
    S["Creator sources & business lead channels"]
    X["Role-based web workspaces"]
    O["Workflow & operations services"]
    A["AI capability layer"]
    D["Unified operational data"]
    G["Governance, audit & analytics"]

    S --> O
    X <--> O
    O <--> A
    O <--> D
    A <--> D
    O --> G
    D --> G
```

The implementation uses a modern web application architecture with an
API-oriented service layer, relational operational data, AI model integration,
and browser-assisted acquisition workflows. The public showcase intentionally
stays at product and system-design level.

## Design principles

- **Human-in-the-loop:** AI recommends; people retain control over important
  operational decisions.
- **One operational record:** teams act from a shared, traceable view of each
  creator or lead.
- **Workflow before automation:** clear states, ownership, and exceptions make
  automation reliable.
- **Privacy by design:** credentials, private data, and implementation details
  remain outside this repository.
- **Extensible capabilities:** acquisition sources, model providers, and
  workflow modules can evolve independently.

## Why it matters

X9 turns a collection of manual tasks into a measurable operating system. The
product is designed to reduce duplicate work, improve prioritization, make
ownership visible, preserve interaction history, and help teams scale a
relationship-driven process with consistent controls.

## Explore the product

- [System architecture](docs/system-architecture.md)
- [Workflow design](docs/workflow-design.md)
- [Experience design](docs/experience-design.md)
- [Domain design](docs/domain-design.md)
- [Product overview](docs/product-overview.md)
- [Showcase scope](SHOWCASE_SCOPE.md) — exactly what is and is not published

## Repository notice

This repository is provided for portfolio review and product discussion. The
X9 application source, deployment assets, schemas, private documentation, and
operational data remain in a separate private repository. No license to the
private implementation is granted.

</details>
