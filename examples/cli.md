# Allabolag Scraper — Apify CLI examples

Client-side usage of the hosted Actor **[logiover/allabolag-scraper](https://apify.com/logiover/allabolag-scraper)** via the Apify CLI. Documentation only — the Actor runs on Apify.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Swedish restaurants (lead list)

```bash
apify call logiover/allabolag-scraper --input '{
  "query": "restaurang",
  "maxResults": 500
}'
```

## Marketing companies, biggest first

```bash
apify call logiover/allabolag-scraper --input '{
  "query": "marketing",
  "maxResults": 300,
  "sort": "revenueDesc"
}'
```

## Construction (bygg) with full detail (board + VAT + share capital)

```bash
apify call logiover/allabolag-scraper --input '{
  "query": "bygg",
  "maxResults": 500,
  "fetchDetails": true,
  "sort": "numEmployeesDesc"
}'
```

## Scrape from your own filtered search URLs

```bash
apify call logiover/allabolag-scraper --input '{
  "searchUrls": ["https://www.allabolag.se/bransch-sök?q=IT"],
  "maxResults": 400
}'
```

## Download the results

```bash
apify datasets ls
apify datasets get-items <DATASET_ID> --format xlsx > companies.xlsx
apify datasets get-items <DATASET_ID> --format csv  > companies.csv
```

More: [README](../README.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md) · [Python](./python.md)
