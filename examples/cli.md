# Global Health Stats Scraper — Apify CLI usage

Run the hosted [Global Health Stats Scraper](https://apify.com/logiover/global-health-stats-scraper) from your terminal with the Apify CLI. These commands call the Actor on the Apify platform.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Live COVID-19 stats for every country

```bash
apify call logiover/global-health-stats-scraper --input '{ "mode": "countries" }'
```

## Historical time series for specific countries

```bash
apify call logiover/global-health-stats-scraper --input '{
  "mode": "historical",
  "countries": ["USA", "Germany", "Turkey"],
  "lastDays": 90
}'
```

## Vaccination coverage timeline

```bash
apify call logiover/global-health-stats-scraper --input '{
  "mode": "vaccine",
  "countries": ["USA", "UK", "India"],
  "lastDays": 60
}'
```

## All US states

```bash
apify call logiover/global-health-stats-scraper --input '{ "mode": "usStates" }'
```

## Full historical timeline (all countries)

```bash
apify call logiover/global-health-stats-scraper --input '{ "mode": "historical", "lastDays": 0 }'
```

## Download the results

```bash
apify datasets get-items --format csv  > health-stats.csv
apify datasets get-items --format json > health-stats.json
```

## Tips

- Use ISO codes (e.g. `US`, `DE`, `TR`) rather than full names to avoid country-name mismatches.
- `lastDays: 0` in historical mode pulls the entire available timeline (can be tens of thousands of rows across all countries).
- Schedule the Actor from the Console → **Schedules** to build a rolling archive.

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/global-health-stats-scraper
