# Bulk WHOIS Lookup: Domain Age, Expiry and Registrar

Paste a list of domains and get the WHOIS basics for each one: registrar, creation date, expiration date, domain age, days until it expires, status codes, nameservers and DNSSEC. Domains that aren't registered are marked as likely available. Full URLs are fine, and `www.` and paths are stripped for you.

It uses RDAP, the official replacement for old-style WHOIS, straight from each registry's server. That means structured data, no WHOIS text parsing and no third-party WHOIS API key.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/domain-whois-rdap-lookup)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 domains costs about $0.155: $0.005 to start plus 100 x $0.0015.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- A weekly domain expiry watcher for your own domains or the client domains an agency looks after
- Bulk WHOIS lookups with domain age and expiry date for SEO and domain buyers
- Flagging newly registered domains by age for security and fraud checks
- Spotting registrar, nameserver, status or DNSSEC changes on domains you care about
- Checking which domains on a list aren't registered

## Example input

```json
{
  "domains": ["example.com", "iana.org", "github.com", "https://www.python.org/downloads/", "bbc.co.uk"],
  "checkRegistrar": true,
  "concurrency": 4,
  "maxItems": 1000
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `domains` | Domain names or full URLs, one per line. `https://`, `www.` and paths are stripped, and duplicates are removed. Required |
| `checkRegistrar` | Also asks the registrar's RDAP server when the registry links to one, which can add the registrant organization and country when they're public. Default true. Turn it off for speed |
| `concurrency` | How many domains to look up at once, 1 to 10. Default 4 |
| `maxItems` | Stop after this many domains. Default 1000, 0 means no limit |

## Example output

One row from a run on December 21, 2026. Registrar abuse contact details are masked here and in the sample file. All three rows are in [`sample-output.json`](sample-output.json).

```json
{
  "domain": "iana.org",
  "tld": "org",
  "registered": true,
  "likelyAvailable": false,
  "registrar": "CSC Corporate Domains, Inc.",
  "registrarIanaId": "299",
  "createdDate": "1995-06-05T04:00:00.772Z",
  "updatedDate": "2026-12-12T16:00:59.645Z",
  "expiresDate": "2027-12-08T17:00:53Z",
  "ageDays": 11522,
  "ageYears": 31.5,
  "daysUntilExpiry": 351,
  "statuses": [
    "server delete prohibited",
    "server transfer prohibited",
    "server update prohibited"
  ],
  "nameservers": [
    "ns.icann.org",
    "a.iana-servers.net",
    "b.iana-servers.net",
    "c.iana-servers.net"
  ],
  "dnssec": true,
  "registrantOrganization": "IETF IPMC",
  "registrantCountry": "US",
  "abuseEmail": "[email masked]",
  "abusePhone": "[phone masked]",
  "rdapServer": "https://rdap.publicinterestregistry.org/rdap/",
  "registrarRdapUrl": "https://rdap.cscglobal.com/dbs/rdap-api/v1/domain/iana.org"
}
```

A domain that isn't registered comes back short: `{"domain": "example-not-registered-domain-2026.com", "tld": "com", "registered": false, "likelyAvailable": true, "rdapServer": "https://rdap.verisign.com/com/v1/"}`.

A domain whose ending has no RDAP server comes back with a note instead of failing the run: `{"domain": "nic.io", "tld": "io", "registered": null, "likelyAvailable": null, "error": "This TLD has no public RDAP server yet, so it cannot be looked up here."}`.

### Output fields

| Field | What it is |
| --- | --- |
| `domain`, `tld` | The cleaned domain, and its ending (for example `co.uk`) |
| `registered` | `true` if the registry has a record, `false` if it doesn't, `null` if the lookup couldn't be done |
| `likelyAvailable` | `true` when the registry has no record. Not a guarantee: premium or reserved names can still be unavailable |
| `registrar`, `registrarIanaId` | The registrar's name, and its IANA ID when the registry lists one |
| `createdDate`, `updatedDate`, `expiresDate` | Registration, last changed and expiration dates, as the registry reports them |
| `ageDays`, `ageYears` | Domain age, counted from `createdDate` |
| `daysUntilExpiry` | Days left until `expiresDate`. Negative if the date has passed |
| `statuses` | Registry status codes, such as `client hold` or `client transfer prohibited` |
| `nameservers` | The domain's nameservers |
| `dnssec` | `true` if the domain is signed with DNSSEC |
| `registrantOrganization`, `registrantCountry` | Filled in only when public. Most registrars hide registrant details for privacy |
| `abuseEmail`, `abusePhone` | The registrar's abuse contact, when listed |
| `rdapServer`, `registrarRdapUrl` | The registry RDAP server used, and the registrar RDAP link if it was followed |
| `error` | A short note when the lookup couldn't be done, for example for an ending without RDAP |

