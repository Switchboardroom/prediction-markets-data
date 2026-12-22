# UK Visa Sponsor List: Licensed Sponsors Register

Get the UK Home Office register of licensed visa sponsors as clean data. Find companies that can sponsor a Skilled Worker visa by name, town, county, visa route or rating, and see which sponsors were added or removed since your last run. Each row is one organisation in one town, with all its routes and licence types together.

The actor always reads the newest "Register of licensed sponsors: workers" CSV on GOV.UK, published by the Home Office under the Open Government Licence. It finds the current file through the GOV.UK Content API, so you don't have to chase the dated file name. No API key, no login and no proxy.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/uk-visa-sponsor-register)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 sponsors costs about $0.105: $0.005 to start plus 100 x $0.001.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- International job seekers and career coaches looking for employers in a town that can sponsor a Skilled Worker visa
- Recruiters and immigration advisers checking whether a company holds a licence, and spotting new sponsors
- HR and global mobility teams keeping an eye on sponsor licences and ratings
- Job boards that tag listings as visa sponsorship friendly
- Researchers tracking how sponsorship changes by region and route

## The register, briefly

The December 21, 2026 edition had 142,482 rows covering 127,234 sponsors (one per organisation and town). 121,942 of those sponsors are licensed for the Skilled Worker route. The register lists a company once per route, so the same company often appears on several rows. The actor merges those rows.

The Home Office updated the register on 61 days in the 90 days before December 21, 2026, always on a weekday, usually between 8 and 11 AM UK time.

## Example input

```json
{
  "towns": ["London"],
  "routes": ["Skilled Worker"],
  "nameContains": ["software", "technology", "digital"],
  "mode": "all",
  "maxItems": 1000
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `nameContains` | Keep sponsors whose name contains any of these words, like `software` or `care`. Not case sensitive |
| `towns` | Exact town or city names, like `London` or `Manchester`. Not case sensitive, but the spelling must match, so `London,` and `Greater Manchester` are different towns |
| `counties` | Exact county names as written in the register. Most rows have no county |
| `routes` | Keep sponsors licensed for any of these routes. Partial names work, like `Skilled Worker`, `Global Business Mobility`, `Scale-up` or `Creative Worker` |
| `ratings` | Keep sponsors with these licence ratings, like `A rating`, `B rating` or `Provisional` |
| `mode` | `all` gives every matching sponsor. `changes` compares with your previous run and gives only sponsors added or removed since then. Default `all` |
| `stateKey` | Watch list name for Changes mode, so different filters keep separate snapshots. Letters, numbers and dashes, up to 40. Default `default` |
| `maxItems` | Stop after this many sponsors. Default 1000, 0 means no limit. You're charged per sponsor saved |

## Example output

One row from a run on December 21, 2026. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "organisationName": "Acuvate Software Limited",
  "townCity": "London",
  "county": null,
  "routes": [
    "Global Business Mobility: Senior or Specialist Worker",
    "Skilled Worker"
  ],
  "licenceTypes": [
    "Worker (A rating)"
  ],
  "skilledWorker": true,
  "rating": "A",
  "registerEdition": "2026-12-21"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `organisationName` | Organisation name as written in the register, with extra spaces removed |
| `townCity` | Town or city as written in the register, so `London` and `LONDON` both appear |
| `county` | County, or `null` when the register leaves it blank (about two thirds of sponsors) |
| `routes` | All visa routes the sponsor is licensed for, in the order they appear in the register |
| `licenceTypes` | Type and rating values, like `Worker (A rating)` or `Temporary Worker (A rating)` |
| `skilledWorker` | `true` if one of the routes is Skilled Worker |
| `rating` | `A`, `B` or `Provisional`. If a sponsor has both A and B, the value is `B` |
| `registerEdition` | Date of the register edition, from the file name, YYYY-MM-DD |
| `change` | Changes mode only: `added` or `removed` |
| `previousEdition` | Changes mode only: the edition date of the snapshot it compared with |

## Changes mode

The first Changes run for a watch list saves a snapshot and returns nothing, so it costs only the run fee. Later runs return only the sponsors added or removed since the previous run, and each of those rows is charged. Use a different `stateKey` for each set of filters you track. If a run stops early because it hit `maxItems` or your cost cap, the snapshot isn't updated, and the next run compares with the older snapshot again.

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/uk-visa-sponsor-register').call({ towns: ['London'], routes: ['Skilled Worker'], nameContains: ['software', 'technology', 'digital'], maxItems: 1000 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~uk-visa-sponsor-register/run-sync-get-dataset-items?maxTotalChargeUsd=1.5" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"towns":["London"],"routes":["Skilled Worker"],"nameContains":["software","technology","digital"],"mode":"all","maxItems":1000}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both check London Skilled Worker sponsors whose name contains software, technology or digital once a week, save each sponsor once, and alert you only about sponsors you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: weekly sponsor watcher to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same weekly check, saving to a Google Sheet and posting only new sponsors to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/uk-visa-sponsor-register](https://github.com/Switchboardroom/prediction-markets-data/tree/main/uk-visa-sponsor-register).

The register has no ID, so both templates build a `sponsorKey` from the organisation, town and routes, in lowercase, for example `acuvate software limited|london|global business mobility: senior or specialist worker+skilled worker`.

Sheet header row for both: `firstSeen, organisationName, townCity, county, routes, licenceTypes, rating, skilledWorker, registerEdition, sponsorKey`.

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~uk-visa-sponsor-register/run-sync-get-dataset-items` with `maxTotalChargeUsd=1.5`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which sponsors it has already sent.
4. Make a Google Sheet with a tab named `Sponsors` and the header row above. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change towns, routes, name words, counties, ratings or the limit. Keep `"mode":"all"`.
7. Schedule it once a week.

