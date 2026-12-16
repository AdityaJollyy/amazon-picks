# Amazon Picks

A quick-commerce storefront where you describe what you need ("movie night for 4", "fever and headache") and AI on Amazon Bedrock builds a ready-to-checkout cart from what's in stock in your delivery zone.

Built as a prototype for Amazon HackOn 6.0.

## What it does

Most quick-commerce apps make you search and scroll item by item. Amazon Picks keeps the normal storefront (categories, search, product pages, cart, checkout, orders) and adds two AI features on top:

- **Quick Mode:** type a plan in plain words, pick how many people it's for, and get one curated cart with a short reason for every item. You can change quantities or remove lines before adding everything to the cart.
- **Ready to restock:** the home page looks at your past orders, works out how often you buy each item, and suggests the ones that are due. You can reorder, skip or snooze each one.

## Features

- **Amazon-style storefront:** home page with deals and category rows, category pages with sorting, keyword search, product pages with per-zone stock and delivery time, cart, checkout and order history.
- **Delivery zones:** five Delhi zones, each with its own stock levels and ETA per product. Orders check stock in the chosen zone and decrement it inside a database transaction.
- **Quick Mode cart builder:** a three-step pipeline (expand the request, retrieve candidates, curate the cart) described below.
- **Hybrid retrieval:** keyword matching plus vector similarity over Titan embeddings stored in Postgres with pgvector, blended with a precomputed product rank.
- **Vibe detection:** the model tags each request as `medical`, `party`, `emergency` or `casual`, and the Quick Mode results screen changes its colours and heading to match.
- **Predictive restock:** reorder intervals are learned from order history (items bought at least twice) and stored per user and product.
- **Price snapshots:** order items store the name and price at the time of purchase, so later price changes don't rewrite old orders.

## Tech stack

| Layer | Tech |
| --- | --- |
| Frontend | React 19, Vite 8, TypeScript, React Router 7, Tailwind CSS v4, framer-motion |
| Backend | Node.js, Express 5, TypeScript (ESM), tsx |
| Database | PostgreSQL with the pgvector extension, Prisma 7 (`prisma-client` generator, `pg` driver adapter) |
| AI | Amazon Bedrock via `@aws-sdk/client-bedrock-runtime`: Converse API for generation, Titan Text Embeddings v2 (1024 dimensions) |
| Seed data | A Zepto product spreadsheet read with `xlsx` |

## How it works

```mermaid
flowchart LR
  UI[React storefront] -->|REST /api/v1| API[Express API]
  API --> DB[(Postgres + pgvector)]
  API -->|Converse| LLM[Bedrock generation model]
  API -->|Titan v2 embeddings| EMB[Bedrock embedding model]
```

### Quick Mode pipeline (`POST /api/v1/ai/quick-cart`)

1. **Expand:** the model reads the request, the group size and the current time of day in Delhi, and returns a vibe, a one-line summary and 5 to 10 generic search phrases limited to the categories that exist in the catalogue.
2. **Retrieve:** each phrase runs through hybrid retrieval (6 results per phrase). Results are merged and de-duplicated into a pool of at most 30 products that are in stock in the user's zone.
3. **Curate:** the model picks 5 to 10 products from that pool, with a quantity and a short "why" for each, and lists anything it couldn't find.
4. **Server checks:** the backend drops IDs that weren't in the pool, keeps only one product of each type, clamps quantities to 12 and to the zone's stock, and computes the total.

### Hybrid retrieval

For a search phrase, the backend:

- tokenises it (dropping stopwords and unit words like "ml" or "pack") and runs a whole-word regex match on product name, brand and tags;
- embeds the phrase with Titan v2 and takes the 80 nearest products by cosine distance;
- keeps keyword hits, plus semantic matches with similarity of at least 0.25;
- gives products that match every token a similarity floor of 0.85;
- returns only products in stock in the requested zone, ordered by similarity and then `rankScore`.

The storefront search bar does not use this. It is a plain case-insensitive "name contains" filter on `GET /products?search=`, which keeps normal search fast and predictable.

### Product ranking

`npm run rank` writes `rankScore` for every product:

```
rankScore = 0.5 × (rating / 5) + 0.3 × log-normalised review count + 0.2 × (popularity / max popularity)
```

