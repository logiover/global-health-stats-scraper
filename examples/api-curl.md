# Global Health Stats Scraper — REST API & curl usage

Call the hosted [Global Health Stats Scraper](https://apify.com/logiover/global-health-stats-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with the token from your [Apify account](https://console.apify.com/account/integrations).

## Run and get dataset items in one request (synchronous)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~global-health-stats-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "countries" }'
```

## Historical time series for specific countries

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~global-health-stats-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "historical", "countries": ["USA", "Germany"], "lastDays": 90 }'
```

## Get results directly as CSV

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~global-health-stats-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "usStates" }' \
  -o us-states.csv
```

## Start an async run (large historical jobs)

```bash
# 1. Start the run (full timeline, all countries)
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~global-health-stats-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "historical", "lastDays": 0 }'
# → note "id" and "defaultDatasetId" in the response
```

```bash
# 2. Poll run status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

```bash
# 3. Fetch items once SUCCEEDED
curl "https://api.apify.com/v2/datasets/DEFAULT_DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

## Export formats

Add `&format=` to any dataset request: `json`, `csv`, `xlsx`, `xml`, `jsonl`.

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/global-health-stats-scraper
