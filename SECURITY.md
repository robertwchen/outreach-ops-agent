# Security

This repo is a public-safe version of a local outreach automation project.

## Intentionally Excluded

The public repo does not include:

* API keys
* OAuth credentials
* n8n encryption keys
* Gmail credentials
* Google Sheet IDs
* Clay workspace, workbook, table, or webhook URLs
* ngrok domains or tokens
* production logs
* real recruiter data
* real contact emails
* real LinkedIn profile URLs
* local n8n database files
* resume PDFs

## Before You Push

Run a grep scan for common secret words:

```bash
grep -RInE "OPENAI|GOOGLE|GMAIL|CLAY|FIRECRAWL|NGROK|WEBHOOK|TOKEN|SECRET|PASSWORD|PRIVATE|client_secret|encryption|oauth|refresh_token|access_token|sheet_id|spreadsheet|gmail|api\\.clay\\.com|ngrok-free" .
```

Expected matches should be placeholders, docs, or sample text only.

## Runtime Rule

Put real values in `.env` and in your local n8n credentials. Do not commit those files.