Each new sponsor gets its own sheet row and Slack message. Sponsors already in the data store are skipped. The Make key keeps the routes in the order the register lists them. If that order ever changed between editions, a sponsor with several routes could show up again as new.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get licensed sponsors from Apify" node.
3. Make a Google Sheet with a tab named `Sponsors` and the header row above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: towns, routes, name words, counties, ratings, the limit and the cost cap. Separate list items with semicolons.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post sponsors that weren't in the sheet yet.

It runs every Monday at 7 by default, saves sponsors matched on `sponsorKey` so none show up twice, sorts the routes inside the key, and posts one Slack message listing up to 15 new sponsors, A to Z.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Sponsor | $0.001 per sponsor saved |

| Run | Cost per run | Weekly for a month (x4.33) |
| --- | --- | --- |
| 100 sponsors | $0.105 | $0.45 |
| Manchester tech, Skilled Worker (30) | $0.035 | $0.15 |
| London tech, Skilled Worker (597) | $0.602 | $2.61 |
| All London Skilled Worker sponsors (35,202) | $35.21 | $152.45 |
| Full register (127,234) | $127.24 | $551.00 |

The counts are from the December 21, 2026 edition. Apify's free plan includes $5 of usage each month, so the London tech default fits on a weekly schedule. Pulling a whole town or the full register every week doesn't. You're charged for every sponsor a run saves, including sponsors saved on earlier runs, so for a watcher either use Changes mode or let the templates skip repeats.

## Good to know

- **A licence isn't a job.** It means the company is allowed to sponsor workers. It doesn't mean it has an open role or will sponsor a particular job.
- **Same company, several rows.** The register lists a company once per route. The December 21 edition had 142,482 rows and 127,234 sponsors after merging. 12,914 sponsors hold more than one route.
- **Same company, several towns.** 334 names are listed in more than one town. Each town is its own row.
- **Town spellings vary.** London appears as `London`, `LONDON`, `london` and a few typos like `London,`. The town filter ignores case but needs the exact spelling.
- **Ratings.** A rating means the sponsor is in good standing. B rating means the Home Office asked the sponsor to fix something. Provisional is used for some UK Expansion Worker licences.
- **Some names are people.** Sole traders and small shops are sometimes listed under the owner's name, often with "T/A" and a trading name.
- **Students.** The separate student sponsor register isn't included.
- **Not affiliated.** This reads the public register and isn't endorsed by the UK government.

## Keywords

uk visa sponsor list, sponsor licence register, skilled worker visa sponsors, companies that sponsor visas uk, home office sponsor register, uk visa sponsorship list

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
