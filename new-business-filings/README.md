# New LLC Filings: Colorado, New York, Connecticut, Oregon

Get new LLC filings and new business registrations from official state open data in Colorado, New York, Connecticut and Oregon, in one format. Each row has the business name, entity type, filing date, state ID, address, city and ZIP, plus the registered agent where the state publishes one. Filter by state, filing date, name, entity type, city or ZIP code.

The actor reads the public Socrata APIs behind each state's open data portal: data.colorado.gov, data.ny.gov, data.ct.gov and data.oregon.gov. No API key, no login and no proxy.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/new-business-filings)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 businesses costs about $0.255: $0.005 to start plus 100 x $0.0025.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- Bookkeepers, CPA firms and payroll providers looking for newly formed companies nearby
- Commercial insurance agents who want to reach new LLCs early
- Merchant services, banks and credit unions building a weekly list of new businesses
- B2B SaaS and local sales teams that sell to new companies
- Researchers tracking business formation by state, city or week

## Supported states

| Code | State | Dataset | ID field | Date field |
| --- | --- | --- | --- | --- |
| `CO` | Colorado | [Business Entities in Colorado](https://data.colorado.gov/resource/4ykn-tg5h.json) | `entityid` | `entityformdate` |
| `NY` | New York | [Active Corporations: Beginning 1800](https://data.ny.gov/resource/n9v6-gdp6.json) | `dos_id` | `initial_dos_filing_date` |
| `CT` | Connecticut | [Connecticut Business Registry - Business Master](https://data.ct.gov/resource/n7gp-d28j.json) | `accountnumber` | `date_registration` |
| `OR` | Oregon | [Active Businesses - ALL](https://data.oregon.gov/resource/tckn-sxa6.json) | `registry_number` | `registry_date` |

What each state provides:

| Field | CO | NY | CT | OR |
| --- | --- | --- | --- | --- |
| Name, type, filing date, ID | Yes | Yes | Yes | Yes |
| Business address | Yes | Yes (from the address for service of process) | Yes | Yes |
| County | No | Yes | No | No |
| Registered agent | Yes | Sometimes | No | Yes, for LLCs and corporations |
| Principal or officer name | No | No in recent filings | No | For assumed business names |
| Email, NAICS industry, owner flags | No | No | Yes | No |

## Example input

```json
{
  "states": ["CO"],
  "filedWithinDays": 8,
  "entityTypeContains": "limited liability",
  "zipPrefixes": ["802"],
  "excludeForeign": true,
  "maxItems": 1000
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `states` | Any of `CO`, `NY`, `CT`, `OR`. Default all four |
| `filedWithinDays` | Businesses registered in the last N days. Default 7. 0 means any date |
| `filedFrom`, `filedTo` | Exact dates, YYYY-MM-DD. `filedFrom` overrides `filedWithinDays` |
| `nameContains` | Only businesses whose name contains this text, for example `ROOFING`. Not case sensitive |
| `entityTypeContains` | For example `limited liability`, `corporation` or `nonprofit`. Not case sensitive |
| `cities` | Only these cities, matched on the business address, any case |
| `zipPrefixes` | ZIP codes or prefixes, for example `80202` or `802` for the whole area |
| `requireEmail` | Only Connecticut publishes emails, so this limits results to Connecticut |
| `excludeForeign` | Keep only companies formed in that state |
| `appToken` | Optional free Socrata app token for very large pulls |
| `maxItems` | Stop after this many businesses. Default 1000, 0 means no limit. You're charged per business saved |

## Example output

One row from a run on December 21, 2026, with street addresses masked. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "sourceState": "CO",
  "entityId": "20268524394",
  "name": "PanelVerse AI INC",
  "entityType": "Domestic Profit Corporation",
  "entityTypeCode": "DPC",
  "status": "Good Standing",
  "filingDate": "2026-12-21",
  "jurisdiction": "CO",
  "address": "[masked]",
  "city": "DENVER",
  "state": "CO",
  "zip": "80203",
  "mailingAddress": null,
  "registeredAgent": "Registered Agents Inc",
  "registeredAgentAddress": "[masked]",
  "sourceUrl": "https://www.coloradosos.gov/biz/BusinessEntityDetail.do?masterFileId=20268524394"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `sourceState` | The registry the row came from: `CO`, `NY`, `CT` or `OR` |
| `entityId` | The state's ID for the business. Unique inside one state, so use `sourceState` plus `entityId` as a key |
| `name` | Business name |
| `entityType` | For example "Domestic Limited Liability Company". Colorado codes are spelled out, and `entityTypeCode` keeps the original code such as `DLLC` |
| `status` | Colorado: Good Standing or Voluntarily Dissolved. Connecticut: Active. New York and Oregon: Active, because those files list active entities only |
| `filingDate` | Registration date, YYYY-MM-DD |
| `jurisdiction` | Where the company was formed. Colorado uses codes like `CO` or `DE`, New York and Connecticut use names |
| `county` | New York only |
| `address`, `city`, `state`, `zip` | Business address. For New York this is usually the address for service of process |
| `mailingAddress` | Mailing address. In New York it starts with the name of the person or company that receives official mail |
| `registeredAgent`, `registeredAgentAddress` | Registered agent, where published. Often a filing service, sometimes the owner |
| `principalName` | New York and Oregon only |
| `email`, `naics`, `womanOwned`, `veteranOwned`, `minorityOwned` | Connecticut only |
| `sourceUrl` | The state's record or search page |

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/new-business-filings').call({ states: ['CO'], filedWithinDays: 8, entityTypeContains: 'limited liability', zipPrefixes: ['802'], excludeForeign: true, maxItems: 1000 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~new-business-filings/run-sync-get-dataset-items?maxTotalChargeUsd=2.5" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"states":["CO"],"filedWithinDays":8,"entityTypeContains":"limited liability","zipPrefixes":["802"],"excludeForeign":true,"maxItems":1000}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both read Colorado filings from the last 8 days, keep LLCs with a ZIP code starting with 802 (the Denver area), skip out-of-state companies, save each business once by state plus ID, and alert you only about businesses you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: new LLC watcher to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same weekly check, saving to a Google Sheet and posting only new businesses to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/new-business-filings](https://github.com/Switchboardroom/prediction-markets-data/tree/main/new-business-filings).

Sheet header row for both: `firstSeen, sourceState, filingDate, name, entityType, status, address, city, state, zip, county, jurisdiction, registeredAgent, email, naics, entityId, filingKey, sourceUrl`. Here `filingKey` is the state plus the ID, for example `CO-20268524394`.

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~new-business-filings/run-sync-get-dataset-items` with `maxTotalChargeUsd=2.5`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which businesses it has already sent, keyed by state plus ID.
4. Make a Google Sheet with a tab named `NewBusinesses` and the header row above. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change states, days, entity type, cities, ZIP prefixes or the limit.
7. Schedule it once a week. A daily schedule works too if your filters keep the volume small.

Each new business gets its own sheet row and Slack message. Businesses already in the data store are skipped. The Make template doesn't skip dissolved Colorado rows, so check the status column.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get new business filings from Apify" node.
3. Make a Google Sheet with a tab named `NewBusinesses` and the header row above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: states, days back, entity type, name text, cities, ZIP prefixes, the limit and the cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post businesses that weren't in the sheet yet.

It runs every Monday at 7 by default, saves businesses matched on `filingKey` so none show up twice, skips Colorado rows that are already dissolved, and posts one Slack message listing up to 15 new businesses, newest first.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Business | $0.0025 per business saved |

| Run | Cost per run | Daily for 30 days | Weekly for a month (x4.33) |
| --- | --- | --- | --- |
| 100 businesses | $0.255 | $7.65 | $1.10 |
| 250 businesses | $0.63 | $18.90 | $2.73 |
| Denver area LLCs, one week (about 900) | $2.25 | n/a | $9.75 |
| All four states, one week (9,869 from Dec 14 to 20, 2026) | $24.68 | n/a | $106.85 |

Apify's free plan includes $5 of usage each month. A weekly run of about 450 businesses fits. The Denver area default above saved about 900 LLCs in one week, so it goes over $5 a month. Narrow it with fewer ZIP codes, a city, or `nameContains`, or use a paid plan. You're charged for every business a run saves, including businesses saved on earlier runs, so use an overlapping window of a few days and let the templates skip repeats.

## Good to know

- **Publishing lag.** On the evening of December 21, 2026, the newest filings were December 21 in Colorado, December 20 in New York and Connecticut, and December 15 in Oregon. A window of "last 1 day" can miss states that publish late, so use a few days and skip repeats.
- **Colorado dissolved companies.** Colorado keeps companies that dissolved in its list and adds ", Dissolved <date>" to the name. There were 8 in the week of December 14 to 20.
- **Oregon rows.** Oregon lists one row per address or agent for each business, and it includes assumed business names (DBAs), which aren't LLCs or corporations.
- **Connecticut statuses.** Connecticut includes rejected filings. The actor keeps only `Active` ones.
- **Registered agents** are often filing services, not the owner.
- **Outreach rules.** If you use this for marketing, follow the rules that apply to you, such as CAN-SPAM for email and the TCPA and Do Not Call rules for calls and texts.

## Keywords

new business filings api, new llc filings, new business registrations, secretary of state business filings, new company formations, colorado new businesses

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
