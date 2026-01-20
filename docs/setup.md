\# Setup



\## Import workflow

1\. Open n8n

2\. Go to Workflows

3\. Click Import

4\. Select `workflow/qa-job-alert-workflow.json`

5\. Save



\## Reconnect credentials

Credentials are not included in the exported JSON.

1\. Open the workflow

2\. For email nodes (Gmail/SMTP), select your credential from the dropdown

3\. Test the node if needed



\## Configure filters

Update:

\- Job titles / keywords

\- Location filter (US-only)

\- Recency filter (last 24 hours)



\## Activate

Turn the workflow ON once testing is successful.



