# Global Health Stats Scraper — JavaScript (apify-client) usage

Call the hosted [Global Health Stats Scraper](https://apify.com/logiover/global-health-stats-scraper) from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). The Actor runs on Apify; your app triggers it and reads the dataset.

## Install

```bash
npm install apify-client
```

## Live COVID-19 stats for every country

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/global-health-stats-scraper').call({
  mode: 'countries',
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Fetched ${items.length} country records`);

for (const c of items.slice(0, 5)) {
  console.log(c.country, c.cases, c.deaths, c.casesPerMillion);
}
```

## Historical time series for specific countries

```javascript
const run = await client.actor('logiover/global-health-stats-scraper').call({
  mode: 'historical',
  countries: ['USA', 'Germany'],
  lastDays: 90,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const row of items.slice(0, 10)) {
  console.log(row.country, row.date, row.cases);
}
```

## Rank countries by active cases per million

```javascript
const run = await client.actor('logiover/global-health-stats-scraper').call({ mode: 'countries' });
const { items } = await client.dataset(run.defaultDatasetId).listItems();

const ranked = items
  .filter((c) => c.population && c.active)
  .map((c) => ({ country: c.country, activePerM: (c.active / c.population) * 1e6 }))
  .sort((a, b) => b.activePerM - a.activePerM)
  .slice(0, 10);

console.table(ranked);
```

## CommonJS variant

```javascript
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
```

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/global-health-stats-scraper
