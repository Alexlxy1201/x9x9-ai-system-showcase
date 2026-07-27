# X9 Experience Design

> Public UX and interface design view derived from the private application.
> Screens are described as specifications rather than published screenshots so
> that accounts, records, metrics, internal navigation, and production access
> remain private.

## 1. Experience strategy

X9 serves four roles with different questions:

| Role | Primary question |
| --- | --- |
| Operations specialist | What should I collect, review, contact, or follow up next? |
| Department manager | Is my team working the right queues, and where are the exceptions? |
| Company administrator | How are departments, funnels, and business assets performing? |
| Platform administrator | Is the system healthy, governed, and correctly configured? |

The interface therefore uses shared components and shared data definitions, but
does not force all roles into one overloaded dashboard.

## 2. Information architecture

```mermaid
flowchart TB
    X["X9 workspace"]

    X --> Home["Home & workbench"]
    X --> Acquire["Acquisition"]
    X --> Creator["Creator operations"]
    X --> Lead["Business-lead operations"]
    X --> Engage["Outreach & follow-up"]
    X --> Assets["Products, samples & content"]
    X --> Tools["Knowledge & AI tools"]
    X --> Manage["Management analytics"]
    X --> Govern["Platform governance"]

    Acquire --> A1["Source collection"]
    Acquire --> A2["Table import"]
    Acquire --> A3["Run status & data quality"]

    Creator --> C1["Creator records"]
    Creator --> C2["Recommendations"]
    Creator --> C3["Evidence & review"]

    Lead --> L1["Company leads"]
    Lead --> L2["Talent & social leads"]
    Lead --> L3["Cleaning & recommendations"]

    Engage --> E1["Email tracking"]
    Engage --> E2["Scheduled outreach"]
    Engage --> E3["Relationship timeline"]

    Govern --> G1["Users & scope"]
    Govern --> G2["System health"]
    Govern --> G3["AI usage & configuration"]
    Govern --> G4["Audit & integrations"]
```

On mobile, this hierarchy becomes a focused task menu: workbench first, current
queue second, and management or governance sections behind role-aware grouping.

## 3. Shared application shell

Every web experience uses the same basic shell:

| Region | Content | Behavior |
| --- | --- | --- |
| Sidebar | Product areas allowed for the current role | Grouped navigation, active state, compact collapse |
| Top bar | Page title, organizational scope, account, language, and theme | Keeps the current context visible |
| Page header | Task-specific title, explanation, and primary action | Avoids ambiguous “dashboard” pages |
| Main canvas | KPI, table, card, chart, timeline, or split workspace | Uses the visual form best suited to the task |
| Drawer or inspector | Record evidence and actions | Preserves list context while reviewing details |
| Feedback layer | Loading, empty, stale, partial, success, and error states | Makes remote and background work explicit |

Navigation adapts to role and department, but the product vocabulary remains
consistent across surfaces.

## 4. Role-based page inventory

### Employee portal

| Area | Key pages | Main tasks |
| --- | --- | --- |
| Workbench | Personal home | Review open tasks, plugin state, recent updates, and common actions |
| Acquisition | Collection overview, source collection, table import | Start or monitor work and inspect accepted/duplicate/failed evidence |
| Creator intelligence | Recommendations, creator detail | Filter candidates, inspect scores and evidence, add missing contact data |
| Outreach | Email tracking, archive, follow-up | Draft, send, reply, update lifecycle state, recycle, or archive |
| Business leads | Collection, cleaning, recommendations, follow-up | Assess evidence, start contact, submit outcome and next action |
| Tools | Data tools, trends, knowledge Q&A, AI assistant | Import/export approved formats and get grounded operational support |

### Department management

| Area | Key pages | Main tasks |
| --- | --- | --- |
| Department dashboard | KPI, queues, funnel, follow-up, collection health | Detect workload imbalance and exceptions |
| Record operations | Creator, lead, sample, video, and product management | Assign work and maintain shared assets |
| Outreach supervision | Mail tracking and scheduled outreach | Inspect mailbox health, queues, failures, and campaign state |
| Department settings | Members, permissions, preferences | Govern local operating scope |

### Company management

| Area | Key pages | Main tasks |
| --- | --- | --- |
| Company overview | Executive KPI and anomaly summary | Understand current operating health |
| Financial and growth views | Revenue, profitability, growth trends | Compare performance over time |
| Department comparison | Department scorecard and workload | Identify strong performance and bottlenecks |
| Conversion funnel | Stage conversion, loss, and duration | Find where relationships stop progressing |
| Asset views | Product value, creator portfolio, important events | Connect operational work with business assets |

