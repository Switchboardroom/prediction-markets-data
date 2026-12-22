# EU Company Registry Search: France, Norway, Finland

Search official company registers in France (Sirene), Norway (Brønnøysund Register Centre, Brreg) and Finland (PRH, business information system YTJ), or list newly registered companies in Norway and Finland. All three come back in the same format, so you can load them into one spreadsheet or CRM. Each row has the registry ID, name, legal form, status, registration date, address and industry code, plus website, email, phone, employees or financials where the register publishes them.

The actor reads the registers' own open APIs: recherche-entreprises.api.gouv.fr (France), data.brreg.no (Norway) and avoindata.prh.fi (Finland). No API key, no login and no proxy. It covers those three registers. It doesn't include the UK Companies House register.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/eu-company-registry-search)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 companies costs about $0.305: $0.005 to start plus 100 x $0.003.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- KYB and compliance teams checking a company by name or registry number (SIREN in France, organisasjonsnummer in Norway, business ID in Finland)
- Vendor onboarding and procurement teams confirming that a supplier is active and reading its address and industry
- B2B sales ops teams building lead lists by industry code, postal code, city or department and legal form
- Watching for newly registered companies in Norway and Finland, for example new limited companies in Oslo
- Enriching a customer list with registry data

## Supported countries and registers

| Code | Country | Register | Source API | Search by name or number | New registrations mode |
| --- | --- | --- | --- | --- | --- |
| `FR` | France | Sirene, through Annuaire des Entreprises | `https://recherche-entreprises.api.gouv.fr/search` | Yes | No. The French API has no registration date filter |
| `NO` | Norway | Enhetsregisteret, Brønnøysund Register Centre | `https://data.brreg.no/enhetsregisteret/api/enheter` | Yes | Yes |
| `FI` | Finland | PRH business information system (YTJ) | `https://avoindata.prh.fi/opendata-ytj-api/v3/companies` | Yes | Yes |

The actor reads one country per run.

What each register provides:

| Field | FR | NO | FI |
| --- | --- | --- | --- |
| Name, registry ID, legal form, status, registration date, address, industry code | Yes | Yes | Yes |
| Industry text | No | Yes | Yes, in English |
| Legal form text | No, `legalForm` is the nature juridique code | Yes | `legalForm` holds the English name, `legalFormCode` the code |
| Map coordinates | Yes | No | No |
| Website | No | When given | When given |
| Email and phone | No | When given | No |
| Employees | Size band (`employeesBand`) and `companySize` | `employees` | No |
| Revenue and net result | Latest year when published | No | No |
| Officer or director names | Not returned | Not returned | Not returned |

Fields that a register doesn't publish are `null` or left out.

## Example input

