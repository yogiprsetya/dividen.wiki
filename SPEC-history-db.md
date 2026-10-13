# SPEC: history-db (SQLite dividend history store)

Parent spec: [SPEC](SPEC)

## Objective

Add a server-side SQLite database, accessed through Drizzle ORM, with one table, `history`, that stores past dividend events per IDX ticker. This is the storage foundation. Later work can persist CSV uploads and feed the engine from the database, but that work is **out of scope here**.

This deliberately lifts the parent spec's "Ask first: adding persistent backend storage, database" boundary for this module only. The radar page keeps working from uploaded or demo CSV exactly as it does today.

### Scope

In:
- Drizzle + `better-sqlite3` connection module (a file database on disk)
- `history` table schema plus a generated SQL migration
- A typed repository: upsert rows and list rows
- Unit tests against an in-memory database

Out:
- UI, route handlers, server actions
- Changes to the parser or engine
- Seed script, CSV import into the database
- Price and yield storage (the engine needs them, so they will come from a separate source later)

## Data Model

Table `history`:

| Column | SQLite type | Null | Notes |
|---|---|---|---|
| `id` | INTEGER PK AUTOINCREMENT | no | surrogate key |
| `ticker` | TEXT | no | uppercase IDX symbol, e.g. `BBCA` |
| `dividend` | REAL | no | cash dividend per share in IDR, `> 0` (fractional values allowed, e.g. `12.47`) |
| `cum_date` | TEXT | no | `YYYY-MM-DD` |
| `ex_date` | TEXT | no | `YYYY-MM-DD` |
| `record_date` | TEXT | yes | `YYYY-MM-DD` |
| `payment_date` | TEXT | yes | `YYYY-MM-DD` |
| `note` | TEXT | no | `CHECK (note IN ('final','interim'))` |

Constraints:
- `UNIQUE (ticker, cum_date, note)`. Re-importing the same event updates the row instead of duplicating it. The unique index also serves lookups by `ticker`.
- Dates are ISO strings, the same convention as `StockbitDividendRow` in `lib/parser/types.ts`.

## Tech Stack

- `drizzle-orm` (runtime), `better-sqlite3` (driver, native addon)
- Dev: `drizzle-kit`, `@types/better-sqlite3`
- Node 20 (installed, `v20.20.2`). `node:sqlite` needs Node 22.5 or later, which is why the driver is `better-sqlite3`.
- `better-sqlite3` must be allowed to build: add `better-sqlite3: true` under `allowBuilds` in `pnpm-workspace.yaml`.
- Next.js externalizes `better-sqlite3` for server bundles by default, so `next.config.ts` needs no change.

## Commands

```bash
pnpm add drizzle-orm better-sqlite3
pnpm add -D drizzle-kit @types/better-sqlite3

pnpm db:generate   # drizzle-kit generate  -> writes SQL into drizzle/
pnpm db:migrate    # drizzle-kit migrate   -> applies to DATABASE_PATH
pnpm test          # vitest run
pnpm lint
pnpm build
```

New `package.json` scripts:

```json
"db:generate": "drizzle-kit generate",
"db:migrate": "drizzle-kit migrate"
```

## Project Structure

```
drizzle.config.ts        dialect sqlite, schema ./lib/db/schema.ts, out ./drizzle, dbCredentials.url = DATABASE_PATH
drizzle/                 generated SQL migrations (committed)
lib/db/
  schema.ts              `history` table definition + inferred types
  client.ts              createDb(path) -> Drizzle instance; default db at DATABASE_PATH
  history.ts             upsertHistory(), listHistory()
  history.spec.ts        repository tests (in-memory DB)
data/                    local DB file location (gitignored)
```

- `DATABASE_PATH` env var, defaulting to `data/dividen.db`.
- Add `/data/` to `.gitignore`.

## Interface

```ts
// lib/db/schema.ts
export const history = sqliteTable(
  "history",
  {
    id: integer("id").primaryKey({ autoIncrement: true }),
    ticker: text("ticker").notNull(),
    dividend: real("dividend").notNull(),
    cumDate: text("cum_date").notNull(),
    exDate: text("ex_date").notNull(),
    recordDate: text("record_date"),
    paymentDate: text("payment_date"),
    note: text("note", { enum: ["final", "interim"] }).notNull(),
  },
  (t) => [
    uniqueIndex("history_ticker_cum_note_uq").on(t.ticker, t.cumDate, t.note),
    check("history_note_ck", sql`${t.note} in ('final','interim')`),
    check("history_dividend_ck", sql`${t.dividend} > 0`),
  ],
);

export type NewHistory = typeof history.$inferInsert;
export type History = typeof history.$inferSelect;
```

```ts
// lib/db/history.ts
export function upsertHistory(db: Db, rows: NewHistory[]): number; // rows written
export function listHistory(db: Db, ticker?: string): History[];   // ordered by ticker asc, cum_date asc
```

- `upsertHistory` runs in one transaction. On conflict of `(ticker, cum_date, note)` it updates `dividend`, `ex_date`, `record_date` and `payment_date`. It uppercases and trims `ticker` before writing.
- The repository takes the `db` as a parameter, so tests can pass an in-memory instance.
- Validation is limited to what the database enforces: NOT NULL, CHECK, UNIQUE. Date-format validation stays in the parser.

## Code Style

Follow the existing `lib/` conventions: pure functions, strict TypeScript, no `any`, short JSDoc only where the existing code has it. Per CLAUDE.md, export a symbol only if another file imports it; tests count as importers.

## Testing Strategy

`lib/db/history.spec.ts`, with `// @vitest-environment node` at the top, because the global environment is `happy-dom`. Each test creates `createDb(":memory:")` and applies `drizzle/` migrations with `migrate()` from `drizzle-orm/better-sqlite3/migrator`, so the tests also cover the generated SQL.

Cases:
1. Insert final and interim rows for one ticker; `listHistory` returns both in `cum_date` order.
2. Upserting the same `(ticker, cum_date, note)` with a new `dividend` leaves one row with the new value.
3. The same `ticker` and `cum_date` with different `note` values creates two rows.
4. `note = 'special'` is rejected with a CHECK error.
5. `dividend <= 0` is rejected.
6. Missing `ex_date` is rejected; null `record_date` and `payment_date` are accepted.
7. `listHistory(db, "bbca")` filters by ticker (input normalized to uppercase).
8. Writing `" bbca "` stores `BBCA`.

## Boundaries

- Always: import `lib/db/*` only from server code (route handlers, server actions, scripts, tests); generate migrations with `drizzle-kit generate`, never hand-edit them; keep tests on `:memory:`.
- Ask first: adding columns (price, yield, etc.), wiring the database into the UI or engine, adding a seed or import script, switching driver or ORM.
- Never: import `lib/db` from a `"use client"` module; commit `data/*.db`; send stored data to any external service.

## Success Criteria

1. `pnpm db:generate` produces one migration in `drizzle/` that creates `history` with the unique index and both CHECK constraints.
2. `pnpm db:migrate` creates `data/dividen.db` containing the `history` table.
3. `pnpm test` passes, including all eight `history.spec.ts` cases, and existing tests stay green.
4. `pnpm lint` and `pnpm build` pass with 0 errors.
5. No changes under `app/`, `components/`, `lib/parser/` or `lib/engine/`.

## Decisions

- `dividend` is REAL (decimal), so fractional IDR amounts are allowed.
- `record_date` and `payment_date` are optional (nullable).
