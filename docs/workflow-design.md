# X9 Workflow Design

> Public behavioral design derived from the private system. Exact endpoints,
> timing, batch sizes, provider configuration, scoring thresholds, and private
> business rules are intentionally excluded.

## 1. Workflow design principles

X9 uses explicit workflows because relationship operations contain long pauses,
handoffs, exceptions, and human judgment. The important design choices are:

- separate discovery evidence from the governed operational record;
- make queued and background work visible;
- treat AI output as decision support with evidence;
- model ownership and lifecycle state explicitly;
- write communication actions into one shared history;
- provide retry, recycle, hold, and archive paths rather than hiding failure.

## 2. Acquisition command loop

Browser-assisted collection is coordinated by the platform. The browser helper
performs source-side work, while the application owns authorization,
deduplication, intake, progress, and completion.

```mermaid
sequenceDiagram
    actor Operator
    participant Workspace
    participant Coordinator as Acquisition coordinator
    participant Helper as Browser helper
    participant Intake
    participant Records as Operational records

    Operator->>Workspace: Configure and start collection
    Workspace->>Coordinator: Create scoped collection command
    Helper->>Coordinator: Claim next allowed command
    Coordinator-->>Helper: Return collection instructions

    loop For each discovered candidate
        Helper->>Intake: Check known identity
        Intake-->>Helper: Existing or new
        alt New or meaningfully updated
            Helper->>Intake: Submit observation
            Intake->>Records: Persist evidence and intake state
        else Duplicate
            Helper->>Helper: Skip duplicate work
        end
        Helper->>Coordinator: Report health and progress
        Coordinator-->>Workspace: Expose current status
    end

    Helper->>Coordinator: Report completion or interruption
    Coordinator-->>Workspace: Close run with outcome
```

### Operator-visible states

| State | Meaning | Expected action |
| --- | --- | --- |
| Ready | Helper is available and eligible to work | Start a new run |
| Running | A command is being processed | Monitor progress or stop safely |
| Partial | Some evidence was accepted and some work could not complete | Inspect exceptions and resume |
| Completed | The scoped command ended normally | Review accepted records |
| Interrupted | Connection, source, or operator action stopped the run | Resolve the cause and retry if appropriate |
| Stale | Progress has not been refreshed within the expected window | Check helper health before issuing more work |

## 3. Intake, normalization, and deduplication

The platform uses a two-stage intake model.

```mermaid
flowchart LR
    A["Raw observation"] --> B{"Known identity or duplicate content?"}
    B -- "Duplicate" --> C["Record discovery signal / skip repeated payload"]
    B -- "New or changed" --> D["Normalize source fields"]
    D --> E["Upsert unified party record"]
    E --> F["Enrich contact and source signals"]
    F --> G["Queue AI qualification"]
    G --> H["Ready for operational review"]
```

This design allows high-volume acquisition to continue without blocking on
every downstream decision. It also preserves the distinction between:

- **observation:** what a source showed at a point in time;
- **party record:** the current operational view of a creator or business lead;
- **history:** how the record and decisions changed.

## 4. Creator qualification pipeline

The real system separates scoring, tagging, recommendation, and review. That
separation makes each decision inspectable and independently adjustable.

```mermaid
flowchart TD
    A["Normalized creator record"] --> B["Data-quality assessment"]
    B --> C["Contactability assessment"]
    C --> D["Audience, content & commercial fit"]
    D --> E["Source and repeated-discovery signals"]
    E --> F["Composite qualification score"]
    F --> G["Positive and risk tags"]
    G --> H["Recommendation policy"]
    H --> I{"Human review required?"}
    I -- "Yes" --> J["Pending review with evidence"]
    J --> K{"Reviewer decision"}
    K -- "Approve" --> L["Eligible recommendation"]
    K -- "Hold" --> M["Return when evidence changes"]
    K -- "Reject" --> N["Archive with reason"]
    I -- "No" --> L
    L --> O["Recommendation queue"]
```

