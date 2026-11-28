# KisanSetu Codebase Guide

A practical map of the KisanSetu application: what it does, how requests move through it, where each feature lives, and which parts currently use the backend versus sample/local data. This guide describes the code currently in this repository; it is not a claim that every feature is production-ready or connected to a live external service.

## 1. What this project is

KisanSetu is an agricultural trading platform for farmers, buyers, logistics providers, and FPOs. The repository contains three main pieces:

1. **Web frontend:** React + TypeScript, built and served by Vite.
2. **API backend:** Python + FastAPI, with PostgreSQL access, in-memory/sample data, and prediction/chat modules.
3. **Android wrapper:** Capacitor packages the built web frontend as an Android app.

The frontend calls the API through `src/services/api.ts`. The API is rooted at `/api`; its OpenAPI UI is available at `/docs` when the backend is running.

## 2. Start here: important files

| File | What it does |
|---|---|
| `src/main.tsx` | Browser entry point; mounts React, `AppProvider`, and global CSS. |
| `src/App.tsx` | Top-level role-based navigation, dashboard selection, and global modals. |
| `src/context/AppContext.tsx` | Shared client state, authentication flow, selected role/language/crop/mandi, sample orders and notifications. |
| `src/services/api.ts` | Central frontend HTTP client; reads `VITE_API_BASE_URL` and attaches bearer tokens for protected routes. |
| `src/types/index.ts` | Frontend TypeScript models for users, crops, mandis, buyers, orders, payments, and dispatch. |
| `src/data/mockData.ts`, `src/data/mockUsers.ts` | Sample UI data and demo accounts; some flows persist locally in browser storage. |
| `src/utils/translations.ts` | Translation strings used by the UI. |
| `backend/main.py` | Creates the FastAPI application, adds CORS, registers API routers, and initializes the database schema on startup. |
| `backend/database.py` | PostgreSQL connection configuration and `initialize_auth_schema()` table/index creation. |
| `backend/auth.py` | Authentication/token helpers used by backend routes. |
| `backend/models.py` | Pydantic request/response models and validation. |
| `backend/data_store.py` | In-memory sample commodities, mandis, buyers, orders, and forecast points. |
| `backend/ml_engine.py` | Net-realization ranking and price advisory calculations. |
| `backend/routers/` | Feature-specific FastAPI endpoints (see section 5). |
| `backend/migrations/` | SQL migrations for selected later schema additions. |
| `data/` | CSV inputs, processed price history, and serialized trained model files. |
| `android/` | Native Android Studio project generated/configured for Capacitor. |
| `capacitor.config.ts` | Android app ID/name and web build directory (`dist`). |
| `package.json` | Frontend scripts and JavaScript dependencies. |
| `backend/requirements.txt` | Python backend dependencies. |

## 3. How a request moves through the app

### Frontend boot

`src/main.tsx` mounts `<AppProvider><App /></AppProvider>`. `App.tsx` reads shared state and renders the dashboard for the selected role. Feature UI is split into components under `src/components/`, grouped by role or feature (farmer, buyer, payments, quality, support, negotiation, and shared navigation).

### Frontend to API

`src/services/api.ts` builds requests from `VITE_API_BASE_URL`, defaulting to `http://127.0.0.1:8000/api`. `protectedRequest()` sends `Authorization: Bearer <token>`; `authRequest()` handles authentication endpoints. The API client has a mixture of authenticated operations and public reads, and some older methods deliberately return `null` after a failed request so UI code can fall back to local/sample data.

### Backend request

`backend/main.py` includes each feature router under `/api`. Routers validate input using Pydantic models, apply authentication/role helpers where implemented, and then use either PostgreSQL (`get_connection()` from `backend/database.py`) or the in-memory `db` from `backend/data_store.py`, depending on the feature.

### Android packaging

Vite builds the web app into `dist`. Capacitor uses `webDir: 'dist'`, then synchronizes the web assets into the native Android project. The Android shell is not a separate React implementation; most application UI is the same web frontend.

## 4. Frontend feature map

