<p align="center"><img src="docs/readme/banner.svg" alt="Cherry" width="100%"></p>

A spending copilot: before a purchase, Cherry scores the merchant and amount against your cards and budgets, recommends which card to use, and tracks reward points for following the advice in a replayable ledger. It is advisory only and never fronts, proxies, or routes a payment.

**The hard part.** Advice about money has to be reproducible, and a points balance has to be explainable from its history. The recommendation engine is versioned and kept deterministic by static checks (no implicit time, ordering, or identity), and the ledger is an event stream whose replay must equal the stored, incrementally materialized state.

## Highlights

- **106 guardrail checks** in one registry ([`docs/guardrails.md`](docs/guardrails.md)), run in CI with `npm run check:guardrails`: determinism, database constraint coverage, accounting invariants, engine version gates, schema evolution, and domain boundaries.
- **Replay equals materialized.** A seeded property test replays the ledger's event stream and asserts the result matches the incrementally applied state. Scale is small and stated: 3 fixed seeds x 80 events each by default ([`tests/node/accounting/replay-equals-materialized.spec.ts`](tests/node/accounting/replay-equals-materialized.spec.ts)).
- **28 Prisma models, 44 migrations, 35 API route handlers** on Postgres, with Zod-validated inputs.
- **187 test files**; CI runs guardrails, Node runtime tests, Next runtime tests, then lint, typecheck, and a production build.

## How it works

<p align="center"><img src="docs/readme/how-it-works.svg" alt="Animated diagram, step by step: 1. You&#x27;re about to spend $22 at a restaurant. 2. The engine lists the moves it could suggest. 3. Any move that breaks a hard rule is dropped. 4. The rest are scored. The best one is the pick. 5. Follow it, and points enter the ledger as pending. 6. Verified points post. The rest get revoked." width="720"></p>

```mermaid
flowchart LR
  IN["Observe<br/>merchant, amount,<br/>cards, budgets"] --> SCAN["POST /api/scan<br/>stateless, advisory only"]
  SCAN --> ENG["Evaluate: lib/engine<br/>candidates, simulate,<br/>score, constraints"]
  ENG --> REC["Recommend<br/>RecommendationSession"]
  REC -- "user confirms" --> PEND["Reward: points ledger<br/>PENDING"]
  PEND -- "verify" --> POST["POSTED"]
  PEND -- "revoke" --> REV["REVOKED"]
  POST --> PG[("Postgres<br/>via Prisma")]
  REV --> PG
```

Stack: Next.js 16 (App Router), React 19, TypeScript, Prisma 6 on Postgres, NextAuth v5, Zod 4, Tailwind. Node 24.

## Quick start

Requires Node 24.15.0 (see `.nvmrc`) and a Postgres database. The environment contract is [`.env.example`](.env.example); at minimum set `DATABASE_URL`.

```bash
nvm use
npm install                  # also applies patches and generates the Prisma client
export DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/cherry
npx prisma migrate deploy    # apply the committed migrations
npm run dev                  # checks the database is ready, then starts Next.js on :3000
```

Health gates (the same ones CI runs through `npm run ci:verify`):

```bash
npm run check    # guardrails, lint, typecheck
npm test
npm run build
```

## Status

Lab-ready, not production. The engine, session flow, points ledger, and admin tools work against seeded or simulated data. There is no real bank connection (a dev-only CSV ingest exists and is blocked in production), session verification is simulated, and no payments are processed or moved. No users. Known gaps, in the repo's own words: real bank ingest, automated verification and ledger posting, enforced Vine signatures, observability, and rate limiting. The Wallet pass endpoint intentionally returns 501, and Cherry Vine (a hardware context beacon) is future work exercised only through a simulator. A demo deployment is at [cherry-liard.vercel.app](https://cherry-liard.vercel.app) (public landing page; the app is behind sign-in). Solo project.

Design docs: [`docs/cherry-vision.md`](docs/cherry-vision.md), [`docs/legal-constraints.md`](docs/legal-constraints.md), [`docs/cherry-vine.md`](docs/cherry-vine.md), [`docs/wallet-pass.md`](docs/wallet-pass.md), [`docs/api.md`](docs/api.md), [`docs/architecture/index.md`](docs/architecture/index.md).

---

## Stack and layout
- Next.js 16 (App Router), React 19, Tailwind tokens in `app/globals.css`. Runtime is Node 24.15.0; `.nvmrc` and `engines.node` are the source of truth.
- Server-first pages under `app/`; client components marked with `"use client"`.
- Auth: NextAuth (PrismaAdapter); routes resolve the user via `resolveUserContext` (`lib/user-context.ts`) or the `withUser` wrapper.
- Data: Postgres via Prisma (`prisma/schema.prisma`).
- Core flows:
  - `/scan` (dev UI) → `/api/scan` for advisory preview, then `/api/sessions` to create a recommendation session.
  - `/api/scan` is stateless and advisory-only; it does not persist sessions or ledger rows.
  - `/sessions` UI lists sessions and ledger statuses.
  - `/vine-simulator` exercises `/api/vine/order` (dev-only Vine ingest).
  - `/admin` exposes local-only maintenance actions.

