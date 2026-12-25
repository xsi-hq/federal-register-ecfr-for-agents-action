# Federal Register and eCFR (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/federal-register-ecfr-for-agents/

GitHub Action that runs the public Apify Actor [xsi/federal-register-ecfr-for-agents](https://apify.com/xsi/federal-register-ecfr-for-agents) and writes the dataset rows to results.json.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run Federal Register and eCFR
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/federal-register-ecfr-for-agents-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          query: |
            truth in lending
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: federal-register
          path: federal-register
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| action | no | search_federal_register | search_federal_register, get_federal_register_documents, public_inspection, ecfr_titles, ecfr_structure, ecfr_text or ecfr_search. |
| query | no |  | Search terms. Empty is allowed for a newest-documents search. |
| document-numbers | no |  | Document numbers, one per line. |
| max-records | no | 10 | Maximum successful records, from 1 to 100. |
| ecfr-title | no |  | CFR title number, from 1 to 50. |
| ecfr-part | no |  | CFR part. |
| ecfr-section | no |  | CFR section. |
| output-dir | no | federal-register | Directory where results.json is written. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/federal-register-ecfr-for-agents/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one returned record costs $0.0014. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/federal-register-ecfr-for-agents
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/federal-register-ecfr-for-agents
- XSI-Ai: https://xsi-ai.com

## n8n workflow

Importable n8n workflow: [n8n/federal-register-ecfr-for-agents-n8n.json](n8n/federal-register-ecfr-for-agents-n8n.json). It calls the public paid Apify Actor [xsi/federal-register-ecfr-for-agents](https://apify.com/xsi/federal-register-ecfr-for-agents) at `https://api.apify.com/v2/acts/xsi~federal-register-ecfr-for-agents/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/federal-register-ecfr-for-agents-make.json](make/federal-register-ecfr-for-agents-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/federal-register-ecfr-for-agents](https://apify.com/xsi/federal-register-ecfr-for-agents) at `https://api.apify.com/v2/acts/xsi~federal-register-ecfr-for-agents/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/federal-register-ecfr-for-agents-activepieces.json](activepieces/federal-register-ecfr-for-agents-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/federal-register-ecfr-for-agents](https://apify.com/xsi/federal-register-ecfr-for-agents) at `https://api.apify.com/v2/acts/xsi~federal-register-ecfr-for-agents/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
