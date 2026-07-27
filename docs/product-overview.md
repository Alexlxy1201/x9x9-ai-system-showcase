# X9 Product Overview

## 1. Product context

Creator collaboration and business lead development are relationship-heavy
workflows. Teams often start with disconnected tools: browser research,
spreadsheets, inboxes, personal notes, and separate reporting systems. As the
operation grows, that fragmentation creates duplicate records, inconsistent
qualification, unclear ownership, missed follow-ups, and limited management
visibility.

X9 provides a shared operating layer for this work. It connects discovery,
structured data, AI-assisted evaluation, team coordination, outreach, and
lifecycle management while keeping important decisions reviewable by people.

## 2. Product goals

X9 is designed to:

1. turn unstructured discoveries into consistent operational records;
2. help teams prioritize opportunities using explainable AI assistance;
3. maintain clear ownership and an auditable interaction history;
4. support repeatable outreach without removing human judgment;
5. give managers a reliable view of workload, progress, and outcomes.

## 3. Capability model

| Domain | Responsibilities |
| --- | --- |
| Acquisition | Discover creator profiles and business leads across supported channels |
| Data quality | Normalize records, identify duplicates, and maintain a single working view |
| Intelligence | Score fit, create summaries and tags, and recommend next actions |
| Review | Present evidence and recommendations for human approval |
| Work distribution | Support claiming, assignment, queues, and ownership changes |
| Engagement | Prepare personalized outreach and coordinate follow-up |
| Relationship lifecycle | Synchronize responses, record status, and retain interaction history |
| Management | Surface operational health, trends, exceptions, and governance signals |

## 4. Lifecycle model

The product treats every creator or lead as a managed lifecycle rather than a
one-time search result.

```mermaid
stateDiagram-v2
    [*] --> Discovered
    Discovered --> Qualified: AI assessment
    Qualified --> Review: evidence ready
    Review --> Assigned: approved
    Review --> Archived: not suitable
    Assigned --> Contacted: outreach sent
    Contacted --> Engaged: response received
    Contacted --> FollowUp: no response
    FollowUp --> Contacted: next attempt
    FollowUp --> Recycled: inactive
    Engaged --> Relationship: ongoing work
    Relationship --> Archived: completed
    Recycled --> Qualified: new signal
```

This structure makes ownership, next actions, and exceptions visible. It also
creates a feedback loop: outcomes can inform future prioritization without
automatically overriding human decisions.

## 5. Human-in-the-loop AI

AI is used as an operational co-pilot rather than an autonomous decision maker.
Typical assistance includes:

- summarizing available signals;
- evaluating likely fit against configurable criteria;
- applying structured labels;
- prioritizing review queues;
- recommending a next action;
- assisting with context-aware outreach preparation.

High-impact actions remain behind review gates. This separation makes the
system easier to supervise and allows teams to improve rules and prompts without
losing operational accountability.

## 6. System boundaries

At a high level, X9 is organized into five collaborating layers:

1. **Acquisition layer** — brings selected public or authorized information
   into a controlled intake workflow.
2. **Operations layer** — manages records, states, ownership, queues, and
   collaboration.
3. **AI capability layer** — provides qualification, tagging, summarization,
   recommendation, and content assistance.
4. **Shared data layer** — maintains the consistent operational history used by
   product workflows and reporting.
5. **Experience layer** — offers role-appropriate workspaces for daily
   operations, management, and administration.

Cross-cutting governance covers access control, history, exceptions, and
operational analytics.

## 7. Key product decisions

### Shared records instead of personal lists

A unified record makes duplicate handling, assignment, collaboration, and
reporting possible. Personal views remain useful, but they are projections of
the same governed data.

### Explicit states instead of implicit progress

Lifecycle states make waiting, follow-up, recycling, and completion visible.
This helps both frontline operators and managers understand what should happen
next.

### AI recommendations instead of opaque automation

Recommendations are most useful when people can inspect the context and choose
an action. The product therefore emphasizes decision support, review gates, and
recorded outcomes.

### Modular capabilities instead of a single fixed pipeline

Acquisition sources, AI capabilities, and workflow modules are treated as
replaceable parts. This allows the platform to adapt to new markets, channels,
and operating policies.

## 8. Operational value

The intended value is not simply “more automation.” X9 aims to create a better
operating model:

- less duplicate research and outreach;
- faster, more consistent opportunity review;
- clearer individual and team ownership;
- fewer missed replies and follow-ups;
- better continuity when work changes hands;
- more useful management insight from structured history.

## 9. Portfolio boundary

This document describes product intent and system design only. It deliberately
omits source code, endpoint definitions, schemas, credentials, production
configuration, private business rules, real operating data, and internal
infrastructure details.

