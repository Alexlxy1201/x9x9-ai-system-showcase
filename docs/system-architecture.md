# X9 System Architecture

> Public design view derived from the private X9 implementation. This document
> intentionally omits internal URLs, endpoint definitions, infrastructure
> addresses, credentials, field-level schemas, and private operating rules.

## 1. Architecture goal

X9 is designed as an operations platform rather than a collection of isolated
automation scripts. The architecture must support two related business lanes:

- creator discovery, qualification, outreach, and relationship operations;
- business-lead discovery, cleaning, qualification, and follow-up.

Both lanes share identity, access control, acquisition infrastructure, AI
capabilities, operational data, communication history, knowledge services, and
analytics. This makes cross-team governance possible without forcing every role
into the same interface.

## 2. System context

This is a UML-like context diagram for product and engineering readers.

```mermaid
flowchart LR
    O["Operations specialist"]
    M["Department manager"]
    C["Company administrator"]
    P["Platform administrator"]

    subgraph X9["X9 operations platform"]
        W["Role-based workspaces"]
        F["Workflow services"]
        I["AI & knowledge capabilities"]
        D["Unified operational records"]
    end

    S["Authorized discovery sources"]
    E["Mailbox & delivery channels"]
    L["Approved model services"]

    O --> W
    M --> W
    C --> W
    P --> W
    S --> F
    W <--> F
    F <--> I
    F <--> D
    I <--> D
    F <--> E
    I <--> L
```

**Reading path:** people work through role-specific experiences; workflow
services coordinate acquisition and relationship operations; AI capabilities
assist decisions; a shared record system preserves state and history.

## 3. Container and capability view

The implementation is organized around four architectural zones.

```mermaid
flowchart TB
    subgraph Experience["Experience zone"]
        Portal["Employee portal"]
        Management["Department & company workspace"]
        Control["Platform control center"]
        Extension["Browser-assisted acquisition"]
    end

    subgraph Application["Application zone"]
        Access["Identity, role & scope"]
        Intake["Acquisition & intake"]
        Records["Creator & lead operations"]
        Decision["Scoring, tagging & recommendation"]
        Review["Human review & assignment"]
        Outreach["Outreach & follow-up"]
        Knowledge["Product knowledge & AI assistant"]
        Insight["Analytics & reporting"]
    end

    subgraph Background["Background processing zone"]
        Normalize["Normalization & deduplication"]
        Sync["Reply synchronization"]
        Campaign["Scheduled outreach"]
        Rescore["Continuous qualification"]
        Snapshot["Metric snapshots"]
        Housekeeping["Operational housekeeping"]
    end

    subgraph Data["Data zone"]
        Operational["Operational records & history"]
        Retrieval["Knowledge retrieval index"]
        Governance["Audit, usage & health signals"]
    end

    Portal --> Access
    Management --> Access
    Control --> Access
    Extension --> Intake

    Access --> Records
    Intake --> Normalize
    Normalize --> Records
    Records --> Decision
    Decision --> Review
    Review --> Outreach
    Outreach --> Sync
    Campaign --> Outreach
    Rescore --> Decision
    Knowledge --> Retrieval
    Insight --> Operational

    Records <--> Operational
    Decision <--> Operational
    Outreach <--> Operational
    Snapshot --> Governance
    Access --> Governance
    Housekeeping --> Governance
```

### Zone responsibilities

| Zone | Responsibility | Design boundary |
| --- | --- | --- |
| Experience | Present the right work, evidence, and controls for each role | Never rely on navigation hiding as the permission boundary |
| Application | Apply workflow rules and coordinate business capabilities | Keep acquisition, decision support, and outreach independently evolvable |
| Background processing | Move queued work forward without blocking interactive screens | Every job must be observable, repeatable, and safe to retry |
| Data | Preserve the current record, history, knowledge, and governance signals | Product views use shared definitions rather than separate spreadsheets |

## 4. Product surfaces

### Employee portal

The employee portal is optimized for daily work:

- open tasks and follow-up priorities;
- acquisition status and import entry points;
- creator or lead recommendations;
- evidence review and contact preparation;
- communication history and next actions;
- knowledge search and AI assistance.

### Department and company workspace

Management surfaces add aggregation and control:

- department-scoped or company-wide dashboards;
- workload, assignment, funnel, and exception views;
- creator, lead, product, sample, and content operations;
- scheduled outreach supervision;
- performance and growth analysis.

### Platform control center

The platform-administration surface separates technical governance from daily
business work:

- user approval, role, and access scope;
- service and resource health;
- AI provider and usage governance;
- audit and operational event review;
- configurable system behavior and integrations.

