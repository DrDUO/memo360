# Memo360: Features and Analysis

## 1. Overview

Memo360 is a web platform for creating, routing, reviewing and approving official memos. It replaces the paper memo that physically walks between offices with a controlled digital journey, and it gives the sender and every officer one shared, time-stamped record of what happened.

In one sentence: **Memo360 lets an organisation decide things through memos faster, with less loss and with a complete trail.**

## 2. The problem it addresses

Institutions that run on memos usually face the same difficulties.

- A memo must pass through several offices, and each hand-off depends on someone carrying or forwarding it.
- The sender cannot see where the memo is or who is holding it.
- Decisions are made without a recorded reason, so the same questions are asked again later.
- Sensitive memos pass through many hands on the way to the person meant to read them.
- Supporting documents get separated from the memo they belong to.

Memo360 treats these as one problem: the memo has no reliable, visible path. The platform gives it one.

## 3. Who uses it

| Role | What they do in Memo360 |
|---|---|
| **Initiator** (staff, student or visitor) | Writes a memo, sets the endorsers and the final recipient, attaches documents, and follows progress |
| **Endorser** | Reviews a memo in sequence, adds a comment, and approves, forwards or rejects it |
| **Final approving office** | Gives the closing decision on the memo |
| **Dispatch officer** | An administrative assistant allocated to an office to handle that office's worklist |
| **Manager** | Administers roles and accounts, allocates dispatch officers, and monitors the community of users |

## 4. Capability analysis

### 4.1 Composing a memo

The composer is a single screen. The initiator chooses the final recipient, writes a subject, and composes the body in a rich-text editor. The initiator then sets the number of endorsers who must see the memo first, optionally attaches a supporting file, and optionally marks the memo confidential.

Supported attachments are PDF, Word, Excel, PowerPoint, plain text and RTF files, up to 5 MB each.

**AI writing assistant.** A button in the editor sends the draft to a language model, which returns a version with improved clarity, grammar and flow while keeping the meaning and tone. The suggestion is shown beside the draft. The author chooses whether to copy it in, so the person stays the author of the memo.

### 4.2 Routing through endorsers

Once sent, a memo goes to the first endorser. When that officer approves, it moves to the next, and so on. After the last endorser it reaches the final approving office. If there are no endorsers, it goes straight to the recipient.

This sequential design matches how real approval chains work: each officer sees the memo only after the one before has dealt with it, and the comments of earlier officers travel with it.

### 4.3 Reviewing and deciding

An officer's worklist shows the memos awaiting action. Opening one reveals three things together: the memo content, the supporting document, and the journey so far. The officer writes a comment and then acts.

| Action | Result |
|---|---|
| **Approve and forward** | The memo moves to the next endorser, or to the final approving office after the last one |
| **Reject** | The memo stops, is marked rejected, and the reason is recorded for the sender |
| **Final approval** (by the closing office) | The memo is marked completed with the decision comment and date |

Officers record a comment with each decision, so reasons are kept with the memo.

### 4.4 Tracking: process workflow and trend

Every memo has a **Process Workflow** and a **Trend** view. Together they show each officer the memo has reached, the action taken, the comment given and the time. For the sender this answers the most common question, "where is my memo?". For management it shows where delays occur.

Memos are grouped by state so that each person finds the right list quickly: pending memos waiting for them, memos under review, and processed memos that have been decided.

### 4.5 Confidential memos

A sender can mark a memo confidential and create an access key. Only the direct recipient, who holds the key, can open the content. This keeps sensitive matters away from intermediate officers and office staff.

### 4.6 Notifications

When an officer takes action on a memo, the sender receives an e-mail that names the memo and states the action taken, so the sender does not have to keep checking the platform.

### 4.7 Official PDF output

Any memo can be exported as a formatted PDF for printing, signing or filing.

### 4.8 Administration

Managers have their own console. They assign roles to staff, allocate dispatch officers to offices, review a dashboard of community users and created accounts, and suspend or reinstate an account. A suspended user is stopped at sign-in.

### 4.9 One platform for the whole community

Users sign in under a category: staff, student or visitor. Staff are linked to an institutional staff register, so the platform knows each officer's department, faculty and role.

## 5. What makes Memo360 distinctive

| Distinctive feature | Why it matters |
|---|---|
| **Trend view of the memo's whole journey** | Gives a 360-degree picture, from initiator to final decision, in one place |
| **A recorded comment with each decision** | Builds an institutional memory of reasons, not only outcomes |
| **Sequential endorsement chosen by the sender** | Fits real approval hierarchies without complex set-up |
| **Access-key confidentiality** | Protects sensitive memos on a shared platform |
| **Built-in AI writing help that leaves the author in control** | Raises the quality of memos without removing human authorship |
| **Dispatch officers per office** | Keeps worklists moving when the principal officer is busy |
| **Single record that holds content, attachments, comments and times together** | Removes the gap between a memo and its evidence |

## 6. Benefits to an organisation

- **Speed:** hand-offs are immediate, not physical.
- **Accountability:** every action has a name, a comment and a time.
- **Transparency:** senders and managers can see progress without asking.
- **Discretion:** confidential memos reach only the intended reader.
- **Savings:** less printing, couriering and filing.
- **Continuity:** the record outlasts changes of office-holder.

## 7. Example scenario

A department needs approval to purchase equipment.

1. A staff member writes the memo, attaches three vendor quotations, and sets three endorsers and the Director of Finance as final recipient.
2. The Head of Department reviews it and approves with a short note.
3. The Dean and the Director of Planning do the same in turn.
4. The Director of Finance gives final approval and comments.
5. The staff member opens the trend view and sees all five steps with their times, and downloads the memo as a PDF for the purchasing file.

The three interface designs in this repository follow this scenario.

## 8. Design principles

1. **One screen per task.** Composing, reviewing and tracking each live on one screen.
2. **The path is always visible.** A memo's journey is never hidden from the people involved.
3. **Humans decide.** AI assists with wording only; every decision is made by a person.
4. **Everything is recorded.** Actions are logged with actor, comment and time.
5. **Least exposure.** Confidential content is limited to the person it is for.