The full field list is on the [Store page](https://apify.com/moneyroom-data/domain-whois-rdap-lookup).

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/domain-whois-rdap-lookup').call({ domains: ['example.com', 'iana.org', 'github.com'], checkRegistrar: true });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~domain-whois-rdap-lookup/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains":["example.com","iana.org","github.com"],"checkRegistrar":true}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both are a weekly domain expiry watcher: they look up your domains, log the results to Google Sheets, and alert Slack when a domain expires within 30 days, when its status codes change, or when it's no longer registered.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/domain-whois-rdap-lookup](https://github.com/Switchboardroom/prediction-markets-data/tree/main/domain-whois-rdap-lookup).

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~domain-whois-rdap-lookup/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Replace the starter domains in the JSON body on that first module with your own list.
4. Create a data structure with text fields `statuses`, `expiresDate` and `error`, boolean `registered`, and date `checkedAt`. Then create a data store that uses it, and pick that data store on the four data store modules. The scenario remembers each domain's last status there, keyed by `domain`.
5. Make a Google Sheet with a tab named `Domains` and this header row: `checkedAt, domain, registered, registrar, expiresDate, daysUntilExpiry, ageYears, statuses, nameservers, dnssec, registrantCountry, error`. Pick the sheet on the Google Sheets module. Every check adds a row, so the tab becomes a history.
6. Connect Slack and choose a channel.
7. To change the warning window, edit the `30` in the two Slack filters.
8. Schedule it once a week.

Each domain that needs attention gets its own Slack message. A domain inside the 30-day window is mentioned every week until it's renewed, which works as a reminder.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Look up domains on Apify" node.
3. Make a Google Sheet with a tab named `Watchlist` and one header, `domain`. Put one domain per row. If the tab is empty, the workflow uses the starter list in the Settings node.
4. Add a tab named `Checks` with this header row: `domain, registered, registrar, createdDate, expiresDate, daysUntilExpiry, ageYears, statuses, nameservers, dnssec, registrantCountry, error, checkedAt`. Paste the sheet ID into the three Google Sheets nodes.
5. Connect Google Sheets and Slack, then pick your channel.
6. Edit the Settings node: the warning window in days (30 by default), the starter domain list, whether to ask the registrar too, and the domain limit.
7. Run it once by hand. The first run fills the Checks tab. Later runs also alert when a status changes.

The workflow runs every Monday at 8 by default. It saves each domain with append or update, matched on `domain`, so the Checks tab always shows the latest result for each domain, and Slack gets one summary message.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Domain | $0.0015 per domain saved |

| Run | Cost per run |
| --- | --- |
| 10 domains | $0.02 |
| 100 domains | $0.155 |
| 500 domains | $0.755 |
| 1,000 domains | $1.505 |

Apify's Free plan includes $5 of usage each month. A weekly check of 100 domains comes to about $0.67 a month. Every domain a run saves is charged, including domains that aren't registered and rows with an `error` note.

## Good to know

- ICANN made RDAP the definitive source for generic domain registration data on January 28, 2025, in place of the sunsetted WHOIS service. Some country-code registries don't run RDAP yet, for example .io, .de, .us, .co and .me (checked against IANA's list on December 21, 2026). Those rows come back with a note in `error`.
- Look up the registered domain itself, not a subdomain. `docs.github.com` comes back as not registered, because the registry only knows `github.com`.
- Most registrars hide registrant details for privacy, so `registrantOrganization` is often empty. The actor only fills it in when it's public and skips privacy placeholders.
- "Likely available" means the registry has no record of the domain. Check at a registrar before you count on it.
- For some country codes, the `registrar` field can hold the name of the organization that registered the domain, depending on what that registry publishes.

## Keywords

bulk whois lookup, domain expiry checker, domain expiration alert, rdap lookup, whois api, domain age checker, domain registrar lookup, domain availability

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