### Browser-assisted acquisition

Browser-side helpers support authorized collection workflows while the platform
retains command, deduplication, intake, progress, and governance responsibilities.
The helper is treated as an edge client, not the source of truth.

## 5. Shared capability model

```mermaid
flowchart LR
    Creator["Creator operations"] <--> Shared["Shared platform capabilities"]
    Lead["Business-lead operations"] <--> Shared

    Shared --- A["Identity & scoped access"]
    Shared --- B["Acquisition command model"]
    Shared --- C["Normalization & deduplication"]
    Shared --- D["AI decision support"]
    Shared --- E["Assignment & collaboration"]
    Shared --- F["Communication history"]
    Shared --- G["Knowledge & product context"]
    Shared --- H["Analytics & audit"]
```

The two business lanes differ in source evidence, qualification criteria, and
follow-up actions, but use the same governance principles:

1. acquire through an observable intake path;
2. normalize into a shared operational record;
3. qualify with explainable signals;
4. retain a human decision point;
5. assign clear ownership;
6. preserve every relationship action and outcome.

## 6. Identity and authorization design

X9 combines role-based access with organizational scope.

| Public role name | Primary scope | Typical responsibilities |
| --- | --- | --- |
| Operations specialist | Assigned department and owned work | Collect, review, claim, contact, follow up, and update lifecycle state |
| Department manager | Department | Manage queues, assignment, workload, exceptions, and department results |
| Company administrator | Company | Compare departments, inspect company funnels, and govern shared business assets |
| Platform administrator | Global platform | Manage access, configuration, health, AI usage, audit, and integrations |

Authorization is enforced by the application layer. The interface adapts its
navigation and data views to the current role, but hidden menus are not treated
as security controls.

## 7. Runtime interaction pattern

Interactive requests and background work are deliberately separated.

```mermaid
sequenceDiagram
    actor User
    participant UI as Role-based workspace
    participant App as Application services
    participant Queue as Background work
    participant Data as Operational records

    User->>UI: Submit an allowed action
    UI->>App: Send scoped request
    App->>App: Authorize and validate transition
    App->>Data: Persist intent and current state
    App-->>UI: Return immediate state

    opt Longer-running work required
        App->>Queue: Enqueue observable task
        Queue->>Data: Process idempotently
        Queue->>Data: Record outcome or failure
        UI->>App: Refresh status
        App-->>UI: Return latest progress
    end
```

This pattern keeps the interface responsive while making collection,
normalization, model-assisted work, synchronization, and scheduled outreach
visible to operators.

## 8. Reliability and control decisions

| Concern | Architectural response |
| --- | --- |
| Duplicate discoveries | Source-aware identity and content-level deduplication before operational use |
| Long acquisition runs | Command, heartbeat, progress, and completion signals |
| Heavy normalization | Queue-backed background processing with visible status |
| Concurrent outreach | Time-bounded ownership locks and explicit assignment |
| Repeat submissions | Idempotent intake and lifecycle transition checks |
| Provider or mailbox failure | Health state, retryable work, pause/skip paths, and fallback channels |
| Missed replies | Background synchronization into the same communication history |
| Inconsistent metrics | Shared metric contracts and controlled snapshots |
| Sensitive administration | Dedicated control surface, scoped permissions, and audit history |

## 9. Technology view

The public technology view is intentionally limited to architectural choices:

| Layer | Technology family |
| --- | --- |
| Web experiences | React, TypeScript, Vite, Tailwind CSS |
| Visualization | ECharts and reusable KPI/table components |
| Application services | Python and FastAPI |
| Operational persistence | PostgreSQL |
| Edge acquisition | Browser extensions and local helper processes |
| Desktop operation | Desktop launcher/shell around the web service |
| AI capabilities | Configurable language-model integration and retrieval-augmented knowledge |

The technology is secondary to the boundaries: experiences do not own business
truth, edge collectors do not own records, and AI services do not bypass human
review or authorization.

## 10. Security and privacy posture

- Organizational scope is applied on the server side.
- High-impact actions pass through explicit authorization and validation.
- Operational history is preserved for accountability.
- AI, mailbox, and integration settings belong to restricted administration.
- Public portfolio material contains no live access, customer data, credentials,
  exact rule thresholds, or internal infrastructure details.

## Diagram notes

- **Primary notation:** C4-inspired component views, UML-like flowcharts, and a
  sequence diagram rendered by GitHub Mermaid.
- **Fallback:** each diagram is followed by a text or table explanation for
  mobile reading and accessibility.
- **Caveat:** the diagrams preserve real capability relationships but combine
  implementation-level components where additional detail would expose private
  internals without improving the product story.
