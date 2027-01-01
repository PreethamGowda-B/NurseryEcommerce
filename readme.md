# Sheeneeka Nursery | Commerce platform

A full-stack plant nursery commerce application with a customer storefront, a separate administration interface, and a shared TypeScript API. It models the lifecycle from plant discovery and checkout to order fulfilment and inventory management.

[Public storefront](https://nursery-ecommerce.vercel.app)

**Repository status:** The storefront, admin console and backend are implemented in source. Payment, storage, deployment and real-time behaviour depend on environment configuration; this README does not certify a production transaction.

## What the platform does

| Customer storefront | Administration |
| --- | --- |
| Browse and filter the plant catalogue; view plant care information and product images | Manage products, categories, pricing and publication |
| Register, sign in and maintain delivery addresses | Review orders and update fulfilment status |
| Maintain a cart, check out and track orders | Manage stock movements, low-stock thresholds and inventory history |
| Start Razorpay checkout or select cash on delivery | View operational dashboard and order records |
| Retrieve order invoices and receive server-sent updates | Upload catalogue images and receive server-sent updates |

The customer experience combines a React shopping flow with animated botanical scenes and responsive product views. The API owns persistence, validation and transaction logic instead of relying on browser-calculated totals.

## Architecture

```mermaid
flowchart LR
    Store["Customer SPA (port 3000)"] -->|REST + credentials| API["Express API (port 8080)"]
    Admin["Admin SPA (port 3001)"] -->|REST + admin checks| API
    API --> Validation["Auth, roles, validation, rate limits"]
    Validation --> Services["Catalogue, cart, orders, payments, inventory"]
    Services -->|Prisma| DB[("PostgreSQL")]
    Services --> Gateway["Razorpay"]
    Gateway -->|Signed webhook| API
    Services --> Storage["Supabase storage"]
    API -.->|SSE| Store
    API -.->|SSE| Admin
```

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query, Axios and Zustand; Three.js, React Three Fiber and GSAP for the botanical experience.
- **Admin:** separate React/Vite build, role-aware navigation, TanStack Query and Axios.
- **Backend:** Node.js, Express, TypeScript, Prisma 5, PostgreSQL, Zod and Winston.
- **Integrations:** Razorpay, Supabase Storage, PDFKit (invoices) and server-sent events (SSE).

## Repository layout

```text
.
├── src/                      Customer storefront
│   ├── components/           Product and visual components
│   ├── features/cart/        Browser cart state
│   ├── hooks/                API and SSE integration
│   └── pages/                Catalogue, checkout and account screens
├── admin/                    Independent admin SPA
│   └── src/pages/            Dashboard, products, orders, inventory
├── backend/
│   ├── prisma/               Schema, migrations and local seed
│   └── src/
│       ├── routes/           Customer and admin routes
│       ├── middleware/       Authentication, permissions, validation
│       ├── schemas/          Request schemas
│       └── services/         Business rules and data access
└── package.json              Storefront scripts and dependencies
```

## Local development

Use a supported Node.js release compatible with the locked dependencies (Node 22 recommended), npm, and a dedicated local PostgreSQL database. Run the three projects in separate terminals.

**1. API** — from the repository root:

```bash
cd backend
npm ci
cp .env.example .env
# Configure the local database URL and fresh development secrets in .env.
npm run prisma:generate
npx prisma migrate deploy
npm run dev
```

The default API port is `8080`. A read-only health check is available at [http://localhost:8080/api/health](http://localhost:8080/api/health).

**2. Storefront** — from the repository root:

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

**3. Standalone admin** — from the repository root:

```bash
cd admin
npm ci
npm run dev
```

Open [http://localhost:3001](http://localhost:3001).

For both Vite applications, set `VITE_API_URL=http://localhost:8080` in their local environment files to explicitly target the local API. Do not append `/api`; the Axios client does that.

### Server configuration

The checked-in [environment example](backend/.env.example) documents the base configuration. Supply fresh values in `backend/.env` rather than committing secrets.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Dedicated PostgreSQL connection string |
| `NODE_ENV`, `PORT` | Runtime mode and API port |
| `FRONTEND_URL`, `ADMIN_URL` | Explicit customer and admin origins |
| `JWT_SECRET`, `COOKIE_SECRET` | Application signing secrets |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | Test-mode payment credentials and webhook validation |
| `SUPABASE_URL`, `SUPABASE_SERVICE_KEY` | Server-side media upload integration |
| `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD` | Explicit disposable development administrator (if seeding) |

Seeding changes database contents. If local test data is required, review the seed first, configure fresh credentials, and run `npm run prisma:seed` **only against a disposable database**. The configured production start lifecycle also invokes the seed; review that lifecycle before deployment.

## API overview

Routes are mounted beneath `/api` unless stated otherwise. See [the app router](backend/src/app.ts) and [route implementations](backend/src/routes) for full request/response contracts.

| Endpoint or group | Purpose |
| --- | --- |
| `GET /api/health` | Health check |
| `POST /api/auth/register`, `/api/auth/login`, `/api/auth/logout`; `GET /api/auth/me` | Customer authentication and session state |
| `GET /api/categories`, `/api/products`, `/api/products/:slug` | Public catalogue |
| `/api/cart`, `/api/cart/items`, `/api/cart/merge` | Cart CRUD and merge |
| `/api/account/profile`, `/api/account/addresses` | Account and address operations |
| `POST /api/orders`, `GET /api/orders/:orderNumber` | Order creation and detail |
| `GET /api/orders/:orderNumber/invoice` | PDF invoice access |
| `POST /api/payments/razorpay/create`, `/api/payments/razorpay/verify`, `/api/payments/razorpay/webhook` | Gateway order creation and signature-checked payment flow |
| `POST /api/payments/cod/confirm` | Cash-on-delivery confirmation |
| `GET /api/sse/customer`, `/api/sse/admin` | Customer/admin event channels |
| `/api/admin/products`, `/api/admin/categories`, `/api/admin/orders`, `/api/admin/inventory`, `/api/admin/dashboard`, `/api/admin/users` | Administration |

The payment service derives gateway amounts from stored order totals, verifies signatures, and updates relevant records within transactions. These controls are implemented in code; verify settlement and webhook behaviour using authorized sandbox credentials before relying on them.

## Validation and deployment

Build each application independently:

```bash
npm run build                # storefront root
(cd admin && npm run build)  # admin SPA
(cd backend && npm run build) # Prisma generation + TypeScript compilation
```

The backend includes integration and Puppeteer-based acceptance scripts under `backend/src/test*E2E.ts`. Some target deployed environments and can exercise operational workflows; inspect and adapt them to an isolated test database and sandbox gateway before execution. There is no consolidated `npm test` script in the current manifests.

The [storefront Vercel configuration](vercel.json) and [admin Vercel configuration](admin/vercel.json) provide SPA route rewrites. Deploy them as separate projects (root and `admin/`) with the intended API origin. Deploy the API from `backend/` to a Node.js service, supply private runtime configuration, apply reviewed migrations and verify health, order, sandbox payment and SSE behaviour before promotion. Deployment names in source are not a guarantee of current deployment status.

## Engineering considerations

- Passwords are hashed with bcrypt; JWT authentication, role checks, request validation, Helmet and rate limiting appear in the API.
- Both clients use credentialed requests and a bearer fallback. Review cookie/session policy, browser token exposure and exact production CORS origins before external rollout.
- Keep external provider keys and custom credentials outside Git. Review setup utilities and screenshots before publishing; use only synthetic customer and admin data for validation.
- Keep payment and order state server-controlled; test duplicate submissions, provider retries and webhook failure cases against isolated data.

## Author

[Preetham Gowda B](https://github.com/PreethamGowda-B)
