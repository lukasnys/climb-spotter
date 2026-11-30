# climb-spotter

> Scrapes climbing shoe prices and discounts from European online shops into one normalised dataset. It's a back-end side project: TypeScript, Puppeteer, Zod and Cloudflare Workers + D1.

**Status:** work in progress (March–April 2025). The scrapers work. The Cloudflare pipeline runs one retailer and stores a minimal record so far. The front end is a placeholder.

## The problem

Climbing shoes are expensive, and the same model is often discounted at one shop while full price at another. Every shop lists products differently. One says "La Sportiva Solution Comp Women", another lists the brand separately, and prices use different formats. To compare prices, you first need to turn every shop's listing into the same shape: brand, model, audience, original price, discount.

## What it does

- **Scrapes three retailers:** [Bergfreunde](https://www.bergfreunde.eu/), [9C Climbing](https://9cclimbing.be/) and [Oliunid](https://www.oliunid.com/). Each scraper walks through every page of the shop's climbing shoe category.
- **Validates every product with Zod.** Prices are cleaned and parsed first. Products with a missing URL, image or price are logged and skipped, so one bad listing doesn't stop the run.
- **Normalises products** against a hand-maintained catalogue of about 30 brands and their models:
  - matches the brand and model from the free-text product name, with longer model names listed before shorter ones (`Solution Comp` before `Solution`)
  - detects the audience (men / women / kids / unisex) from keywords
  - calculates the discount percentage
- **Runs on Cloudflare:** a Worker on a daily cron (01:00 UTC) scrapes Bergfreunde with Cloudflare Browser Rendering and writes the results to a D1 database through Drizzle ORM.

## Architecture

```
                         ┌──────────────────────────────────────────────┐
 Cloudflare Cron ──────► │ Worker: bergfreunde-shoe-scraper             │
 (daily, 01:00 UTC)      │                                              │
                         │  @climb-spotter/scraper                      │
                         │   ├─ Scraper (abstract): pagination loop,    │
                         │   │   validation, normalisation              │
                         │   ├─ BergfreundeScraper / 9C / Oliunid       │
                         │   │   (shop-specific selectors only)         │
                         │   └─ browser: Cloudflare Browser Rendering   │
                         │       (local: regular Puppeteer)             │
                         │                 │                            │
                         │        Zod validation + Shoe model           │
                         │                 │                            │
                         │  @climb-spotter/d1 (Drizzle ORM)             │
                         └─────────────────┼────────────────────────────┘
                                           ▼
                                   Cloudflare D1 (SQLite)
```

## Technical highlights

- **One base class, small per-shop scrapers.** The abstract `Scraper` handles the browser, pagination, validation and mapping to the shared `Shoe` type. Each retailer only implements three methods: `getUrlWithPage`, `getProductDataForPage` (DOM selectors) and `hasNextPage`. Adding a shop means writing selectors, not a new pipeline.
- **The same code runs locally and on Cloudflare.** `getBrowser()` launches regular Puppeteer when there's no Worker environment, and `@cloudflare/puppeteer` with the Browser Rendering binding inside a Worker.
- **Defensive parsing.** Shops format prices differently: 9C Climbing renders cents in a `<sup>`, and Oliunid exposes `data-price-amount`. The scrapers return raw strings, then one central step parses them and validates them with Zod.
- **Shared types across the monorepo.** pnpm workspaces split the code into `shared` (types, retailer and brand catalogue, logger), `scraper`, `d1` (Drizzle schema and client) and the Worker app.
- **Iterating on infrastructure.** The git history shows several hosting attempts before Cloudflare:
  1. a Vercel function caching results in Redis
  2. a scheduled GitHub Actions job writing to Google Sheets
  3. a Cloudflare Worker with Browser Rendering and D1, where the headless browser and the database run on the same platform

## Tech stack

TypeScript · pnpm workspaces · Puppeteer / `@cloudflare/puppeteer` · Zod · Cloudflare Workers (Cron Triggers, Browser Rendering) · Cloudflare D1 · Drizzle ORM / drizzle-kit · Wrangler · Ember (Vite + Embroider) for the placeholder front end

## Repository structure

```
apps/workers/bergfreunde-shoe-scraper/   Cloudflare Worker: cron → scrape → D1
scraper/                                 Scraper base class + one scraper per retailer
shared/                                  Shoe type, retailer and brand/model catalogue, logger
packages/shoes-d1/                       Drizzle schema, migrations and D1 client (@climb-spotter/d1)
frontend/                                Placeholder Ember app
```

## What's next

- Store the full normalised record in D1 (currently only `scrapedName`) and add the other two retailers to the Worker.
- Expose the data through a small read API, then build the front end on top of it.
- Track prices over time, so you can see real discounts and price history instead of one snapshot.

## Running it

Requirements: Node 22 and pnpm 9 (`corepack enable`).

```bash
pnpm install
pnpm build                                    # builds shared, scraper and d1
```

The Worker needs a Cloudflare account with Browser Rendering enabled and a D1 database. Put your own `database_id` in `apps/workers/bergfreunde-shoe-scraper/wrangler.jsonc`.

```bash
pnpm --filter @climb-spotter/bergfreunde-shoe-scraper dev    # wrangler dev --test-scheduled
curl "http://localhost:8787/__scheduled"                       # trigger the cron handler
pnpm deploy:scraper-worker                                    # deploy to Cloudflare
```
