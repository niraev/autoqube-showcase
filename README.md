# AutoQube: architecture showcase

**Non-custodial crypto trading automation. FastAPI · PostgreSQL · Redis · React Native (Expo) · Python execution engine**

> **Status: closed beta.** iOS builds go out through TestFlight. Stripe (web) and RevenueCat (App Store / Google Play) subscriptions are designed and tested end to end but **not live**, and the beta is free.
>
> The source code is private. This repository describes the architecture and the engineering decisions behind it. It contains no code, keys, trading strategy logic, server addresses or user data.

## What it does

Users connect their own exchange account with a **trade-only API key**, choose an automation template, and set how much capital it may use. When a TradingView alert fires, the execution engine places the order **on the user's own exchange account**.

- AutoQube never holds funds. Money never leaves the user's exchange.
- Keys with **withdrawal permission are rejected automatically** (fail-closed check against each exchange's permission API).
- The user stays in control. They activate every template themselves, each activation is recorded with the version of the terms they accepted, and a kill switch is always visible.

Exchanges: Binance and Bybit (spot + USDT-M futures). Coinbase and Kraken are integrated for spot.

I designed and built it solo: backend, engine, mobile app, payments and infrastructure.

## Architecture

```mermaid
flowchart LR
    TV[TradingView alerts] -->|webhook| ENG

    subgraph EU["EU region"]
        ENG[Execution engine<br/>Python · Flask · ccxt]
        LEDGER[(PostgreSQL<br/>trade ledger +<br/>encrypted exchange keys)]
        ENG --- LEDGER
    end

    ENG -->|orders| EX[Binance · Bybit<br/>Coinbase · Kraken]

    subgraph US["US region"]
        API[AutoQube API<br/>FastAPI]
        DB[(PostgreSQL<br/>accounts, plans,<br/>subscriptions)]
        REDIS[(Redis<br/>rate limits)]
        API --- DB
        API --- REDIS
    end

    ENG <-->|HMAC-signed bridge| API
    CF[Cloudflare<br/>WAF · geo policy] --> API
    APP[Mobile app<br/>React Native · Expo] -->|HTTPS + JWT, SSE| CF
    API -->|push| PUSH[APNs · FCM]
    PUSH --> APP
    STRIPE[Stripe] -->|signed webhooks| API
    RC[RevenueCat<br/>App Store · Google Play] -->|webhooks| API
```

**Why two regions?** Exchanges refuse API traffic from some US IP ranges, so the engine runs in the EU. Account data stays in a separate service and database. The engine holds only what it needs to trade: the ledger and the encrypted keys.

**Why a separate engine?** The engine is latency-sensitive and holds the most sensitive data (exchange keys). Keeping it apart from the user-facing API means the API never sees or logs a key. The two services only talk through a signed internal bridge.

## Components

| Part | Stack | Responsibility |
|---|---|---|
| Mobile app | React Native 0.88, Expo SDK 58, React Navigation 7, TypeScript | Onboarding, risk disclosure, exchange connection, template activation, portfolio, live alerts, support chat |
| API | Python, FastAPI, SQLAlchemy 2, PostgreSQL, Redis | Auth, plans and entitlements, subscriptions, activations, live event stream, push, support, account export and deletion |
| Execution engine | Python, Flask, ccxt, PostgreSQL | Receives alerts, checks each user's activation and limits, places and closes orders, keeps the trade ledger |
| Payments | Stripe Checkout + Billing Portal, RevenueCat | One entitlement model fed by two payment paths |
| Edge and ops | Cloudflare (WAF, geo rules), Sentry (errors, PII off), Postmark (OTP mail) | Security, monitoring |

## API surface

Endpoint groups only, not the implementation:

| Group | Endpoints |
|---|---|
| `/auth` | email OTP request and verify, Sign in with Apple, refresh, logout, logout-all |
| `/account` | profile, terms acceptances, push token, exchange connect/disconnect, data export, account deletion |
| `/subscriptions` | current entitlement, Stripe checkout, billing portal |
| plans and templates | list plans, select plan, list templates, capital requirements, activate, change allocation, stop, stop all |
| feed | alerts, activity, signal updates, portfolio, live stream (Server-Sent Events), support messages |
| `/webhooks` | Stripe, RevenueCat |
| `/internal` | engine → API events (HMAC-signed, not public) |
| health | shallow and deep (touches the database) health checks for uptime monitoring |

## Payment webhook flow

Payment state is written **only** by verified provider webhooks. The client is never trusted about payment.

```mermaid
sequenceDiagram
    participant P as Stripe / RevenueCat
    participant A as API
    participant DB as PostgreSQL
    participant E as Engine

    P->>A: POST /webhooks/{provider}
    A->>A: verify signature (Stripe) or bearer token (RevenueCat)
    A->>DB: INSERT webhook_events (provider, event_id) UNIQUE
    alt already seen
        A-->>P: 200 OK (ack duplicate, do nothing)
    else first time
        A->>DB: upsert subscription (provider, provider_sub_id) UNIQUE
        A->>A: recompute entitlement (plan, status, period end)
        A->>E: HMAC-signed entitlement update
        A-->>P: 200 OK
    end
```

Rules built into the handlers:

- **Idempotency ledger.** Every provider event is stored once, keyed by `(provider, event_id)`. Providers retry, so duplicates are acknowledged and ignored.
- **One entitlement, two paths.** Apple requires in-app purchase for digital subscriptions inside the app, so mobile goes through RevenueCat. The web uses Stripe Checkout. Both write to the same `subscriptions` table, and a single function answers "does this user have access?".
- **Grace periods.** Cancelling keeps access until the end of the paid period. `past_due` keeps access only while the paid period lasts.

## Data model (simplified)

```mermaid
erDiagram
    USERS ||--o{ REFRESH_TOKENS : has
    USERS ||--o{ DEVICES : "push targets"
    USERS ||--o| EXCHANGE_CONNECTIONS : "summary only, no keys"
    USERS ||--o{ SUBSCRIPTIONS : has
    USERS ||--o{ ACCEPTANCES : "signed terms"
    USERS ||--o{ TEMPLATE_ACTIVATIONS : activates
    USERS ||--o{ SUPPORT_MESSAGES : writes
    SIGNALS ||--o{ SIGNAL_UPDATES : has

    USERS { string id PK
            string email
            string country }
    REFRESH_TOKENS { string token_hash
                     string family_id
                     bool revoked
                     datetime expires_at }
    EXCHANGE_CONNECTIONS { string exchange
                           string environment "live or demo"
                           bool spot_enabled
                           bool futures_enabled }
    SUBSCRIPTIONS { string provider "stripe, apple, google"
                    string provider_sub_id
                    string plan
                    string status
                    datetime current_period_end }
    WEBHOOK_EVENTS { string provider
                     string event_id "unique with provider"
                     string event_type }
    ACCEPTANCES { string doc_type
                  string doc_version
                  datetime created_at }
    TEMPLATE_ACTIVATIONS { string template
                           string symbol
                           decimal capital_usdt
                           string status "active or stopped"
                           datetime activated_at }
```

Other tables: `otp_codes`, `user_events`, `beta_invites`, `audit_log`, `signals`, `signal_updates`.

## Security decisions

- **Exchange keys live only in the engine**, encrypted at rest with Fernet. The API stores only a key-free summary (which exchange, live or demo, which markets work) and never logs keys.
- **Refresh tokens rotate and are hashed at rest.** If an already-used refresh token shows up again, it is treated as theft and the whole token family is revoked.
- **Signed service-to-service calls.** Engine ↔ API requests carry `HMAC-SHA256(secret, timestamp + "." + body)` with a timestamp, so they can't be forged or replayed.
- **Layered geo policy.** It is enforced at three levels: the edge (Cloudflare rule), each request (middleware returns HTTP 451 with a reason the app shows) and the account (country captured at sign-up).
- **Rate limiting** on auth endpoints is backed by Redis, with an in-process fallback.
- **Privacy.** Users can export and delete their data. Error reporting has PII turned off.
- **Two-phase stop.** Before a template is stopped, the app asks the engine for open positions and shows them. Only after the user confirms does it close exactly the quantity in the ledger, never positions the user opened by hand.

## Mobile app structure

```
src/
├── api/            typed client + endpoint definitions
├── context/        AuthContext (tokens in SecureStore, refresh on 401)
├── navigation/     RootNavigator, bottom Tabs, support event bus
├── screens/        Onboarding · Auth · RiskDisclosure · PlanSelect · ConnectExchange
│                   Home · Signals · Alerts · Portfolio · Support · Profile
├── components/     BiometricGate · SlideToConfirm · DocReaderModal · ErrorBoundary · UI kit
├── legal/          versioned in-app legal documents
├── theme/          design tokens
├── constants/      country list (kept in sync with the API's geo policy)
└── utils/          push registration, haptics, date and symbol formatting, export summary
```

Native features: Sign in with Apple, Face ID / Touch ID gate (`expo-local-authentication`), secure token storage (`expo-secure-store`), push notifications, haptics, and slide-to-confirm for actions that move money.

## What I would change next

- Move from ad-hoc idempotent `ALTER` migrations to Alembic before the schema grows further.
- Back the SSE broadcaster with Redis pub/sub so the API can run on more than one instance.
- Switch the geo check to fail closed when the country is unknown before a paid launch.

---

Built solo by [Mert Tellioglu](https://github.com/niraev), working AI-first with Claude Code.
