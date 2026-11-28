# n8n workflows for KYB and compliance automation

> **Two ways to get the data**
> - **Use it in code or automations:** run the Apify Actors from [kyb-api-toolkit on Apify](https://apify.com/kyb-api-toolkit). You pay per result.
> - **Just want the file:** the UK new-company list is a ready CSV/Excel download, $19: [buy it](https://excel1min.gumroad.com/l/uk-companies-list). A free 50-company sample is [here](https://excel1min.gumroad.com/l/uk-companies-sample) (Gumroad asks for an email).
>
> Pick the Actor if you need fresh or repeated runs. Pick the file if you want it once, right now.

Two import-ready n8n workflows. Import the JSON, add one Bearer Auth credential (your Apify API token) and an email credential, and run.

| Workflow | File | Actor used |
|---|---|---|
| Screen CRM customers against OFAC, EU and UN sanctions lists | `sanctions-crm-screening.n8n.json` | [Sanctions List Screening](https://apify.com/kyb-api-toolkit/sanctions-list-screening) |
| Daily EU public tenders from TED to your inbox | `ted-daily-tenders.n8n.json` | [TED Europa Scraper](https://apify.com/kyb-api-toolkit/ted-europa-scraper) |

## 1. Sanctions screening for CRM contacts

Every Monday it reads your contacts, screens each person and company name against the OFAC SDN, EU consolidated and UN Security Council lists, and emails the compliance team the names that look like matches, with the CRM email, score, list and a link to the list entry.

The workflow ships with three sample contacts so you can run it right away. Replace the node "Sample CRM contacts" with your CRM node (HubSpot, Salesforce, Pipedrive, Google Sheets). It only needs `firstname`, `lastname`, `company` and `email` on each item.

A match is a lead for a person to review, not a legal decision. Common names give false positives: in our test run "Maria Garcia" matched a "GAXIOLA GARCIA, Maria Elena" entry at score 90. Raise `minScore` in "Configuration" to cut noise.

Cost: $0.005 per unique name screened (pay per event on Apify).

## 2. Daily EU tenders

Every weekday at 07:00 it asks TED for notices from the last day that match your keywords, buyer countries (3-letter codes such as DEU) and CPV codes, removes tenders it already sent, and emails one digest with title, buyer, value, deadline and link.

Cost: $0.003 per notice returned. The default cap is 20 notices a day.

## Setup (both workflows)

1. In n8n: Workflows > Import from file (or paste the JSON onto the canvas).
2. Create a Bearer Auth credential with your Apify API token and select it on the Apify HTTP node.
3. Open "Configuration" and set the values.
4. Add SMTP credentials to the email node, or swap it for a Slack node.
5. Click "Run manually" to test, then publish.

## What was tested

Both workflows were imported into a fresh n8n Cloud instance on 2026-11-28 and run end to end against the live Actors with the sample settings. Every node ran correctly up to the email step. The email node itself was not run, because no SMTP account was connected in the test instance. The duplicate-removal in the TED workflow was checked with local test data, and it only works across scheduled runs (a manual run does not save state).

No credentials or tokens are stored in the JSON files.

## License
MIT
