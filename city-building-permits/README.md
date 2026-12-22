# Building Permit Data: Chicago, NYC, LA, Austin, Seattle, SF

Get newly issued building permits from the official open data portals of Chicago, New York City, Los Angeles, Austin, Seattle and San Francisco, in one format. Each row has the city, permit number, permit type, work type, description, status, issued date, address, estimated cost, and contractor details where the city publishes them.

The actor reads each city's official Socrata open data API. No login and no scraping of permit search pages.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/city-building-permits)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 permits costs about $0.305: $0.005 to start plus 100 x $0.003.

Built by Switchboard Room, published on Apify as Money Room Data.

## Supported cities

| City key | City | Source dataset | Permit number column | Issued date column | Cost column |
| --- | --- | --- | --- | --- | --- |
| `chicago` | Chicago, IL | [Building Permits](https://data.cityofchicago.org/resource/ydr8-5enu.json) | `permit_` | `issue_date` | `reported_cost` |
| `austin` | Austin, TX | [Issued Construction Permits](https://data.austintexas.gov/resource/3syk-w9eu.json) | `permit_number` | `issue_date` | `total_job_valuation` |
| `los_angeles` | Los Angeles, CA | [Building Permits Issued from 2020 to Present](https://data.lacity.org/resource/pi9x-tg5x.json) | `permit_nbr` | `issue_date` | `valuation` |
| `new_york` | New York City, NY | [DOB NOW: Build, Approved Permits](https://data.cityofnewyork.us/resource/rbx6-tga4.json) | `work_permit` | `issued_date` | `estimated_job_costs` |
| `seattle` | Seattle, WA | [Building Permits](https://data.seattle.gov/resource/76t5-zqzr.json) | `permitnum` | `issueddate` | `estprojectcost` |
| `san_francisco` | San Francisco, CA | [Building Permits](https://data.sf.gov/resource/i98e-djp9.json) | `permit_number` | `issued_date` | `revised_cost`, else `estimated_cost` |

What each city fills in, from a local run of the live actor code for permits issued November 22 to December 21, 2026 (25,781 permits):

| City | Permits | Cost filled | Contractor name | Contractor phone | Owner | ZIP |
| --- | --- | --- | --- | --- | --- | --- |
| New York City | 13,458 | 100% | 100% | No | 99.9% | Yes |
| Austin | 4,451 | 16% | 94% | 92% | No | Yes |
| Los Angeles | 4,281 | 100% | No | No | No | Yes |
| Chicago | 2,135 | 88% | 98% | No | 95% | No |
| San Francisco | 1,053 | 100% | No | No | No | Yes |
| Seattle | 403 | 100% | 7% | No | No | 94% |

## What it's good for

- Commercial contractors and subcontractors looking for new projects and the general contractors running them
- Building material suppliers and equipment rental companies following construction activity
- B2B local-service teams that sell to active job sites
- Real estate analysts tracking development by city and neighborhood

## Example input

```json
{
  "cities": ["chicago", "austin", "los_angeles", "new_york", "seattle", "san_francisco"],
  "issuedWithinDays": 7,
  "minCost": 1000000,
  "maxItems": 1500
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `cities` | Any of `chicago`, `austin`, `los_angeles`, `new_york`, `seattle`, `san_francisco`. Default all six |
| `issuedWithinDays` | Permits issued in this many days. Default 7. 0 means any date. Counted back from today in UTC |
| `issuedFrom`, `issuedTo` | Exact dates, YYYY-MM-DD. `issuedFrom` overrides `issuedWithinDays` |
| `minCost` | Keep permits with a reported cost at or above this amount. Permits with no cost are skipped when this is set |
| `keywords` | Keep permits whose description, permit type or work type mentions any of these words |
| `permitTypeContains` | Keep permits whose permit type or work type contains this text, for example `new` or `commercial` |
| `zipCodes` | Only these ZIP codes. Chicago doesn't publish ZIP codes on permits |
| `requireContractor` | Skip permits with no contractor listed |
| `appToken` | Optional free Socrata app token for very large pulls |
| `maxItems` | Stop after this many permits. Default 1000. 0 means no limit. You're charged per permit saved |

## Example output

One Austin row from a live run on December 21, 2026, with the contractor's personal name and phone numbers masked. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "city": "Austin, TX",
  "cityKey": "austin",
  "permitNumber": "2026-162825 BP",
  "permitType": "Building Permit",
  "workType": "Commercial New",
  "description": "ePlan: Commercial Expedited Review - New Construction of Building 1 Fire Area 1B Garage Dog Park Fountain Covered Walkway Phase 4.",
  "status": "Active",
  "issuedDate": "2026-12-18",
  "appliedDate": "2026-05-05",
  "estimatedCost": 1000000,
  "address": "10911 STONELAKE BLVD BLDG 1",
  "zip": "78759",
  "squareFeet": 55002,
  "housingUnits": 0,
  "contractorName": "Skybeck",
  "contractorPerson": "[masked]",
  "contractorTrade": "General Contractor",
  "contractorPhone": "[masked]",
  "contractorAddress": "Austin",
  "applicantName": "Skybeck",
  "applicantPhone": "[masked]",
  "ownerName": null,
  "sourceUrl": "https://abc.austintexas.gov/web/permit/public-search-other?t_detail=1&t_selected_folderrsn=13820376"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `city`, `cityKey` | City label, and the key used in `cities` |
| `permitNumber` | The city's permit number. Not unique on its own in New York City or San Francisco |
| `permitType`, `workType` | Type and kind of work, in each city's own wording |
| `description` | Work description as published |
| `status` | Permit status as published |
| `issuedDate`, `appliedDate` | YYYY-MM-DD. In New York City, `appliedDate` is the approved date |
| `estimatedCost` | Reported cost or valuation, as a number. Often empty in Austin |
| `address`, `zip` | Job address and ZIP code. Chicago has no ZIP |
| `latitude`, `longitude` | Location, when published |
| `contractorName`, `contractorTrade`, `contractorPhone`, `contractorAddress` | Contractor, where the city publishes it. Only Austin publishes phones |
| `ownerName`, `applicantName` | Owner and applicant, where published |
| `sourceUrl` | Link to the city record. Chicago and New York City link to the city's general permit search page, the same for every row |
| Extra fields | `contacts` (Chicago), `contractorPerson` (Austin, New York City), `jobFilingNumber`, `contractorLicense`, `ownerAddress` (New York City), `squareFeet`, `housingUnits`, `solar`, `evCharger`, `applicantPhone` where the city has them |

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/city-building-permits').call({ issuedWithinDays: 7, minCost: 1000000, maxItems: 1500 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~city-building-permits/run-sync-get-dataset-items?maxTotalChargeUsd=5" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"issuedWithinDays":7,"minCost":1000000,"maxItems":1500}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50, which is about 165 permits. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both look at permits issued in the last 7 days across all six cities, keep permits with a reported cost of $1,000,000 or more, and alert you only about permits you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: building permit watcher to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same weekly check, saving to a Google Sheet and posting only new permits to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/city-building-permits](https://github.com/Switchboardroom/prediction-markets-data/tree/main/city-building-permits).

**Permit key.** Both templates remember permits by `cityKey|permitNumber|workType|address`. The permit number alone repeats: in New York City one `work_permit` covers several work types, and in San Francisco one permit number can be listed once per address. `sourceUrl` isn't unique either, because Chicago and New York City rows all link to the same city page.

Sheet header row for both: `firstSeen, city, issuedDate, permitNumber, permitType, workType, estimatedCost, address, zip, description, contractorName, contractorTrade, contractorPhone, status, sourceUrl, permitKey`.

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~city-building-permits/run-sync-get-dataset-items` with `maxTotalChargeUsd=5`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which permits it has already sent, keyed by the permit key.
4. Make a Google Sheet with a tab named `Permits` and the header row above. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change cities, days, minimum cost or the limit.
7. Schedule it once a week.

Each new permit gets its own sheet row and Slack message. Permits already in the data store are skipped. The Make template doesn't skip New York City renewals, so check the permit type column.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get building permits from Apify" node.
3. Make a Google Sheet with a tab named `Permits` and the header row above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: cities, days back, minimum cost, keywords, type text, whether to skip New York City renewals, permit limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post permits that weren't in the sheet yet.

It runs every Monday at 7 by default, saves permits matched on `permitKey` so none show up twice, skips New York City renewal permits by default, and posts one Slack message listing up to 15 new permits, newest and highest cost first.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Permit | $0.003 per permit saved |

| Run | Cost per run | Weekly for a month (about 4.3 runs) | Daily for 30 days |
| --- | --- | --- | --- |
| 100 permits | $0.305 | about $1.33 | $9.15 |
| About 250 permits | $0.755 | about $3.28 | $22.65 |
| About 400 permits | $1.205 | about $5.24 | $36.15 |
| 1,000 permits | $3.005 | about $13.06 | $90.15 |

Apify's free plan includes $5 of usage each month. Across four full weeks from November 23 to December 20, 2026, permits at $1,000,000 or more across the six cities came to 128 to 398 rows a week, so a weekly run usually fits. You're charged for every permit a run saves, including permits saved on earlier runs and New York City renewals, so keep `maxItems` and the filters in mind.

## Good to know

- **Permit numbers repeat.** Use the permit key above, not the permit number or `sourceUrl`, to spot new permits.
- **New York City renewals.** About 40% of New York City rows issued in the 30 days to December 21, 2026 were renewals of existing permits. They show up as newly issued rows but aren't new projects. The n8n template skips them by default.
- **Late publishing.** Cities publish on their own schedule, and the last day or two are often incomplete. Weekend dates have very few permits.
- **"Commercial" isn't a shared label.** Austin, Los Angeles and Seattle use the word commercial in the type or work type. Chicago, New York City and San Francisco mostly don't, so `permitTypeContains: "commercial"` misses them. A minimum cost works across all six.
- **Austin costs.** Only some Austin building permits have a cost, so `minCost` skips most Austin permits.
- **Filters match parts of words.** Keywords and `permitTypeContains` are case-insensitive substring matches.
- **Personal details.** Some rows include owner names, applicant names, contractor contact names and phone numbers. Follow privacy and marketing rules before you contact anyone.

## Keywords

building permits api, city building permits, construction permits data, commercial building permits, permit leads, chicago building permits, nyc dob permits, los angeles building permits

---

Switchboard Room. Questions or a missing city? Open an issue on the Store page.
