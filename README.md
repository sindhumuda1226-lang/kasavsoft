# ShopPulse — a data-driven store admin built on Mazer

ShopPulse is a customised version of [Mazer](https://github.com/zuramai/mazer), the free MIT-licensed Bootstrap 5 admin template. It turns Mazer's static demo dashboard into an e-commerce operations admin. Every number, chart, table and notification comes from a `data.json` file or from REST endpoints, and you can switch between the two at runtime.

![Dashboard, light theme](docs/screenshots/dashboard-light.jpg)

| Dark theme | Orders | Mobile |
|---|---|---|
| ![Dark](docs/screenshots/dashboard-dark.jpg) | ![Orders](docs/screenshots/orders.jpg) | ![Mobile](docs/screenshots/mobile.jpg) |

---

## Contents

1. [Quick start](#quick-start)
2. [What changed (summary)](#what-changed-summary)
3. [Features](#features)
4. [Architecture and data flow](#architecture-and-data-flow)
5. [Data sources: data.json vs REST API](#data-sources-datajson-vs-rest-api)
6. [Theme customisation](#theme-customisation)
7. [File-by-file change log](#file-by-file-change-log)
8. [Testing and QA](#testing-and-qa)
9. [Known limitations and next steps](#known-limitations-and-next-steps)

---

## Quick start

Requirements: **Node 18+** (tested on Node 22) and Yarn 1 or npm.

```bash
git clone <your-fork-url> shoppulse && cd shoppulse
yarn install            # or: npm install

yarn dev                # http://localhost:5173  (uses data.json)
```

| Command | What it does |
|---|---|
| `yarn dev` | Vite dev server with hot reload |
| `yarn build` | Production build into `dist/` (static, deploy anywhere) |
| `yarn preview` | Serves the production build locally |
| `yarn api` | Starts the mock REST API on `http://localhost:3001` (json-server) |
| `yarn test` | Unit tests for the analytics and query logic (Node's built-in runner) |
| `yarn data` | Regenerates `data.json` from the seeded generator script |

**Try the REST mode:** run `yarn api` in one terminal and `yarn dev` in another. Then open
`http://localhost:5173/?api=rest`, or use the **data source** switcher in the top bar.

---

## What changed (summary)

| Area | Mazer (original) | ShopPulse (this fork) |
|---|---|---|
| Dashboard | Hard-coded "Profile Statistics" numbers and a hard-coded chart | KPIs, 4 charts, tables and lists all **derived from data** at runtime |
| Data | None (static HTML) | `data.json` (283 orders, 36 customers, 15 products) **or** REST endpoints |
| Pages | Template demo pages | New **Dashboard**, **Orders** (full CRUD-style list) and **Customers** pages. All original pages are still reachable. |
| Layout | Bare header with a burger button | New **ShopPulse layout** with a data-driven top bar: user, notifications and data-source switcher |
| Theme | Blue `#435ebe` | Teal brand driven by **one SCSS token** (`$brand-primary`), WCAG-AA contrast, dark mode included |
| Branding | Mazer logo and footer | New SVG logo and favicon, title and footer (Mazer credited, per the MIT licence) |
| Quality | — | Unit tests, loading skeletons, empty and error states, keyboard and ARIA support |

---

## Features

### Dashboard (`index.html`)
- **Reporting period switcher** (7D / 30D / 90D / 12M). KPIs and charts recompute instantly without refetching, and the choice is saved in the URL (`?range=90`).
- **KPI cards**: revenue, orders, average order value and active customers, each with a % change against the previous period of the same length. When there is no earlier data, the card says so instead of showing a misleading "+100%".
- **Revenue and orders combo chart** (ApexCharts). It groups by day, week or month depending on the range.
- **Sales by category** donut, calculated from line items so mixed-category orders split correctly.
- **Monthly target** radial gauge, with a linear projection and an on-track/behind indicator.
- **Recent orders** table that deep-links to the order detail (`orders.html?open=SP-1280`).
- **Inventory alerts** (low or out of stock), **top products** with share bars, and **orders by channel**.
- Charts **re-theme live** when Mazer's dark-mode toggle is flipped.

### Orders (`orders.html`)
- Server-style list with **search** (debounced), **status chips** with live counts, a **channel filter**, **sortable columns** (`aria-sort`) and **pagination** with ellipses.
- Every view is **in the URL** (`?q=priya&status=Shipped&sort=total&page=2`), so it can be shared and survives a reload.
- **Order detail modal** with customer, line items and totals, plus a **status update** (persisted).
- **Create order** form with Bootstrap validation, dynamic line items, out-of-stock products disabled, duplicate products merged, and a live subtotal/shipping/total (free shipping from $100).
- **CSV export** of the current filtered view, with proper CSV escaping.
- Rows can be opened with the keyboard (Enter or Space).

### Customers (`customers.html`)
- Card grid that joins each customer with **lifetime spend, order count and last order** (calculated from orders).
- Search, tier filter and sort (top spenders, most orders, recently active, name).
- "View orders" links to the Orders page, pre-filtered.

### App shell (all ShopPulse pages)
- The top bar shows the **current user** and **notifications** from the data, plus a **data-source switcher** (JSON or REST, with base URL) and a "reset demo data" button.
- A toast system built on the Bootstrap 5 Toast component.
- **Loading skeletons** (Bootstrap placeholders), **empty states** and **error states with retry** on every data-bound component.

---

## Architecture and data flow

```
src/
├─ layouts/shoppulse.html          ← new layout (extends Mazer's master.html)
├─ index.html / orders.html / customers.html
├─ assets/
│  ├─ static/data/data.json        ← sample dataset (single source of truth)
│  ├─ scss/shoppulse.scss          ← ShopPulse components (light and dark)
│  └─ js/shoppulse/
│     ├─ config.js                 ← runtime config (data source, base URL, latency)
│     ├─ shell.js                  ← top bar: user, notifications, source switcher
│     ├─ api/
│     │  ├─ index.js               ← picks the adapter → exports `api`
│     │  ├─ json-adapter.js        ← mock API over data.json (+ localStorage writes)
│     │  ├─ rest-adapter.js        ← HTTP client (json-server compatible contract)
│     │  └─ query.js               ← shared search/filter/sort/paginate logic
│     ├─ core/
│     │  ├─ analytics.js           ← PURE functions: KPIs, series, breakdowns
│     │  ├─ format.js              ← Intl currency/number/date formatting
│     │  ├─ dom.js                 ← escaping `html` template tag, render helpers
│     │  └─ ui.js                  ← KPI card, badges, pagination, toasts, chart theme
│     └─ pages/
│        ├─ dashboard.js
│        ├─ orders.js
│        └─ customers.js
scripts/
├─ generate-data.mjs               ← seeded, reproducible data generator
└─ start-api.mjs                   ← json-server mock API (writes to a scratch copy)
tests/analytics.test.mjs
```

**Flow:** page controller → `api` (adapter) → raw data → `core/analytics.js` (pure functions) → `core/ui.js` components → DOM.

Key design decisions:

- **One source of truth.** `data.json` stores only raw entities (orders, customers, products, categories). Every aggregate (KPIs, monthly revenue, category split, customer lifetime value) is *calculated*, so the numbers can never disagree with each other. A unit test checks that the revenue chart's total equals the revenue KPI.
- **Adapter pattern.** `JsonAdapter` and `RestAdapter` expose the same methods (`getMeta`, `listOrders`, `listCustomers`, `listProducts`, `getSnapshot`, `createOrder`, `updateOrderStatus`, `reset`). They return the same `{ items, total, page, pageSize }` shape, so pages don't know or care which one is active.
- **Deterministic "now".** Analytics use `meta.generatedAt` as the reference date, so the sample data still looks right whenever the project is opened.
- **Safe rendering.** All markup goes through an `html` tagged template that escapes interpolated values by default, so data can't inject HTML.
- **No framework, ES modules.** Vanilla ES2020+ modules are bundled by Mazer's existing Vite build. Third-party libraries already shipped with Mazer (Bootstrap 5 JS, ApexCharts, Bootstrap Icons) are reused rather than adding new ones.
- **Race-safe lists.** The Orders page tags each request with a sequence number and ignores stale responses when you type quickly.

---

## Data sources: data.json vs REST API

### 1. `data.json` (default)
File: [`src/assets/static/data/data.json`](src/assets/static/data/data.json)

```jsonc
{
  "meta":       { "store": "ShopPulse", "currency": "USD", "locale": "en-US",
                  "generatedAt": "2026-12-10T23:59:00.000Z", "monthlyRevenueTarget": 9500 },
  "user":       { "name": "Riya Kapoor", "role": "Store Manager", "avatar": "…" },
  "categories": [{ "id": "audio", "name": "Audio", "color": "#0d9488" }, …],
  "products":   [{ "id": "P-001", "sku": "SP-AUD-001", "name": "…", "category": "audio", "price": 89, "stock": 97 }, …],
  "customers":  [{ "id": "C-001", "name": "…", "email": "…", "city": "…", "country": "IN", "tier": "Gold", … }, …],
  "orders":     [{ "id": "SP-1001", "customerId": "C-014", "date": "2026-01-03T…Z", "channel": "Web",
                   "status": "Delivered", "items": [{ "productId": "P-003", "qty": 1, "unitPrice": 129 }],
                   "shipping": 0, "total": 129 }, …],
  "activity":   [{ "type": "order", "text": "New order SP-1283 received", "time": "…" }, …]
}
```

- Reads are fetched once and cached, with a small artificial delay (`?latency=0` turns it off) so the loading states are visible.
- Writes (new orders, status changes) are saved as an overrides patch in `localStorage` and merged on top. The demo therefore behaves like a backend across reloads, and **Reset demo data** clears it.
- Changing `meta.currency` or `meta.locale` (for example `"INR"` / `"en-IN"`) reformats every amount and date with no code change.
- `yarn data` regenerates the file from a **seeded** generator, so the output is reproducible.

### 2. REST endpoints
`yarn api` starts json-server against a **scratch copy** of `data.json` (`.api-db.json`, git-ignored), so writes never touch the committed file. Use `yarn api -- --fresh` to start again from the original data.

| Method | Endpoint | Used for |
|---|---|---|
| GET | `/meta`, `/user`, `/categories`, `/products`, `/activity` | shell, analytics |
| GET | `/customers?q=&_sort=&_order=&_page=&_limit=` | customers |
| GET | `/orders?q=&status=&channel=&_sort=&_order=&_page=&_limit=&_expand=customer` | orders list (`X-Total-Count` header) |
| POST | `/orders` | create order |
| PATCH | `/orders/:id` `{ "status": "Shipped" }` | update status |

To point at another backend that implements the same contract, either:
- open `?api=rest&baseUrl=https://your-api.example.com`, or
- use the top-bar **data source** menu (saved in `localStorage`).

If the API can't be reached, each component shows an error state with a **Try again** button.

---

## Theme customisation

The whole palette comes from **two tokens** in [`src/assets/scss/_variables.scss`](src/assets/scss/_variables.scss):

```scss
$brand-primary: #0f766e !default;   // teal-700: white text on it passes WCAG AA (≈5.4:1)
$brand-ink:     #1e293b !default;   // sidebar/link text
```

Bootstrap's `$primary`, the `primary-*-subtle` scales, Mazer's alerts, sidebar hover, auth-page gradient, SweetAlert buttons and the **dark theme** (`themes/dark/_variables-dark.scss`) all derive from these tokens, so changing one value re-skins every page, including the original Mazer demo pages. ShopPulse-only components live in `src/assets/scss/shoppulse.scss`. They use CSS custom properties (`--sp-surface`, `--sp-border`, …) that switch under `[data-bs-theme="dark"]`.

---

## File-by-file change log

**Modified Mazer files**

| File | Change |
|---|---|
| `src/layouts/master.html` | Wrapped the header in `{% block header %}` so layouts can replace it. The default output is unchanged. |
| `src/assets/scss/_variables.scss` | Added `$brand-primary` and `$brand-ink`; pointed `$primary`, subtle scales, alerts, sidebar, auth and error page colours at them |
| `src/assets/scss/themes/dark/_variables-dark.scss` | Dark-mode primary text, subtle colours, alerts and list-group now follow the brand token |
| `src/sidebar-items.json` | New "Store" section (Dashboard, Orders, Customers) and a "Mazer template reference" section |
| `src/index.html` | Replaced with the data-driven ShopPulse dashboard |
| `src/partials/footer.html` | ShopPulse footer that credits Mazer |
| `src/assets/static/images/logo/{logo,favicon}.svg` | New ShopPulse logo |
| `vite.config.js` | `web_title` → "ShopPulse Admin" |
| `package.json` | Scripts `api`, `data`, `test`, `dev:rest`; dev dependency `json-server@0.17.4` |
| `README.md` | This file (the original is kept at `docs/MAZER_README.md`) |

**Added files**

| File | Purpose |
|---|---|
| `src/template-dashboard.html` | The original Mazer dashboard, kept for side-by-side comparison |
| `src/layouts/shoppulse.html` | ShopPulse layout and top bar |
| `src/orders.html`, `src/customers.html` | New pages |
| `src/assets/js/shoppulse/**` | Data layer, analytics, UI components, page controllers (see Architecture) |
| `src/assets/scss/shoppulse.scss` | ShopPulse component styles |
| `src/assets/static/data/data.json` | Sample dataset |
| `scripts/generate-data.mjs`, `scripts/start-api.mjs` | Data generator and mock API |
| `tests/analytics.test.mjs` | Unit tests |
| `docs/screenshots/*` | Screenshots used in this README |

---

## Testing and QA

```bash
yarn test
```
Seven unit tests cover: % change edge cases, KPI windows (cancelled orders count as orders but not as revenue), series granularity, a check that the **revenue chart total equals the revenue KPI**, category split, the month-to-date projection, the list query engine, and **referential integrity of `data.json`** (every order points to a real customer and product, and its total equals the line items plus shipping).

Manual and automated browser checks (headless Chrome, production build):
- Dashboard renders all components; switching range updates KPIs and charts and the URL; dark-mode toggle re-themes the charts.
- Orders: search, status chips, sort, pagination, deep link, status update (persists after reload), create order (validation blocks an empty submit; the new order appears first), and CSV export (284 rows + header).
- Customers: search, tier filter and sort.
- REST mode against `yarn api`: list, filter, `X-Total-Count` pagination and PATCH status all work, and the "API down" error state appears with a retry button.
- 390 px mobile viewport: no horizontal page overflow; tables scroll inside `.table-responsive`.
- No console errors in any flow.

---

## Known limitations and next steps

- **Authentication** is out of scope. The auth pages are Mazer's static demos, and the user comes from `data.json`.
- In REST mode, **analytics load the full order list** (`getSnapshot`). A production backend would expose pre-aggregated endpoints (for example `/stats?range=30`); the adapter interface makes that a single-method change.
- In REST mode, search on the Orders page uses json-server's full-text `q`, which doesn't search the joined customer name the way JSON mode does.
- Possible next steps: product/inventory CRUD, date-range picker (flatpickr is already bundled with Mazer), i18n of UI strings, and Playwright end-to-end tests in CI.

---

## Credits and licence

Built on **[Mazer](https://github.com/zuramai/mazer)** by Saugi ([zuramai](https://github.com/zuramai)), MIT licence. The original licence is kept in [`LICENSE`](LICENSE).
Avatars are Mazer's bundled sample images. All names, emails and orders in `data.json` are fictional.
My assignment for KeshavSoft
