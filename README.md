\# QA Job Alert Automation (n8n)



This project contains an n8n workflow that collects QA-related job postings, filters for US-based roles and recent listings, and sends a structured daily email summary.



\## What it does

\- Searches QA titles (e.g., QA Analyst, Quality Assurance Engineer, Test Engineer)

\- Filters results to US-only locations (configurable)

\- Filters by recency (e.g., last 24 hours)

\- Sends a daily email summary



\## Files

\- `workflow/qa-job-alert-workflow.json` — n8n workflow export (no credentials included)

\- `docs/setup.md` — import + configuration steps

\- `samples/` — example outputs (optional)



\## How to use

1\. Import the workflow JSON into n8n

2\. Reconnect credentials (email/SMTP)

3\. Update keywords/locations as needed

4\. Activate the workflow (schedule or trigger)



