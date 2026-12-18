# Amazon 1–2 Star Review Triage Template (4-Bucket Product & Listing Fix Framework)

A lightweight, reusable CSV and Markdown checklist for Amazon.com sellers auditing competitor **1–2 star verified reviews** before launching a new SKU, negotiating factory specs, or rewriting listing bullets and gallery callouts.

Works 100% manually in Google Sheets or Excel — no paid suite required.

## Why 1–2 Star Reviews Beat 5-Star Reviews

Most 5-star reviews say `"works great"` or `"fast shipping"`. Actionable product differentiation almost always lives in **1–2 star reviews**, once you strip out pure carrier/FBA warehouse complaints.

## Step-by-Step Workflow (15 Minutes per Competitor ASIN)

1. Open a top competitor product page on `amazon.com` and filter to **1-star and 2-star Verified Purchase reviews**.
2. Skip pure delivery/carrier noise (`box arrived crushed`, `UPS left it in the rain`).
3. Copy 20–40 recurring product complaints into [`amazon_1_2_star_review_triage_template.csv`](./amazon_1_2_star_review_triage_template.csv).
4. Tag every row into one of **4 defect buckets**:
   - `Material/Build Defect` — weak welds, cheap plastic, peeling coating, loose joints
   - `Expectation Mismatch` — smaller/thinner/dimmer than photos implied, wrong compatibility
   - `Missing Accessory/Instructions` — missing screws/adapter, unclear setup steps
   - `Durability/Sizing` — fails after 2–4 weeks, runs small/tight, battery/seal degrades fast
5. Rank the top 2 buckets by frequency and translate each into:
   - One **factory / QC spec change** (if sourcing or upgrading)
   - One **listing bullet + gallery image callout** (use [`listing_fix_checklist.md`](./listing_fix_checklist.md))

## Files Included

- [`amazon_1_2_star_review_triage_template.csv`](./amazon_1_2_star_review_triage_template.csv) — Ready-to-import spreadsheet template with 4 clearly labeled `[EXAMPLE]` rows demonstrating each bucket.
- [`listing_fix_checklist.md`](./listing_fix_checklist.md) — 10-point pre-launch checklist turning top complaint buckets into factory specs, bullet copy, and gallery graphics.

## Optional Chrome Side Panel Helper

If you prefer not to copy-paste reviews manually or pay $99+/mo for heavy all-in-one suites, I also maintain [ReviewHarbor](https://reviewharbor.romain-ai.com/) ([Chrome Web Store](https://chromewebstore.google.com/detail/reviewharbor/fmhaeiimgobkgoipekjmiipjhhfhaoce)) — a lightweight Chrome MV3 side panel scoped strictly to `amazon.com` (zero page overlays, no seller-central login) that reads open-page product facts locally, clusters up to 40 selected 1–2 star reviews into top pain points and listing angles in ~30 seconds, and exports clean CSV/Markdown (10 free AI insights, no card required).

Full guides & free local tools:
- [How to Analyze Amazon 1–2 Star Reviews & Export CSV](https://reviewharbor.romain-ai.com/guides/amazon-1-star-review-analysis.html)
- [How to Mine Competitor Review Pain Points for FBA Listing Optimization](https://reviewharbor.romain-ai.com/guides/amazon-fba-competitor-review-pain-points.html)
- [How to Export Amazon Reviews to CSV Without Page Clutter](https://reviewharbor.romain-ai.com/guides/export-amazon-reviews-to-csv.html)
- [Free Browser-Local Amazon Review Pain Point Analyzer](https://reviewharbor.romain-ai.com/tools/amazon-review-pain-point-analyzer.html)
- [Free Amazon FBA Margin Calculator](https://reviewharbor.romain-ai.com/tools/amazon-fba-margin-calculator.html)

## License

CC0 1.0 Universal — copy, fork, and adapt freely for your own product research.
