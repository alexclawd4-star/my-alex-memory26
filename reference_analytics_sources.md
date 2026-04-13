---
name: Analytics Canonical Data Sources
description: The authoritative data sources for marketing analytics — Shopify API, Google Sheet (IG/Meta), GA4, then Airtable
type: reference
---

Canonical data sources for marketing analytics (in order of authority):

1. **Shopify API** — Orders, revenue, product performance. Source of truth for orders.
2. **Google Sheet** — `https://docs.google.com/spreadsheets/d/1w9WiPlVPgmTAytFknaRiytXbb5U2d5jk7bI5loP0SMA/edit?usp=sharing`
   - IG Insights
   - Meta Ads Performance
   - Meta Ads Creatives Insights
3. **GA4** — Google Analytics 4, website traffic and behavior
4. **Airtable** — Source of truth for costs, inventory, targets. NOT the source of truth for orders or ad performance.

**Why:** The current analytics module only pulls from Airtable, which may have stale or incomplete data (especially Meta ads). The Google Sheet and Shopify API are the live sources.

**How to apply:** Analytics dashboard should pull from these sources directly or ensure a reliable sync pipeline feeds Airtable from them.
