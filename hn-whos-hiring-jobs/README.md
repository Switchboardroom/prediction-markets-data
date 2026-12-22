# Hacker News Who Is Hiring Jobs (Ask HN)

Turn the monthly Hacker News "Ask HN: Who is hiring?" thread into clean job rows. Each top-level post becomes one row with the company, roles, locations, remote flag, salary, visa sponsorship, tech stack, links and emails. Filter by keyword, remote, location or minimum salary, and read the current month or go back up to 36 months.

The actor reads the public Hacker News search API run by Algolia. No API key, no login and no proxy.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/hn-whos-hiring-jobs)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 job posts costs about $0.405: $0.005 to start plus 100 x $0.004.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- Job hunting: every remote Rust or Python job from the last few months in one sheet
- Hiring signals: which startups are hiring, for which roles, and with which stack
- Recruiting and dev-tool sales teams that want a monthly list of companies hiring engineers
- Salary, remote and tech stack trends across months

## Example input

```json
{
  "threadType": "hiring",
  "monthsBack": 1,
  "keywords": ["rust", "python"],
  "keywordMode": "any",
  "remoteOnly": true,
  "maxItems": 100
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `threadType` | `hiring` (default, "Who is hiring?"), `seekers` ("Who wants to be hired?") or `freelancer` ("Freelancer? Seeking freelancer?") |
| `monthsBack` | Read the latest N monthly threads. Default 1, the current month. Up to 36 |
| `months` | Exact months as YYYY-MM, for example `["2026-10", "2026-11"]`. Overrides `monthsBack` |
| `threadIds` | HN item IDs or URLs of specific threads. Overrides the month settings |
| `keywords` | Keep posts that mention these words anywhere in the text |
| `keywordMode` | `any` (default) or `all` |
| `remoteOnly` | Keep only posts whose header says REMOTE |
| `locationContains` | Keep only posts whose header contains this text, for example `London` |
| `minSalary` | Keep only posts with a parsed salary whose top end is at least this number. Posts without a salary are left out |
| `includeFullText` | Default true. Turn off for smaller rows without `text` |
| `maxItems` | Stop after this many posts. Default 0, no limit. You're charged per post saved |

## Example output

One row from a run on December 21, 2026, with the post text trimmed. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "id": 50716636,
  "url": "https://news.ycombinator.com/item?id=50716636",
  "threadId": 50716606,
  "threadTitle": "Ask HN: Who is hiring? (December 2026)",
  "threadMonth": "2026-12",
  "postedAt": "2026-12-01T16:02:53.000Z",
  "author": "offscript",
  "company": "We The Flywheel",
  "companyStage": null,
  "companyUrl": null,
  "headline": "We The Flywheel | Agentic QA Engineer | REMOTE (worldwide) | Contract, hourly, 10-20 h/week",
  "roles": ["Agentic QA Engineer"],
  "locations": ["REMOTE (worldwide)"],
  "remote": true,
  "hybrid": false,
  "onsite": false,
  "employmentType": ["contract"],
  "salaryText": null,
  "salaryMin": null,
  "salaryMax": null,
  "salaryCurrency": null,
  "salaryPeriod": null,
  "visaSponsorship": null,
  "technologies": ["AI"],
  "links": ["https://wetheflywheel.com/en/careers/agentic-qa-engineer/?utm_source=hackernews&utm_medium=whoishiring&utm_campaign=hn-2026-12"],
  "emails": [],
  "text": "We The Flywheel | Agentic QA Engineer | REMOTE (worldwide) | Contract, hourly, 10-20 h/week\n\nWe run a portfolio of 500+ sites and products, built and maintained with a team of AI agents. ...",
  "replyCount": 1
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `id` | The HN comment ID of the post. It's unique, and `url` is built from it, so either works as a key |
| `url` | The post on Hacker News, `https://news.ycombinator.com/item?id=<id>` |
| `threadId`, `threadTitle`, `threadMonth` | The monthly thread the post is in. `threadMonth` is YYYY-MM |
| `postedAt`, `author` | When the post went up, and the HN username that posted it |
| `company`, `companyStage`, `companyUrl` | The first part of the header, a stage written like "(Series B)", and a website in the header |
| `headline` | The header of the post, the part usually split by pipes |
| `roles`, `locations` | Role and location parts of the header, as written. Empty when the parser can't tell |
| `remote`, `hybrid`, `onsite` | Read from the header. `remote` is `null` when the header doesn't say |
| `employmentType` | full-time, part-time, contract, internship |
| `salaryText`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | Salary as written, plus parsed numbers. Period is year, month or hour |
| `visaSponsorship` | `true` if offered, `false` if ruled out, `null` if not mentioned |
| `technologies` | Languages, frameworks and tools mentioned in the post |
| `links`, `emails` | Links and plain email addresses in the post |
| `text` | The full post as plain text, with HTML removed and entities decoded |
| `replyCount` | Replies under the post. Replies aren't saved as rows |

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/hn-whos-hiring-jobs').call({ threadType: 'hiring', monthsBack: 1, keywords: ['rust', 'python'], keywordMode: 'any', remoteOnly: true, maxItems: 100 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~hn-whos-hiring-jobs/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"threadType":"hiring","monthsBack":1,"keywords":["rust","python"],"keywordMode":"any","remoteOnly":true,"maxItems":100}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.20. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both read the current month's hiring thread, keep remote posts that mention rust or python, save each post once by its `url`, and alert you only about posts you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: HN job watcher to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same daily check, saving to a Google Sheet and posting only new jobs to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/hn-whos-hiring-jobs](https://github.com/Switchboardroom/prediction-markets-data/tree/main/hn-whos-hiring-jobs).

Both start with the current month, keywords `rust` and `python` (any), remote only, and a limit of 100 posts per run. Change these to match the jobs you care about.

Sheet header row for both: `firstSeen, threadMonth, postedAt, company, roles, locations, remote, employmentType, salaryText, salaryMin, salaryMax, salaryCurrency, salaryPeriod, visaSponsorship, technologies, emails, headline, id, url`.

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~hn-whos-hiring-jobs/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which posts it has already sent, keyed by `url`.
4. Make a Google Sheet with a tab named `Jobs` and the header row above. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change keywords, remote only, location, minimum salary, months or the limit.
7. Schedule it once a day, or once a week.

New posts get a sheet row and a Slack message with the company, roles, locations, remote flag, salary, tech and link.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get HN job posts from Apify" node.
3. Make a Google Sheet with a tab named `Jobs` and the header row above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: keywords, keyword mode, remote only, location text, minimum salary, months back, post limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post jobs that weren't in the sheet yet.

It runs every morning at 7 by default, saves posts matched on `url` so none show up twice, skips posts that say applications are closed and posts from people looking for work, and posts one Slack message listing up to 15 new jobs, newest first.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Job post | $0.004 per post saved |

| Run | Cost per run | Daily for 30 days | Weekly for a month |
| --- | --- | --- | --- |
| 10 posts | $0.045 | $1.35 | about $0.20 |
| 40 posts | $0.165 | $4.95 | about $0.71 |
| 100 posts | $0.405 | $12.15 | about $1.76 |
| A full month, about 230 posts | $0.925 | $27.75 | about $4.01 |

Apify's free plan includes $5 of usage each month. A daily run that saves about 40 posts fits. A daily run of 100 posts goes over $5, so run larger pulls weekly. You're charged for every post a run saves, including posts saved on earlier runs, so keep `maxItems` and the filters in mind.

## Good to know

- **Free text.** Most posts start with `Company | Role | Location | ...`, but some don't use pipes, and some have no paragraph break after the header. A few fields can be empty or rough. In the December 2026 thread, 69 of 228 posts had no parsed role. The full text is always included, so nothing is lost.
- **Keywords match parts of words.** `rust` also matches "trust", and `go` matches "good" and "Google". Filter whole words afterwards if you need to.
- **Not every post is a job.** Some people looking for work post in the hiring thread, and some companies edit their post to say applications are closed. The n8n template skips both.
- **Only top-level posts** are returned. Replies are counted in `replyCount` but not saved.
- **The freelancer thread** was last posted in October 2025, so `threadType: freelancer` returns older threads.
- **Check the post.** Posts are written by the people who posted them. Open the HN link before you apply or reach out.

## Keywords

hacker news who is hiring api, ask hn who is hiring, hn jobs, remote tech jobs, hacker news jobs scraper, hiring thread data

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
