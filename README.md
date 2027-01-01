# KovaStack — B2B data Actors for Apify

Fast, HTTP-only (no headless browser) data extraction tools for B2B sales, e-commerce and SEO teams, published on the [Apify Store](https://apify.com/kovastack). Pay only per result (Pay-Per-Event), export to JSON / CSV / Excel, run via API, schedule, or connect to Make, Zapier, n8n and Google Sheets.

| Actor | What you get | Price (Pay-Per-Event) |
|---|---|---|
| [ATS Job Scraper & B2B Hiring Signals (Greenhouse, Lever, Ashby)](https://apify.com/kovastack/kovastack-ats-b2b-hiring-intelligence) | Sales teams prospecting companies that are hiring, recruiters, VC/market researchers. | $0.005 per run start + $0.001 per job extracted |
| [B2B Website Contact & Tech Stack Enricher](https://apify.com/kovastack/kovastack-b2b-website-contact-tech-enricher) | Lead enrichment for outbound, agencies, CRM cleanup. | $0.005 per run start + $0.002 per website enriched + $0.002 per contact found (failed sites are free) |
| [Shopify Store Intelligence (catalog, price & stock changes)](https://apify.com/kovastack/kovastack-shopify-store-intelligence) | E-commerce brands, pricing analysts, DTC competitor monitoring. | $0.005 per run start + $0.001 per variant extracted + $0.002 per change detected |
| [Website SEO, Sitemap & Meta Auditor](https://apify.com/kovastack/kovastack-website-seo-sitemap-auditor) | SEO agencies, site migrations, technical SEO checks at scale. | $0.005 per run start + $0.001 per page audited |

## ATS Job Scraper & B2B Hiring Signals (Greenhouse, Lever, Ashby)

Pull every open job from public Greenhouse, Lever and Ashby job boards, auto-detect the ATS from a company slug or URL, and turn hiring activity into sales triggers (e.g. *Hiring Sales/GTM*, *Scaling Engineering*). Salary ranges, seniority, remote/hybrid, department filters. Exports `JOBS.csv` + `HIRING_SUMMARY.json`.

**Best for:** Sales teams prospecting companies that are hiring, recruiters, VC/market researchers.

**Try it:** https://apify.com/kovastack/kovastack-ats-b2b-hiring-intelligence — ready-made input: [`examples/kovastack-ats-b2b-hiring-intelligence.input.json`](examples/kovastack-ats-b2b-hiring-intelligence.input.json)

```bash
curl -X POST "https://api.apify.com/v2/acts/kovastack~kovastack-ats-b2b-hiring-intelligence/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @examples/kovastack-ats-b2b-hiring-intelligence.input.json
```

**Real sample output** (run of 27 Dec 2026, preset `stripe` + `linear`: 751 open jobs found, 130 returned, 39 remote, 11 with salary): [dataset rows](samples/ats-b2b-hiring-intelligence.dataset-sample.json) · [HIRING_SUMMARY.json](samples/ats-b2b-hiring-intelligence.HIRING_SUMMARY.sample.json)

Pricing (pay per event): $0.005 per run start + $0.001 per job extracted — 1,000 jobs ≈ $1.

## B2B Website Contact & Tech Stack Enricher

Give it a list of company domains; it finds contact/about/team/legal pages, extracts emails (incl. obfuscated / Cloudflare-protected), classifies them (professional / generic / free provider), picks a `bestEmail`, finds phones and 12 social networks, fingerprints 60+ technologies and scores each lead 0-100 (A-D). Respects robots.txt. Exports `LEADS.csv` + `SUMMARY.json`.

**Best for:** Lead enrichment for outbound, agencies, CRM cleanup.

**Try it:** https://apify.com/kovastack/kovastack-b2b-website-contact-tech-enricher — ready-made input: [`examples/kovastack-b2b-website-contact-tech-enricher.input.json`](examples/kovastack-b2b-website-contact-tech-enricher.input.json)

```bash
curl -X POST "https://api.apify.com/v2/acts/kovastack~kovastack-b2b-website-contact-tech-enricher/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @examples/kovastack-b2b-website-contact-tech-enricher.input.json
```

**Real sample output** (run of 27 Dec 2026): [dataset rows](samples/b2b-website-contact-tech-enricher.dataset-sample.json) — best email, phones, socials, tech stack and lead score per domain.

## Shopify Store Intelligence (catalog, price & stock changes)

Lightweight HTTP extraction of any public Shopify catalog (products, variants, prices, stock) with built-in change detection between runs: NEW_PRODUCT, PRICE_DROP, PRICE_INCREASE, OUT_OF_STOCK, BACK_IN_STOCK, REMOVED_PRODUCT. Schedule it daily for competitor price monitoring. Exports `CATALOG.csv`, `CHANGES.csv`, `SUMMARY.json`.

**Best for:** E-commerce brands, pricing analysts, DTC competitor monitoring.

**Try it:** https://apify.com/kovastack/kovastack-shopify-store-intelligence — ready-made input: [`examples/kovastack-shopify-store-intelligence.input.json`](examples/kovastack-shopify-store-intelligence.input.json)

```bash
curl -X POST "https://api.apify.com/v2/acts/kovastack~kovastack-shopify-store-intelligence/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @examples/kovastack-shopify-store-intelligence.input.json
```

**Real sample output** (run of 27 Dec 2026): [dataset rows](samples/shopify-store-intelligence.dataset-sample.json) — one row per variant with price, compare-at price and stock.

## Website SEO, Sitemap & Meta Auditor

Discovers pages from sitemap.xml, audits titles, meta descriptions, headings, canonical, robots, Open Graph, structured data, internal links and status codes, and gives each page a 0-100 score (A-D) with concrete fixes. Exports `SEO_AUDIT.csv` + `SUMMARY.json`.

**Best for:** SEO agencies, site migrations, technical SEO checks at scale.

**Try it:** https://apify.com/kovastack/kovastack-website-seo-sitemap-auditor — ready-made input: [`examples/kovastack-website-seo-sitemap-auditor.input.json`](examples/kovastack-website-seo-sitemap-auditor.input.json)

```bash
curl -X POST "https://api.apify.com/v2/acts/kovastack~kovastack-website-seo-sitemap-auditor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @examples/kovastack-website-seo-sitemap-auditor.input.json
```

**Real sample output** (run of 27 Dec 2026): [dataset rows](samples/website-seo-sitemap-auditor.dataset-sample.json) — per-page score, grade, issues and fixes.

## FAQ

**Do these Actors need a browser or proxies?** No. They use public endpoints and lightweight HTTP requests, which keeps runs fast and cheap.

**How much does a run cost?** You pay a tiny fee per run start plus a fee per result (see table). Apify's free plan includes monthly platform credit you can use to test.

**Can I schedule them?** Yes — use Apify Schedules (e.g. daily price or hiring monitoring) and push results to Google Sheets, Slack, a webhook or your CRM.

**Is the data public?** The Actors only read publicly available pages and official public job-board APIs, and the contact enricher respects robots.txt. You are responsible for using the data in line with applicable laws (GDPR, CAN-SPAM, etc.).

**Feature request or bug?** Open an issue in this repository or on the Actor's Issues tab on Apify.

---
Made by KovaStack · https://apify.com/kovastack
