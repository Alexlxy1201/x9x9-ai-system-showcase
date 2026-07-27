# X9 Domain Design

> This is a conceptual domain model, not the private database schema. Entity
> names are product-facing abstractions; field names, keys, constraints, table
> names, indexes, migrations, and operational data remain private.

## 1. Domain-model goal

X9 needs to answer five questions consistently:

1. Who or what was discovered?
2. What evidence supports the current view?
3. What did the system recommend, and why?
4. Who owns the next action?
5. What happened across the relationship lifecycle?

The domain model separates evidence, current records, decisions, ownership,
communication, and events so that one concern does not overwrite another.

## 2. Conceptual relationship map

```mermaid
erDiagram
    ORGANIZATION ||--o{ DEPARTMENT : contains
    DEPARTMENT ||--o{ USER : scopes
    USER ||--o{ ASSIGNMENT : owns

    SOURCE ||--o{ OBSERVATION : produces
    COLLECTION_RUN ||--o{ OBSERVATION : captures
    OBSERVATION }o--|| PARTY_RECORD : contributes_to

    PARTY_RECORD ||--o{ TAG : carries
    PARTY_RECORD ||--o{ RECOMMENDATION : receives
    RECOMMENDATION ||--o| REVIEW_DECISION : may_require
    PARTY_RECORD ||--o{ ASSIGNMENT : is_owned_through

    PARTY_RECORD ||--o{ CONVERSATION : participates_in
    CONVERSATION ||--o{ MESSAGE : contains
    CONVERSATION ||--o{ FOLLOW_UP : schedules
    PARTY_RECORD ||--o{ LIFECYCLE_EVENT : records

    CAMPAIGN ||--o{ OUTREACH_JOB : creates
    OUTREACH_JOB }o--|| PARTY_RECORD : targets
    MAILBOX ||--o{ MESSAGE : sends_or_receives

    PRODUCT ||--o{ RECOMMENDATION : contextualizes
    KNOWLEDGE_SOURCE ||--o{ KNOWLEDGE_ITEM : contains
    KNOWLEDGE_ITEM }o--o{ PRODUCT : describes

    USER ||--o{ AUDIT_EVENT : performs
    PARTY_RECORD ||--o{ AUDIT_EVENT : may_affect
```

### Reading path

- Sources and collection runs create observations.
- Observations contribute to one governed party record.
- The record accumulates tags, recommendations, review decisions, ownership,
  communication, follow-up, and lifecycle history.
- Campaigns and mailboxes participate in outreach without becoming the owner of
  the relationship.
- Products and approved knowledge provide decision and message context.
- Audit events preserve accountability across sensitive actions.

## 3. Domain areas

### Organization and access

| Concept | Responsibility |
| --- | --- |
| Organization | Company-level security and reporting boundary |
| Department | Operational scope and team grouping |
| User | Authenticated actor with role and status |
| Assignment | Durable ownership of a record or next action |
| Session | Time-bounded authenticated interaction |

### Acquisition

| Concept | Responsibility |
| --- | --- |
| Source | Category of authorized discovery evidence |
| Collection run | One scoped acquisition command and its progress |
| Observation | Immutable or append-oriented evidence received from a source |
| Intake result | Accepted, duplicate, incomplete, rejected, or failed outcome |

### Relationship subject

`Party record` is the public abstraction for either a creator or a business
lead. Each subtype can have different attributes and policies while still
sharing ownership, evidence, communication, lifecycle, and audit concepts.

| Party subtype | Distinct emphasis |
| --- | --- |
| Creator | Audience, content, commerce fit, collaboration direction |
| Company lead | Business profile, contactability, commercial relevance |
| Talent lead | Role, capability, geography, and business context |
| Social lead | Profile evidence, engagement, intent, and contact context |

### Intelligence

| Concept | Responsibility |
| --- | --- |
| Score | Comparable qualification signal with a known evaluation context |
| Tag | Structured positive, risk, source, or operational classification |
| Recommendation | Current suggested priority, direction, and next action |
| Review decision | Human approval, hold, or rejection with reason |

### Relationship operations

| Concept | Responsibility |
| --- | --- |
| Conversation | Creator- or lead-centered communication thread |
| Message | Draft, outbound, inbound, or delivery-failure communication |
| Follow-up | Due next action with status and ownership |
| Lifecycle event | Append-only record of a meaningful relationship change |
| Collaboration lock | Short-lived protection against simultaneous conflicting actions |

### Campaign operations

| Concept | Responsibility |
| --- | --- |
| Campaign | Audience, timing, content policy, and operational controls |
| Outreach job | One scheduled attempt with retry/skip/cancel state |
| Mailbox | Approved sending and reply-synchronization context |
| Capacity state | Whether a mailbox is healthy and allowed to send |

### Knowledge and product context

| Concept | Responsibility |
| --- | --- |
| Product | Approved business context for fit and outreach |
| Product asset | Controlled media or messaging context |
| Knowledge source | Approved document or content origin |
| Knowledge item | Searchable unit linked to its source context |
| Model capability | Configured AI function available to an allowed workflow |

### Governance and analytics

| Concept | Responsibility |
| --- | --- |
| Audit event | Who performed a sensitive action, against what, and with what result |
| Usage event | AI, integration, or system-use signal for governance |
| Health signal | Service or operational availability state |
| Metric snapshot | Consistent measurement at a defined scope and time |

## 4. Identity and deduplication design

Deduplication happens at more than one level.

