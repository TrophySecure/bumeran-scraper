[Bumeran Scraper](https://apify.com/blackfalcondata/bumeran-scraper?fpr=data)

## What does Bumeran Scraper do?

Bumeran Scraper extracts structured job data from [bumeran.com](https://bumeran.com) — including salary data, company metadata, and full descriptions. It supports keyword search, location filters, and controllable result limits, so you can run the same query consistently over time. The actor also offers detail enrichment (full descriptions and company metadata) where the source provides them.

**New to Apify?** [Sign up free](https://console.apify.com/sign-up?fpr=1h3gvi) and use the included $5 monthly platform credit to test this actor.

## Key features

- **Incremental mode** — recurring runs emit and charge only for listings that are new or whose tracked content changed. First run builds the baseline state; subsequent runs emit only new or changed records.
- **Detail enrichment** — full descriptions and company metadata where the source provides them.
- **Compact mode** — AI-agent and MCP-friendly payloads with core fields only.
- **Notifications** — push results to Telegram, Discord, or Slack after each run. Pair with incremental mode and `notifyOnlyChanges` to alert only on new or updated items.

## What data can you extract from bumeran.com?

Each result includes Core listing fields (`jobId`, `jobKey`, `canonicalUrl`, `portalUrl`, `title`, `location`, `salaryText`, and `employmentType`, and more), detail fields when enrichment is enabled (`description`, `descriptionLength`, and `detailFetched`), and company metadata (`company`, `companyId`, `companyLogo`, and `companyIndustry`). In standard mode, all fields are always present — unavailable data points are returned as `null`, never omitted. In compact mode, only core fields are returned.

Enable detail enrichment in the input to get richer fields such as full descriptions and company metadata where the source provides them.

## Input

The main inputs are a search keyword, an optional location filter, and a result limit. Additional filters and options are available in the input schema.

Key parameters:

- **`query`** — Job search keywords (e.g. "developer", "analista"). Use JSON array for multiple queries.
- **`country`** — Which LATAM market to search. Each country uses the local brand. (default: `"AR"`)
- **`location`** — City or province filter (e.g. "Buenos Aires", "Lima"). Use JSON array for multiple.
- **`sort`** — Sort results by relevance or date. (default: `"RELEVANTES"`)
- **`maxResults`** — Maximum total job listings to return (0 = unlimited). (default: `50`)
- **`includeDetails`** — Include full job description text (returned inline at no extra cost). (default: `true`)
- **`descriptionMaxLength`** — Truncate description to this many characters. 0 = no truncation. (default: `0`)
- **`compact`** — Output only core fields (for AI-agent/MCP workflows). (default: `false`)
- **`incrementalMode`** — Compare against previous run state. Requires stateKey. (default: `false`)
- **`stateKey`** — Stable identifier for the tracked search universe (e.g. "ar-developer").
- **`emitUnchanged`** — When incremental, also emit records that haven't changed. (default: `false`)
- **`emitExpired`** — When incremental, also emit records no longer found. (default: `false`)
- ...and 12 more parameters

## Input examples

**Basic search** — Keyword-driven search with a result cap.

→ Full payload per result — all standard fields populated where the source provides them.

```
{
  "query": "developer",
  "maxResults": 50
}
```

**Incremental tracking** — Only emit jobs that changed since the previous run with this `stateKey`.

→ First run builds the baseline state. Subsequent runs emit only records that are new or whose tracked content changed. Set `emitUnchanged: true` to include unchanged records as well.

```
{
  "query": "developer",
  "maxResults": 200,
  "incrementalMode": true,
  "stateKey": "developer-tracker"
}
```

**Compact output for AI agents** — Return only core fields for AI-agent and MCP workflows.

→ Small payload with the most important fields — ideal for piping into LLMs without token overhead.

```
{
  "query": "developer",
  "maxResults": 50,
  "compact": true
}
```

## Output

Each run produces a dataset of structured job records. Results can be downloaded as JSON, CSV, or Excel from the Dataset tab in Apify Console.

## Example job record

```
{
  "jobId": "fbe241ae3480b433450b0aa208cba8bbc8bf12987b944eec9e13822ccc944dc3",
  "jobKey": "1118203859",
  "canonicalUrl": "https://www.bumeran.com.ar/empleos/analista-de-packaging-management-select-hr-s.r.l.-1118203859.html",
  "portalUrl": "https://www.bumeran.com.ar/empleos/analista-de-packaging-management-select-hr-s.r.l.-1118203859.html",
  "title": "Analista de Packaging",
  "company": "MANAGEMENT-SELECT HR S.R.L.",
  "companyId": "10153879",
  "companyLogo": "https://imgbum.jobscdn.com/portal/img/empresas/1/static/logoMainPic_10153879_bum_vae59f908.jpg",
  "location": "Capital Federal, Buenos Aires",
  "description": "<p>Para importante compañía estamos en la búsqueda de un <strong>Analista en Packaging.</strong></p><p><strong>Misión del puesto:</strong></p><p>Diseñar, validar e implementar el embalaje primario y s...",
  "descriptionLength": 2912,
  "salaryText": null,
  "employmentType": "Full-time",
  "contractType": "Indeterminado",
  "workModality": "Híbrido",
  "seniorityLevel": "Senior",
  "jobArea": "Diseño",
  "jobSubArea": "Diseño Gráfico",
  "vacancies": 1,
  "isDisabilityFriendly": false,
  "companyIndustry": "Consultoría",
  "companySize": "Entre 11 y 50",
  "companyDescription": "Es una empresa dedicada al servicio personalizado de selección y búsqueda directa a nivel nacional e Internacional, para identificar, captar y retener los profesionales requeridos para los puestos cla...",
  "postedDate": "2026-04-04T21:58:49",
  "expiresDate": "2026-06-03"
}
```

## Incremental fields

When `incremental: true`, each record also carries:

- `changeType` — one of `NEW`, `UPDATED`, `UNCHANGED`, `REAPPEARED`, `EXPIRED`. Default output covers `NEW` / `UPDATED` / `REAPPEARED`; set `emitUnchanged: true` or `emitExpired: true` to opt into the others.
- `firstSeenAt`, `lastSeenAt` — ISO-8601 timestamps tracking the listing across runs.
- `isRepost`, `repostOfId`, `repostDetectedAt` — populated when a new listing matches the tracked content of a previously expired one. Set `skipReposts: true` to drop detected reposts from the output.

## How to scrape bumeran.com

1. Go to [Bumeran Scraper](https://apify.com/blackfalcondata/bumeran-scraper?fpr=1h3gvi) in Apify Console.
2. Enter a search keyword and optional location filter.
3. Set `maxResults` to control how many results you need.
4. Enable `includeDetails` if you need full descriptions, contact info, or company data.
5. Click **Start** and wait for the run to finish.
6. Export the dataset as JSON, CSV, or Excel.

## Use cases

- Extract job data from bumeran.com for market research and competitive analysis.
- Track salary trends across regions and categories over time.
- Monitor new and changed listings on scheduled runs without processing the full dataset every time.
- Research company hiring patterns, employer profiles, and industry distribution.
- Feed structured data into AI agents, MCP tools, and automated pipelines using compact mode.
- Export clean, structured data to dashboards, spreadsheets, or data warehouses.

## How much does it cost to scrape bumeran.com?

Bumeran Scraper uses [pay-per-event](https://docs.apify.com/platform/actors/paid-actors/pay-per-event) pricing. You pay a small fee when the run starts and then for each result that is actually produced.

- **Run start:** $0.0005 per run
- **Per result:** $0.001 per job record

Example costs:

- 10 results: **$0.01**
- 100 results: **$0.1**
- 500 results: **$0.5**

### Example: recurring monitoring savings

These examples compare full re-scrapes with incremental runs at different churn rates. Churn is the share of listings that are new or whose tracked content changed since the previous run. Actual churn depends on your query breadth, source activity, and polling frequency — the scenarios below are examples, not predictions.

Example setup: 200 results per run, daily polling (30 runs/month). Event-pricing examples scale linearly with result count.

| Churn rate | Full re-scrape run cost | Incremental run cost | Savings vs full re-scrape | Monthly cost after baseline |
| --- | --- | --- | --- | --- |
| 5% — stable niche query | $0.20 | $0.01 | $0.19 (95%) | $0.32 |
| 15% — moderate broad query | $0.20 | $0.03 | $0.17 (85%) | $0.92 |
| 30% — high-volume aggregator | $0.20 | $0.06 | $0.14 (70%) | $1.81 |

Full re-scrape monthly cost at daily polling: $6.02. First month with incremental costs $0.51 / $1.08 / $1.96 for the 5% / 15% / 30% scenarios because the first run builds baseline state at full cost before incremental savings apply.

 

## FAQ

### How many results can I get from bumeran.com?

The number of results depends on the search query and available listings on bumeran.com. Use the `maxResults` parameter to control how many results are returned per run.

### Does Bumeran Scraper support recurring monitoring?

Yes. Enable incremental mode to only receive new or changed listings on subsequent runs. This is ideal for scheduled monitoring where you want to track changes over time without re-processing the full dataset.

### Can I integrate Bumeran Scraper with other apps?

Yes. Bumeran Scraper works with Apify's [integrations](https://apify.com/integrations?fpr=1h3gvi) to connect with tools like Zapier, Make, Google Sheets, Slack, and more. You can also use webhooks to trigger actions when a run completes.

### Can I use Bumeran Scraper with the Apify API?

Yes. You can start runs, manage inputs, and retrieve results programmatically through the [Apify API](https://docs.apify.com/api/v2). Client libraries are available for JavaScript, Python, and other languages.

### Can I use Bumeran Scraper through an MCP Server?

Yes. Apify provides an [MCP Server](https://apify.com/apify/actors-mcp-server?fpr=1h3gvi) that lets AI assistants and agents call this actor directly. Use compact mode and `descriptionMaxLength` to keep payloads manageable for LLM context windows.

### Is it legal to scrape bumeran.com?

This actor extracts publicly available data from bumeran.com. Web scraping of public information is generally considered legal, but you should always review the target site's terms of service and ensure your use case complies with applicable laws and regulations, including GDPR where relevant.

### Your feedback

If you have questions, need a feature, or found a bug, please [open an issue](https://apify.com/blackfalcondata/bumeran-scraper/issues?fpr=1h3gvi) on the actor's page in Apify Console. Your feedback helps us improve.

## You might also like

- [Actiris Brussels Job Scraper](https://apify.com/blackfalcondata/actiris-scraper?fpr=1h3gvi) — Scrape all active job listings from actiris.brussels — official Brussels public employment service..
- [Adzuna Job Scraper — Global Jobs with Salary & Coordinates](https://apify.com/blackfalcondata/adzuna-scraper?fpr=1h3gvi) — Scrape adzuna.com job listings across 19 country markets with structured salary data.
- [APEC.fr Scraper - French Executive Jobs](https://apify.com/blackfalcondata/apec-scraper?fpr=1h3gvi) — Scrape apec.fr - French executive job listings with salary ranges, company, location, skills,.
- [Arbeitsagentur Jobs Feed — German Federal Employment Agency](https://apify.com/blackfalcondata/arbeitsagentur-jobs-feed?fpr=1h3gvi) — Extract job listings from arbeitsagentur.de — Germany's official public employment portal with 1M+.
- [Arbeitsagentur Scraper - German Jobs](https://apify.com/blackfalcondata/arbeitsagentur-scraper?fpr=1h3gvi) — Scrape arbeitsagentur.de - Germany’s official employment portal with 1M+ listings. Contact data,.
- [Arbetsformedlingen Job Scraper](https://apify.com/blackfalcondata/arbetsformedlingen-scraper?fpr=1h3gvi) — Scrape arbetsformedlingen.se (Platsbanken) — Sweden's official employment portal. Returns 84.
- [AutoScout24 Scraper](https://apify.com/blackfalcondata/autoscout24-scraper?fpr=1h3gvi) — Scrape autoscout24.com - Europe's largest used car marketplace with 770K+ listings. Structured.
- [Bayt.com Scraper - Jobs from the Middle East](https://apify.com/blackfalcondata/bayt-scraper?fpr=1h3gvi) — Scrape bayt.com - the leading Middle East job board. Salary data, experience requirements.

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open this actor and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).