# Outreach Ops Agent

A job outreach automation MVP built around Google Sheets, n8n, Clay, Gmail, and an AI lead research worker.

I built this because job outreach has a lot of small failure points. You paste a job link, lose track of the recruiter, forget which draft was approved, or send a message before checking if the contact even makes sense. This project turns that messy process into one queue with clear states and safety gates.

## Demo

Video walkthrough: Coming soon

Screenshots:

* Dashboard: Coming soon
  ![Dashboard placeholder](screenshots/dashboard-placeholder.png)
* n8n workflow: Coming soon
  ![n8n workflow placeholder](screenshots/n8n-workflow-placeholder.png)
* Clay selected-person table: Coming soon
  ![Clay table placeholder](screenshots/clay-table-placeholder.png)
* Draft review flow: Coming soon
  ![Draft review placeholder](screenshots/draft-review-placeholder.png)
* SendQueue safety gate: Coming soon
  ![SendQueue placeholder](screenshots/sendqueue-placeholder.png)

## What It Does

The pipeline starts from a job URL in Google Sheets and ends with reviewed outreach ready to send. Email can only send after explicit approval. LinkedIn stays manual.

Flow:

```mermaid
flowchart TD
  A["Google Sheets Dashboard: job URL"] --> B["n8n job intake"]
  B --> C["Scrape and extract job"]
  C --> D["Jobs tab: lead_research_queued"]
  D --> E["Async lead research worker"]
  E --> F["AI agent finds evidence-backed people"]
  F --> G["n8n sends one selected-person row per lead to Clay"]
  G --> H["Clay Work Email waterfall"]
  H --> I["Clay HTTP callback to n8n"]
  I --> J["Contacts tab"]
  J --> K["Ranking"]
  K --> L["Draft generation"]
  L --> M["Anti-AI review"]
  M --> N["Manual approval"]
  N --> O["Gmail SendQueue schedules after approval"]
  N --> P["LinkedInActionBank manual note"]
```

## Why This Project Matters

This project connects a lot of moving parts into one working system: scraping, AI research, email enrichment, Google Sheets as the control plane, n8n orchestration, Clay enrichment, Gmail scheduling, and manual approval.

The hard part is not making one draft. The hard part is keeping the whole path accountable. A selected person needs evidence. Clay needs one clean row per person. A callback needs to land in the right job. A draft needs review. A real email needs an approval gate. This project is about those handoffs.

## Daily Workflow

1. Paste a job URL.
2. Pick priority.
3. Click Start Job.
4. Worker finds contacts and sends them to Clay.
5. Refresh until contacts are ready.
6. Continue pipeline.
7. Review draft and LinkedIn note.
8. Approve, revise, or reject.
9. Real email only sends after explicit approval.
10. LinkedIn is manual.

## Architecture

Google Sheets is the control plane. n8n owns orchestration. Clay handles work email enrichment. Gmail only sends from a queue after approval.

The main queues are:

* `Jobs`: one row per job URL and current pipeline status.
* `LeadCandidates`: evidence-backed people considered by the agent.
* `Contacts`: contacts returned from Clay.
* `Drafts`: email and LinkedIn draft rows.
* `SendQueue`: approval-gated email scheduling.
* `LinkedInActionBank`: manual LinkedIn notes to send by hand.
* `Logs`: useful audit trail for each workflow step.

More detail is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Safety Gates

* No automatic LinkedIn messages.
* No real email without explicit approval.
* Scheduler cannot send unapproved rows.
* Test mode exists for Gmail.
* Clay only receives selected people, not broad people-search jobs.
* Secrets and production data are excluded from this repo.
* All sample data is fake.

## Clay Limitation

Clay/email enrichment does not always find a Work Email. When that happens, the job can stay `waiting_for_clay` or move to a no-email state, depending on your local handling. That does not always mean the workflow broke. Sometimes there is no safe work email to use. The fallback is LinkedIn/manual outreach.

## Setup

1. Clone this repo.
2. Copy `.env.example` to `.env`.
3. Add API keys locally.
4. Start n8n with Docker Compose.
5. Import the sanitized workflows in `n8n-workflows/`.
6. Create Google Sheet tabs using `google-sheets/headers.tsv`.
7. Install the Apps Script dashboard.
8. Create the Clay selected-person webhook table.
9. Add a Clay Work Email waterfall.
10. Add the Clay HTTP API callback back to n8n.
11. Test with a fake job and fake contact before live use.

Use [docs/SETUP.md](docs/SETUP.md) for the longer version.

## Included Workflows

The `n8n-workflows/` folder contains sanitized templates:

* job intake and Clay handoff
* async lead research worker
* 15-minute lead research scheduler
* Clay contact return parser
* contact ranking
* draft generation
* anti-AI review
* draft approval
* Gmail SendQueue
* SendQueue scheduler
* LinkedIn manual action bank

Credentials, live webhook URLs, Google Sheet IDs, Clay URLs, and personal data were removed.

## Sample Payloads

* [samples/job-intake.json](samples/job-intake.json)
* [samples/selected-person-to-clay.json](samples/selected-person-to-clay.json)
* [samples/clay-callback.json](samples/clay-callback.json)
* [samples/fake-dashboard-row.csv](samples/fake-dashboard-row.csv)

## What I Learned Technically

* Long-running agents need a queue, a lock, and stale-run recovery.
* Clay works best when one row equals one selected person.
* Sheets can be a good control plane if every tab has a clear owner.
* Approval gates matter more than clever draft generation.
* External callbacks need strict parsing because field names drift.
* A scheduler should process one job at a time and exit quickly when busy.

## Known Limitations

* Clay Work Email can return blank.
* Public web evidence can be sparse or stale.
* The AI research worker needs tight tool limits to avoid long runs.
* Gmail sending is intentionally conservative.
* LinkedIn is manual by design.
* This is a working automation MVP, not a commercial SaaS product.

## Future Improvements

* Add a cleaner local installer.
* Add a fake-data demo video.
* Add stronger unit tests for workflow helper code.
* Add a better no-email fallback state.
* Add workflow health checks for stale running jobs.
* Add a small static demo dashboard with fake data.

## Repo Safety

This public version is intentionally incomplete in one way: it does not include secrets, credentials, production logs, real contacts, live Sheet IDs, live webhook URLs, Clay workspace links, or a real resume PDF.

Read [SECURITY.md](SECURITY.md) before making changes.