### Platform administration

| Area | Key pages | Main tasks |
| --- | --- | --- |
| System overview | Global service and business health | Triage platform-wide issues |
| Users and access | Approval, roles, organizational scope | Control who can see and do what |
| AI control | Model configuration, usage, cost signals | Govern AI capabilities safely |
| Operations | Health, resource usage, request behavior | Find performance and reliability problems |
| Governance | Audit history, integrations, controlled configuration | Review changes and manage external connections |

## 5. Key screen: personal workbench

The workbench is a prioritization screen, not a report.

```mermaid
flowchart LR
    Scope["Current department & account"]
    Priority["Priority strip<br/>follow-up · uncontacted · connector health"]
    Actions["Quick actions<br/>collection · import · recommendations · dashboard"]
    Status["Acquisition status"]
    Recent["Recent changes"]

    Scope --> Priority
    Priority --> Actions
    Actions --> Status
    Status --> Recent
```

### Screen anatomy

1. **Scope header** — current department and account so the user understands
   which data boundary is active.
2. **Priority cards** — work due now, not vanity totals.
3. **Common actions** — direct entry to the most frequent tasks.
4. **Collection health** — whether acquisition helpers and current runs are
   ready, active, partial, or stale.
5. **Recent changes** — replies, assignments, run completions, and other changes
   that may alter the day's plan.

## 6. Key screen: acquisition monitor

The acquisition monitor combines control and evidence:

| Section | Information |
| --- | --- |
| Connector health | Ready/running/stale/interrupted state and latest progress |
| Command control | Start, stop, and safe resume for allowed collection work |
| Funnel | Discovered, checked, accepted, duplicate, incomplete, and failed |
| Live progress | Current phase and bounded progress indicator |
| Source distribution | Accepted records by source category |
| Exceptions | Authentication, source, parsing, rate, or intake problems |
| Recent runs | Outcome, operator, scope, and completion state |

Essential run status is always visible as text; color only reinforces meaning.

## 7. Key screen: recommendation workspace

The recommendation page is designed for high-volume review with an evidence-rich
detail path.

```mermaid
flowchart LR
    Summary["Queue summary"]
    Filter["Search & multi-dimensional filters"]
    Cards["Candidate cards"]
    Detail["Evidence drawer"]
    Action["Review, claim, assign, or contact"]

    Summary --> Filter
    Filter --> Cards
    Cards --> Detail
    Detail --> Action
    Action -. "state refresh" .-> Cards
```

### List layer

- new-record, recent, and high-priority summaries;
- search and filters for source, priority, contactability, score band, audience
  size, time range, review state, owner, product, collaboration type, and
  lifecycle state;
- visible active-filter chips with one-click removal;
- recommendation cards with identity, source, key evidence, score band, tags,
  contact state, ownership, and next action.

### Detail layer

- profile and source evidence;
- commerce or audience signals when available;
- data-quality and collection progress;
- positive and risk tags;
- recommendation explanation;
- review state and decision history;
- contact methods and outreach entry;
- discovery history.

The detail opens in a drawer so the reviewer can move through a queue without
losing filters or scroll position.

## 8. Key screen: communication workspace

The communication interface uses a master-detail composition.

| Left queue | Main timeline | Action rail |
| --- | --- | --- |
| Creator/lead cards, filters, due state | Outbound messages, replies, notes, delivery state | Reply, follow up, status change, recycle, archive |
| Ownership and latest activity | Full message detail on demand | Mailbox and send-state feedback |

The composer supports:

- subject and rich-text body;
- reusable approved messaging;
- safe image attachment handling;
- preview before send;
- clear disabled state for delivery failures or unsupported replies;
- preservation of the original thread context.

The screen keeps operational actions beside the conversation so state changes
are not separated from the evidence that caused them.

## 9. Key screen: management dashboard

Management views use progressive disclosure.

1. **Immediate evidence:** current KPI, due work, exception counts, and health.
2. **Workflow explanation:** acquisition and relationship funnels.
3. **Comparison:** department, source, owner, or time trend.
4. **On-demand detail:** filtered records behind the metric.

Typical modules include:

- discovery, contactability, recommendation, and outreach KPI;
- current relationship-state funnel;
- follow-up overdue and due-today signals;
- source and collection quality;
- workload and owner distribution;
- sample, content, and active-relationship stages;
- trend and exception panels.

Metrics use shared definitions so company views aggregate department work rather
than reinterpreting it.

## 10. Key screen: business-lead recommendation