### Restock suggestions

On every `GET /restock`, the backend looks at the demo user's non-cancelled orders. For each product bought at least twice it computes the average gap between purchases (clamped to 2 to 90 days) and the average quantity. An item is due when the last purchase plus that interval has passed and it isn't snoozed. Skip resets the clock to now. Snooze hides it for 1 to 365 days (the UI offers 3, 7 and 14).

## API

All routes are under `/api/v1` and return `{ statusCode, data, message, success }`.

| Method | Route | What it does |
| --- | --- | --- |
| GET | `/health` | Health check with product, zone and order counts |
| GET | `/products` | List products. Query: `page`, `limit` (max 100), `categorySlug`, `zoneCode`, `search` |
| GET | `/products/:id` | One product with stock and ETA in every zone |
| GET | `/categories` | All categories |
| GET | `/zones` | All delivery zones |
| GET | `/ai/ping` | Calls Bedrock generation and embeddings once to check the setup |
| GET | `/ai/retrieve` | Debug view of hybrid retrieval. Query: `q`, `zoneCode`, `limit` (1 to 50) |
| POST | `/ai/quick-cart` | Build a cart. Body: `{ intent, groupSize (1 to 20), zoneCode }` |
| POST | `/ai/chat` | Stateless shopping chat that returns a reply and an optional shopping list. Body: `{ messages, zoneCode }` |
| POST | `/orders` | Place an order. Body: `{ items: [{ productId, quantity }], zoneCode }`. Returns 409 if stock is short |
| GET | `/orders` | The demo user's orders, newest first |
| GET | `/orders/:id` | One order |
| GET | `/restock` | Items that are due for restock |
| POST | `/restock/:productId/reorder` | Returns the suggested quantity and the product's stock and ETA in the user's zone |
| POST | `/restock/:productId/skip` | Resets the restock clock for that item |
| POST | `/restock/:productId/snooze` | Hides the item. Body: `{ days }` (1 to 365) |

`/ai/chat` is built on the backend, but the frontend doesn't call it yet.

## Project structure

```
amazon-picks/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma          # User, Zone, Category, Product, ZoneStock, Order, OrderItem, RestockState
│   │   ├── migrations/            # includes CREATE EXTENSION vector
│   │   └── seed.ts                # builds the catalogue from the Zepto spreadsheet
│   ├── prisma.config.ts           # Prisma 7 config (database URL lives here)
│   └── src/
│       ├── server.ts, app.ts
│       ├── config/                # env, Prisma client, Bedrock client (generate + embed)
│       ├── routes/                # mounts every module under /api/v1
│       ├── modules/               # health, products, categories, zones, ai, orders, restock
│       ├── features/ai/           # retrieve, quickCart and chat services + prompt templates
│       ├── scripts/               # embedProducts.ts, rankProducts.ts
│       ├── middlewares/           # 404 and error handlers
│       └── utils/                 # ApiError, ApiResponse, asyncHandler
└── frontend/
    └── src/
        ├── api/                   # apiClient + typed wrappers per feature
        ├── components/            # layout (Header, CategoryNav, RootLayout) and ui
        ├── features/              # ai (Quick Mode), cart, products, restock, toast, zone
        ├── hooks/useAsync.ts
        ├── lib/                   # ApiError, ApiResponse, cn
        ├── pages/                 # Home, Category, Product, Cart, Checkout, OrderSuccess, Orders
        └── router.tsx
```

## Getting started

### Prerequisites

- Node.js 20 or newer
- A PostgreSQL database where the `vector` extension can be enabled (the `.env.example` assumes Neon, which supports it)
- Amazon Bedrock access with a generation model that supports the Converse API and `amazon.titan-embed-text-v2:0`
- The Zepto product spreadsheet saved as `zepto dataset.xlsx` in the repo root (see the note below)

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env        # on Windows: copy .env.example .env
```

Fill in `backend/.env` (see [Environment variables](#environment-variables)), then:

```bash
npm run migrate             # creates the tables and enables pgvector
npm run prisma:generate     # generates the Prisma client into src/generated/prisma
npm run seed                # needs "zepto dataset.xlsx" in the repo root
npm run embed -- --all      # writes Titan embeddings for every product
npm run rank                # writes rankScore for every product
npm run dev                 # http://localhost:5000
```

Check the setup:

- `GET http://localhost:5000/api/v1/health` should show product, zone and order counts.
- `GET http://localhost:5000/api/v1/ai/ping` should return a generated reply and an embedding length of 1024.

