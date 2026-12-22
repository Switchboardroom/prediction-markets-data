# Grants.gov Opportunities: Open Federal Grants

Search open and forecasted federal grants from the official Grants.gov API. Rows include funding totals, award ceiling and floor, close date, eligibility, funding instrument and agency contact. Filter by keyword, status, eligible applicant type, funding category, instrument, agency code or assistance listing number, or pull everything posted in the last few days for a regular alert.

The actor reads the official Grants.gov API. No API key, no login and no proxy.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/grants-gov-opportunities)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 grants with details costs about $0.205: $0.005 to start plus 100 x $0.002.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- A daily or weekly list of new federal grants for a nonprofit, city, school, university or tribe
- Grant writers and consultants who track new opportunities for several clients
- Spotting forecasted grants before they open, so you can prepare early
- Finding grants open to small businesses, nonprofits, local governments or universities

## Example input

```json
{
  "statuses": ["posted", "forecasted"],
  "eligibilities": ["12", "13"],
  "postedWithinDays": 7,
  "includeDetails": true,
  "maxItems": 50
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `keywords` | Search words, for example `broadband`, `workforce` or `rural health`. Put a phrase in quotes to match it exactly |
| `statuses` | Any of `posted` (open), `forecasted`, `closed`, `archived`. Default `posted` and `forecasted` |
| `postedWithinDays` | Only opportunities opened in the last N days. Default 0, which means any date |
| `eligibilities` | Applicant type codes: `00` state governments, `01` county governments, `02` city or township governments, `04` special district governments, `05` independent school districts, `06` public or state higher education, `07` tribal governments, `08` public housing authorities, `11` other tribal organizations, `12` nonprofits with 501(c)(3), `13` nonprofits without 501(c)(3), `20` private higher education, `21` individuals, `22` for-profit (not small business), `23` small businesses, `25` others, `99` unrestricted |
| `fundingCategories` | Grants.gov category codes, for example `AG` agriculture, `CD` community development, `ED` education, `ENV` environment, `HL` health, `ST` science and technology |
| `fundingInstruments` | `G` grant, `CA` cooperative agreement, `PC` procurement contract, `O` other. Empty means all |
| `agencies` | Agency codes as Grants.gov lists them, for example `HHS-NIH11`, `USDA-FS` or `DOC-EDA`. Parent codes like `USDA` or `HHS` returned no results in our tests, so use the sub-agency codes |
| `cfdaNumber` | Assistance listing (CFDA) number, for example `10.766` |
| `includeDetails` | Adds funding amounts, eligibility, contacts and description. Turn off for a cheaper list. Default true |
| `maxDescriptionChars` | Cuts long descriptions to this length. Default 4000, 0 means no limit |
| `maxItems` | Stop after this many opportunities. Default 300, 0 means no limit. You're charged per opportunity saved, so this is also your budget |

## Example output

One row from a run on December 21, 2026, with the description trimmed and the eligible applicants list shortened. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "opportunityId": "363532",
  "opportunityNumber": "HRSA-27-027",
  "title": "Alliance for Innovation on Maternal Health (AIM) Technical Assistance Center",
  "agency": "Health Resources and Services Administration",
  "agencyCode": "HHS-HRSA",
  "status": "posted",
  "postedDate": "2026-12-17",
  "closeDate": "2027-01-26",
  "assistanceListings": ["93.688"],
  "url": "https://www.grants.gov/search-results-detail/363532",
  "category": "Discretionary",
  "closeDateNote": "Electronically submitted applications must be submitted no later than 11:59 p.m., ET, on the listed application due date.",
  "estimatedTotalFunding": 3500000,
  "awardCeiling": 3500000,
  "awardFloor": 0,
  "expectedNumberOfAwards": 1,
  "costSharingRequired": false,
  "fundingInstruments": ["Cooperative Agreement"],
  "fundingCategories": ["Health"],
  "eligibleApplicants": ["Nonprofits having a 501(c)(3) status with the IRS, other than institutions of higher education", "..."],
  "eligibilityNotes": "Eligible applicants include any domestic public or private entity. ...",
  "contactName": "Health Resources and Services Administration",
  "contactTitle": null,
  "contactEmail": "Wellwomancare@hrsa.gov",
  "contactPhone": "301-443-7432",
  "fullAnnouncementUrl": "https://mchb.hrsa.gov/programs-impact/programs/alliance-innovation-maternal-health",
  "lastUpdated": "2026-12-17",
  "description": "The purpose of the Alliance for Innovation on Maternal Health (AIM) program is to provide technical assistance ..."
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `opportunityId`, `opportunityNumber` | The Grants.gov ID and the agency's opportunity number |
| `title`, `agency`, `agencyCode` | Basics. Some agency names come from Grants.gov cut short, for example "Substance Abuse and Mental Health Services Adminis" |
| `status` | `posted`, `forecasted`, `closed` or `archived` |
| `postedDate` | The date the opportunity opened, as YYYY-MM-DD |
| `closeDate`, `closeDateNote` | The application deadline and any note about it. Forecasted opportunities often have no close date yet |
| `assistanceListings` | Assistance listing (CFDA) numbers |
| `category` | For example Discretionary |
| `estimatedTotalFunding`, `awardCeiling`, `awardFloor`, `expectedNumberOfAwards` | Funding in USD. Empty when the agency didn't list it. `awardFloor` can be 0 |
| `costSharingRequired` | Whether applicants must share costs |
| `fundingInstruments`, `fundingCategories` | Grant or cooperative agreement, and the funding areas |
| `eligibleApplicants`, `eligibilityNotes` | Who can apply, as listed |
| `contactName`, `contactTitle`, `contactEmail`, `contactPhone` | The agency contact as published on Grants.gov |
| `fullAnnouncementUrl` | Link to the agency's full announcement, when given |
| `lastUpdated` | When the listing was last updated |
| `description` | The synopsis or forecast text as plain text |
| `url` | The opportunity's page on Grants.gov |

Rows saved without details (`includeDetails` false) only have `opportunityId`, `opportunityNumber`, `title`, `agency`, `agencyCode`, `status`, `postedDate`, `closeDate`, `assistanceListings` and `url`.

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/grants-gov-opportunities').call({ statuses: ['posted', 'forecasted'], eligibilities: ['12', '13'], postedWithinDays: 7, maxItems: 50 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~grants-gov-opportunities/run-sync-get-dataset-items?maxTotalChargeUsd=0.5" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"statuses":["posted","forecasted"],"eligibilities":["12","13"],"postedWithinDays":7,"maxItems":50}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.20. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both check for grant opportunities once a day, save each opportunity once by its `opportunityId`, and alert you only about opportunities you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: federal grant alert radar to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same daily check, saving to a Google Sheet and posting only new opportunities to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/grants-gov-opportunities](https://github.com/Switchboardroom/prediction-markets-data/tree/main/grants-gov-opportunities).

Both start with posted and forecasted opportunities open to nonprofits (eligibility codes `12` and `13`), opened in the last 7 days, with a limit of 50 per run. Change these to match who you write grants for.

Sheet header row for both: `firstSeen, opportunityId, opportunityNumber, title, agency, status, postedDate, closeDate, estimatedTotalFunding, awardCeiling, awardFloor, expectedNumberOfAwards, fundingCategories, eligibleApplicants, contactEmail, url`.

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~grants-gov-opportunities/run-sync-get-dataset-items` with `maxTotalChargeUsd=0.5`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which opportunities it has already sent, keyed by `opportunityId`.
4. Make a Google Sheet with a tab named `Grants` and the header row above. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change statuses, eligibility, keywords, days back or the limit.
7. Schedule it once a day, or once a week.

