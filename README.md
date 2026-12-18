<p align="center">
  <img src="docs/images/memo360-logo.svg" alt="Memo360 logo" width="96">
</p>

<h1 align="center">Memo360</h1>

<p align="center">
  <b>A digital memorandum and approval workflow platform.</b><br>
  Compose, route, review and approve official memos online, with a complete trail of every hand-off.
</p>

---

## Contents

1. [What Memo360 is](#what-memo360-is)
2. [Why it matters](#why-it-matters)
3. [Unique features](#unique-features)
4. [3D framework design](#3d-framework-design)
5. [Architectural design](#architectural-design)
6. [Interface previews](#interface-previews)
7. [How a memo travels](#how-a-memo-travels)
8. [Technology stack](#technology-stack)
9. [Documentation](#documentation)

---

## What Memo360 is

Memo360 is a web platform that moves official memos through an organisation without paper. A staff member writes a memo, chooses who must endorse it, and names the office that will give the final decision. From that moment the memo travels from one officer to the next in order. Each officer reads it, adds a comment, and approves, forwards or rejects it. The sender can follow the journey at any time, and every action is recorded with the person, the comment and the time.

It is built for institutions where a memo must pass through several offices before it is decided: universities, public agencies, hospitals, corporations and similar organisations.

The name reflects the aim: a **360-degree view** of a memo, from the person who started it to the office that closed it.

## Why it matters

| Paper memo | Memo360 |
|---|---|
| Walks between offices, can be delayed or lost | Arrives instantly in the next officer's worklist, with the sender alerted by e-mail on every action |
| Nobody can say where it is | Live position and full history on one screen |
| Comments are scribbled or forgotten | Comments are recorded at each step |
| Confidential content is seen by couriers and clerks | Confidential memos need an access key |
| Reprinting and filing take time | Official PDF on demand, attachments kept with the memo |

## Unique features

**Sequential endorsement chain.** The sender chooses how many endorsers a memo needs. The memo reaches them one at a time, in order, and only then reaches the final approving office.

**Full journey and trend view.** Every memo has a process workflow and a trend view that show each office it has passed through, what was decided, the comment given and the time.

**Decisions recorded with a comment.** Approving, forwarding or rejecting is done with a comment, so the sender can see why.

**Confidential memos with an access key.** A sender can lock a memo so that only the direct recipient, holding the key, can open it.

**AI writing assistant.** Inside the composer, one click refines the draft for clarity, grammar and flow. The author sees the suggestion and decides whether to use it.

**Supporting documents.** Attach PDF, Word, Excel, PowerPoint or text files to a memo and keep them with its record.

**Official PDF output.** Any memo can be turned into a formatted PDF for printing or filing.

**Automatic e-mail alerts.** The sender receives an e-mail whenever an officer takes action on their memo.

**Office worklists and dispatch officers.** Managers can allocate administrative assistants to an office so that the office's worklist is handled promptly.

**Role management and control.** Managers assign staff roles, see a dashboard of community users and accounts, and can suspend an account.

**Open to the whole community.** Staff, students and visitors each sign in under their own category.

## 3D framework design

Four layers cooperate, and each can be replaced without disturbing the others.

![3D framework design of Memo360](docs/images/01-3d-framework.png)

## Architectural design

A three-tier web application with a workflow engine at its core. Notifications, AI assistance and PDF output are separate services that the core calls on.

![Architectural design of Memo360](docs/images/02-architecture.png)

## Interface previews

### Staff creating a memo

The composer brings recipient, subject, rich-text body, endorser chain, attachment and confidentiality together on one screen.

![Staff interface: creating a memo](docs/images/03-staff-create-memo.png)

### Officer attending to a memo

The officer sees the memo, the supporting document and the journey so far, then records a comment and decides.

![Officer interface: attending to a memo](docs/images/04-officer-review-memo.png)

### Memo trend and flow

The trend view follows a memo from its initiator through every endorser to the final approving office, with the time taken at each hand-off.

![Memo trend and flow from initiator to final approval](docs/images/05-memo-flow-trend.png)

> The screens above are design illustrations that use sample data.

## How a memo travels

```mermaid
flowchart LR
    A([Initiator writes memo]) --> B[Endorser 1]
    B -->|approve with comment| C[Endorser 2]
    C -->|approve with comment| D[Endorser n]
    D -->|approve with comment| E{{Final approving office}}
    E -->|approve| F([Completed])
    B -. reject .-> R([Returned to initiator])
    C -. reject .-> R
    D -. reject .-> R
    E -. reject .-> R
```

Every arrow is written to the memo's activity log with the actor, the comment and the time.

## Technology stack

| Area | Technology |
|---|---|
| Server | PHP |
| Database | MySQL |
| Interface | HTML, CSS, JavaScript, Bootstrap, jQuery |
| Rich-text editing | Summernote |
| File upload | Dropify, with a 5 MB limit per attachment |
| PDF generation | TCPDF |
| E-mail | PHPMailer over SMTP |
| AI assistance | Hosted large-language-model API |

## Documentation

| Document | What it covers |
|---|---|
| [Features and analysis](docs/FEATURES.md) | A descriptive analysis of what Memo360 is, who uses it and what sets it apart |
| [Architecture](docs/ARCHITECTURE.md) | Layers, modules, data model, workflow rules and design decisions |

## Repository contents

This repository holds documentation only. The application source code is kept private.

```
.
├── README.md
└── docs
    ├── ARCHITECTURE.md
    ├── FEATURES.md
    └── images
        ├── memo360-logo.svg
        ├── 01-3d-framework.png
        ├── 02-architecture.png
        ├── 03-staff-create-memo.png
        ├── 04-officer-review-memo.png
        └── 05-memo-flow-trend.png
```

## Author & contact

- Author: _Dosumu Ololade_
- Contact: _dosumuololade.u@gmail.com_

## License
_© DUO. All Rights Reserved_