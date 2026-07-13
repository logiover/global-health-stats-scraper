# Global Health Stats Scraper — Python (apify-client) usage

Call the hosted [Global Health Stats Scraper](https://apify.com/logiover/global-health-stats-scraper) from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). The Actor runs on Apify; your script triggers it and reads the dataset.

## Install

```bash
pip install apify-client
```

## Live COVID-19 stats for every country

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/global-health-stats-scraper").call(run_input={
    "mode": "countries",
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Fetched {len(items)} country records")

for c in items[:5]:
    print(c["country"], c["cases"], c["deaths"], c["casesPerMillion"])
```

## Historical time series for specific countries

```python
run = client.actor("logiover/global-health-stats-scraper").call(run_input={
    "mode": "historical",
    "countries": ["USA", "Germany"],
    "lastDays": 90,
})

for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(row["country"], row["date"], row["cases"])
```

## Load into pandas for analysis

```python
import pandas as pd

run = client.actor("logiover/global-health-stats-scraper").call(run_input={"mode": "countries"})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())

df = pd.DataFrame(items)
top = df.sort_values("casesPerMillion", ascending=False).head(10)
print(top[["country", "cases", "deaths", "casesPerMillion"]])
df.to_csv("health_stats.csv", index=False)
```

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/global-health-stats-scraper
