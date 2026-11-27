# n8n workflows for KYB and compliance automation

Import-ready n8n workflows. Zero code to run: import the JSON, attach your credentials, activate.

## 1. Screen CRM customers against sanctions lists

File: `sanctions-crm-screening.n8n.json`

Every Monday it pulls your HubSpot contacts, screens each person and company name against the OFAC SDN, EU and UN lists with the [Sanctions List Screening Actor](https://apify.com/kyb-api-toolkit/sanctions-list-screening), and emails your compliance team if anything looks like a match.

Setup:
1. In n8n: Workflows > Import from file.
2. Add a HubSpot credential to "Get HubSpot contacts" (swap the node for Salesforce, Pipedrive or a Google Sheet if you use another CRM; the next node only needs `firstname`, `lastname`, `company`, `email`).
3. Create a Header Auth credential named for the Apify call: header `Authorization`, value `Bearer YOUR_APIFY_TOKEN`.
4. Set the From and To addresses on the email node, or replace it with Slack.

Cost: the Actor is pay per event, $0.005 per unique name screened. 1,000 contacts is about $5 per run, plus Apify platform usage.

Limits: a match is a lead for a person to review, not a legal decision. Name screening only. Lists covered: OFAC SDN, EU consolidated, UN Security Council.

## License
MIT