### Decision output

The pipeline produces a structured decision package rather than only a number:

- overall priority;
- fit and quality signals;
- positive and risk tags;
- recommended product or collaboration direction;
- suggested next action;
- review requirement and decision status;
- evidence used to support the recommendation.

Exact weights and thresholds remain private.

## 5. Human review design

Review is a risk gate, not a duplicate data-entry step.

| Review element | Purpose |
| --- | --- |
| Evidence summary | Shows why the record reached the queue |
| Data-quality flags | Distinguishes missing evidence from negative evidence |
| Positive and risk tags | Makes automated classification inspectable |
| Source history | Shows repeated or conflicting discoveries |
| Recommendation rationale | Connects signals to the suggested action |
| Decision controls | Approve, hold, reject, or request correction |
| Decision history | Preserves who decided what and when |

Records that do not require review can move directly to an eligible queue.
Records that do require review cannot silently bypass the gate.

## 6. Ownership and collaboration

Before outreach, a creator or lead is claimed or assigned.

```mermaid
stateDiagram-v2
    [*] --> Unassigned
    Unassigned --> Claimed: operator claims
    Unassigned --> Assigned: manager assigns
    Claimed --> Assigned: manager reassigns
    Claimed --> Unassigned: operator releases
    Assigned --> Unassigned: manager releases
    Assigned --> InProgress: first relationship action
    Claimed --> InProgress: first relationship action
    InProgress --> Assigned: handoff with history
    InProgress --> [*]: relationship closed
```

The system combines durable assignment with a short-lived collaboration lock.
Assignment answers “who owns the work?” while the lock answers “who is editing
or sending right now?” This prevents duplicate outreach without permanently
blocking a handoff.

## 7. Creator relationship lifecycle

```mermaid
stateDiagram-v2
    [*] --> Recommended
    Recommended --> PendingContact: claimed or assigned
    PendingContact --> Contacted: outreach sent
    Contacted --> Communicating: reply received
    Contacted --> FollowUp: follow-up becomes due
    FollowUp --> Contacted: next outreach sent
    FollowUp --> Recycled: no active progress
    Recycled --> Recommended: new evidence or renewed priority
    Communicating --> SampleStage: sample agreed
    SampleStage --> ContentStage: collaboration content produced
    ContentStage --> ActiveRelationship: ongoing collaboration
    Recommended --> Archived: not suitable
    Contacted --> Archived: closed or invalid
    ActiveRelationship --> Archived: relationship completed
```

### Transition rules

- Sending outreach creates a communication event and advances lifecycle state.
- Replies attach to the same relationship history rather than creating a new
  unrelated record.
- Follow-up is a first-class state with due work, not a note hidden in email.
- Recycling returns an inactive opportunity to a governed queue.
- Archiving requires a reason and keeps history visible to authorized roles.

## 8. Outreach preparation and sending

```mermaid
flowchart LR
    A["Eligible creator"] --> B["Acquire collaboration lock"]
    B --> C["Select product & message context"]
    C --> D["Generate or choose draft"]
    D --> E["Human edit & preview"]
    E --> F{"Send allowed?"}
    F -- "No" --> G["Save draft or release"]
    F -- "Yes" --> H["Send through approved mailbox"]
    H --> I["Record message & delivery state"]
    I --> J["Schedule next-action reminder"]
    J --> K["Synchronize replies"]
    K --> L["Update relationship state"]
```

AI can assist with message variants, language, and context, but a person can
inspect and edit the draft before a sensitive send action.

## 9. Communication workspace

The communication design uses one creator- or lead-centered timeline:

- outbound drafts and sent messages;
- synchronized replies;
- delivery or bounce state;
- manual notes and relationship events;
- follow-up due dates;
- lifecycle decisions such as recycle or archive.

This avoids splitting the relationship between a mailbox, a spreadsheet, and a
separate task system.

