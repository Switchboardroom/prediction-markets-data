# Remote Jobs API: Remote OK, Jobicy, Himalayas

Pull current remote jobs from Remote OK, Jobicy, Himalayas and Arbeitnow into one clean table. Every source gets the same columns, jobs posted on more than one board are listed once, and salary is converted to a yearly number so you can sort and filter it. Filter by keyword, category or tag, region, job type and minimum salary, or turn on alert mode to get only the jobs you haven't seen in earlier runs.

The actor reads each site's own public job API. No login, no proxy and no browser.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/remote-jobs-feed)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 jobs costs about $0.205: $0.005 to start plus 100 x $0.002.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- A daily remote job alert for your own job search, saved to a sheet and posted to Slack
- One remote jobs feed for your own research, dashboard or newsletter, instead of four separate integrations
- Recruiting leads and hiring signals: which companies are hiring for a role right now
- Salary and role research across remote boards, with pay on one yearly scale

## Sources

| Source | What it covers | Salary data |
| --- | --- | --- |
| Remote OK | Remote jobs, mostly tech and marketing | Sometimes (yearly, USD) |
| Jobicy | Remote jobs across many fields, last 7 days | Often, with currency and period |
| Himalayas | Large remote job index with seniority and country limits | Some listings, with currency and period |
| Arbeitnow | Remote jobs in Europe, many in German | Rarely |

## Example input

