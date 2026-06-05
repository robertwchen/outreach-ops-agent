# Architecture

Outreach Ops Agent is a queue-based outreach system. Google Sheets holds state. n8n moves rows between states. Clay enriches work emails. Gmail only sends after approval. LinkedIn stays manual.

## Pipeline

```mermaid
sequenceDiagram
  participant Sheet as Google Sheets Dashboard
  participant N8N as n8n
  participant Agent as Lead Research Worker
  participant Clay as Clay
  participant Gmail as Gmail
  participant User as User

  Sheet->>N8N: POST job URL
  N8N->>N8N: scrape and extract job
  N8N->>Sheet: upsert Jobs row
  N8N->>Agent: queue one lead research job
  Agent->>Agent: find evidence-backed people
  Agent->>Clay: one selected-person row per person
  Clay->>Clay: Work Email waterfall
  Clay->>N8N: callback with Work Email
  N8N->>Sheet: write Contacts
  User->>N8N: continue pipeline
  N8N->>Sheet: rank, draft, review
  User->>N8N: approve
  N8N->>Sheet: queue scheduled email
  N8N->>Gmail: send only when approved and due
```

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

