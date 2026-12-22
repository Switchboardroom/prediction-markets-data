# FMCSA New Carrier List: Trucking Company Leads

Get a list of new trucking companies from the official FMCSA motor carrier census. Filter by state, date the USDOT number was added, fleet size, cargo type, for-hire and hazmat. Each row includes the USDOT number, MC numbers when the census has them, company name, phone, email, address, fleet size, driver count, cargo types and a link to the carrier's SAFER page.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/fmcsa-new-carriers)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 carriers costs about $0.405: $0.005 to start plus 100 x $0.004.

**New MC numbers:** brand-new carriers often don't have an MC number yet, because operating authority is granted later. Every row does have a USDOT number.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- A daily or weekly list of new trucking companies in your states
- Trucking leads for insurance, factoring, ELD, fuel card, dispatch or compliance sales
- Building a carrier list by state, fleet size or cargo type
- Looking up a list of USDOT numbers to refresh contact and fleet details

## Example input

```json
{
  "states": ["MO", "KS"],
  "addedWithinDays": 7,
  "activeOnly": true,
  "forHireOnly": true,
  "minPowerUnits": 1,
  "maxItems": 250
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `states` | Two-letter state codes of the carrier's physical address, for example `["MO", "KS"]`. Empty means all states |
| `addedWithinDays` | Only carriers whose USDOT registration was added in the last N days. Default 30, 0 means any date. Ignored if `addedFrom` is set |
| `addedFrom`, `addedTo` | Exact date range, YYYY-MM-DD |
| `activeOnly` | Skip inactive and pending USDOT numbers. Default true |
| `carrierOperation` | `A` interstate, `B` intrastate hazmat, `C` intrastate non-hazmat. Empty means all |
| `forHireOnly` | Only carriers classified as authorized for hire, not private fleets. Default false |
| `hazmatOnly` | Only carriers flagged as hauling hazardous materials. Default false |
| `minPowerUnits`, `maxPowerUnits` | Fleet size range (trucks and tractors). 0 means no limit |
| `cargoTypes` | Only carriers that haul all of the selected cargo types, for example `["crgo_genfreight"]` or `["crgo_coldfood"]` |
| `requireEmail`, `requirePhone` | Skip carriers with no email or no phone on file. Default false |
| `dotNumbers` | Look up these exact USDOT numbers instead. All other filters are ignored |
| `appToken` | Optional free app token from data.transportation.gov, which raises the rate limit for very large pulls |
| `maxItems` | Stop after this many carriers. Default 1000, 0 means no limit |

## Example output

One row from a run on December 21, 2026. Phone, email, officer name and street are masked, both here and in the sample file. All three rows are in [`sample-output.json`](sample-output.json).

```json
{
  "dotNumber": "9730353",
  "legalName": "TNT FREIGHT LLC",
  "dbaName": null,
  "status": "Active",
  "addedDate": "2026-12-17",
  "lastMcs150Date": null,
  "operation": "Interstate",
  "classifications": ["AUTHORIZED FOR HIRE"],
  "mcNumbers": [],
  "dockets": [],
  "phone": "[phone masked]",
  "email": "[email masked]",
  "companyOfficer1": "[name masked]",
  "street": "[street masked]",
  "city": "SAINT LOUIS",
  "state": "MO",
  "zip": "63147",
  "powerUnits": 1,
  "trucks": 1,
  "drivers": 4,
  "cdlDrivers": 1,
  "hazmat": false,
  "cargoTypes": ["General Freight"],
  "safetyRating": null,
  "saferUrl": "https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=9730353"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `dotNumber`, `legalName`, `dbaName`, `status` | Who the carrier is, and whether the USDOT number is Active, Inactive or Pending |
| `addedDate`, `lastMcs150Date` | When the USDOT number was added, and when the carrier last updated its MCS-150 form |
| `operation`, `classifications`, `businessType` | Interstate or intrastate, for-hire or private, and company type |
| `mcNumbers`, `dockets` | MC numbers, and all docket numbers (MC, FF or MX), when the census has them. Often empty for brand-new carriers |
| `phone`, `cellPhone`, `fax`, `email` | Contact details the carrier filed with FMCSA |
| `companyOfficer1`, `companyOfficer2` | Officer names on file |
| `street`, `city`, `state`, `zip`, `country`, plus `mailing...` fields | Physical and mailing address |
| `powerUnits`, `trucks`, `buses`, `drivers`, `cdlDrivers`, `mileage`, `mileageYear` | Fleet size and activity |
| `hazmat`, `cargoTypes` | Whether they haul hazmat, and what they haul |
| `safetyRating`, `safetyRatingDate`, `saferUrl` | Safety rating if any, and a link to the SAFER snapshot |

The full field list and filters are on the [Store page](https://apify.com/moneyroom-data/fmcsa-new-carriers).

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/fmcsa-new-carriers').call({ states: ['MO', 'KS'], addedWithinDays: 7, activeOnly: true, forHireOnly: true, minPowerUnits: 1, maxItems: 250 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~fmcsa-new-carriers/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"states":["MO","KS"],"addedWithinDays":7,"activeOnly":true,"forHireOnly":true,"minPowerUnits":1,"maxItems":250}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both check for new FMCSA carriers once a day, save each carrier once by USDOT number, and alert you only about carriers you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: new FMCSA carriers to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same daily check, saving to a Google Sheet and posting only new carriers to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/fmcsa-new-carriers](https://github.com/Switchboardroom/prediction-markets-data/tree/main/fmcsa-new-carriers).

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~fmcsa-new-carriers/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which carriers it has already sent, keyed by `dotNumber`.
4. Make a Google Sheet with a tab named `Carriers` and this header row: `dotNumber, mcNumbers, legalName, dbaName, addedDate, city, state, phone, email, powerUnits, drivers, operation, classifications, cargoTypes, saferUrl`. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change states, days back, for-hire, fleet size or the carrier limit.
7. Schedule it once a day.

New carriers get a sheet row and a Slack message with the company, USDOT number, city, state, date added, fleet size, phone, email and SAFER link.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get FMCSA carriers from Apify" node.
3. Make a Google Sheet with a tab named `Carriers` and this header row: `dotNumber, mcNumbers, legalName, dbaName, addedDate, city, state, phone, email, powerUnits, drivers, operation, classifications, cargoTypes, saferUrl`. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: states, days back, for-hire only, minimum power units, must have email, carrier limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post carriers that weren't in the sheet yet.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Carrier | $0.004 per carrier saved |

| Run | Cost per run |
| --- | --- |
| 30 carriers | $0.125 |
| 100 carriers | $0.405 |
| 250 carriers | $1.005 |

Apify's Free plan includes $5 of usage each month, which is enough for a daily or weekly check of a modest list. You're charged for every carrier a run saves, so a daily run with a 7-day window pays again for carriers it already saved on earlier days. A weekly schedule, or a daily run with `addedWithinDays` set to 1 or 2, keeps the cost down.

## Good to know

- The census file is updated by FMCSA and published on data.transportation.gov. New carriers usually show up within a few days of getting their USDOT number.
- `addedDate` is the date the USDOT number was added, not the date operating authority was granted. MC numbers are often missing for brand-new carriers in this file, because operating authority is granted later and tracked in a separate FMCSA system.
- Not every carrier has both a phone and an email, and some records leave fields blank. The actor returns what the census has.
- This is public government data, but many small carriers are one-person businesses. If you use it for marketing, follow the rules that apply to you, such as CAN-SPAM for email and the TCPA and Do Not Call rules for calls and texts.

## Keywords

fmcsa new carrier list, new trucking companies, trucking leads, usdot lookup, new mc numbers, motor carrier census, carrier list by state, trucking company list

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