```json
{
  "sources": ["remoteok", "jobicy", "himalayas", "arbeitnow"],
  "keywords": ["python"],
  "keywordMode": "any",
  "postedWithinDays": 7,
  "maxItems": 50
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `sources` | Any of `remoteok`, `jobicy`, `himalayas`, `arbeitnow`. Default all four |
| `keywords` | Only jobs that mention these words, for example `python`, `react`, `designer`. Empty means all jobs |
| `keywordMode` | `any` (default) or `all` keywords |
| `excludeKeywords` | Skip jobs that mention any of these words |
| `titleOnly` | Look for keywords in the job title only, not the description or tags. Fewer, more relevant rows. Default false |
| `category` | A category or tag passed to the sources that support it, for example `python`, `design`, `marketing`. Helps when you want more than the latest few hundred jobs |
| `worldwideOnly` | Skip jobs limited to certain countries. Default false |
| `locationContains` | For example `USA`, `United States`, `Europe`. Jobs open worldwide also pass |
| `employmentTypes` | For example `full-time`, `contract`, `part-time`. Remote OK doesn't give a type, so its jobs are skipped when this is set |
| `minSalaryUsd` | Only jobs that list pay in USD at or above this yearly amount. Hourly and monthly pay is converted to yearly. Jobs with no salary are skipped. Default 0 |
| `requireSalary` | Skip jobs with no pay information. Default false |
| `postedWithinDays` | Only jobs posted in the last N days. Default 14, 0 means no limit |
| `onlyNewSinceLastRun` | Alert mode. Remembers jobs it has already given you, so a scheduled run returns only new ones. Default false |
| `stateName` | Name of the saved list of seen jobs. Use a different name for each separate alert. Default `remote-jobs-feed-seen` |
| `includeDescription` | Include the job text as plain text. Turn off for smaller rows. Default true |
| `maxItems` | Stop after this many jobs. Default 200, up to 20000. You're charged per job saved, so this is also your budget |

## Example output

One row from a run on December 21, 2026, with the description trimmed. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "source": "Jobicy",
  "jobId": "170303",
  "url": "https://jobicy.com/jobs/170303-data-engineer-9",
  "applyUrl": "https://jobicy.com/jobs/170303-data-engineer-9",
  "title": "Data Engineer",
  "company": "Solace",
  "companyLogo": "https://jobicy.com/data/server-nyc0409/galaxy/mercury/2025/06/4e37a66b-221.png",
  "location": "USA",
  "locationRestrictions": ["USA"],
  "worldwide": false,
  "employmentType": "Full-Time",
  "seniority": [],
  "categories": ["Data Science & Analytics"],
  "tags": [],
  "salaryMin": 145000,
  "salaryMax": 195000,
  "salaryCurrency": "USD",
  "salaryPeriod": "year",
  "salaryAnnualMin": 145000,
  "salaryAnnualMax": 195000,
  "postedAt": "2026-12-21T10:50:21.000Z",
  "expiresAt": "2027-01-20T23:59:59.000Z",
  "description": "About Solace \n\n Healthcare in the U.S. is fundamentally broken. ...",
  "scrapedAt": "2026-12-22T01:03:12.566Z"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `source`, `jobId` | The board the job came from, and its ID on that board |
| `url`, `applyUrl` | The job's page on that board, and the link to apply |
| `title`, `company`, `companyLogo` | Basics |
| `location`, `locationRestrictions`, `worldwide` | The region or countries the job is open to, and whether it's open worldwide |
| `employmentType`, `seniority`, `categories`, `tags` | As each board gives them. Empty when a board doesn't provide them |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | The pay as listed (`year`, `month`, `hour`) |
| `salaryAnnualMin`, `salaryAnnualMax` | The same pay as a yearly figure (monthly x 12, hourly x 2,080) |
| `postedAt`, `expiresAt` | Dates in UTC |
| `description` | Job text as plain text, with HTML removed |
| `scrapedAt` | When the actor saved the row |

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/remote-jobs-feed').call({ keywords: ['python'], postedWithinDays: 7, maxItems: 50 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~remote-jobs-feed/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords":["python"],"postedWithinDays":7,"maxItems":50}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both check for remote jobs once a day, save each job once by its link, and alert you only about jobs you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: daily remote jobs alert to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same daily check, saving to a Google Sheet and posting only new jobs to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/remote-jobs-feed](https://github.com/Switchboardroom/prediction-markets-data/tree/main/remote-jobs-feed).

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~remote-jobs-feed/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which jobs it has already sent, keyed by `url`.
4. Make a Google Sheet with a tab named `Jobs` and this header row: `firstSeen, postedAt, source, title, company, location, worldwide, employmentType, seniority, salaryMin, salaryMax, salaryCurrency, salaryPeriod, salaryAnnualMax, url, applyUrl, jobId`. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change keywords, days back or the job limit.
7. Schedule it once a day.

New jobs get a sheet row and a Slack message with the title, company, source, location, job type, pay, posted date and link.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get remote jobs from Apify" node.
3. Make a Google Sheet with a tab named `Jobs` and this header row: `firstSeen, postedAt, source, title, company, location, worldwide, employmentType, seniority, salaryMin, salaryMax, salaryCurrency, salaryPeriod, salaryAnnualMax, url, applyUrl, jobId`. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: keywords, keyword match, title only, location, minimum yearly salary in USD, days back, job limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post jobs that weren't in the sheet yet.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Job | $0.002 per job saved |

| Run | Cost per run |
| --- | --- |
| 12 jobs | $0.029 |
| 20 jobs | $0.045 |
| 50 jobs | $0.105 |
| 100 jobs | $0.205 |

Apify's Free plan includes $5 of usage each month. A daily run that saves 20 new jobs comes to about $1.35 a month. You're charged for every job a run saves, so a daily run with a long `postedWithinDays` window pays again for jobs it already saved on earlier days. Keep the window short, set `maxItems`, or use alert mode.

## Good to know

- **Credit the sources.** Remote OK, Jobicy, Himalayas and Arbeitnow publish their feeds for use by job sites on the condition that you link back to the original listing and name the source. Every row has `source` and `url` for that. If you republish the jobs, keep the link and the name. Himalayas also asks that its data isn't passed on to other job boards or aggregators.
- **Freshness.** The feeds show recent listings. Jobicy's public API only returns jobs published in the last 7 days.
- **Duplicates.** Jobs posted on more than one board are listed once, matched on company and title.
- **Alert mode.** The list of seen jobs is kept for 45 days under the state name you choose.
- **Currency.** The yearly salary filter only compares jobs that list pay in USD.
- **Arbeitnow** mostly lists jobs in Germany, and many are written in German. Drop it from `sources` if you don't want those.

## Keywords

remote jobs api, remote jobs aggregator, remote ok api, jobicy api, himalayas jobs api, remote job alerts, remote jobs feed, job board feed

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
