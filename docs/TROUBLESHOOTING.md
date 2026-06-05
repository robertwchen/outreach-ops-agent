# Troubleshooting

## Start Job Leaves A Row Queued

Check:

* Apps Script called `/webhook/job-intake`
* Apps Script also called `/webhook/process_lead_research`
* n8n worker workflow is active
* another row is not already `lead_research_running`

## Job Stuck At lead_research_running

Check the `lead_research_started_at` value.

If it is older than your stale timeout, the scheduler should reset or fail it. If it does not, inspect the Google Sheets update node in the worker.

## Clay Gets A Blob Instead Of Columns

The n8n handoff is wrong. Clay needs flat top-level fields, not a nested webhook blob.

Check the selected-person payload in `samples/selected-person-to-clay.json`.

## Clay Callback Does Not Run

Check:

* `Work Email` is not blank
* run condition references `Work Email`
* `clay_payload_kind` is `selected_person_email_enrichment`
* `clay_mode` is `email_enrichment_only_for_selected_people`
* callback URL points to your public n8n tunnel

## waiting_for_clay Does Not Move

This can be normal. Clay may not have found a Work Email.

Manual options:

* use LinkedIn
* find a better contact
* rerun with a different job priority
* mark the job no-email in your local sheet

## Real Email Did Not Send

Check:

* row is approved
* `test_mode` is false only when you really want live send
* `send_at` is due
* Gmail OAuth credential is connected
* scheduler has permission to process real sends

