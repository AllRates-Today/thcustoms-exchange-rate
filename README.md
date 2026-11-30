# Thai Customs Department Exchange Rates API — thcustoms-exchange-rate

[![npm version](https://img.shields.io/npm/v/thcustoms-exchange-rate.svg)](https://www.npmjs.com/package/thcustoms-exchange-rate)
[![license](https://img.shields.io/npm/l/thcustoms-exchange-rate.svg)](https://github.com/AllRates-Today/thcustoms-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/thcustoms-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/THB today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fthcustoms%3Fsource%3DUSD%26target%3DTHB&query=%24.rate&label=USD%2FTHB%20official%2C%20Thai%20Customs%20Department&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/tax-authority-rates-api/thcustoms/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fthcustoms%3Fsource%3DUSD%26target%3DTHB&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/tax-authority-rates-api/thcustoms/)

**Official Thai Customs Department (Thailand) monthly exchange rates for Node.js and TypeScript. The published tax authority rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Thai Customs Department itself prints, every month.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Thai Customs Department's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2001** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Thai Customs Department itself published, fixed once printed and carrying the tax authority's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Thai Customs Department table](https://allratestoday.com/api/open/central-bank/thcustoms/table.svg)](https://allratestoday.com/tax-authority-rates-api/thcustoms/)

The image is rendered live from the keyless endpoint, so it follows the tax authority's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the tax authority publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-11-01 by Thai Customs Department — 96 rates, first 60 shown. Updated 2026-11-25.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | THB | export | 9.0969 |
| AED | THB | import | 9.1856 |
| AUD | THB | export | 22.9888 |
| AUD | THB | import | 23.7912 |
| BDT | THB | export | 0.2706 |
| BDT | THB | import | 0.2733 |
| BHD | THB | export | 88.5148 |
| BHD | THB | import | 89.3782 |
| BND | THB | export | 25.7789 |
| BND | THB | import | 26.6204 |
| CAD | THB | export | 23.4851 |
| CAD | THB | import | 23.9381 |
| CHF | THB | export | 40.2195 |
| CHF | THB | import | 40.8717 |
| CNY | THB | export | 4.9489 |
| CNY | THB | import | 5.0764 |
| CZK | THB | export | 1.5391 |
| CZK | THB | import | 1.5541 |
| DKK | THB | export | 4.9851 |
| DKK | THB | import | 5.0758 |
| EGP | THB | export | 0.6218 |
| EGP | THB | import | 0.6279 |
| EUR | THB | export | 37.2154 |
| EUR | THB | import | 37.9697 |
| GBP | THB | export | 44.1694 |
| GBP | THB | import | 45.0861 |
| HKD | THB | export | 4.2273 |
| HKD | THB | import | 4.3168 |
| HUF | THB | export | 0.103 |
| HUF | THB | import | 0.104 |
| IDR | THB | export | 0.0016789 |
| IDR | THB | import | 0.001964 |
| ILS | THB | export | 10.7689 |
| ILS | THB | import | 10.8739 |
| INR | THB | export | 0.3216 |
| INR | THB | import | 0.3845 |
| IQD | THB | export | 0.022 |
| IQD | THB | import | 0.0222 |
| JOD | THB | export | 47.1257 |
| JOD | THB | import | 47.5853 |
| JPY | THB | export | 0.208334 |
| JPY | THB | import | 0.215444 |
| KES | THB | export | 0.2573 |
| KES | THB | import | 0.2598 |
| KHR | THB | export | 0.008212 |
| KHR | THB | import | 0.008293 |
| KRW | THB | export | 0.025 |
| KRW | THB | import | 0.0253 |
| KWD | THB | export | 108.4457 |
| KWD | THB | import | 109.5035 |
| LAK | THB | export | 0.001485 |
| LAK | THB | import | 0.001499 |
| LKR | THB | export | 0.1008 |
| LKR | THB | import | 0.1018 |
| MMK | THB | export | 0.0159 |
| MMK | THB | import | 0.016 |
| MVR | THB | export | 2.1612 |
| MVR | THB | import | 2.1823 |
| MXN | THB | export | 1.8099 |
| MXN | THB | import | 1.8275 |

</details>

[Full table on the Thai Customs Department rates page](https://allratestoday.com/tax-authority-rates-api/thcustoms/) · Source: [Official rates published by THCUSTOMS, served by AllRatesToday](https://allratestoday.com/tax-authority-rates-api/thcustoms/). Rates are as printed by the tax authority; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install thcustoms-exchange-rate
```

```bash
yarn add thcustoms-exchange-rate
```

```bash
pnpm add thcustoms-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/thcustoms-exchange-rate`](https://www.npmjs.com/package/@allratestoday/thcustoms-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'thcustoms-exchange-rate';

const pair = await getRate('USD', 'THB', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Thai Customs Department rate, on the tax authority's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the tax authority printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the tax authority does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'THB', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'thcustoms',
  name: 'Thai Customs Department',
  rate_date: '2026-11-01',   // Thai Customs Department's own publication date
  source: 'USD',
  target: 'THB',
  rate: 33.3314,
  rate_type: 'export',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'thcustoms-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'thcustoms',
  name: 'Thai Customs Department',
  rate_date: '2026-11-01',
  rates: [
    { "base": "USD", "quote": "THB", "type": "export", "value": 33.3314 },
    { "base": "USD", "quote": "THB", "type": "import", "value": 33.738 },
    // … the rest of the official table (48 currencies vs THB)
  ],
  disclaimer: '…'
}
```

### Table for a date

Paid plans. The official table for any date since 2001 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'thcustoms-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'THB' });
```

**Response:**

```javascript
{
  bank: 'thcustoms',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Paid plans. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'thcustoms-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'THB', from: '2026-01-01', to: '2026-11-01' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'thcustoms',
  source: 'USD',
  target: 'THB',
  from: '2026-01-01',
  to: '2026-11-01',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-01', rate: 33.3314, rate_type: 'export', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Thai Customs Department currently publishes rates covering **48 currencies** against the THB (as of the latest table):

🇦🇪 `AED` · 🇦🇺 `AUD` · 🇧🇩 `BDT` · 🇧🇭 `BHD` · 🇧🇳 `BND` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇨🇿 `CZK` · 🇩🇰 `DKK` · 🇪🇬 `EGP` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇭🇰 `HKD` · 🇭🇺 `HUF` · 🇮🇩 `IDR` · 🇮🇱 `ILS` · 🇮🇳 `INR` · 🇮🇶 `IQD` · 🇯🇴 `JOD` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇭 `KHR` · 🇰🇷 `KRW` · 🇰🇼 `KWD` · 🇱🇦 `LAK` · 🇱🇰 `LKR` · 🇲🇲 `MMK` · 🇲🇻 `MVR` · 🇲🇽 `MXN` · 🇲🇾 `MYR` · 🇳🇴 `NOK` · 🇳🇵 `NPR` · 🇳🇿 `NZD` · 🇴🇲 `OMR` · 🇵🇬 `PGK` · 🇵🇭 `PHP` · 🇵🇰 `PKR` · 🇵🇱 `PLN` · 🇶🇦 `QAR` · 🇷🇺 `RUB` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇹🇼 `TWD` · 🇺🇸 `USD` · 🇻🇳 `VND` · 🇿🇦 `ZAR`

## 🏛️ Source

The exchange rates the Thai Customs Department notifies for converting the foreign-currency value of goods into baht, with one rate for exports and one for imports per currency. They are the legal basis for computing customs duty and VAT on declarations, and a table normally stays in force for a whole calendar month.

- Publisher's own page: [Customs exchange rates (export and import)](https://www.customs.go.th/content_special.php?link=exch_search.php&lang=en&left_menu=nmenu_esevice_003) · [www.customs.go.th](https://www.customs.go.th/)
- Publication: every month; the exact schedule, freshness status and any current delay are on the [Thai Customs Department rates page](https://allratestoday.com/tax-authority-rates-api/thcustoms/)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- Thai Customs Department quotes **THB per 1 unit of foreign currency** (e.g. `base: "USD", quote: "THB"` means THB per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the tax authority's series a row belongs to (`export` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Thai Customs Department rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/thcustoms/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('thcustoms')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate thcustoms ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need a [paid plan](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Thai Customs Department does not print a pair directly, the API resolves it from the tax authority's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The tax authority printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via THB from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs a [paid plan](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Thai Customs Department |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'thcustoms-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('thcustoms-exchange-rate');

getRate('USD', 'THB', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once a month — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The tax authority's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Paid | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Paid | Daily series since 2001 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/thcustoms.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/thcustoms/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Thai Customs Department rates page](https://allratestoday.com/tax-authority-rates-api/thcustoms/) — live table, publication cadence, FAQ
- [All tax authority sources](https://allratestoday.com/tax-authority-rates-api/) · [Full list of 138 central banks and 66 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/thcustoms-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/thcustoms-exchange-rate)

## 📜 License

MIT