## 10. Scheduled outreach campaigns

Scheduled outreach reuses the same message and relationship records as manual
outreach.

```mermaid
flowchart TD
    A["Define campaign"] --> B["Set eligible audience & time window"]
    B --> C["Generate candidate jobs"]
    C --> D{"Mailbox healthy and capacity available?"}
    D -- "No" --> E["Pause, skip, or defer with reason"]
    D -- "Yes" --> F["Render contextual message"]
    F --> G["Send through approved channel"]
    G --> H{"Delivery result"}
    H -- "Success" --> I["Record send & next action"]
    H -- "Retryable failure" --> J["Retry queue"]
    H -- "Permanent failure" --> K["Mark failed and surface exception"]
    J --> D
```

Campaign controls include preview, start, pause, resume, retry, skip, cancel,
and emergency pause. Capacity and mailbox health are treated as constraints,
not merely dashboard metrics.

## 11. Business-lead workflow

The business-lead lane has different evidence and actions but follows the same
governed operating pattern.

```mermaid
flowchart LR
    A["Authorized business & social sources"] --> B["Lead intake"]
    B --> C["Cleaning & contact extraction"]
    C --> D["AI-assisted intent assessment"]
    D --> E["Score, tier & evidence"]
    E --> F["Human recommendation review"]
    F --> G["Open source profile or contact context"]
    G --> H["Start contact"]
    H --> I["Submit result & next follow-up"]
    I --> J{"Outcome"}
    J -- "Interested" --> K["Active opportunity"]
    J -- "Follow up" --> I
    J -- "Invalid" --> L["Closed with reason"]
    J -- "Converted" --> M["Completed relationship"]
```

### Business-lead states

| State | Meaning |
| --- | --- |
| Pending contact | Qualified but not yet acted on |
| Contact started | Operator opened the approved contact context |
| Follow-up | A next action is scheduled |
| Replied | A response has been recorded |
| Interested | Evidence of commercial interest exists |
| Invalid | The record is unsuitable, unreachable, or incorrect |
| Converted | The relationship reached the defined business outcome |

## 12. Knowledge and AI-assistant workflow

```mermaid
flowchart LR
    A["Approved knowledge source"] --> B["Extract & normalize"]
    B --> C["Chunk with document context"]
    C --> D["Create searchable representation"]
    D --> E["Knowledge index"]

    Q["User question"] --> F["Scope & intent"]
    F --> G["Retrieve relevant knowledge"]
    G --> H["Rerank & assemble context"]
    H --> I["Generate grounded response"]
    I --> J["Return answer with source context"]
```

The knowledge service is separated from general operational records. It
provides approved context for product, process, and outreach assistance while
retaining a traceable link to the source material.

## 13. Exception and recovery design

| Exception | User-visible response | Recovery path |
| --- | --- | --- |
| Duplicate observation | Mark as already known without creating a second party | Retain useful discovery signal |
| Missing contact evidence | Keep record in a manual-enrichment or watch queue | Add evidence, then re-evaluate |
| AI service unavailable | Preserve normalized record and show deferred decision state | Re-run qualification later |
| Review on hold | Keep evidence and reason visible | Resume when new information arrives |
| Collaboration collision | Show current ownership/lock | Wait, release, or request reassignment |
| Mailbox unhealthy | Stop unsafe sends and surface mailbox state | Repair, switch approved channel, or resume |
| Reply cannot be matched | Place in an exception queue | Manually associate with authorized history |
| Background task failure | Record failure without losing initial intent | Retry safely or cancel with reason |

## Diagram notes

- **Primary notation:** sequence diagrams for message order, flowcharts for
  decision pipelines, and state machines for allowed lifecycle transitions.
- **Fallback:** the adjacent tables preserve the meaning on narrow screens and
  when Mermaid is unavailable.
- **Accessibility:** transitions are labeled with verbs, color is not required
  to understand state, and essential behavior is stated in text.
