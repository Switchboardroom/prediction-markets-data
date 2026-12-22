# NPI Registry Search: Doctors and Providers by Specialty

Search the official NPPES NPI Registry for US healthcare providers by specialty, state, city or ZIP code. Get each provider's NPI number, name, credential, specialty, practice address, phone, fax and license in one clean row.

The registry's own API stops at 1,200 results per search. This actor gets past that by splitting big searches by ZIP code on its own, so you can pull every dentist in a state in one run.

No login and no API key.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/npi-registry-search)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 providers costs about $0.155: $0.005 to start plus 100 x $0.0015.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- A weekly list of providers or clinics by specialty and state, saved to a sheet, with a Slack message for each NPI you haven't seen before
- NPI lookup by specialty, state, city or ZIP
- Provider lists for healthcare sales, billing, credentialing and staffing
- Checking NPI numbers and specialties in bulk
- Health tech teams that need provider records as a flat dataset instead of nested registry JSON

## Example input

```json
{
  "specialties": ["Chiropractor"],
  "states": ["MO"],
  "providerType": "organization",
  "maxItems": 200
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `specialties` | Taxonomy names, like Dentist, Chiropractor, Physical Therapist, Family Medicine or Nurse Practitioner. Partial names work, and matching isn't case sensitive. Default `["Dentist"]` |
| `states` | Two-letter US state codes, like MO or TX. Default `["MO"]`. The registry refuses a search with only a state, so add a specialty, name, city or ZIP |
| `cities` | Only providers in these cities |
| `postalCodes` | 5-digit ZIP codes, or a prefix with a star like `658*` for a whole area |
| `providerType` | `individual` (NPI-1), `organization` (NPI-2, like clinics, practices and hospitals) or `any`. Default `any` |
| `firstName`, `lastName` | Individual provider name |
| `organizationName` | Practice, clinic or hospital name. Add a star for partial names, like `Mercy*`, because the registry matches the whole name otherwise |
| `npiNumbers` | Look up these exact 10-digit NPI numbers. Other filters are ignored when this is set |
| `onlyPrimarySpecialty` | Keep only providers whose main specialty matches, not just a secondary one. Default false |
| `maxItems` | Stop after this many providers. Default 500. 0 means no limit. You're charged per provider saved, so this is also your budget |

## Example output

One row from a run on December 21, 2026, for chiropractic organizations in Springfield, Missouri. Street address, phone, fax, mailing address and the authorized official's name and phone are shown as `[masked]` here. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "npi": "1952467797",
  "providerType": "Organization",
  "name": "180 HEALTH LIFESTYLE WELLNESS CENTERS",
  "credential": null,
  "firstName": null,
  "lastName": null,
  "organizationName": "180 HEALTH LIFESTYLE WELLNESS CENTERS",
  "gender": null,
  "soleProprietor": null,
  "primarySpecialty": "Chiropractor",
  "primaryTaxonomyCode": "111N00000X",
  "licenseNumber": null,
  "licenseState": null,
  "allSpecialties": ["Chiropractor"],
  "address": "[masked]",
  "city": "SPRINGFIELD",
  "state": "MO",
  "postalCode": "65804-2305",
  "phone": "[masked]",
  "fax": "[masked]",
  "mailingAddress": "[masked]",
  "authorizedOfficial": "[masked]",
  "authorizedOfficialTitle": "Owner",
  "authorizedOfficialPhone": "[masked]",
  "status": "Active",
  "enumerationDate": "2006-12-28",
  "lastUpdated": "2023-10-10",
  "registryUrl": "https://npiregistry.cms.hhs.gov/provider-view/1952467797"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `npi` | The 10-digit NPI number. Unique, so it's a good key for removing duplicates |
| `providerType` | `Individual` (NPI-1) or `Organization` (NPI-2) |
| `name` | The person's full name, or the organization's name |
| `credential`, `firstName`, `lastName`, `gender`, `soleProprietor` | Individuals only, like `PT, DPT`. Null for organizations |
| `organizationName` | Organizations only. Null for individuals |
| `primarySpecialty`, `primaryTaxonomyCode` | The specialty marked primary in the registry, and its taxonomy code. If no specialty is marked primary, the first one listed |
| `licenseNumber`, `licenseState` | License on the primary specialty, when the registry has one |
| `allSpecialties` | Every specialty listed, primary or not |
| `address`, `city`, `state`, `postalCode`, `phone`, `fax` | The practice location address (`LOCATION` in the registry) |
| `mailingAddress` | The mailing address as one line, when the registry has one |
| `authorizedOfficial`, `authorizedOfficialTitle`, `authorizedOfficialPhone` | Organizations only: the person the organization named as its contact |
| `status` | `Active` for active NPIs |
| `enumerationDate`, `lastUpdated` | When the NPI was issued, and when the record last changed |
| `registryUrl` | The provider's page on the NPI Registry |

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/npi-registry-search').call({ specialties: ['Chiropractor'], states: ['MO'], providerType: 'organization', maxItems: 200 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~npi-registry-search/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"specialties":["Chiropractor"],"states":["MO"],"providerType":"organization","maxItems":200}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both look up providers by specialty and state on a schedule, save each provider once by its NPI number, and alert you only about NPIs you haven't seen before. They start with chiropractic organizations in Missouri, up to 200 per run.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: scheduled NPI lookup to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same weekly check, saving to a Google Sheet and posting only new providers to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/npi-registry-search](https://github.com/Switchboardroom/prediction-markets-data/tree/main/npi-registry-search).

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~npi-registry-search/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which providers it has already sent, keyed by `npi`.
4. Make a Google Sheet with a tab named `Providers` and this header row: `firstSeen, npi, providerType, name, credential, primarySpecialty, primaryTaxonomyCode, allSpecialties, address, city, state, postalCode, phone, enumerationDate, lastUpdated, status, registryUrl`. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change the specialties, states, cities, ZIP codes, provider type or provider limit.
7. Schedule it, for example once a week.

New providers get a sheet row and a Slack message with the name, credential, type, specialty, city, state, NPI, enumeration date and link.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get providers from Apify" node.
3. Make a Google Sheet with a tab named `Providers` and the same header row as above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: specialties, states, cities, ZIP codes, provider type, provider limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post providers that weren't in the sheet yet.

It runs every Monday at 7 by default.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Provider | $0.0015 per provider saved |

| Run | Cost per run | Weekly for a month (about 4.3 runs) | Daily for 30 days |
| --- | --- | --- | --- |
| 50 providers | $0.080 | $0.35 | $2.40 |
| 100 providers | $0.155 | $0.67 | $4.65 |
| 200 providers | $0.305 | $1.32 | $9.15 |
| 500 providers | $0.755 | $3.27 | $22.65 |

Apify's Free plan includes $5 of usage each month. A weekly run that saves 200 providers comes to about $1.32 a month. You're charged for every provider a run saves, including providers it already saved on earlier runs, so set `maxItems` to cover your search without going far past it, and prefer weekly over daily.

## Good to know

- **Address filters match any address.** The registry matches state, city and ZIP against the practice location, the mailing address and other practice locations. In a search for chiropractic organizations in Springfield, Missouri, 4 of 59 rows had their practice location in another town. Filter on `city` and `state` in your own code or sheet if you need an exact match.
- **Specialty names are loose.** `Dentist` also matches `Dentist, General Practice` and other dental specialties. Turn on `onlyPrimarySpecialty` to keep providers whose main specialty matches.
- **Organization names** match the whole name unless you add a star, like `Mercy*`. They also match other names, such as a doing-business-as name.
- **maxItems covers the whole run.** With several specialties and states, the run stops as soon as it reaches `maxItems`, even if later combinations haven't been searched yet.
- **Duplicates.** The actor saves each NPI once per run, even when it matches more than one specialty or state.
- **Public data.** It reads public CMS NPPES data and isn't endorsed by CMS.

## Keywords

npi registry search, npi lookup, nppes, npi registry api, doctors list by specialty, dentist list, healthcare provider data, npi number lookup

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
