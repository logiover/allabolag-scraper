# Allabolag Scraper — JavaScript (apify-client) examples

Call the hosted Actor **[logiover/allabolag-scraper](https://apify.com/logiover/allabolag-scraper)** from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). Documentation only — the Actor runs on Apify.

## Install

```bash
npm install apify-client
```

## Scrape an industry and read companies

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/allabolag-scraper').call({
  query: 'marketing',
  maxResults: 300,
  sort: 'revenueDesc',
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

for (const c of items) {
  console.log(`${c.companyName} (${c.orgNumber}) — rev ${c.revenue ?? 'n/a'} kSEK — ${c.ceoName ?? ''}`);
}
```

## Build a B2B lead list (companies with an email)

```javascript
const run = await client.actor('logiover/allabolag-scraper').call({
  query: 'restaurang',
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const leads = items
  .filter((c) => c.email)
  .map((c) => ({
    company: c.companyName,
    orgNumber: c.orgNumber,
    ceo: c.ceoName,
    email: c.email,
    phone: c.phone,
    city: c.city,
    revenueKSEK: c.revenue,
  }));

console.log(`${leads.length} leads with email`);
```

## Export to Excel

```javascript
const xlsx = await client.dataset(run.defaultDatasetId).downloadItems('xlsx');
await (await import('node:fs/promises')).writeFile('companies.xlsx', xlsx);
```

Docs: [apify-client JS](https://docs.apify.com/api/client/js/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [Python](./python.md)
