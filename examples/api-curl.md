# Allabolag Scraper — API / cURL examples

Call the hosted Actor **[logiover/allabolag-scraper](https://apify.com/logiover/allabolag-scraper)** over the Apify REST API. Documentation only — the Actor runs on Apify. Replace `YOUR_APIFY_TOKEN` with your token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations).

## Run synchronously and get dataset items in one call

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~allabolag-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "marketing",
    "maxResults": 300,
    "sort": "revenueDesc"
  }'
```

## Full-detail run (board + F-skatt + VAT + share capital)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~allabolag-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "bygg",
    "maxResults": 500,
    "fetchDetails": true,
    "sort": "numEmployeesDesc"
  }'
```

## Get Excel (XLSX) directly

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~allabolag-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=xlsx" \
  -H "Content-Type: application/json" \
  -d '{ "query": "restaurang", "maxResults": 500 }' \
  -o companies.xlsx
```

## Start an async run (large industries)

```bash
# 1) start
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~allabolag-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "query": "IT", "maxResults": 0, "sort": "revenueDesc" }'

# 2) poll the run
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3) fetch the dataset when SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=csv" -o companies.csv
```

Docs: [Apify API reference](https://docs.apify.com/api/v2) · [run-sync-get-dataset-items](https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post)

More: [README](../README.md) · [CLI](./cli.md) · [JavaScript](./javascript.md) · [Python](./python.md)
