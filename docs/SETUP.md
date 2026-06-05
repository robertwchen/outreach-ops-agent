# Setup

Use fake data first. Do not start with a real contact.

## 1. Clone

```bash
git clone https://github.com/robertwchen/outreach-ops-agent.git
cd outreach-ops-agent
```

## 2. Create Local Env

```bash
cp .env.example .env
```

Fill in local values. Keep `.env` private.

## 3. Start n8n

This public repo includes workflow templates, not a production Docker stack. Use your own n8n instance or add a local `compose.yaml` based on your setup.

Minimum services:

* n8n
* persistent n8n data volume
* local tunnel if Clay or Apps Script need to call back into n8n

## 4. Add Credentials In n8n

Create credentials locally:

* Google Sheets OAuth
* OpenAI API
* Firecrawl API
* Gmail OAuth

Do not paste secrets into workflow JSON.

## 5. Import Workflows

Import files from `n8n-workflows/`.

After import:

* attach local credentials
* replace placeholder Sheet ID values
* replace placeholder callback base URLs
* keep workflows inactive until fake tests pass

## 6. Create Google Sheet

Create tabs using `google-sheets/headers.tsv`.

See [GOOGLE_SHEETS_SETUP.md](GOOGLE_SHEETS_SETUP.md).

## 7. Add Apps Script Dashboard

Install your dashboard script in the Google Sheet. Use placeholders first.

See [APPS_SCRIPT_SETUP.md](APPS_SCRIPT_SETUP.md).

## 8. Create Clay Table

Create a webhook source table where one row equals one selected person.

See [CLAY_SETUP.md](CLAY_SETUP.md).

## 9. Fake Test

Use:

* `samples/job-intake.json`
* `samples/selected-person-to-clay.json`
* `samples/clay-callback.json`

Expected first milestone:

* fake job writes to Jobs
* fake selected person writes to Clay
* fake callback writes to Contacts
* no Gmail send occurs
* LinkedIn stays manual

