# TableSieve Recipes — Free Importable Web-to-Excel Selector Blueprints

Public, zero-private-data JSON selector recipes for **[TableSieve](https://tablesieve-web.pages.dev/?utm_source=github&utm_campaign=recipes_repo)** — a free, 100% local-first Chrome extension for turning web lists into Excel (`.xlsx`), enriching linked detail pages, and tracking price or listing changes via local Snapshot Diff.

- **Install from Chrome Web Store:** https://chromewebstore.google.com/detail/haihaaiomlaljnbajnnllipfhfeledpi
- **Install from Microsoft Edge Add-ons:** https://microsoftedge.microsoft.com/addons/detail/nmfpcgkfkabmpgajiengigajoidhgdie
- **Try the 30s no-install demo:** https://tablesieve-web.pages.dev/playground?mode=demo&utm_source=github&utm_campaign=recipes_repo
- **Browse web Recipe Vault:** https://tablesieve-web.pages.dev/recipes?utm_source=github&utm_campaign=recipes_repo
- **Compare workflows:**
  - [TableSieve vs Instant Data Scraper](https://tablesieve-web.pages.dev/compare/instant-data-scraper)
  - [TableSieve vs Browse AI](https://tablesieve-web.pages.dev/compare/browse-ai)
  - [TableSieve vs Web Scraper](https://tablesieve-web.pages.dev/compare/web-scraper)
  - [TableSieve vs Octoparse](https://tablesieve-web.pages.dev/compare/octoparse)
  - [TableSieve vs Bardeen](https://tablesieve-web.pages.dev/compare/bardeen)
  - [TableSieve vs Apify](https://tablesieve-web.pages.dev/compare/apify)

## Why This Repo Exists
Every recipe in this repository contains only public CSS selectors (`name`, `host`, `rowSelector`, optional `nextSelector`) — zero scraped data, zero cookies, zero credentials.

## How to Import a Recipe
1. Download any `.json` file from `recipes/` (or start with [`starter-templates.json`](./recipes/starter-templates.json)).
2. Open TableSieve inside Chrome → **Templates** → **Import JSON**.
3. Open the matching public webpage and click **Scan** → **Multi-Page** / **Detail Enrich** / **Diff**.

## Privacy & Permissions Recap
- **4 minimal Chrome permissions:** `activeTab`, `scripting`, `storage`, `downloads` (zero `<all_urls>` or static content scripts).
- **100% local execution:** Rows, cookies, snapshots, and Excel `.xlsx` files never leave Chrome.
- **Price:** $0 forever for all core local features (no signup, no ads).

## Included Starter Blueprints
1. Live Playground Vendor Directory (Week 1/2 Diff)
2. SaaS Pricing Comparison Matrix
3. SaaS Directory Listing Cards
4. Remote Job Board Feed
5. Open Roles HTML Table
6. Vendor Catalog / Product Grid
7. Wholesale SKU & Stock Matrix
8. ARIA Data Grid (Notion / Linear style)
9. Product Specification Definition List
10. Competitor Changelog & Status Feed

## Request a Free Recipe (48h Challenge)
Need a blueprint for a tricky public directory, catalog, or job board?
- Open a GitHub Issue with the public URL and desired columns (never post private logins or PII), **or**
- Submit directly at https://tablesieve-web.pages.dev/feedback?category=selector_request&utm_source=github&utm_campaign=recipes_repo

## Honest Fit Note
TableSieve runs on demand inside desktop Chrome. If you need unattended headless cloud schedules while your laptop is closed, managed proxies, or backend REST APIs, use tools such as Browse AI, Octoparse, or Apify instead.

## Support
- Feedback & recipes: https://tablesieve-web.pages.dev/feedback
- Email: `tablesieve@outlook.com`
