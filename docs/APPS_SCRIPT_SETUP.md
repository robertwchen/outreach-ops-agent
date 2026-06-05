# Apps Script Setup

The Apps Script dashboard gives the Sheet a simple menu and button flow.

This public repo does not include the production Apps Script file because live webhook URLs and Sheet-specific assumptions should stay private. Use this guide to recreate the public-safe shape.

## Required Settings

In Apps Script, define local placeholders:

```js
const N8N_BASE_URL = 'https://your-tunnel.example.com';
```

Do not hard-code production ngrok domains in a public repo.

## Menu Actions

Useful menu actions:

* Start Job
* Refresh Status
* Continue Pipeline
* Review Draft
* Approve Draft
* Reject Draft
* Queue Real Send
* Get LinkedIn Manual Action
* Mark LinkedIn Sent

## Start Job Behavior

Start Job should:

1. read the selected dashboard row
2. POST to `/webhook/job-intake`
3. immediately POST one safe call to `/webhook/process_lead_research`
4. respect existing `lead_research_running` locks
5. update the dashboard row with the returned state

The scheduler remains as backup. The user should not need to wait 15 minutes after clicking Start Job.

## Approval Behavior

Approval should never send email directly from Apps Script. It should mark the relevant row approved, then let n8n SendQueue enforce timing and test mode.