- **App shell and role routing:** `src/App.tsx`, `src/components/common/Navbar.tsx`, `src/context/AppContext.tsx`.
- **Sign-in and registration:** `src/components/auth/AuthModal.tsx`, backed by `KisanSetuApi.login/register/me` and backend `routers/auth.py`.
- **Farmer dashboard and selling:** `src/components/farmer/FarmerDashboard.tsx`, `FarmerOrdersList.tsx`, `DemandMarketplace.tsx`, `MarketBuyersView.tsx`, and related order/market cards.
- **Buyer dashboard and demand workflow:** `src/components/buyer/BuyerDashboard.tsx`, `BuyerDemandWorkflow.tsx`.
- **Logistics and tracking:** `src/components/buyer/LogisticsDashboard.tsx`, `TransportApprovalSection.tsx`, and farmer shipment components/modals.
- **FPO dashboard:** `src/components/fpo/FpoDashboard.tsx`.
- **Price intelligence:** `PriceIntelligenceCard.tsx`, `SmartMarketPredictor.tsx`, `MaxProfitOptimizerCard.tsx`.
- **AI assistance:** `KisanSetuAssistant.tsx` calls the backend chat endpoint; it is an agricultural user assistant, not a repository-code chatbot.
- **Quality assessment and storage:** `src/components/quality/AiQualityAssessorModal.tsx`, `StorageFinderModal.tsx`.
- **Negotiation, payment, and support:** `src/components/negotiation/NegotiationPanel.tsx`, `src/components/payments/`, and `src/components/support/SupportModule.tsx`.
- **Styling:** `src/index.css`, `src/App.css`, Tailwind/PostCSS configuration, and component class names.

## 5. Backend router and endpoint map

Every router below is mounted under `/api` by `backend/main.py`.

| Router | Main responsibilities and route families |
|---|---|
| `auth.py` | `/auth/register`, `/auth/login`, `/auth/me`, role checks. |
| `commodities.py` | `/commodities` and `/commodities/{crop_id}`. |
| `mandis.py` | `/mandis`, `/mandis/{mandi_id}`, and `/buyers`. |
| `predictions.py` | `/predict/realization` and `/predict/forecast/{crop_id}`. |
| `orders.py` | Legacy/sample order routes: `/orders`, `/orders/proposal`, `/orders/direct-po`, accept/counter/reject/dispatch/settle; database-backed `/orders/my-orders` and `/orders/real-deals`. |
| `demands.py` | Buyer demand and farmer offer routes: demands, direct requests, deals, offer creation, negotiation history, accept/reject/counter actions. It also defines an offer router mounted at `/api`. |
| `logistics.py` | Available deals, buyer/farmer/provider shipment views, accepting providers, assigning vehicles, dispatch/location updates, delivery state transitions, and freight-payment requests/decisions. |
| `payments.py` | Deal payment listing and secure/pay/release operations. |
| `communities.py` | Community creation/list/details, farmer membership, leave, and leadership transfer. |
| `support.py` | Support tickets, trade issues, and feedback. |
| `admin.py` | Admin dashboard, market prices, issues, feedback, support, and activity summaries. |
| `chat.py` | Authenticated agricultural assistant endpoint at `/chat`; contains intent/routing and response logic. |
| `farmers.py` | Farmer lookup route exists, but this router is not currently included in `backend/main.py`. |

The API root (`/`) and health endpoint (`/api/health`) are defined directly in `backend/main.py`.

## 6. Main business workflows

### Buyer demand → farmer offer → trade deal

1. Buyer creates a demand via `POST /api/demands`.
2. Farmer browses demands and sends an offer via `POST /api/demands/{demand_id}/offers`.
3. Buyer and farmer negotiate by accepting, rejecting, or countering an offer; negotiation history is exposed for offers.
4. An accepted offer/direct request can create a `trade_deals` record.
5. Deal views use endpoints such as `/api/demands/deals` and `/api/orders/my-orders`.

### Deal → logistics → delivery

1. Logistics providers view available deals and accept/are approved for a shipment.
2. Provider assigns vehicle details and dispatches the shipment.
3. Shipment state advances through dispatch, transit, delivered, and buyer completion operations.
4. Freight payment has request/approve/reject/pay endpoints under `/api/logistics/shipments/{deal_id}/...`.

### Payment

`backend/routers/payments.py` exposes backend-authoritative deal payment states. The repository describes an internal escrow/sandbox flow; do not assume this is a live bank or payment-provider integration without checking the actual deployment configuration and implementation.

### Market intelligence

The prediction router delegates realization/forecast work to `backend/ml_engine.py`. The current engine uses values from the in-memory `backend.data_store.db` for market rankings and forecast advisory. Historical CSV files, training/preparation scripts, and `.pkl` models exist under `data/` and `backend/`, but their presence alone does not mean every API request loads a trained model or live market data.

## 7. Data and persistence: what is real vs sample

This is important when reading or testing the project:

- **PostgreSQL-backed areas:** user profiles/authentication, demands/offers/deals, shipments, payment records, communities, support records, and related data are represented in `backend/database.py` and feature routers. Exact behavior depends on each route.
- **In-memory backend sample data:** `backend/data_store.py` defines commodities, mandis, verified buyers, example orders, and forecast points. This data resets when the backend process restarts.
- **Frontend sample/local state:** `src/data/` supplies demo fixtures. `AppContext.tsx` stores some users/orders and the access token in `localStorage`; its legacy order actions update local state and are distinct from database-backed API workflows.
- **Fallback behavior:** a number of public reads in `src/services/api.ts` catch request errors and return `null`; components may then use sample data. A screen showing values does not, by itself, prove they came from PostgreSQL or an external live feed.
- **External services:** the repository has market-data, distance, and chat-related modules and environment-variable examples. Check configuration and the specific call path before assuming a provider is configured or reachable.

