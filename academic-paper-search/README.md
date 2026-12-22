# Academic Paper Search API: Citations, DOI, Abstracts

Search scholarly papers by keyword and get clean rows back: title, authors, year, publication date, journal, publisher, DOI, citation count, reference count, abstract and an open access link when there is one. Sort by best match, most cited or newest.

The actor reads Crossref and OpenAlex, two large open research databases. No captcha, and nothing breaks when a page layout changes.

Runs on the Apify platform. Pay per result, no subscription.

**[Open it in Apify Store](https://apify.com/moneyroom-data/academic-paper-search)**

**Try it free.** Apify's free plan comes with $5 of usage each month, and you don't need a credit card. On this actor, a run that saves 100 papers costs about $0.105: $0.005 to start plus 100 x $0.001.

Built by Switchboard Room, published on Apify as Money Room Data.

## What it's good for

- Follow new papers on a topic, for ML and AI engineers, R&D teams and technical newsletters
- Build a literature list for a topic as CSV or JSON
- Find the most cited papers on a subject
- Add DOIs, citation counts and abstracts to a reading list

## Example input

```json
{
  "query": "retrieval augmented generation",
  "source": "crossref",
  "fromYear": 2026,
  "sortBy": "newest",
  "maxItems": 50
}
```

### Inputs

| Input | What it does |
| --- | --- |
| `query` | Required. Words to search for in titles, abstracts and metadata, like `crispr gene editing` |
| `source` | `crossref` (default, no key needed) or `openalex`. OpenAlex adds open access status, institutions and topics, and needs a free OpenAlex key for steady use |
| `fromYear`, `toYear` | Publication year range. 0 means no limit |
| `sortBy` | `relevance` (default), `citations` or `newest` |
| `workType` | `any` (default), `article`, `review`, `preprint`, `book-chapter`, `book`, `conference-paper`, `dissertation` or `dataset` |
| `openAccessOnly` | Only free-to-read papers. Works with OpenAlex. Crossref ignores it |
| `includeAbstract` | Adds the abstract when the database has one. Default true |
| `openAlexApiKey` | Optional free key from openalex.org. Without one, OpenAlex may refuse and the run switches to Crossref |
| `contactEmail` | Optional. Crossref and OpenAlex give steadier service to requests that include a contact email |
| `maxItems` | Stop after this many papers. Default 100, 0 means up to 10,000 |

"Most cited" and "Newest" on Crossref take the best-matching papers first, then sort them, so you don't get highly cited papers that only share one word with your search.

## Example output

One row from a run on December 21, 2026, with the abstract trimmed. All three sample rows are in [`sample-output.json`](sample-output.json).

```json
{
  "title": "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks",
  "authors": ["Anirudh Gannarapu"],
  "firstAuthor": "Anirudh Gannarapu",
  "year": 2026,
  "publicationDate": "2026-12-19",
  "venue": "Mathematics for Applications",
  "publisher": "Global Edge Printers and Publishers",
  "type": "journal-article",
  "doi": "10.66838/ma.276",
  "doiUrl": "https://doi.org/10.66838/ma.276",
  "citationCount": 0,
  "referencesCount": 0,
  "isOpenAccess": null,
  "openAccessUrl": "https://mathsapplication.com/submissions/index.php/ma/article/download/276/154",
  "abstract": "Knowledge-intensive natural language processing (NLP) tasks require systems to answer questions, explain facts, verify claims, summarize specialist material, and generate responses that depend on information beyond the immediate input. Large language models (LLMs) provide fluent ...",
  "subjects": [],
  "issn": ["1805-3629", "1805-3610"],
  "volume": "15",
  "issue": "2s",
  "pages": "540-563",
  "language": null,
  "source": "crossref",
  "url": "https://doi.org/10.66838/ma.276"
}
```

### Output fields

| Field | What it is |
| --- | --- |
| `title` | Paper title. A few Crossref titles arrive with HTML entities like `&lt;p&gt;` |
| `authors`, `firstAuthor` | Author names, and the first one on its own |
| `year`, `publicationDate` | Publication year, and the date as YYYY-MM-DD, YYYY-MM or YYYY. Some papers carry a future issue date |
| `venue`, `publisher` | Journal, conference or repository, and the publisher |
| `type` | For example `journal-article`, `posted-content` (preprint), `proceedings-article`, `book-chapter`, or OpenAlex's `article` and `preprint` |
| `doi`, `doiUrl` | The DOI and its link. Crossref rows always have one. Some OpenAlex rows, often arXiv preprints, have none |
| `citationCount`, `referencesCount` | Times cited, and references listed |
| `isOpenAccess`, `openAccessUrl` | Open access flag (OpenAlex only, null on Crossref) and a free full-text link when known |
| `abstract` | Abstract when the database has one, otherwise empty |
| `subjects` | Crossref subjects, or up to 5 OpenAlex topics |
| `institutions` | OpenAlex only: author institutions |
| `issn`, `volume`, `issue`, `pages`, `language` | Journal details |
| `source` | `crossref` or `openalex` |
| `url` | The DOI link on Crossref rows, or the OpenAlex record link on OpenAlex rows |

## Run it from code

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('moneyroom-data/academic-paper-search').call({ query: 'retrieval augmented generation', source: 'crossref', fromYear: 2026, sortBy: 'newest', maxItems: 50 });
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

Or get the rows back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/moneyroom-data~academic-paper-search/run-sync-get-dataset-items?maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"retrieval augmented generation","source":"crossref","fromYear":2026,"sortBy":"newest","maxItems":50}'
```

`maxTotalChargeUsd` stops the run when it reaches that amount. This actor's minimum for the cap is $0.50. Keep your token in an environment variable, never in shared code.

## Ready-to-import templates

Download either JSON file and import it directly. Both check for new papers on your topic once a day, save each paper once, and alert you only about papers you haven't seen before.

- [`templates/make-blueprint.json`](templates/make-blueprint.json) for Make: research paper alerts to Google Sheets and Slack
- [`templates/n8n-workflow.json`](templates/n8n-workflow.json) for n8n: the same daily check, saving to a Google Sheet and posting only new papers to Slack

The folder lives at [github.com/Switchboardroom/prediction-markets-data/tree/main/academic-paper-search](https://github.com/Switchboardroom/prediction-markets-data/tree/main/academic-paper-search).

Both start with "retrieval augmented generation" on Crossref, from 2026 on, sorted newest first, and a limit of 50 papers per run. Change these to match your topic.

Sheet header row for Make: `firstSeen, publicationDate, title, firstAuthor, authors, year, venue, publisher, type, doi, citationCount, isOpenAccess, openAccessUrl, source, abstract, url`.

Sheet header row for n8n: `firstSeen, paperKey, publicationDate, title, firstAuthor, authors, year, venue, publisher, type, doi, citationCount, isOpenAccess, openAccessUrl, source, abstract, url`.

### Make

1. In Make, create a scenario, open the menu, choose Import Blueprint, and pick `make-blueprint.json`.
2. Connect your Apify account on the "Make an API Call" module. It posts to `/v2/acts/moneyroom-data~academic-paper-search/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`.
3. Create a data structure with one date field called `seenAt`, then a data store that uses it. Pick that data store on the two data store modules. The scenario remembers which papers it has already sent, keyed by the lowercase DOI, or by `url` when a paper has no DOI.
4. Make a Google Sheet with a tab named `Papers` and the Make header row above. Pick the sheet on the Google Sheets module.
5. Connect Slack and choose a channel.
6. Edit the JSON body on the first module to change the topic, database, years, sort order or limit.
7. Schedule it once a day, or once a week.

New papers get a sheet row and a Slack message with the title, first author, venue, type, publication date, citation count and link.

### n8n

1. In n8n, go to Workflows, then Import from file, and pick `n8n-workflow.json`.
2. Add your Apify API token as a Bearer Auth credential and select it on the "Get papers from Apify" node.
3. Make a Google Sheet with a tab named `Papers` and the n8n header row above. Paste the sheet ID into both Google Sheets nodes.
4. Connect Google Sheets and Slack, then pick your channel.
5. Edit the Settings node: topic, database, year range, sort order, type, open access only, paper limit and cost cap.
6. Run it once by hand. The first run fills the sheet and posts the current matches. Later runs only post papers that weren't in the sheet yet.

It runs every morning at 7 by default and saves papers matched on `paperKey` (the lowercase DOI, or the record link when there's no DOI). It also checks saved DOIs, links and titles, so the same paper isn't posted twice. It skips reference entries and datasets, cleans HTML entities out of titles, sorts papers newest first, and posts one Slack message listing up to 15 new papers.

## Pricing

Pay per event:

| Event | Price |
| --- | --- |
| Actor start | $0.005 per run |
| Paper | $0.001 per paper saved |

| Run | Cost per run | Daily for 30 days | Weekly for a month |
| --- | --- | --- | --- |
| 10 papers | $0.015 | $0.45 | about $0.07 |
| 50 papers | $0.055 | $1.65 | about $0.24 |
| 100 papers | $0.105 | $3.15 | about $0.46 |
| 200 papers | $0.205 | $6.15 | about $0.89 |

Apify's free plan includes $5 of usage each month. A daily run that saves 100 papers fits. A daily run of 200 goes over $5, so run larger pulls weekly or set `maxItems` lower. You're charged for every paper a run saves, even papers you already saw, so keep `maxItems` close to how many new papers you expect.

## Good to know

- **Future issue dates.** Some journals date papers ahead. On December 21, 2026, a "newest" OpenAlex search with `fromYear` 2026 returned papers dated into 2027. Set `toYear` to the current year to leave them out, or rely on the templates, which only send papers they haven't saved before.
- **Not papers.** Search results can include reference entries, datasets and book records. The n8n template skips reference entries and datasets.
- **Same paper, two DOIs.** Preprint versions (v1, v2) and duplicate deposits can share a title but have different DOIs. The n8n template collapses matching titles.
- **Abstracts.** Only some publishers share abstracts with Crossref. OpenAlex often has more.
- **Citation counts** come from each database's own citation data and are usually lower than Google Scholar's.
- **Not arXiv directly.** The actor doesn't call the arXiv API. arXiv preprints can still show up through OpenAlex.

## Keywords

academic paper search, crossref api, openalex api, research paper alerts, doi lookup, citation count, literature review data, arxiv preprints

---

Switchboard Room. Questions or a missing filter? Open an issue on the Store page.