---

## Key Commands and Scripts
- Dev server: `npm run dev`
- Build/serve: `npm run build && npm run start`
- Prisma:
  - `npx prisma migrate dev --name <desc>`: apply schema changes
  - `npx prisma generate`: regenerate client after edits
  - `npx prisma studio`: inspect data (users, cards, buckets, sessions, ledger)
- Data:
  - `npm run ingest:mcc [path]`: populate MCC → RewardCategory mapping
  - `npm run seed:demo`: seed demo cards/buckets/sessions/ledger rows
  - `npm run dev:ingest:moustafa-bank [userEmail|userId]`: DEV ONLY; ingest moustafa SafeBalance CSV into `BankTransaction` with `source="csv_dev"` (blocked in production)
  - `npm run dev:evaluator:moustafa [userEmail|userId]`: DEV ONLY; offline engine replay of csv_dev `BankTransaction` rows into `HistoricalEngineEvaluation`
  - Offline evaluator commands write only to `HistoricalEngineEvaluation` and are diagnostic-only.
  - They must never affect Sessions, Ledger, Buckets, or user-facing behavior.
- Integrity: `npm run audit:integrity`
- Dev login (cookies): `./scripts/dev-login.sh [email]` → writes `cookies.txt`

---

## API Quickstart (authenticated; use cookies from `dev-login.sh`)
```bash
# Buckets
curl http://localhost:3000/api/buckets -b cookies.txt

# Simulate a hypothetical spend (records SimulatedTransaction)
curl -X POST http://localhost:3000/api/simulate \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"amountCents":5000,"category":"DINING","merchantName":"Chipotle"}'

# Create a recommendation session (Manual Lookup & Rewards)
curl -X POST http://localhost:3000/api/sessions \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"merchantName":"Chipotle","amountCents":2200,"currency":"USD"}'

# Confirm a session (claim points; moves ledger to PENDING)
curl -X POST http://localhost:3000/api/sessions/<sessionId>/confirm \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"followedRecommendation":true,"actualAmountCents":2200}'

# Verify/revoke a session (simulated verification)
curl -X POST http://localhost:3000/api/sessions/<sessionId>/verify \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"verified":true}'

# Vine order ingestion (dev simulator)
curl -X POST http://localhost:3000/api/vine/order \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"deviceId":"VINE-SIM-1","merchantName":"Chipotle","amountCents":2200,"currency":"USD","source":"VINE_SIM","timestamp":1732765200000,"mcc":"5812"}'
```
Also available via UI: `/scan`, `/sessions`, `/vine-simulator`, `/admin`.

---

## Data Model (selected Prisma models)
- `Card`, `RewardRule`: user cards and category multipliers.
- `Bucket`: per-category budgets with `budgetAmount`, `spentCents`, `strictMode`, `periodStart/End`.
- `SimulatedTransaction`: sandbox simulations (non-authoritative history).
- `RecommendationSession`: advisory decision (manual scan or Vine), verdicts, coverage, offered points, expiry, anomaly flags.
- `CherryPointLedger`: Cherry Points movements (PENDING/POSTED/REVOKED) tied to sessions; anomalies flagged.
- MCC mapping tables: `MerchantCategory`, `MccToRewardCategory`.

Import Prisma only from `lib/prisma.ts` (relative import with `.js` extension; there is no `@/` alias) and validate inputs with Zod schemas in `lib/schemas/*` plus `parseJsonBody` from `lib/validation.ts`. Architecture map: `docs/architecture/index.md`.

---

## Related docs
- `docs/cherry-vision.md`: product identity and legal guardrails (copilot, not a card).
- `docs/cherry-vine.md`: hardware/context blueprint and `/api/vine/order` contract.
- `docs/wallet-pass.md`: Wallet pass scaffold and 501 gating.
- `docs/api.md`: endpoint reference, including `/api/scan` (advisory only).
- `AGENTS.md`: operating rules for contributors/agents.
- `docs/repo-structure.md`: canonical layout of this repo and conventions for new code.

### Cherry Wallet Pass (storeCard, not payment)
- Endpoint: `GET /api/wallet/cherry-pass`
- Default behavior: returns **501 Not Implemented** unless `CHERRY_WALLET_PASS_ENABLED=true` **and** all Apple Wallet env vars are set; no cert/file access occurs otherwise.
- Purpose: loyalty-style trigger into the advisory flow; never a payment instrument. See `docs/wallet-pass.md` for full details.

---

## Editor/Tooling Notes
- Use workspace TypeScript in VS Code; restart TS/ESLint servers after Prisma changes.
- Third-party typing gaps must be patched via `types/compat/**` with a documented audit boundary.
- Tailwind tokens live in `app/globals.css`; prefer semantic utilities.
- Keep lint/typecheck green; add focused tests when touching engine/sessions/ledger logic.

---

Built by Moustafa Nasr · [github.com/div0rce](https://github.com/div0rce) · [linkedin.com/in/mn801](https://www.linkedin.com/in/mn801)
