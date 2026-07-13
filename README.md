# Global Health Stats Scraper — COVID-19 Data, Vaccines, Historical Time Series & US States (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/global-health-stats-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/global-health-stats-scraper)
[![No login](https://img.shields.io/badge/No%20login-required-2ea44f)](https://apify.com/logiover/global-health-stats-scraper)
[![4 modes](https://img.shields.io/badge/4%20data%20modes-in%20one%20actor-7c3aed)](https://apify.com/logiover/global-health-stats-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/global-health-stats-scraper)

### ▶️ [**Run Global Health Stats Scraper on Apify**](https://apify.com/logiover/global-health-stats-scraper)

Extract comprehensive **global epidemiological data** — **COVID-19 cases, deaths, recoveries, active and critical patients, tests, population, per-million ratios, vaccination coverage** and full **historical time series** — for **200+ countries**, all **US states** and every continent, returned as one clean structured dataset. **No API key, no login, no CAPTCHA.**

This **COVID-19 data scraper** reads a stable, openly accessible public health dataset and normalizes it into flat JSON with **20+ fields per record**. Switch between four modes in a single Actor: live per-country stats, day-by-day historical trends, vaccination-coverage timelines, and US state-level breakdowns. Countries mode returns 200+ rows in seconds; historical mode with the full timeline can yield tens of thousands of time-series rows in a single run — export any of it to JSON, CSV or Excel.

> This is the documentation & usage guide. The scraper itself runs on the Apify platform — click the badge above to run it.

---

## 🌍 What you get / Output fields

One flat row per record; which fields are populated depends on the selected mode:

| Field | Type | Description |
|-------|------|-------------|
| `mode` | string | Scrape mode: `countries`, `historical`, `vaccine`, `usStates` |
| `country` | string | Country name (or US state name in `usStates` mode) |
| `state` | string | US state name (`usStates` mode only) |
| `continent` | string | Continent name (e.g. Asia, Europe, North America) |
| `date` | string | Data-point date (historical / vaccine modes) |
| `iso2` | string | ISO 3166-1 alpha-2 country code (e.g. `DE`) |
| `iso3` | string | ISO 3166-1 alpha-3 country code (e.g. `DEU`) |
| `flag` | string | URL to the country flag image |
| `cases` | number | Cumulative confirmed cases |
| `todayCases` | number | New cases reported today |
| `deaths` | number | Cumulative deaths |
| `todayDeaths` | number | New deaths reported today |
| `recovered` | number | Cumulative recoveries |
| `active` | number | Currently active cases |
| `critical` | number | Patients in critical / ICU condition |
| `tests` | number | Cumulative tests performed |
| `population` | number | Population |
| `casesPerMillion` | number | Cases per one million people |
| `deathsPerMillion` | number | Deaths per one million people |
| `testsPerMillion` | number | Tests per one million people |
| `vaccinated` | number | Total vaccine doses administered (vaccine mode) |
| `vaccinatedPerHundred` | number | Daily doses / per-hundred rate (vaccine mode) |
| `updated` | string | Date the record was last updated |

The **Output** tab ships a ready-made **Overview** table view across all key metrics.

## 💡 Use cases

- **Epidemiology & public-health research** — pull structured, downloadable disease datasets for 200+ countries without manual collection.
- **Pandemic dashboards** — feed live per-country and per-state stats into a real-time dashboard or alerting system.
- **Data journalism** — compare country responses, chart trends, and build interactive pandemic visualizations.
- **ML training data** — build historical time-series datasets for models predicting disease spread or healthcare strain.
- **Vaccination-rollout monitoring** — track daily doses per country across the entire rollout period for NGOs and policy analysts.
- **Academic & coursework projects** — download historical COVID-19 data for statistical modeling and analysis.

## 🚀 Quick start (4 ways)

### 1. Apify Console (no code)
Open the Actor, click **Try for free**, and hit **Start** with empty input to get live COVID-19 stats for every country. Change **Mode** for historical, vaccine or US-state data.
▶️ **[Run it in Console](https://apify.com/logiover/global-health-stats-scraper)**

### 2. Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/global-health-stats-scraper --input '{ "mode": "countries" }'
```

### 3. API / curl
```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~global-health-stats-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "historical", "countries": ["USA", "Germany", "Turkey"], "lastDays": 90 }'
```

### 4. JavaScript & Python
See [`examples/javascript.md`](examples/javascript.md) and [`examples/python.md`](examples/python.md). More recipes: [`examples/cli.md`](examples/cli.md) · [`examples/api-curl.md`](examples/api-curl.md).

## 📥 Input

Every field is optional — an empty input returns current COVID-19 stats for every country.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mode` | string (enum) | `countries` | Data type: `countries` (per-country stats), `historical` (time series), `vaccine` (vaccination coverage), `usStates` (US state data). |
| `countries` | array | `[]` | Optional list of country names or ISO codes to filter (e.g. `["USA", "Germany", "Turkey"]`). Empty = all countries. Not used in US-States mode. |
| `lastDays` | integer | `30` | Number of days for historical / vaccine modes (e.g. `30`, `90`, `365`). Use `0` for all available data. |
| `proxy` | object | Apify Proxy | Apify Proxy settings. The source is a keyless public dataset, so a direct connection also works. |

### Example inputs

```json
{ "mode": "countries" }
```
```json
{ "mode": "historical", "countries": ["USA", "Germany", "Turkey"], "lastDays": 90 }
```
```json
{ "mode": "vaccine", "countries": ["USA", "UK", "India"], "lastDays": 60 }
```
```json
{ "mode": "usStates" }
```

## 📤 Output — sample record (countries mode)

```json
{
  "mode": "countries",
  "country": "Germany",
  "continent": "Europe",
  "date": null,
  "iso2": "DE",
  "iso3": "DEU",
  "flag": "https://.../flags/de.png",
  "cases": 38437756,
  "todayCases": 0,
  "deaths": 174979,
  "todayDeaths": 0,
  "recovered": 37900000,
  "active": 362777,
  "critical": 605,
  "tests": 122332384,
  "population": 84270625,
  "casesPerMillion": 456216,
  "deathsPerMillion": 2077,
  "testsPerMillion": 1452176,
  "vaccinated": null,
  "updated": "2024-03-15"
}
```

Historical mode returns one row per country per date (cumulative `cases` / `deaths` / `recovered`); vaccine mode returns daily dose counts; fields not available in a given mode come back as `null`.

## 🔌 Integrations & automation

- **Schedules** — run daily or twice daily to build a continuously growing archive of global health data.
- **Webhooks** — POST run results to your endpoint to trigger analytics pipelines or push alerts to Slack/email.
- **Google Sheets / Airtable / S3** — sync each run into a spreadsheet for live dashboards, or archive to storage.
- **Zapier / Make / n8n / Pipedream** — route new data into your database, BI tool or notification channels without code.

## 📦 Export formats

Download from the run page or the Apify API as **CSV, JSON, JSONL, Excel (XLSX) or XML** — every format is available on every run.

## ❓ FAQ

### Does this actor require an API key?
No. The underlying health dataset is fully open and keyless — no registration, account or token. Just run the Actor and get data (you only need an Apify account).

### How many countries are covered?
Countries mode covers 200+ countries and territories. US-States mode covers all 50 US states plus territories. Historical and vaccine modes cover roughly the same set, depending on data availability.

### How far back does historical data go?
Historical data reaches back to early 2020 for most countries. Set `lastDays: 0` to retrieve the entire available timeline — for popular countries this yields 1,000+ daily data points.

### Why are some fields null?
Not every mode returns every field. For example, historical mode returns cases, deaths and recovered but not tests or population; vaccine mode returns vaccination figures. Fields not present in a mode come back as `null`.

### Can I export COVID-19 data to Excel or CSV?
Yes. From the dataset view click **Export** and choose CSV, JSON, Excel (XLSX), XML or JSONL — all free.

### How fast does it run?
Countries mode completes in roughly 10–30 seconds for all 200+ countries. Full historical runs (`lastDays: 0`, all countries) may take a few minutes due to the volume of rows. US-States mode finishes in under 15 seconds.

### How do I get historical COVID data for specific countries?
Set `mode` to `historical`, list your countries in `countries` (names or ISO codes), and set `lastDays` to the window you want (or `0` for everything).

### Is this legal to use?
The Actor reads an open, publicly available health dataset intended for public use. No authentication is bypassed and no private data is accessed. You are responsible for complying with applicable laws and terms in your jurisdiction.

### What if I get zero results?
Zero results usually means an invalid country name or ISO code. Run an unfiltered `countries` mode first to confirm the source is responding, then verify your country names against the output.

### Can I track vaccination coverage over time?
Yes. Use `vaccine` mode with a `countries` filter and a `lastDays` window to get daily dose counts per country across the rollout period.

## 🔗 Related actors by logiover

- **[ClinicalTrials.gov Scraper](https://apify.com/logiover/clinicaltrials-gov-scraper)** — clinical trial records, sponsors and conditions.
- **[FDA Data Scraper](https://apify.com/logiover/fda-data-scraper)** — FDA drug, device and adverse-event data.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — no scraper source code lives in this repository. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/global-health-stats-scraper

Licensed under the [MIT License](LICENSE) · © 2026 logiover
