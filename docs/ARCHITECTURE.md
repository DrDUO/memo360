# Memo360: Architecture

This document describes how Memo360 is organised. It accompanies the [3D framework design](images/01-3d-framework.png) and the [architectural diagram](images/02-architecture.png).

## 1. Architectural style

Memo360 is a **three-tier web application** with a dedicated **workflow engine** at its core.

- **Presentation tier:** role-based web portals running in the browser.
- **Application tier:** server-side modules that apply the memo rules, plus supporting services.
- **Data tier:** a relational database and a store for attachments.

Cross-cutting concerns are role-based access, session handling, account suspension and an activity log.

![3D framework design](images/01-3d-framework.png)

## 2. Layers

### 2.1 Presentation layer

| Portal | Purpose |
|---|---|
| Sign-in and registration | Category-aware access for staff, students and visitors |
| Staff portal | Compose memos; follow pending, under-review and processed memos |
| Officer worklist | Review memos assigned to the officer and act on them |
| Manager console | Assign roles, allocate dispatch officers, view the user dashboard, suspend accounts |

The interface is responsive, so memos can be read and actioned on desktop and mobile browsers.

### 2.2 Workflow engine

The engine holds the rules that make Memo360 a workflow system rather than a mailbox.

- It creates the memo record and decides who is the **current officer**.
- It keeps an ordered **endorsement chain** for each memo.
- On approval it advances the memo to the next endorser, or to the final recipient when the chain ends.
- On rejection it stops the memo and records the reason.
- On final approval it marks the memo completed.
- It writes an entry to the activity log for every step.
- It enforces **confidential access**: a protected memo opens only with its access key.
- It applies **dispatch allocation**: an office's worklist can be handled by the allocated administrative assistant.

### 2.3 Service layer

| Service | Role |
|---|---|
| AI writing assistant | Sends draft text to a hosted language model and returns a refined version as a suggestion |
| Notification service | Sends an e-mail to the sender when action is taken on their memo, over SMTP |
| PDF service | Produces a formatted, printable PDF of a memo |
| Attachment service | Accepts and stores supporting files, and serves them back with the memo |
| Onboarding | Creates user accounts for the different user categories |

### 2.4 Data layer

A relational MySQL database holds all records. Attachments are stored as files and referenced from the database.

## 3. Architectural diagram

![Architectural design](images/02-architecture.png)

## 4. Data model

```mermaid
erDiagram
    USER ||--o{ MEMO : sends
    STAFF ||--o| USER : "registers"
    MEMO ||--o{ MEMO_THROUGH : "endorsed by"
    MEMO ||--o{ MEMO_ACTIVITIES : logs
    MEMO ||--o{ MEMO_ATTACHMENT : has
    MEMO ||--o{ MEMO_REJECTED : "may have"
    USER ||--o| SUSPENSION : "may be under"
    STAFF ||--o{ DISPATCH_OFFICER : "allocated as"
    MANAGER ||--o{ DISPATCH_OFFICER : assigns

    MEMO {
        int id
        string subject
        text content
        string complete_status
        string confidential
        int no_through
    }
    MEMO_THROUGH {
        int memo_id
        string user_role
        string event
        text comment
        datetime date
    }
    MEMO_ACTIVITIES {
        int memo_id
        string actor
        string event
        text comment
        datetime date
    }
```

| Table | Holds |
|---|---|
| `user` | Registered accounts with category, faculty, department and contact details |
| `staff` | The institutional staff register with department, faculty and role |
| `manager` | Administrator accounts |
| `memo` | The memo itself, its sender and recipient, current officer and completion status |
| `memo_through` | The ordered endorsement chain and each endorser's decision and comment |
| `memo_activities` | The activity log: every action with actor, role, event, comment and time |
| `memo_attachment` | Files attached to a memo and who added them |
| `memo_rejected` | Rejection records with the reason |
| `dispatch_officer` | Administrative assistants allocated to offices |
| `suspension` | Account suspension status and date |

## 5. Memo life cycle

```mermaid
stateDiagram-v2
    [*] --> Pending: memo sent
    Pending --> Pending: endorser approves, next officer receives
    Pending --> Completed: final approving office approves
    Pending --> Rejected: any officer rejects
    Completed --> [*]
    Rejected --> [*]
```

A memo has one of three statuses: **pending**, **completed** or **rejected**. While pending, the memo has exactly one current officer who must act.

## 6. Interaction sequence

```mermaid
sequenceDiagram
    actor S as Initiator
    participant W as Workflow engine
    participant E as Endorser
    participant F as Final office
    participant M as E-mail service
    participant L as Activity log

    S->>W: Send memo (endorsers, recipient, attachment)
    W->>L: Record "sent"
    W->>E: Place in worklist
    E->>W: Approve with comment
    W->>L: Record approval
    W->>M: Notify initiator
    W->>F: Place in worklist
    F->>W: Approve with comment
    W->>L: Record final decision
    W->>M: Notify initiator
    W-->>S: Memo completed, journey visible in trend view
```

## 7. Interface architecture

The three reference screens show how the layers appear to the user.

| Screen | Layers involved |
|---|---|
| ![Staff creating a memo](images/03-staff-create-memo.png) | Composer UI, workflow engine, attachment service, AI assistant |
| ![Officer attending to a memo](images/04-officer-review-memo.png) | Worklist UI, workflow engine, activity log, PDF service |
| ![Memo flow and trend](images/05-memo-flow-trend.png) | Trend UI, activity log, endorsement chain |

## 8. Security and governance

- **Authentication:** session-based sign-in, with access limited by user category and role.
- **Account control:** managers can suspend an account, and suspended users cannot sign in.
- **Confidentiality:** confidential memos open only for the direct recipient with the access key.
- **Auditability:** all actions are written to the activity log with actor, comment and time.
- **Controlled uploads:** attachments are limited to approved document types and a maximum size.

## 9. Deployment view

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| W[Web server with PHP]
    W --> D[(MySQL)]
    W --> A[(Attachment storage)]
    W --> S[SMTP server]
    U -->|text refinement| L[Hosted language model API]
```

The application runs on a conventional web server with PHP and MySQL, which keeps hosting simple and inexpensive.

## 10. Extensibility

Because the layers are separate, each can evolve on its own. Possible directions include:

- Additional notification channels such as SMS or in-app alerts.
- Reporting on turnaround time per office, using the activity log.
- Digital signatures on approved memos.
- Single sign-on with an institutional identity provider.
- Parallel endorsement for offices that can review at the same time.
