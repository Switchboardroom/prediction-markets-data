# USAspending Federal Contract Awards Search

Search USAspending.gov for federal contract awards and see who won. Filter by signing date, NAICS, PSC, agency, state, small business type and amount. Rows include the winner, UEI, address, business categories, amount, agency, NAICS, set-aside and number of offers. It also works for contract vehicles, grants, loans and other assistance.

The actor reads the official USAspending.gov API, run by the US Treasury. No API key, no login and no proxy.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/usaspending-contract-awards)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 awards with details costs about $0.305: $0.005 to start plus 100 x $0.003.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- See who won federal contracts in your NAICS codes, agency by agency
- Find prime contractors that just won work, for teaming and subcontracting
- Re-compete research: who holds the work now, how much it was worth, and how many offers came in
- Agency spending research for analysts, consultants and journalists

## Example input

```json
{
  "awardType": "contracts",
  "signedWithinDays": 7,
  "naicsCodes": ["541330", "236220"],
  "minAmount": 25000,
  "includeDetails": true,
  "maxItems": 100
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `awardType` | `contracts` (default), `idvs` (contract vehicles), `grants`, `loans`, `direct_payments` or `other` |
| `signedWithinDays` | Awards first signed in the last N days. Default 7. USAspending usually runs a few days behind |
| `signedFrom`, `signedTo` | Exact date range, YYYY-MM-DD. These override `signedWithinDays` |
| `keywords` | Search words, for example `janitorial` or `cybersecurity` |
| `naicsCodes` | NAICS codes, 2 to 6 digits, for example `236220`. A short code like `54` matches every code that starts with it |
| `pscCodes` | Product and service codes, for example `S201` |
| `recipientStates` | Two-letter state of the winning company, for example `MO` |
| `placeOfPerformanceStates` | Two-letter state where the work happens |
| `awardingAgencies` | Full top-tier agency names, for example `Department of Veterans Affairs`. A name that doesn't match returns nothing |
| `recipientTypes` | Any of `small_business`, `other_than_small_business`, `woman_owned_business`, `veteran_owned_business`, `service_disabled_veteran_owned_business`, `minority_owned_business`, `8a_program_participant`, `historically_underutilized_business_firm`, `nonprofit`, `higher_education`, `government` |
| `minAmount`, `maxAmount` | Amount range in USD. 0 means no limit |
| `includeDetails` | Adds the recipient address, business categories, set-aside, competition, number of offers and more. Turn off for a cheaper, faster list. Default true |
| `maxItems` | Stop after this many awards. Default 500, 0 means no limit. You're charged per award saved, so this is also your budget |

## Example output

One row from a run on December 21, 2026, with the description trimmed. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "awardId": "80HQTR27C0003",
  "url": "https://www.usaspending.gov/award/CONT_AWD_80HQTR27C0003_8000_-NONE-_-NONE-",
  "recipientName": "GROUND CONTROL ROBOTICS, INC.",
  "recipientUei": "YB8UD9JN3PG1",
  "amount": 3000000,
  "description": "THE CONTRACTOR WILL CONDUCT A STRIDE TRACK B CONCEPT STUDY, PROTOTYPE-DEVELOPMENT EFFORT, TESTING CAMPAIGN, AND SYSTEM DEMONSTRATION FOR SCUTL- S(TM) (SLITHERING CENTIPEDE-LIKE UNDULATORY ...",
  "awardingAgency": "National Aeronautics and Space Administration",
  "awardingSubAgency": "National Aeronautics and Space Administration",
  "dateSigned": "2026-12-18",
  "startDate": "2026-12-18",
  "endDate": "2027-12-17",
  "awardType": "DEFINITIVE CONTRACT",
  "naics": "541715",
  "naicsDescription": "RESEARCH AND DEVELOPMENT IN THE PHYSICAL, ENGINEERING, AND LIFE SCIENCES (EXCEPT NANOTECHNOLOGY AND BIOTECHNOLOGY)",
  "psc": "AR12",
  "pscDescription": "SPACE R&D SERVICES; SPACE FLIGHT, RESEARCH AND SUPPORTING ACTIVITIES; APPLIED RESEARCH",
  "recipientCity": "ATLANTA",
  "recipientState": "GA",
  "businessCategories": ["Category Business", "Corporate Entity Not Tax Exempt", "Manufacturer of Goods", "Small Business", "Special Designations", "U.S.-Owned Business"],
  "setAside": "NO SET ASIDE USED.",
  "extentCompeted": "FULL AND OPEN COMPETITION",
  "numberOfOffers": 45,
  "solicitationId": "80HQTR26R0011",
  "parentAwardId": null
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `awardId` | The contract or order number (PIID). It isn't always unique: two orders under different parent contracts can share one |
| `url` | The award's page on USAspending.gov. It contains USAspending's `generated_internal_id`, which is unique, so use `url` to tell awards apart |
| `recipientName`, `recipientUei` | The winning company and its Unique Entity ID |
| `amount` | The award amount in USD. It can be negative when money was taken back (a de-obligation) |
| `totalObligation`, `potentialValue` | Total obligated so far, and the base plus all options value |
| `description` | The award description as reported |
| `awardingAgency`, `awardingSubAgency` | The agency and sub-agency that made the award |
| `dateSigned`, `startDate`, `endDate` | Date signed (USAspending's base obligation date), and the period of performance |
| `awardType` | For example DEFINITIVE CONTRACT, PURCHASE ORDER, DELIVERY ORDER or BPA CALL |
| `naics`, `naicsDescription`, `psc`, `pscDescription` | Industry and product or service codes |
| `parentAwardId` | The parent contract or vehicle, for orders under one |
| `recipientAddress`, `recipientCity`, `recipientState`, `recipientZip`, `recipientCounty`, `recipientCountry` | The winner's business address |
| `parentCompany` | The parent company, when reported |
| `businessCategories` | Business types as reported, such as Small Business or Woman Owned Business |
| `setAside`, `extentCompeted`, `numberOfOffers`, `solicitationId` | Set-aside type, competition type, offers received, and the solicitation number |
| `placeOfPerformanceCity`, `placeOfPerformanceState`, `placeOfPerformanceZip` | Where the work happens |
| `subawardCount` | Number of reported subawards |
| `recipientProfileUrl` | The winner's recipient profile on USAspending.gov |
| `executives` | Highly compensated officers, where the recipient reported them. Left out of the sample file |

Rows saved without details (`includeDetails` false) skip the address, business categories, set-aside, competition, offers, parent award and executives.

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/usaspending-contract-awards').call({ awardType: 'contracts', signedWithinDays: 7, naicsCodes: ['541330', '236220'], minAmount: 25000, maxItems: 100 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~usaspending-contract-awards/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"awardType":"contracts","signedWithinDays":7,"naicsCodes":["541330","236220"],"minAmount":25000,"maxItems":100}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both check for new federal contract awards once a day, save each award once by its `url`, and alert you only about awards you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: federal contract awards tracker to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same daily check, saving to a Google Sheet and posting only new awards to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/usaspending-contract-awards](https://github.com/Switchboardroom/prediction-markets-data/tree/main/usaspending-contract-awards).

Both start with contracts newly signed in the last 7 days, NAICS `541330` and `236220`, a minimum of $25,000, and a limit of 100 awards per run. Change these to match your market.

Sheet header row for both: `firstSeen, dateSigned, awardId, recipientName, recipientUei, amount, awardingAgency, awardingSubAgency, awardType, naics, naicsDescription, psc, setAside, extentCompeted, numberOfOffers, businessCategories, recipientCity, recipientState, placeOfPerformanceState, parentAwardId, description, url`.

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~usaspending-contract-awards/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which awards it has already sent, keyed by `url`.
4. Make a Google Sheet with a tab named `Awards` and the header row above. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change NAICS codes, agencies, states, days back, minimum amount or the limit.
7. Schedule it once a day, or once a week.

New awards get a sheet row and a Slack message with the winner, award ID, agency, amount, signed date, NAICS, set-aside, offers and link.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get contract awards from Apify" node.
3. Make a Google Sheet with a tab named `Awards` and the header row above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: NAICS codes, agencies, keywords, recipient states, recipient types, days back, minimum amount, award limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post awards that weren't in the sheet yet.

It runs every morning at 7 by default, saves awards matched on `url`, skips awards with a negative amount, and posts one Slack message listing up to 15 new awards, newest first.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Award with details | $0.003 per award saved |
| Award (basic) | $0.001 per award saved without details |

| Run | Cost per run | Daily for 30 days | Weekly for a month |
| --- | --- | --- | --- |
| 10 awards with details | $0.035 | $1.05 | about $0.15 |
| 50 awards with details | $0.155 | $4.65 | about $0.67 |
| 100 awards with details | $0.305 | $9.15 | about $1.32 |
| 100 awards, basic | $0.105 | $3.15 | about $0.46 |

Apify's free plan includes $5 of usage each month. A daily run that saves 10 awards with details fits easily. A daily run of 100 awards goes over $5, so run larger pulls weekly or set `maxItems` lower. You're charged for every award a run saves, so keep `signedWithinDays` close to how often you run it.

## Good to know

- **Reporting delay.** USAspending usually shows new contracts a few days after they're signed, because agencies report through FPDS first. On December 21, 2026, the newest signed date in our checks was December 19.
- **Award IDs can repeat.** Use `url` to tell awards apart.
- **Negative amounts.** Some awards show a negative amount when money was taken back. Set `minAmount` to leave them out.
- **No contact details.** Recipient emails and phones aren't part of USAspending. You get the business address and UEI.
- **Pairs well with SAM.gov.** SAM.gov shows open solicitations, and USAspending shows who won.

## Keywords

usaspending api, federal contract awards, who won government contracts, contract awardees, government contractors list, naics, recompete

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
