# App Store Apps, Charts & Review Sentiment — Free Sample

Free samples from a mobile-app intelligence dataset of **6,384 chart apps** built entirely from **Apple's official public APIs** (iTunes RSS charts, Search & Lookup) plus Google Play public pages: app metadata, chart-rank snapshots, review-derived sentiment metrics, and a unique **"Category Opportunity Index"** that ranks every US App Store category by *high demand × low rating* — where the most underserved app markets are.

➡️ **Full dataset & slices:** https://data.zalize.com/datasets/app-store-apps-review-sentiment-dataset

## Files

| File | Rows | Description |
|---|---|---|
| `data/apps_sample_500.csv` | 500 | App metadata (name, developer, genre, rating, ratingCount, price, IAP, released/updated, size, content rating, …), stratified by store × country |
| `data/chart_snapshots_sample_500.csv` | 500 | Chart-rank snapshots (free / paid / top-grossing, per genre × country) |
| `data/review_metrics_sample_500.csv` | 500 | Per-app monthly **review-derived metrics**: language mix, rating histogram, sentiment mean/shares, complaint-topic tags — **derived metrics only, no review texts** |
| `data/category_opportunity.csv` | 25 | All 25 US App Store categories ranked by opportunity score (weighted avg rating, low-rated share, opportunity index) |
| `data/apps_top_opportunity_sample.csv` | 100 | Top-100 apps by opportunity index (demandScore / painScore / opportunityIndex per app) |

## Example insight (2026-08-01 snapshot)

Education is the biggest opportunity pocket: Schoology (130k ratings, 1.35★) scores opportunity index 84. "Forced-use" apps — school portals, dental insurance, cable TV streaming — combine huge installed bases with chronically low ratings.

## Use cases

- ASO benchmarking & mobile market analysis
- Finding underserved app niches (indie devs, studios, VCs)
- App-traction signals for due diligence
- Sentiment-model evaluation against rating-paired aggregates

## Provenance & compliance

- 100% public, login-free sources: Apple iTunes RSS/Search/Lookup APIs and Google Play public pages; no anti-bot circumvention.
- **No review texts** are redistributed here — derived metrics only; reviewer identities are never collected.
- Every row carries store/country/snapshot provenance fields; each app links back to its public App Store page.

## Known limitations (disclosed honestly)

- Apple makes up the large majority of rows; not an Apple/Google-balanced corpus.
- Chart snapshots in this sample are from the initial runs, not a long daily time series.
- Sentiment scoring covers English reviews; complaint topics use keyword rules.

## License

This sample: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (non-commercial evaluation).
Full dataset (incl. deeper history and category slices) under a tiered commercial license at **[data.zalize.com](https://data.zalize.com/datasets/app-store-apps-review-sentiment-dataset)**.
