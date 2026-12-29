<div align="center">

# Unscrape — Community Edition

**An open-core TypeScript scraping starter kit: a Playwright stealth browser, response interception, six working extractors, a CLI, and a local REST API.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3176C6?logo=typescript&logoColor=white)](package.json)
[![Playwright](https://img.shields.io/badge/engine-Playwright-2EAD33?logo=playwright&logoColor=white)](package.json)
[![Extractors](https://img.shields.io/badge/free%20extractors-6%20of%2050-2ea44f)](#whats-in-the-free-edition)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

</div>

> **Scope of this repository.** This is the **community slice** of Unscrape (v4.0.0). It contains the catalog of all 50 targets, 6 free extractor implementations, shared core utilities, sample outputs, and the product/audit pages. The remaining 44 extractors, the arbitrage engine, the price watchdog, and the MCP server live in the private Pro SDK, which is not in this repo.

## What's in the free edition

| Included | Details |
| --- | --- |
| **6 free extractors** (`src/parsers/`) | `blinkit` (quick commerce, with city pin-code spoofing), `coingecko`, `github-trending`, `hn-jobs`, `npm-registry`, `reddit-search`. Each returns schema-validated JSON (`src/core/validator.ts`). |
| **Core utilities** (`src/core/`) | Playwright browser helper with response interception, response cache, Zod validators, CSV/JSON exporter, and Indian city geo presets. |
| **Target catalog** (`src/catalog.ts`) | Metadata for all 50 targets with `FREE` / `PRO` tier flags. |
| **CLI** (`src/index.ts`) | `list`, single-target extraction, and `serve`. |
| **REST server** (`src/server.ts`) | `/api/targets`, `/api/scrape/<target>`, `/api/compare/<kind>` (returns a Pro upsell notice). |
| **Samples & pages** | `samples/` JSON/CSV outputs, `site/index.html` landing page, and generated D2C audit pages under `site/audits/` and `public/audits/`. |

The other **44 targets** (Zepto, BigBasket, JioMart, Amazon.in, Flipkart, Myntra, Nykaa, 1mg, PharmEasy, MagicBricks, 99acres, Housing, NSE India, Screener, MoneyControl, IPO GMP, IndiaMART, TradeIndia, Naukri, Cars24, RedBus, and more) are catalogued here but return a `pro_locked` notice if invoked.

## Quick start

Requires Node.js 22+.

```bash
git clone https://github.com/deveshkolte/unscrape.git
cd unscrape
npm install
npx playwright install chromium
```

### CLI

```bash
# List the catalog (6 FREE, 44 PRO)
npx tsx src/index.ts list

# Run a free extractor
npx tsx src/index.ts blinkit "amul butter"
npx tsx src/index.ts github-trending typescript
npx tsx src/index.ts hn-jobs "engineer"
npx tsx src/index.ts npm-registry playwright
npx tsx src/index.ts coingecko ethereum
npx tsx src/index.ts reddit-search "local llms"

# Start the local server on http://localhost:3000
npm run serve
```

### REST server

```bash
curl http://localhost:3000/api/targets
curl "http://localhost:3000/api/scrape/npm-registry?q=playwright&limit=5"
```

`/api/scrape/<target>?q=<query>&city=<city>&limit=<n>` works for the six free targets. Any Pro target or `/api/compare/*` returns HTTP 402 with `{ "status": "pro_locked", ... }` explaining what is in the private SDK.

### Programmatic use

```typescript
import { runCommunityExtractor } from "./src/index.js";

const result = await runCommunityExtractor({
  target: "blinkit",
  query: "amul butter",
  city: "bengaluru",
  limit: 10,
});
```

## How extraction works

Unscrape does not rely only on brittle CSS selectors. Parsers combine Playwright-rendered pages with:

- runtime XHR/fetch response interception,
- Next.js `#__NEXT_DATA__` hydration payloads,
- Redux preloaded state,
- `application/ld+json` structured data,
- and Zod validation of every emitted record.

City presets include Bengaluru `560001`, Mumbai `400001`, Delhi `110001`, Hyderabad `500001`, Pune `411001`, Chennai `600001`, and Kolkata `700001` (used by city-aware parsers such as Blinkit).

## Project layout

```text
src/
  catalog.ts      50-target catalog with FREE/PRO tiers
  index.ts        CLI + runCommunityExtractor()
  server.ts       REST API + static landing page
  core/           browser, cache, exporter, geo, validator
  parsers/        6 free extractors
samples/          sample JSON/CSV outputs
site/, public/    landing page, audit pages, sample files
```

## Testing

There is currently **no automated test suite in this repository** — the unit tests for the community build live in the private SDK. Verify your changes by running the CLI against the free targets, e.g. `npx tsx src/index.ts npm-registry playwright` (does not need Playwright), or `npx tsx src/index.ts list`.

## Limitations and responsible use

- **Not the full product.** MCP server, arbitrage comparisons, price watchdog, and 44 extractors are not in this repo.
- **Scraping breaks.** Targets change markup and bot defenses; some extractors may fail from your network or location.
- **Respect terms and law.** Automated access may violate a site's terms of service. Use responsibly and at your own risk; you are responsible for compliance and data-protection obligations.
- **Personal research project**, provided as-is without support.

## License

MIT. See [LICENSE](LICENSE). © 2026 Devesh Kolte.