### 2. Frontend

There is no `.env.example` in `frontend/`, so create `frontend/.env` yourself:

```ini
VITE_API_URL=http://localhost:5000/api/v1
```

Then:

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

The app throws on start if `VITE_API_URL` is missing.

### About the seed data

`prisma/seed.ts` reads `zepto dataset.xlsx` from the repo root, but that file is not committed. On a fresh clone `npm run seed` fails until you add it. The seed expects these columns on every sheet: `Name`, `Price`, `Original Price`, `Ratings`, `Review`, `Quantity`, `Status`, `Category`, `Sub-Category`, `Image`.

From that file the seed:

- keeps rows with `Status` = `Available`, de-duplicates by name (keeping the cheaper one) and keeps the top 100 products per category by review count;
- creates five Delhi zones (CP, SKT, HKS, DWK, RHN) but **only stocks Connaught Place (CP)**, with 20 to 80 units and an 8 to 16 minute ETA per product;
- creates one demo user, Aarav Sharma, with CP as the default zone;
- creates up to 8 past orders spread over the last eight weeks, so the restock section has something to show.

The seed wipes all existing data before it runs. After any reseed, run `npm run embed -- --all` and `npm run rank` again, or Quick Mode will have no embeddings to search.

## Environment variables

### `backend/.env`

| Name | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | Postgres connection string. With Neon, use the direct (non-pooled) string, because pooled connections break Prisma migrations |
| `PORT` | No | API port, defaults to `5000` |
| `NODE_ENV` | No | Defaults to `development` |
| `AWS_BEARER_TOKEN_BEDROCK` | Yes | Bedrock API key. The AWS SDK reads it from the environment |
| `BEDROCK_REGION` | No | Bedrock region, defaults to `us-east-1` |
| `BEDROCK_MODEL_ID` | Yes | Generation model ID used through Converse. `.env.example` sets `us.amazon.nova-pro-v1:0` |
| `BEDROCK_EMBED_MODEL_ID` | Yes | Embedding model ID, `amazon.titan-embed-text-v2:0` |

### `frontend/.env`

| Name | Required | Description |
| --- | --- | --- |
| `VITE_API_URL` | Yes | Base URL of the API, including `/api/v1` |

## Scripts

### Backend (`backend/`)

| Script | What it does |
| --- | --- |
| `npm run dev` | Starts the API with `tsx watch` |
| `npm run build` | Generates the Prisma client and compiles TypeScript to `dist/` |
| `npm start` | Runs the compiled server from `dist/src/server.js` |
| `npm run migrate` | `prisma migrate dev` |
| `npm run prisma:generate` | `prisma generate` |
| `npm run seed` | Loads the spreadsheet into the database |
| `npm run embed` | Embeds products that don't have an embedding yet. Add `-- --all` to redo every product |
| `npm run rank` | Recomputes `rankScore` for every product |
| `npm run db:reset` | Resets the database, re-applies migrations and reseeds |
| `npm run studio` | Opens Prisma Studio |

### Frontend (`frontend/`)

| Script | What it does |
| --- | --- |
| `npm run dev` | Vite dev server |
| `npm run build` | Type-checks and builds to `dist/` |
| `npm run lint` | ESLint |
| `npm run preview` | Serves the production build |

## Good to know

This is a hackathon prototype, so a few things are deliberately simple:

- **No login.** Every request acts as the first user in the database, the seeded Aarav Sharma. The checkout address is fixed text.
- **No real payments.** The UPI, card and cash-on-delivery options on the checkout page are for show; placing an order only records it.
- **CORS is open** to every origin.
- **Only the CP zone has stock** after seeding. The app starts in CP. Switch to another zone and product lists come back empty.
- **The cart lives in `localStorage`** in the browser, not on the server.
- **`npm run embed` and `npm run rank` are manual.** Nothing schedules them.
- **No automated tests** are included.
