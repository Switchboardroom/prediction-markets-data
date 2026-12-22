# SAM.gov Contract Opportunities and Federal Bids

Search open SAM.gov contract opportunities (federal bids) without a SAM.gov API key. Filter by keyword, NAICS code, set-aside, state and posting date. Each row includes the notice type, agency, response deadline, place of performance, contracting officer contacts and attachment links.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/sam-gov-opportunities)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 notices with details costs about $0.305: $0.005 to start plus 100 x $0.003.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- A daily list of new federal bids in your NAICS codes
- Small business set-aside alerts (small business, 8(a), WOSB, SDVOSB, HUBZone and more)
- Pulling contracting officer contacts and attachment links into a sheet

## Example input

```json
{
  "naicsCodes": ["561720"],
  "setAsides": ["SBA", "8A", "WOSB", "SDVOSBC"],
  "postedWithinDays": 2,
  "responseDeadlineAfterToday": true,
  "maxItems": 100
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `keywords` | Words to search in titles and descriptions, for example `janitorial`. Empty returns everything that matches the other filters |
| `keywordMode` | `ALL` (every word must appear, the default) or `ANY` |
| `noticeTypes` | Notice type codes. Default `["o", "k", "p", "r"]`: solicitation, combined synopsis/solicitation, presolicitation, sources sought |
| `naicsCodes` | Only notices with these NAICS codes, for example `["561720"]` for janitorial services |
| `setAsides` | Only notices with these set-aside codes, for example `SBA`, `8A`, `WOSB`, `SDVOSBC`, `HZC` |
| `placeOfPerformanceStates` | Two-letter state codes where the work happens, for example `["MO", "KS"]` |
| `postedWithinDays` | Only notices posted in the last N days. Default 7, 0 means any date |
| `responseDeadlineAfterToday` | Skip notices whose response deadline has passed. Default false |
| `includeDetails` | Adds NAICS, set-aside, place of performance, contacts and award info. Default true. Turn off for cheaper title-only rows |
| `includeDescription`, `maxDescriptionChars` | Add the notice description as plain text, cut to a length (default 5000) |
| `includeAttachments` | Add the name and download link of each public attachment. Default true |
| `maxItems` | Stop after this many notices. Default 200, up to 10,000 |

## Example output

One row from a run on December 21, 2026. Contact details are masked, both here and in the sample file, and the descriptions are shortened. All three rows are in [`sample-output.json`](sample-output.json).

```json
{
  "noticeId": "4b7bdd86b6cd45d4931d52195a663d2f",
  "url": "https://sam.gov/opp/4b7bdd86b6cd45d4931d52195a663d2f/view",
  "title": "Dayton National Cemetery Janitorial Services",
  "solicitationNumber": "36C78626Q50258",
  "noticeType": "Combined Synopsis/Solicitation",
  "postedDate": "2026-12-21T19:46:41+00:00",
  "responseDeadline": "2027-01-04T16:30:00-05:00",
  "department": "VETERANS AFFAIRS, DEPARTMENT OF",
  "agency": "VETERANS AFFAIRS, DEPARTMENT OF",
  "office": "NATIONAL CEMETERY ADMIN (36C786)",
  "primaryNaics": "561720",
  "pscCode": "S201",
  "setAsideCode": "SDVOSBC",
  "setAside": "Service-Disabled Veteran-Owned Small Business Set-Aside",
  "placeOfPerformanceCity": "Dayton",
  "placeOfPerformanceState": "OH",
  "contacts": [
    { "type": "primary", "name": "[name masked]", "email": "[email masked]", "phone": "[phone masked]" }
  ],
  "attachments": [
    { "name": "Attachment A - Dayton Janitorial SOW.docx", "url": "https://sam.gov/api/prod/opps/v3/opportunities/resources/files/b8de703bd56140c1833e02ffa41a58f9/download", "sizeBytes": 3415211 }
  ]
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `noticeId`, `url`, `title`, `solicitationNumber` | The basics, with a link to the notice on SAM.gov |
| `noticeType`, `noticeTypeCode` | Solicitation, combined synopsis/solicitation, presolicitation, sources sought and so on |
| `postedDate`, `modifiedDate`, `responseDeadline`, `responseTimeZone`, `archiveDate` | Key dates |
| `department`, `agency`, `office`, `officeCity`, `officeState` | Who is buying |
| `naicsCodes`, `primaryNaics`, `pscCode` | Industry and product codes |
| `setAside`, `setAsideCode` | Small business, 8(a), HUBZone, SDVOSB, WOSB and so on. Empty means no set-aside |
| `placeOfPerformanceCity`, `placeOfPerformanceState`, `placeOfPerformanceZip`, `placeOfPerformanceCountry` | Where the work happens |
| `contacts` | Contracting officer and backup, with name, email and phone when listed |
| `description` | Notice text as plain text |
| `attachments` | Name and download link for each public file. Files are not downloaded |
| `awardNumber`, `awardDate`, `awardAmount`, `awardeeName` | Filled in on award notices |

The full field list and filters are on the [Store page](https://apify.com/moneyroom-data/sam-gov-opportunities).

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/sam-gov-opportunities').call({ naicsCodes: ['561720'], setAsides: ['SBA'], postedWithinDays: 2, responseDeadlineAfterToday: true, maxItems: 100 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~sam-gov-opportunities/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"naicsCodes":["561720"],"setAsides":["SBA"],"postedWithinDays":2,"responseDeadlineAfterToday":true,"maxItems":100}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both check SAM.gov once a day, save each notice once, and alert you only about notices you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: new SAM.gov notices by NAICS and set-aside to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same daily check, saving to a Google Sheet and posting only new notices to Slack

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~sam-gov-opportunities/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules.
4. Make a Google Sheet with a tab named `Bids` and this header row: `noticeId, title, noticeType, postedDate, responseDeadline, agency, office, naics, setAside, state, contactName, contactEmail, url`. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change NAICS codes, set-asides, keywords or states.
7. Schedule it once a day.

If a run with details goes over Make's wait limit for your plan, drop `maxItems` to 50.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get SAM.gov notices from Apify" node.
3. Make a Google Sheet with a tab named `Bids` and this header row: `noticeId, title, solicitationNumber, noticeType, postedDate, responseDeadline, agency, office, naics, setAside, state, contactName, contactEmail, url`. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: NAICS codes, set-aside codes, keywords, states, days back, notice limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post notices that weren't in the sheet yet.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Notice with details | $0.003 per notice |
| Notice without details (`includeDetails` off) | $0.001 per notice |

A daily run that saves 30 notices with details costs about $0.095. Apify's Free plan includes $5 of usage each month, which is enough for a daily check.

## Good to know

- SAM.gov search returns at most 10,000 notices per query. Use filters or shorter date ranges for bigger pulls.
- Some notices leave fields blank, most often place of performance and set-aside. The actor returns what SAM.gov has.
- Contact details are the official government points of contact listed on each notice.
- Always confirm the deadline and documents on SAM.gov before you submit a bid.

## Keywords

sam.gov api, sam.gov contract opportunities, federal bids, federal contract opportunities, naics code search, small business set aside, government contracts, rfp, solicitations

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
