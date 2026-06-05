# Architecture

A queue-based outreach system. Google Sheets holds state. n8n moves rows between states. Clay enriches work emails. Gmail sends only after approval. LinkedIn stays manual.

## System

Each box below is owned by one system. Sheets is the control plane. n8n reads and writes rows. Clay, Gmail, and LinkedIn sit at the edges.

```mermaid
flowchart TB
  subgraph user[User]
    dash[Dashboard sheet]
    review[Review and approve]
  end

  subgraph n8n[n8n]
    intake[Job intake]
    worker[Lead research worker]
    callback[Clay callback handler]
    gen[Rank, draft, anti-AI review]
    sched[SendQueue scheduler]
  end

  subgraph clay[Clay]
    waterfall[Work Email waterfall]
  end

  subgraph sheets[Google Sheets]
    jobs[Jobs]
    contacts[Contacts]
    drafts[Drafts]
    queue[SendQueue]
    bank[LinkedInActionBank]
  end

  subgraph gmail[Gmail]
    send[Send]
  end

  subgraph linkedin[LinkedIn]
    manual[Send by hand]
  end

  dash --> jobs
  jobs --> intake --> worker --> waterfall
  waterfall -->|Work Email exists| callback
  waterfall -->|no email| bank
  callback --> contacts --> gen --> drafts --> review
  review -->|email approved| queue
  queue --> sched -->|approved and due| send
  review -->|note| bank --> manual

  classDef edge fill:#ececec,stroke:#b0b0b0,color:#1f1f1f;
  class waterfall,send,manual edge;
```

## Safety Gates

* Clay calls back only when a Work Email exists. No email means the job drops to the LinkedIn bank.
* Email reaches the SendQueue only after you approve the draft.
* The scheduler picks up approved and due rows. It cannot approve a row itself.
* LinkedIn notes are never sent automatically. They wait in the bank for you.

## State Model

Common job states:

* `lead_research_queued`
* `lead_research_running`
* `waiting_for_clay`
* `no_selected_people`
* `contacts_received`
* `contacts_ready`
* `contacts_ranked`
* `draft_ready_for_approval`
* `draft_approved`

The exact states can change by local version, but the important idea stays the same: every step writes a visible state back to Sheets.

## Lead Research Worker

The worker is async because research can take longer than a normal dashboard click. It claims one queued job, sets `lead_research_running`, then writes a final state.

Safety rules:

* only one worker should run at a time
* one queued job per run
* stale `lead_research_running` rows should reset or fail after a timeout
* scheduler ticks should exit when a worker is active

## Clay Handoff

Clay gets selected people only. One Clay row equals one person. That matters because the email waterfall needs `full_name` and `company_domain` at the top level.

The selected-person payload includes:

* job context
* company domain
* person name
* person title
* contact type
* LinkedIn or source URL
* evidence text
* callback URL

## Draft And Send

Drafts are not sent automatically. They go through review and approval. The SendQueue scheduler can pick up approved rows, but it cannot approve rows by itself.

LinkedIn notes are stored as manual actions. The system can prepare the note, but it does not send it.

