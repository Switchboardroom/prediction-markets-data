# Polymarket and Kalshi Prediction Market Data

Polymarket, Kalshi and Manifold market data in one table: prices, volume, liquidity and close dates. Search by keyword or category, sort by volume, find markets closing soon, or pull resolved markets for history. Uses each platform's public market-data API, so no API key is needed. Manifold uses play money.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/prediction-markets-data)**

## What it's good for

- Download Polymarket and Kalshi data to CSV or JSON
- Compare the same question across platforms
- Build a dashboard, newsletter or model input from market prices

## Example input

```json
{
  "platforms": [
    "polymarket",
    "kalshi"
  ],
  "query": "fed rate",
  "status": "open",
  "sortBy": "volume24h",
  "maxItems": 50
}
```

## Example output

```json
{
  "platform": "polymarket",
  "question": "Will 2 Fed rate hikes happen in 2026?",
  "eventTitle": "How many Fed rate hikes in 2026?",
  "status": "open",
  "yesPrice": 0.9485,
  "bestBid": 0.945,
  "bestAsk": 0.952,
  "volume": 331792.79,
  "volume24h": 9158.34,
  "liquidity": 41500.5,
  "closeTime": "2026-12-31T23:59:00Z",
  "currency": "USD",
  "url": "https://polymarket.com/event/how-many-fed-rate-hikes-in-2026-20260623190717369"
}
```

The full field list, filters and pricing are on the [Store page](https://apify.com/moneyroom-data/prediction-markets-data).

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/prediction-markets-data').call({"platforms": ["polymarket", "kalshi"], "query": "fed rate", "status": "open", "sortBy": "volume24h", "maxItems": 50});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

## Ready-to-import templates

Download either JSON file and import it directly:

- `templates/make-blueprint.json` for Make (Polymarket, Kalshi, and Manifold odds moves to Slack)
- `templates/n8n-workflow.json` for n8n (daily Google Sheets snapshot plus Slack alerts on big odds moves)

## Keywords

polymarket data, kalshi data, polymarket api, kalshi api, download polymarket data, prediction market data, polymarket scraper, kalshi scraper

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
