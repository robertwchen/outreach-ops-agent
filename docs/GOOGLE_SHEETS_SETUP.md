# Google Sheets Setup

Google Sheets is the control plane. Each tab has a clear job.

## Tabs

Create these tabs:

* `Dashboard`
* `Jobs`
* `Contacts`
* `LeadCandidates`
* `Drafts`
* `SendQueue`
* `LinkedInActionBank`
* `Logs`

Use `google-sheets/headers.tsv` for backend tab headers.

## Dashboard

The Dashboard tab is the human-facing view. A typical row has:

* job URL
* priority
* current pipeline status
* next action
* selected contact
* draft status
* send status

The dashboard should call n8n webhooks through Apps Script.

## Backend Tabs

Do not hand-edit backend tabs unless you are debugging.

The usual owner is:

* n8n writes `Jobs`
* Clay callback writes `Contacts`
* lead research writes `LeadCandidates`
* draft workflow writes `Drafts`
* approval workflow writes `SendQueue`
* LinkedIn workflow writes `LinkedInActionBank`
* all workflows write `Logs`

## Status Debugging

If the Dashboard looks wrong, check backend tabs in this order:

1. `Jobs`
2. `Logs`
3. `LeadCandidates`
4. `Contacts`
5. `Drafts`
6. `SendQueue`