New opportunities get a sheet row and a Slack message with the title, number, agency, status, close date, ceiling, total funding and link.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get grants from Apify" node.
3. Make a Google Sheet with a tab named `Grants` and the header row above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: keywords, statuses, eligible applicants, funding categories, days back, details, opportunity limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post opportunities that weren't in the sheet yet.

It runs every morning at 7 by default, saves opportunities matched on `opportunityId`, and posts one Slack message listing up to 15 new opportunities.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Grant with details | $0.002 per opportunity saved |
| Grant (basic) | $0.0005 per opportunity saved without details |

| Run | Cost per run |
| --- | --- |
| 10 grants with details | $0.025 |
| 50 grants with details | $0.105 |
| 100 grants with details | $0.205 |
| 100 grants, basic | $0.055 |

Apify's free plan includes $5 of usage each month. A daily run that saves 10 grants with details comes to about $0.75 a month, and a weekly run about $0.11. You're charged for every opportunity a run saves, so keep `postedWithinDays` close to how often you run it, and set `maxItems`.

## Good to know

- **Forecasted grants.** Forecasts often have no close date and no award ceiling. They usually list `estimatedTotalFunding` instead.
- **Missing amounts.** Some grants leave funding amounts or deadlines blank. Those fields come back empty.
- **Titles.** Some titles contain HTML codes like `&ndash;`. The n8n template turns these into plain hyphens.
- **Always read the full announcement** before you apply. Deadlines and rules can change.

## Keywords

grants.gov api, federal grants, grant opportunities, grant alerts, funding opportunities, nonprofit grants, small business grants

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
