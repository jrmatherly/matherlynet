---
paths:
  - "web/src/lib/playground*.ts"
  - "web/src/pages/playground.astro"
  - "web/src/pages/api/playground.ts"
  - "web/src/components/GatewayConsole.astro"
  - "web/src/components/TraceRow.astro"
  - "web/src/components/FlowTable.astro"
  - "web/src/components/LogRow.astro"
  - "web/src/data/gateway.ts"
  - "web/src/db/schema.ts"
  - "web/src/db/index.ts"
  - "web/tests/playground*.test.ts"
  - "web/tests/fake-llama.ts"
  - "web/e2e/live.spec.ts"
  - "web/e2e/db.ts"
---

# Playground

Operator settings, limits and the model server: `docs/deployment.md` section 8.

## The page

- /playground is a browser simulation of the gateway, with a live path when `PLAYGROUND_MODEL_URL` is set. Live, the
  page POSTs the visitor's own request to `/api/playground`, and the server checks it, sends it to a self-hosted
  model and streams the answer back. The scenario chips and the no-script replay stay simulated in both modes.
- `lib/playground.ts` is pure and shared by the SSR replay, the page script, the server and the tests; every invented
  value lives in its `SIM` and is labelled demo or example on the page. The live path's real values live in its
  `LIVE`, except `PROMPT_MAX` beside it, and `BODY_MAX`, `BODY_MS`, `IN_FLIGHT_MAX` and the SQL's hour and day windows
  in `lib/playground-io.ts`. That file is server-only (the `playground_call` row, the model fetch, the stream): the
  page script must not import it.
- Prompt text must never be bound to a query or logged (a failed query's error quotes its parameters).
- A live "routed" decision's target is a branded `LiveTarget` (`playground.ts`) that only `liveModel()` makes, so the
  page shows the model id the call really used.
- `data/gateway.ts` is the one list of gates, callers and targets that the home figure and the playground share.
- The scenario chips switch panels with generated CSS (`scenarioCss()`, an inline `<style>` whose hash
  `GatewayConsole.astro` registers with `Astro.csp`). Without script each panel shows its scenario's `replay()`
  and the log shows `RECORDED_TOUR`.
- `GatewayConsole`, `TraceRow`, `FlowTable` and `LogRow` all take `live`. With it, `GatewayConsole` adds the answer box
  and the "Live values" list (from `LIVE`). `TraceRow` with `entry={null}` and `LogRow` with `row={null}` render the
  page script's templates.

## The live call and its table

- `playground_call` (`web/src/db/schema.ts`) holds one row per accepted live call, written before any gate and closed
  with one decision (`forwarded`, `refused`, `cut`, `lost`). No row is written for Astro's 403, `parseCall()`'s 400,
  408, 413 or 415, the per-process 503, or a failed insert. If the count after the insert fails, `open()` returns the
  row's id with no load, so the call is refused at Rate limits ("unavailable") and `run()` closes it like any other.
- The same rows are the rate limiter and the seat counter, so limits hold across replicas. A seat is claimed under a
  Postgres advisory lock, so at most three are seated at once, and the claim also enforces the site's daily cap
  (`open()` counts the day outside the lock; a call that loses that race at the cap is refused "busy"). `routed_at` is
  never cleared: a row with it held a seat and counts toward the site's day.
- `liveIo.claim` takes a pool client and releases it itself rather than call `db.transaction()`: drizzle-orm leaks the
  client when BEGIN fails (checked on drizzle-orm 0.45.4).
- The table never stores prompt text, answer text or an IP (section 8 lists what a row holds). `visitorKey()` is the
  only playground code that reads `cf-connecting-ip`; `lib/auth.ts` gives better-auth the same header.
- The route takes an 8 KB form body. Each process holds at most 6 calls (`IN_FLIGHT_MAX`), and more answer 503. The
  playground queries on its own pg pool (`playgroundDb` in `web/src/db/index.ts`), sized to that number.
- A model failure reaches the log and Sentry as a code, never the caught error; section 8 lists which failures are
  reported.

## E2E

- `live.spec.ts` runs in two passes: model off, then against `tests/fake-llama.ts`. A test for one mode skips itself on
  the other stack.
- A model-on run reads and seeds `playground_call` through the stack's `APPDB_URI` and, when it ends, deletes every row
  created while it ran (any other live call on that stack included), so runs don't use up the 300-a-day site cap. A run
  killed midway leaves its rows: inside the site-daily test, 300 seeded seated rows that refuse every local live call
  for a day, unless the next model-on run deletes them or you run
  `delete from playground_call where visitor = 'e2e-seed'`.