```mermaid
flowchart TD
    A["Incoming evidence"] --> B{"Exact content already seen?"}
    B -- "Yes" --> C["Skip repeated payload"]
    B -- "No" --> D{"Known source identity?"}
    D -- "Yes" --> E["Attach evidence to existing party"]
    D -- "No" --> F{"Strong cross-source match?"}
    F -- "Yes" --> G["Queue merge or human verification"]
    F -- "No" --> H["Create new party record"]
    E --> I["Re-evaluate current record"]
    G --> I
    H --> I
```

### Identity rules

- Source identity is preferred when stable and authorized.
- Content fingerprints prevent repeated payload processing.
- Cross-source matches are treated with more caution than exact source matches.
- A merge must preserve source history and prior decisions.
- Repeated discovery can be a positive signal without creating duplicate
  records.

Exact identifiers and matching thresholds remain private.

## 5. Current state and history

X9 uses both current projections and append-oriented history.

| Data form | Answers |
| --- | --- |
| Current party record | What is true for day-to-day work now? |
| Observation history | What did each source show and when? |
| Recommendation history | How did automated advice change? |
| Review history | What did people decide and why? |
| Communication history | What was sent or received? |
| Lifecycle events | How did the relationship move between stages? |
| Audit history | Who changed access, configuration, or sensitive state? |

This avoids forcing every dashboard to replay all history while still
preserving explainability and accountability.

## 6. Recommendation and review state

```mermaid
stateDiagram-v2
    [*] --> Evaluating
    Evaluating --> Eligible: policy satisfied
    Evaluating --> ReviewRequired: risk or uncertainty
    Evaluating --> Watch: insufficient priority

    ReviewRequired --> Approved: human approves
    ReviewRequired --> Held: more evidence needed
    ReviewRequired --> Rejected: not suitable
    Held --> Evaluating: evidence changes

    Eligible --> Superseded: re-evaluation
    Approved --> Superseded: re-evaluation
    Watch --> Evaluating: new signal
    Rejected --> Evaluating: material new evidence
```

A new recommendation does not erase the earlier one. One recommendation is the
current operational projection, while prior recommendations remain history.

## 7. Communication state

Messages and relationship state are related but not identical.

| Message state | Meaning |
| --- | --- |
| Draft | Prepared but not sent |
| Queued | Approved and waiting for an allowed send window |
| Sent | Accepted by the delivery channel |
| Delivered/active | Available for reply tracking when supported |
| Failed | Delivery attempt did not complete |
| Replied | An inbound response is associated with the conversation |

A failed message does not automatically invalidate the party record. A reply
can advance the relationship state, but the full message history remains
available to authorized users.

## 8. Follow-up design

A follow-up is a managed object rather than free-form reminder text.

It contains the public concepts:

- relationship subject;
- owner;
- reason or next action;
- due state;
- source conversation or event;
- open, completed, skipped, or cancelled outcome.

Follow-up views can therefore answer:

- what is overdue;
- what is due today;
- who owns it;
- which relationship stage it belongs to;
- what happened after completion.

## 9. Event model

Meaningful actions generate lifecycle or audit events.

```mermaid
flowchart LR
    A["Authorized command"] --> B["Validate current state"]
    B --> C["Apply transition"]
    C --> D["Update current projection"]
    C --> E["Append lifecycle event"]
    C --> F["Append audit event when sensitive"]
    D --> G["Refresh queues & metrics"]
    E --> G
```

Representative lifecycle events include:

- discovered or materially updated;
- qualified or review requested;
- review approved, held, or rejected;
- claimed, assigned, released, or handed off;
- outreach drafted, sent, failed, or replied;
- follow-up created or completed;
- sample/content milestone;
- recycled, archived, invalidated, or converted.

Events use stable categories so analytics does not depend on parsing free text.

## 10. Metric contract

X9 groups metrics into four public domains.

| Metric domain | Examples of questions |
| --- | --- |
| Business | How many relationships are at each stage? What work is due or overdue? |
| Acquisition | What was discovered, accepted, duplicated, incomplete, or failed? |
| Recommendation | How many records were evaluated, recommended, held, or rejected? |
| System health | Are essential services, helpers, mailboxes, and background work healthy? |

### Metric design rules

- Every metric has a defined scope: user, department, company, or platform.
- Time windows are explicit.
- A funnel stage uses lifecycle definitions, not page-specific guesses.
- Duplicate and incomplete evidence are not counted as accepted records.
- Queue counts distinguish current workload from historical totals.
- Stale, partial, or unavailable data is labeled rather than shown as zero.

Exact production values and private calculation logic are not part of this
showcase.

## 11. Data ownership and boundaries

| Concern | Owner |
| --- | --- |
| Source observation | Acquisition domain |
| Current party record | Relationship-record domain |
| Qualification decision | Intelligence domain |
| Human approval | Review domain |
| Work ownership | Assignment domain |
| Message and reply | Communication domain |
| Due next action | Follow-up domain |
| Knowledge context | Knowledge domain |
| Access and configuration change | Governance domain |

Clear ownership reduces accidental coupling. For example, a mailbox integration
can deliver a reply, but it does not own lifecycle policy; a model can recommend
priority, but it does not own access or assignment.

## 12. Privacy and retention principles

- Keep credentials outside business records.
- Apply organizational scope before returning records.
- Restrict message bodies and integration details to authorized roles.
- Retain decision and lifecycle history needed for accountability.
- Separate operational metrics from public portfolio claims.
- Avoid exposing field-level schema or sample customer data in design material.

## Diagram notes

- **Primary notation:** a conceptual ER diagram, lifecycle state machine, and
  domain flowcharts in Mermaid.
- **Fallback:** the domain catalog and state tables carry the same meaning.
- **Caveat:** relationships are based on the private implementation but entities
  are intentionally consolidated into product concepts rather than published
  schema objects.