The business-lead screen presents two coordinated boards:

- social/customer evidence;
- company/business evidence.

The review path is:

1. inspect cleaned profile and source evidence;
2. read the AI-assisted intent assessment and reason;
3. inspect suggested outreach direction;
4. start contact through the approved source context;
5. record the result and next follow-up.

Status remains visible on every card: pending contact, contact started,
follow-up, replied, interested, invalid, or converted.

## 11. Key screen: platform control center

The control center favors dense, inspectable tables and diagnostic panels over
decorative dashboards.

| Module | Primary evidence | Primary actions |
| --- | --- | --- |
| Users and access | Approval, role, scope, status | Approve, suspend, change scope |
| Service health | Availability and resource signals | Inspect, restart through controlled path |
| AI usage | Provider state, use, and cost signals | Configure or disable approved capabilities |
| Audit | Actor, action, object, result, time | Filter and inspect change history |
| Integrations | Connection and delivery health | Configure, test, pause |
| Controlled settings | Current effective behavior | Validate and update restricted settings |

Sensitive values are masked by default and separated from business-facing
screens.

## 12. Knowledge and assistant experience

The knowledge interface includes:

- approved source catalog;
- upload or ingestion status for authorized administrators;
- question input;
- grounded answer;
- source context and retrieval feedback;
- empty and unavailable states.

The assistant is positioned as operational help, not an unrestricted chat
window. Questions inherit the user's allowed scope, and answers should make it
clear when evidence is missing.

## 13. Interaction patterns

### Table to drawer

Use tables or cards for scanning, then a side drawer for evidence and actions.
This preserves list state and supports repetitive review.

### Explicit ownership

Claim, release, assign, and handoff are named actions. The current owner is
visible before communication begins.

### Visible system state

Remote work is represented as:

- loading;
- ready;
- running;
- partial;
- stale;
- failed;
- completed.

The interface does not use a perpetual spinner to hide uncertainty.

### Safe actions

Preview and confirmation are used for sends, bulk operations, access changes,
campaign activation, and archive actions. Destructive actions explain impact.

### Filter persistence

Operational queues retain search and filter context while a user opens detail,
acts, and returns. Active filters are visible and individually removable.

## 14. Visual language

X9 uses two related visual modes.

### Employee portal

| Token role | Public design value |
| --- | --- |
| Base background | Deep blue-black |
| Elevated surface | Dark neutral cards with a second hover layer |
| Primary accent | Cyan |
| Semantic states | Distinct success, warning, and error treatments |
| Theme | Dark by default with a light-mode option |

Representative colors include `#0b0d12` for the base, `#12161e` and `#181e2a`
for elevation, and `#06b6d4` for the primary accent.

### Management workspace

The management surface uses a deep sidebar, restrained light content surfaces,
and an orange active-navigation accent. KPI icons use small semantic color
families so the number remains the visual focus.

Representative colors include `#1f1f2e` for navigation and `#f97316` for the
active accent.

### Shared details

- compact type scale for data-dense work;
- tabular numerals for KPI and tables;
- small-to-medium corner radius;
- consistent card spacing and alignment;
- reusable KPI, chart, table, status, drawer, and pagination components;
- bilingual Chinese/English metadata where the task requires it.

## 15. Responsive and accessibility behavior

### Large screens

- keep sidebar, queue, and inspector visible when the workflow benefits from
  simultaneous context;
- use wide tables only when scanning requires column comparison;
- avoid shrinking diagram or table labels below a readable size.

### Mobile portrait

- start from workbench or current queue;
- stack summary before filters and records;
- move the detail drawer to a full-screen panel;
- replace hover-only help with tap/focus;
- keep status text visible beside semantic color;
- provide a direct “back to queue” action that preserves filters.

### Accessibility

- headings describe the user's task, not only the module name;
- focus order follows sidebar → header → primary action → content;
- controls have text labels and sufficiently large targets;
- charts retain summaries or tabular equivalents;
- color is redundant with text, icon, or shape;
- loading, error, stale, and completion states are announced clearly.

## 16. Public-showcase decision

No production screenshots are included in this repository. Detailed interface
specifications and diagrams communicate the real design while avoiding exposure
of accounts, identities, internal routes, message content, live metrics, or
customer records.

## Diagram notes

- **Primary notation:** an information-architecture tree and lightweight screen
  flows rendered by GitHub Mermaid.
- **Fallback:** page inventories and screen-anatomy tables provide the same
  reading path without interaction.
- **Mobile path:** users read role → page group → key task vertically, without
  needing to pan a dense desktop mockup.
