# Apify B2B Data Scrapers & API Examples (Python, Clay, n8n, MCP)

Ready-to-run **pay-per-event** Apify Actors with **platform compute included** and a **$0.00005** Actor start fee. Built for B2B lead generation, e-commerce price monitoring, prediction-market analytics, and hiring intent signals—usable directly from Python, REST APIs, Clay, n8n, Make, Zapier, and MCP/AI agents.

## Optimized Apify Actors

| # | Actor | Pricing (Free to Business / 1,000) | Free Monthly Yield ($5 Credit) |
|---|---|---|---|
| 1 | [Shopify Product, Price & Catalog Scraper API](https://apify.com/mehdad-datalabs/shopify-store-spy-product-catalog-price-b2b-scraper) | $0.80 to $0.56 / 1k | ~6,250 products free/mo |
| 2 | [Podcast Host Email & B2B Sponsorship Lead Scraper](https://apify.com/mehdad-datalabs/b2b-podcast-host-email-guest-sponsorship-lead-scraper) | $1.50 to $1.05 / 1k | ~3,330 leads free/mo |
| 3 | [Polymarket Live Odds, Volume & Arbitrage Scraper](https://apify.com/mehdad-datalabs/polymarket-live-odds-volume-arbitrage-prediction-api) | $1.00 to $0.70 / 1k | ~5,000 markets free/mo |
| 4 | [Y Combinator (YC) Startups & Founders B2B Lead Scraper](https://apify.com/mehdad-datalabs/y-combinator-yc-startup-directory-b2b-lead-scraper) | $1.50 to $1.05 / 1k | ~3,330 startups free/mo |
| 5 | [Greenhouse & Lever Jobs Scraper & Hiring Intent API](https://apify.com/mehdad-datalabs/greenhouse-lever-tech-jobs-hiring-intent-b2b-scraper) | $1.20 to $0.84 / 1k | ~4,160 jobs free/mo |
| 6 | [ClinicalTrials.gov Scraper & Biotech Catalyst API](https://apify.com/mehdad-datalabs/clinical-trials-biotech-catalyst-cro-b2b-lead-scraper) | $1.20 to $0.84 / 1k | ~4,160 trials free/mo |
| 7 | [US Pharmacy, Clinical Lab & Medical Supply B2B Lead Scraper](https://apify.com/mehdad-datalabs/us-pharmacy-medical-lab-dme-b2b-lead-scraper) | $1.50 to $1.05 / 1k | ~3,330 leads free/mo |
| 8 | [CFPB Bank & Fintech Consumer Complaints Scraper API](https://apify.com/mehdad-datalabs/cfpb-fintech-bank-consumer-complaint-b2b-scraper) | $1.20 to $0.84 / 1k | ~4,160 complaints free/mo |
| 9 | [AI & Biotech Research Scientist & Lab B2B Lead Scraper](https://apify.com/mehdad-datalabs/ai-biotech-research-scientist-lab-b2b-lead-scraper) | $1.50 to $1.05 / 1k | ~3,330 leads free/mo |
| 10 | [Bug Bounty Programs & Security Scope Scraper API](https://apify.com/mehdad-datalabs/bug-bounty-programs-security-scope-scraper) | $1.00 to $0.70 / 1k | ~5,000 programs free/mo |
| 11 | [Civitai AI Models, LoRAs & Checkpoints Scraper API](https://apify.com/mehdad-datalabs/civitai-ai-models-lora-checkpoints-scraper) | $0.80 to $0.56 / 1k | ~6,250 models free/mo |

## Python Quick Start

Install the official Apify Python client:

```bash
pip install apify-client
```

Run the **Shopify Product, Price & Catalog Scraper API** Actor (`mehdad-datalabs/shopify-store-spy-product-catalog-price-b2b-scraper`):

```python
import os
from apify_client import ApifyClient

# Set APIFY_TOKEN in your environment or paste it here for testing
client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "storeUrls": ["https://www.allbirds.com"],
    "maxProducts": 100,
}

run = client.actor(
    "mehdad-datalabs/shopify-store-spy-product-catalog-price-b2b-scraper"
).call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Workflow Integrations

- **Clay**: Use the **HTTP API** enrichment column to trigger any Actor via the Apify REST API (`POST /v2/acts/<actor-id>/run-sync-get-dataset-items`) and map returned JSON fields directly into your prospect table.
- **n8n**: Add the **Apify** community node (or **HTTP Request** node) to run Actors on a schedule, filter results (e.g., new hiring roles or price drops), and push updates to Slack, HubSpot, or Google Sheets.
- **Make**: Connect the **Apify** module to run an Actor, wait for completion, and iterate over dataset items to enrich CRMs or trigger outreach sequences.
- **Zapier**: Use the **Apify** app integration (or **Webhooks by Zapier**) to launch runs from form submissions or CRM triggers and route structured leads to your sales stack.
- **MCP / AI Agents**: Connect Apify's **Model Context Protocol (MCP)** server to Claude, Cursor, or custom AI agents so they can call these Actors as live data tools for research, lead sourcing, and market monitoring.

## More Actors

Explore the full catalog on the publisher profile: [https://apify.com/mehdad-datalabs](https://apify.com/mehdad-datalabs)

## License

This repository is licensed under the [MIT License](LICENSE).