```json
{
  "country": "NO",
  "mode": "new",
  "daysBack": 8,
  "area": "0301",
  "legalForm": "AS",
  "activeOnly": true,
  "maxItems": 300
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `country` | `NO`, `FI` or `FR`. Default `NO`. One country per run |
| `mode` | `search`, or `new` for companies registered in the last N days (Norway and Finland only). Default `search` |
| `query` | A company name, or a registry number: SIREN (France, 9 digits), organisasjonsnummer (Norway, 9 digits) or business ID (Finland, `1234567-8`, with or without the dash) |
| `industryCode` | Norway næringskode such as `62.100`, Finland TOL such as `62010`, France NAF such as `62.01Z` |
| `postalCode` | Exact postal code |
| `area` | Norway: municipality number such as `0301` (Oslo). Finland: city name such as `Helsinki`. France: department code such as `75` |
| `legalForm` | Norway: `AS`, `ENK`, `ASA`. Finland: `OY`, `KY`. France: nature juridique code such as `5710` (SAS) |
| `daysBack` | In New registrations mode, companies registered in the last N days. Default 7 |
| `registeredFrom`, `registeredTo` | Optional dates, YYYY-MM-DD. `registeredFrom` overrides `daysBack` |
| `activeOnly` | Default on. Skips ceased, bankrupt and winding-up companies |
| `excludeCommercialOptOut` | Default on, France only. Skips businesses that asked not to be used for prospecting |
| `maxItems` | Stop after this many companies. Default 100. You're charged per company saved |

Every search needs at least one filter. Norway and France return at most 10,000 results for one search, so split big lists with filters.

## Example output

One Norway row from a run on December 21, 2026. All three sample rows (Norway, Finland and France) are in [`sample-output.json`](sample-output.json).

```json
{
  "country": "NO",
  "registryId": "939151702",
  "name": "ABE GROUP AS",
  "legalName": "ABE GROUP AS",
  "tradeName": null,
  "legalForm": "AS",
  "legalFormText": "Aksjeselskap",
  "status": "active",
  "registeredAt": "2026-12-21",
  "foundedAt": "2026-10-16",
  "address": {
    "street": "Korshavn 17",
    "postalCode": "4586",
    "city": "KORSHAMN",
    "region": "LYNGDAL",
    "full": "Korshavn 17, 4586 KORSHAMN",
    "latitude": null,
    "longitude": null
  },
  "industryCode": null,
  "industryText": null,
  "employees": null,
  "vatRegistered": false,
  "website": null,
  "email": null,
  "phone": null,
  "purpose": "Investering i og deltakelse i andre selskaper, yte tjenester, samt alt som står i naturlig forbindelse med dette.",
  "lastAnnualAccounts": null,
  "sourceUrl": "https://virksomhet.brreg.no/nb/oppslag/enheter/939151702",
  "source": "data.brreg.no Enhetsregisteret (NLOD 2.0)",
  "scrapedAt": "2026-12-22T02:05:33.315Z"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `country` | `FR`, `NO` or `FI` |
| `registryId` | SIREN, organisasjonsnummer or Finnish business ID. Unique inside one country, so use `country` plus `registryId` as a key |
| `name`, `legalName`, `tradeName` | Company name. `tradeName` is the French nom commercial when there is one |
| `legalForm` | Norway: code such as `AS`. Finland: English name such as "Limited company". France: code such as `5710` |
| `legalFormText` | Norway only |
| `legalFormCode` | Finland only |
| `status` | `active`, `ceased`, `bankrupt`, `winding up` or `ceased or ending` |
| `registeredAt` | Registration date in the register, YYYY-MM-DD. France: creation date |
| `foundedAt` | Norway only, the founding date, which can be weeks before registration |
| `ceasedAt` | France only |
| `address` | Object with `street`, `postalCode`, `city`, `region`, `full`, `latitude`, `longitude`. France: head office address |
| `industryCode`, `industryText` | Industry code, and its text where published |
| `employees`, `vatRegistered`, `purpose`, `lastAnnualAccounts` | Norway only |
| `employeesBand`, `companySize`, `establishments`, `revenue`, `netResult`, `financialsYear`, `commercialOptOut` | France only |
| `euId`, `lastModified`, `businessIdIssuedAt` | Finland only. `businessIdIssuedAt` can be months before `registeredAt` |
| `website`, `email`, `phone` | Contact details where published |
| `sourceUrl` | The register's page for the company |
| `source` | The source and its licence |
| `scrapedAt` | When the row was saved |

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/eu-company-registry-search').call({ country: 'NO', mode: 'new', daysBack: 8, area: '0301', legalForm: 'AS', maxItems: 300 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~eu-company-registry-search/run-sync-get-dataset-items?maxTotalChargeUsd=1.5" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"country":"NO","mode":"new","daysBack":8,"area":"0301","legalForm":"AS","activeOnly":true,"maxItems":300}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both watch new limited companies (AS) registered in Oslo, Norway, over the last 8 days, save each company once by country plus registry ID, and alert you only about companies you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: new company watcher to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same weekly check, saving to a Google Sheet and posting only new companies to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/eu-company-registry-search](https://github.com/Switchboardroom/prediction-markets-data/tree/main/eu-company-registry-search).

Sheet header row for both: `firstSeen, country, registeredAt, name, legalForm, legalFormText, status, street, postalCode, city, region, industryCode, industryText, website, email, phone, registryId, companyKey, sourceUrl`. Here `companyKey` is the country plus the registry ID, for example `NO-939151702`.

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~eu-company-registry-search/run-sync-get-dataset-items` with `maxTotalChargeUsd=1.5`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which companies it has already sent, keyed by country plus registry ID.
4. Make a Google Sheet with a tab named `NewCompanies` and the header row above. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change country, mode, days, area, legal form, industry code or the limit.
7. Schedule it once a week.

Each new company gets its own sheet row and Slack message. Companies already in the data store are skipped.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get companies from Apify" node.
3. Make a Google Sheet with a tab named `NewCompanies` and the header row above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: country, mode, days back, name or number, industry code, postal code, area, legal form, the limit and the cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post companies that weren't in the sheet yet.

It runs every Monday at 7 by default, saves companies matched on `companyKey` so none show up twice, and posts one Slack message listing up to 15 new companies, newest first.

To watch Finland instead, set country `FI`, legal form `OY`, and area to a city such as `Helsinki`. Keep New registrations mode for Norway and Finland only.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Company | $0.003 per company saved |

| Run | Cost per run | Weekly for a month (x4.33) |
| --- | --- | --- |
| 100 companies | $0.305 | $1.32 |
| 250 companies | $0.755 | $3.27 |
| New AS companies in Oslo, 8 days (177 rows on Dec 21, 2026) | $0.536 | $2.32 |
| New OY companies in Finland, Dec 14 to 20 (488) | $1.469 | $6.36 |
| New AS companies in all of Norway, Dec 14 to 20 (842 rows) | $2.531 | $10.96 |

Apify's free plan includes $5 of usage each month. A weekly run of about 380 companies fits. All of Norway or all of Finland goes over that, so filter by municipality, city, legal form or industry, and use a weekly schedule. You're charged for every company a run saves, including companies saved on earlier runs, so use an overlapping window of several days and let the templates skip repeats.

## Good to know

- **Norway paging in New registrations mode.** In this mode the actor asks Norway to sort by registration date. Many companies share one date, and with that sort, pages of 100 can repeat some companies and skip others. In our checks on December 21, 2026, the Oslo AS default saved 177 rows for 167 companies, and all Norwegian AS companies registered December 14 to 20 came back as 842 rows for 810 to 862 distinct companies depending on the run. The templates drop repeats, but a skipped company can be missed. Search mode doesn't add that sort. In our checks, Norway's default order and sorting by organisation number returned every row once, so for Norway you can use Search mode with `registeredFrom` instead.
- **Norway industry codes.** Norway now uses codes such as `62.100` for programming. The older `62.010` returned no companies. Many new companies have no industry code yet, or `00.000` (not stated).
- **Norway legal forms.** New registrations include sole proprietorships (`ENK`), bankruptcy estates (`KBO`), foreign entities (`UTLA`) and associations. Filter by `legalForm` if you only want companies.
- **Finland dates.** `registeredAt` is the trade register date. The business ID can be issued months earlier.
- **Finland legal form codes.** `OY` and `KY` work. `TMI` is ignored by the Finnish API, so the actor returns all forms.
- **Finland publishing lag.** On the evening of December 21, 2026, the newest Finnish registration date was December 18. Use a window of several days.
- **France place filters.** The department and postal code filters match any establishment, while the row shows the head office address. Of the first 100 France rows for software companies in department 75, 41 had their head office in Paris.
- **France and marketing.** Some French businesses, mostly sole traders, asked not to be used for prospecting. The actor skips them by default.
- **Licences.** Norway publishes under NLOD 2.0, Finland under CC BY 4.0 and France under the Licence Ouverte 2.0. Keep the `source` field for attribution.
- **Outreach rules.** If you use this for marketing, follow the rules that apply to you, such as GDPR and local e-marketing rules.

## Keywords

eu company registry api, sirene api, brreg api, prh ytj api, company registry search, norway company search, france company search, finland company search, kyb company lookup

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
