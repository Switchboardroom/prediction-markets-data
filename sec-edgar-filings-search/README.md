# SEC EDGAR Filings Search and Form D Leads

Search SEC EDGAR filings by keyword, form type, company or state, and get clean rows back. Turn on Form D details to see private fundraising: how much a company is raising, how much it has sold, its industry, phone and the executives on the filing.

The actor uses the SEC's own EDGAR full-text search, the same one behind the search box on sec.gov. No login and no API key.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/sec-edgar-filings-search)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 filings costs about $0.205: $0.005 to start plus 100 x $0.002.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- A daily SEC filing alert: new 8-K material events, 10-K and 10-Q reports, S-1 registrations or Form 4 insider filings, saved to a sheet and posted to Slack
- Keyword watchlists across filings, such as "acquisition", "going concern" or "material weakness"
- Watching a short list of companies by CIK number
- Form D filings for new private fundraising, with offering size, industry and the people on the filing
- Journalists and researchers who need filings as a spreadsheet, not a web page

## Example input

```json
{
  "query": "\"acquisition\"",
  "forms": ["8-K"],
  "filedWithinDays": 3,
  "maxItems": 200
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `query` | Full-text search across filing documents. Use quotes for exact phrases, like `"series a"` or `"going concern"`. Leave empty to list every filing of the chosen forms |
| `forms` | SEC form types to include, like D, 8-K, 10-K, 10-Q, S-1, 13D or 4. Default `["D"]`. Leave empty for all forms. A form also matches its amendments, so 8-K returns 8-K/A too |
| `filedWithinDays` | Filings from this many days back. Default 7. 0 means no start date. Ignored when `filedFrom` is set |
| `filedFrom`, `filedTo` | Exact date range, YYYY-MM-DD. `filedTo` defaults to today |
| `businessStates` | Two-letter US state codes for the company's business address, like TX or CA |
| `ciks` | Only filings by these SEC company IDs |
| `onePerFiling` | A full-text search can match several documents in the same filing. On (default) keeps one row per filing |
| `includeFormDDetails` | For Form D filings, also read the filing itself: offering amount, amount sold, industry, year of incorporation, phone and executives. Needs `contactEmail` |
| `contactEmail` | The SEC asks automated tools to send a contact email. Only needed for Form D details. It's sent to sec.gov and nowhere else |
| `maxItems` | Stop after this many filings. Default 100, up to 10,000. You're charged per filing saved, so this is also your budget |

## Example output

One row from a run on December 21, 2026. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "accessionNumber": "0002071876-26-000280",
  "form": "8-K",
  "filedDate": "2026-12-21",
  "periodEnding": "2026-12-17",
  "companyName": "CAPITAL CITY BANK GROUP INC",
  "ticker": "CCBG",
  "cik": "726601",
  "otherFilers": [],
  "businessLocation": "Tallahassee, FL",
  "businessState": "FL",
  "incorporationState": "FL",
  "sic": "6022",
  "fileNumber": "000-13358",
  "matchedDocument": "i26473_ccbg-8k.htm",
  "matchedDocumentType": "8-K",
  "matchedDocumentDescription": null,
  "documentUrl": "https://www.sec.gov/Archives/edgar/data/726601/000207187626000280/i26473_ccbg-8k.htm",
  "filingIndexUrl": "https://www.sec.gov/Archives/edgar/data/726601/000207187626000280/0002071876-26-000280-index.htm"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `accessionNumber` | The SEC's ID for the filing. Unique, so it's a good key for removing duplicates |
| `form` | The form type, for example `8-K`, `8-K/A`, `10-Q`, `4` or `D` |
| `filedDate`, `periodEnding` | When it was filed, and the period the filing covers |
| `companyName`, `ticker`, `cik` | The filer. `ticker` is empty when the filer has none. On Form 4 insider filings, `companyName` is the insider and the company is in `otherFilers` |
| `otherFilers` | Other names on the filing, such as the company on a Form 4 |
| `businessLocation`, `businessState`, `incorporationState` | Where the filer does business and where it's incorporated |
| `sic`, `fileNumber` | Industry code and SEC file number |
| `matchedDocument`, `matchedDocumentType`, `matchedDocumentDescription` | The document in the filing that matched, which can be an exhibit such as `EX-99.1` |
| `documentUrl`, `filingIndexUrl` | Link to the matched document, and to the filing's index page on sec.gov |
| `formD` | Only when Form D details are on: offering amounts, industry, address, phone and related persons |

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/sec-edgar-filings-search').call({ query: '"acquisition"', forms: ['8-K'], filedWithinDays: 3, maxItems: 200 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~sec-edgar-filings-search/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"\"acquisition\"","forms":["8-K"],"filedWithinDays":3,"maxItems":200}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both check for new SEC filings once a day, save each filing once by its accession number, and alert you only about filings you haven't seen before. They start with 8-K filings from the last 3 days that mention "acquisition".

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: daily SEC filing alert to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same daily check, saving to a Google Sheet and posting only new filings to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/sec-edgar-filings-search](https://github.com/Switchboardroom/prediction-markets-data/tree/main/sec-edgar-filings-search).

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~sec-edgar-filings-search/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which filings it has already sent, keyed by `accessionNumber`.
4. Make a Google Sheet with a tab named `Filings` and this header row: `firstSeen, filedDate, form, companyName, ticker, otherFilers, cik, businessLocation, businessState, sic, matchedDocumentType, accessionNumber, documentUrl, filingIndexUrl`. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change the search words, forms, days back or filing limit.
7. Schedule it once a day.

New filings get a sheet row and a Slack message with the form, company, ticker, filed date, location and link.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get SEC filings from Apify" node.
3. Make a Google Sheet with a tab named `Filings` and this header row: `firstSeen, filedDate, form, companyName, ticker, otherFilers, cik, businessLocation, businessState, sic, matchedDocumentType, accessionNumber, documentUrl, filingIndexUrl`. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: search words, form types, company CIKs, days back, filing limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post filings that weren't in the sheet yet.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Filing | $0.002 per filing saved |

| Run | Cost per run |
| --- | --- |
| 10 filings | $0.025 |
| 50 filings | $0.105 |
| 77 filings | $0.159 |
| 100 filings | $0.205 |
| 200 filings | $0.405 |

Apify's Free plan includes $5 of usage each month. A daily run that saves 50 filings comes to about $3.15 a month. You're charged for every filing a run saves, including filings it already saved on earlier days, so keep `filedWithinDays` short and set `maxItems` to cover the window without going far past it.

## Good to know

- **Keyword order.** With search words, EDGAR returns the best matches first, not the newest. A low `maxItems` can cut off recent filings, so keep the date window short and the limit high enough for every match in it. Without search words, results come newest first.
- **Forms and amendments.** Asking for 8-K also returns 8-K/A. Ask for 8-K/A to get only amendments.
- **Form 4.** On insider filings the first name is the reporting person, so `companyName` holds the insider and `otherFilers` holds the company.
- **Items.** The actor doesn't return 8-K item numbers. Open `filingIndexUrl` to see them, or read the `items` field from the SEC's own search results.
- **Limits.** Full-text search covers filings from 2001 on. One search returns at most 10,000 documents, so split big pulls by date.
- **Form D details** need a contact email, because the SEC asks automated tools to identify themselves.
- **Public data.** It reads public SEC data and isn't endorsed by the SEC.

## Keywords

sec edgar, edgar full text search, sec filings api, sec filing alerts, 8-k alerts, form 4 insider trading, form d filings search, form d database

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
