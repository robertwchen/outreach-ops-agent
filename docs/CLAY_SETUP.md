# Clay Setup

Clay is used for work email enrichment only. The AI worker selects the people before Clay gets involved.

## Table Rule

One Clay row equals one selected person.

Do not send one job row with `Selected Person_1`, `Selected Person_2`, or a large blob. Clay should receive flat top-level fields.

## Required Fields

Each inbound Clay row should include:

* `job_url`
* `normalized_job_url`
* `company`
* `company_domain`
* `role_title`
* `role_type`
* `priority`
* `clay_payload_kind`
* `clay_mode`
* `full_name`
* `title`
* `contact_type`
* `linkedin_url`
* `source_url`
* `evidence_text`
* `why_this_person`
* `selected_person_rank`
* `callback_url`

Expected values:

```text
clay_payload_kind = selected_person_email_enrichment
clay_mode = email_enrichment_only_for_selected_people
```

## Work Email

Create a Clay email type column named exactly:

```text
Work Email
```

The waterfall should use:

* `full_name`
* `company_domain`

Do not point the callback at old fields like `Email`, `Score`, or Hunter-only output.

## HTTP API Callback

Add a Clay HTTP API column.

Method:

```text
POST
```

Endpoint:

```text
https://your-tunnel.example.com/webhook/clay_contact_return
```

Run condition:

```text
{{Work Email}}!=""&&{{clay_payload_kind}}=="selected_person_email_enrichment"&&{{clay_mode}}=="email_enrichment_only_for_selected_people"
```

Body:

```json
{
  "job_url": "{{job_url}}",
  "normalized_job_url": "{{normalized_job_url}}",
  "company": "{{company}}",
  "company_domain": "{{company_domain}}",
  "role_title": "{{role_title}}",
  "role_type": "{{role_type}}",
  "priority": "{{priority}}",
  "full_name": "{{full_name}}",
  "title": "{{title}}",
  "contact_type": "{{contact_type}}",
  "linkedin_url": "{{linkedin_url}}",
  "email": "{{Work Email}}",
  "email_source": "Clay Work Email Waterfall",
  "email_confidence": "",
  "clay_mode": "{{clay_mode}}",
  "source_url": "{{source_url}}",
  "evidence_text": "{{evidence_text}}",
  "why_this_person": "{{why_this_person}}",
  "selected_person_rank": "{{selected_person_rank}}"
}
```

## Common Clay Result

Sometimes `Work Email` is blank. In that case the callback should not run.

That can leave a job in `waiting_for_clay`. That does not always mean n8n is broken. It can mean Clay did not find a safe work email.