## 8. Database tables

`initialize_auth_schema()` creates/updates schema on backend startup. The main tables declared there include:

- **Identity/profile:** `users`, `farmer_profiles`, `farmer_crops`, `buyer_profiles`, `logistics_profiles`.
- **Trading:** `buyer_demands`, `demand_offers`, `farmer_direct_requests`, `trade_deals`.
- **Fulfillment and payment:** `logistics_shipments`, `deal_payments`.
- **Community:** `communities`, `community_members`.

The schema includes foreign keys, status constraints, uniqueness checks, and query indexes. Additional SQL files are under `backend/migrations/`; inspect the relevant migration and startup schema before changing database behavior. Avoid editing production data or running destructive SQL without a reviewed migration plan and backup.

## 9. Runtime configuration and developer commands

### Frontend

- Install JavaScript dependencies from `package-lock.json` with npm.
- `npm run dev` starts Vite.
- `npm run build` runs TypeScript project builds and then Vite production bundling.
- `npm run lint` runs Oxlint.
- Configure `VITE_API_BASE_URL` to the backend API root, including `/api` (for example `http://127.0.0.1:8000/api`).

### Backend

- Install Python dependencies from `backend/requirements.txt`.
- Start from the repository root using `uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000`.
- Configure PostgreSQL using `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD`.
- Other features may require provider-specific variables; consult `.env.example` and the specific module. Keep secrets out of source control.
- Visit `/docs` for interactive API documentation and `/api/health` for the health response.

### Android

- Build frontend assets first (`npm run build`).
- Use Capacitor sync/open tasks from the repository README or Android Studio workflows to update and run the native wrapper.
- `android/` contains the native Gradle application; `capacitor.config.ts` identifies it as `com.kisansetu.app` with display name `KisanSetu`.

## 10. Data and ML scripts

- `backend/import_historical_data.py`, `prepare_ml_data.py`, and `train_forecast.py` support preparing/training forecast data.
- `backend/populate_mandi_locations.py` and `distance_service.py` relate to mandi locations and distance calculations.
- `backend/market_data.py` contains market-data integration logic.
- `data/*.csv` includes commodity/MSP, mandi price, historical trend, and verified buyer inputs; `data/processed/` contains transformed/observed datasets; `data/models/` holds serialized model artifacts.

Treat scripts that write to a database or overwrite generated data as operational tasks: inspect their inputs and outputs before running them.

## 11. Checks and a sensible learning path

1. Read `src/main.tsx`, then `src/App.tsx` to understand app startup and role navigation.
2. Read `src/context/AppContext.tsx` and `src/services/api.ts` to understand state and API behavior.
3. Follow one user flow from a component to its API client method and corresponding router.
4. Read `backend/main.py`, then the relevant router, `backend/models.py`, and `backend/database.py` for the server-side implementation.
5. Check whether that particular path uses PostgreSQL, in-memory fixtures, or browser-local state before relying on its output.
6. Run the narrowest useful checks first: `npm run lint` for frontend linting, `npm run build` for TypeScript/Vite production compilation, and Python compilation/tests for backend code. Database-backed tests also require a configured PostgreSQL service.

## 12. Current implementation caveats to keep in mind

- Frontend types include `fpo` and `admin` roles; backend `users.role` and `AuthUserResponse` support only `farmer`, `buyer`, and `logistics` in the inspected authentication path. Verify role support end-to-end before enabling those roles for authenticated accounts.
- The UI contains both browser-local/demo order flows and backend-backed deal flows. When changing order behavior, determine which dashboard/component calls which API and avoid assuming the two stores synchronize automatically.
- A backend health response reporting `ml_engine: online` is a status label, not proof that a trained model or external data source was called for that request.
- CORS configuration currently includes a wildcard origin together with credentials. Review and restrict allowed origins before production use.
- Project docs and historical implementation summaries may describe earlier designs. Prefer the live route and component code when documentation conflicts with current behavior.

## 13. Quick lookup by question

- **Where does this screen come from?** Start in `src/App.tsx` and the matching component under `src/components/`.
- **Where is a network call made?** Find the method in `src/services/api.ts`, then its matching route in `backend/routers/`.
- **Where is the response shape defined?** Check the frontend type in `src/types/index.ts` and backend Pydantic model in `backend/models.py`.
- **Where does data persist?** Check the route's SQL calls and table in `backend/database.py`; distinguish these from `backend/data_store.py` or `src/context/AppContext.tsx` local/demo state.
- **Where are crop/mandi sample values?** `backend/data_store.py` and `src/data/mockData.ts`.
- **Where does Android configuration live?** `capacitor.config.ts` and `android/`.
