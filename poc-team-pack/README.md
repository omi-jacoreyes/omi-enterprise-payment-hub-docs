# Maya POC Team Pack (PRDV-24238)

How we build the Enterprise Payment Hub (EPH) and the omi-backend changes **locally**, so leadership sees Maya Wallet and Maya card payments (saved cards included) create real SMOP orders on Maya's public sandbox.

Start every Claude session with:

> Read `poc-team-pack/README.md`, `CONTRACTS.md`, `TESTING.md`, `LOCAL-SETUP.md` and Task N's section in `KICKOFFS.md` in `omi-enterprise-payment-hub-docs`. Follow the hard rules in the README. Then plan Task N before writing code.

| File | Read it for |
|---|---|
| `README.md` (this file) | What and why, done means, scope, decisions, hard rules, who does what |
| `CONTRACTS.md` | What your task depends on and what it must deliver: interfaces, API rules, callback signing, branches and merge dates |
| `KICKOFFS.md` | One section per task: owner, dates, files, what to build, the tests that prove it |
| `TESTING.md` | How to write tests that can fail, fixtures, sandbox checks, regression matrix |
| `LOCAL-SETUP.md` | Running EPH and omi-backend together on your machine |

Design background: `design/solution-design.md` (SD) and `design/technical-specification.md` (TS). Terms: `GLOSSARY.md` in the app repo.

---

## 1. What and why

- SM is replacing Xendit with Maya. Instead of putting Maya inside omi-backend, we build **EPH**: a separate Django + DRF app with **its own Postgres database**, which omi-backend calls over REST with a business-unit API key.
- EPH owns payments: creating them at Maya, confirming them, saved cards, and the records needed to reconcile. **omi-backend keeps orders**: EPH tells it "paid" through an HMAC-signed callback, and omi-backend creates the order once, with the same lock-and-create step it already uses for Xendit V3. MBOS keeps reading omi-backend only.
- SMOP is the first business unit. Others connect later with their own merchant account and API key.
- The POC is **local only**: Maya's public sandbox keys, no AWS, and a throwaway demo page in place of the SMOne app.

## 2. Done means

The POC is done when the demo (about Jan 29) shows all of these, run locally against Maya's public sandbox:

1. **Maya Wallet, one-time:** the success account pays, omi-backend creates one order and shows the completed page. The insufficient-balance account shows the failed page and creates no order.
2. **Card with 3DS:** the right 3DS password passes; a wrong one fails.
3. **Pay and save:** the card then appears in the shopper's existing card list.
4. **Pay with the saved card:** no 3DS, straight to the completed page, one order.
5. **Save a card only:** Maya's ₱10 verification, the card landing page says verified, the card is in the list.
6. **Remove the card:** gone from the list, and Maya's token no longer works.
7. **EPH API:** `GET /v1/payments?reference=…` and the Swagger page at `/v1/docs/`.
8. **Safety nets:** with omi-backend stopped, the callback waits in the outbox and the sweeper delivers it once omi-backend is back (one order). A replayed callback creates no second order. The replayed-webhook tests run live: bad signature, wrong IP, duplicate, out of order, late success.
9. **Rollback:** start a Maya payment, empty `MAYA_ENABLED_USER_EMAILS` and restart. The payment in flight still creates its order; new checkouts go to Xendit, and Maya cards are hidden.

The demo says plainly that real webhook delivery and retries, the IP allowlist on real traffic and the "shopper closed the browser" case are tested on staging (Feb 1 to 5), on SM's own Maya account.

## 3. Scope

**In:** Maya Wallet one-time payment (Pay with Maya), Vault cards (one-time with 3DS, pay and save, pay with a saved card, save only, list, remove), return routes, status API, callback outbox and sweeper, payment and card requery, Maya webhook endpoint (proven by replayed payloads), omi-backend checkout branches, callback endpoint, saved Maya cards in GraphQL, demo page.

**Only if Maya's void/refund API spec arrives by Jan 8:** refunds and voids through EPH (Task 21). Otherwise they move to staging.

**Out (don't build):**
- Registering a Maya webhook on the public keys. They are shared with other people: we would overwrite theirs or receive their events.
- AWS resources and the deploy file. Mangum is wired and tested with a sample event only.
- The omi-backend requery backstop (Task 19, moved to staging).
- QR Ph, wallet linking, authorize-and-capture: Dev 2 write-ups only.
- MBOS, Webtool and Treasury refund changes for the new gateway ID (staging list in `CONTRACTS.md` Section 7).
- Restructuring existing omi-backend code beyond what a task needs. List ideas as follow-ups.

## 4. Decisions already made (don't reopen)

- **EPH is its own app with its own database**, built as a modular monolith: `business_units`, `payments`, `cards`, `providers.maya`, `callbacks`, plus `api`. A module's tables are written only through its own `services.py`; only `providers/maya/` knows about Maya.
- **Django 5.2 + DRF + drf-spectacular**, Python 3.12, psycopg 3, Mangum as the AWS entry point (later).
- **Maya payments use their own gateway ID** in omi-backend, `smop.payments.maya` (ADR 0001 in the app repo). A minimal Maya plugin is required, because `complete_checkout` looks up the plugin by `payment.gateway`.
- **The reference sent to Maya is `smop_trans_id`**, unchanged, as `requestReferenceNumber` (Maya echoes it; underscores confirmed in sandbox).
- **Routing switch stays in omi-backend:** `MAYA_ENABLED_USER_EMAILS` and `MAYA_ENABLED_CHANNELS`. The wallet keeps channel `PAYMAYA`; Maya cards leave `channel_code` blank, as Xendit cards do. No channel-code migration in the POC.
- **The SMOne app tokenizes cards** with Maya's public key; in the POC the demo page does it. Card numbers never touch SMOP or EPH.
- **Saved cards:** EPH owns the Maya tokens. omi-backend keeps a display copy in the existing `UserCreditCards` table, filtered by `merchant_code_type="MAYA"`; only the `card.saved` callback writes it. Save-only is the GraphQL mutation `saveMayaCard`.
- **Unknown-result rule:** a Maya timeout, connection error or 5xx on create means "maybe charged". Look it up by reference first. A saved-card charge is never sent twice. omi-backend sends an unknown result to the check-order loader, never to the failed page.
- **Late money is never lost:** `expired`, `failed` or `cancelled` followed by Maya success sends `payment.succeeded_late`, and omi-backend records it for a Treasury refund (no order).
- **A Maya record whose amount or currency differs from ours is never applied** (shared public keys). Two matches for one reference raise an alert and stay pending; the extra is not voided in the POC.
- **Callback failure on order creation returns 500**, so the outbox retries.
- **The shared "create order once" step** moves out of the Xendit view into `saleor/payment/paid_notifications.py`; Xendit keeps calling it until it's switched off.
- **`save_payment_method=true` is ignored for Maya wallet users** (one-time only); the app spec tells the app team to hide "save PayMaya" for them.
- **The demo page lives in the app repo's `demo/`** and is never deployed.

## 5. Hard rules (paste into every subagent prompt)

1. omi-backend tests: never `TransactionTestCase` or `django_db(transaction=True)`. omi-backend tests run against the real local dev DB, so a flush wipes it. Use `TestCase` / `django_db()`. EPH tests follow the same rule (see `TESTING.md` for on-commit and "committed before" tests).
2. No hardcoded secrets anywhere, tests included. Generate keys and secrets at runtime (`secrets.token_hex`, `cryptography`). Django test users use `password=make_password(None)`.
3. No new code comments, no explanatory docstrings, no section headers. Keep existing comments.
4. Don't remove existing logs or prints in omi-backend.
5. Never commit `docs/superpowers/` or `docs/postman/`. Never `git add -A` / `git add .`: add files by name.
6. No AI watermark in git. A commit message is exactly one line, `PRDV-24238 - Title Case Present-Tense Description`, with no trailers. Check with `git log -1 --format=%B` after every commit.
7. Never push, merge to shared branches, open PRs, or touch staging/UAT/prod without the lead's go-ahead.
8. **Maya keys are never read, printed, logged or stored by Claude or a subagent.** Each dev puts them in their own `.env`. Steps that need live keys are marked **(human runs)**. `make test` never loads `.env`.

Repo gotchas:
- omi-backend runs in Docker: `make pytest ARGS="…"`, `make makemigrations ARGS="…"`; never bare `python` / `pytest`. Dependency pins: edit `requirements.txt` and `pyproject.toml` by hand.
- omi-backend URL patterns are unanchored regexes: new route names must not contain `checkout`, `completed` or `xendit`.
- EPH runs in Docker too: `make db`, `make test ARGS="…"`, `make manage ARGS="…"`, `make schema` after any endpoint change (commit `openapi.yaml`); never bare `python` / `pytest` on the host. `make up` / `down` / `reset` load `.env` and are human-only. EPH's containers reach omi-backend at `host.docker.internal:8000` (see `LOCAL-SETUP.md`).

## 6. Who does what, and when

| Part | Marco | Dev 2 |
|---|---|---|
| **Build part 1**, Dec 21 to Jan 8 | Tasks 1 to 4 and 6 to 10. Reviews Tasks 5 and 13. App integration spec (document) due Jan 8. | Task 5 on Dec 28 to 29, merged before Marco starts Task 7. Task 12 (client part after Task 4, wiring after Tasks 6 and 7). Task 13 from about Jan 4, **on `feature/PRDV-24238` by Jan 8**. Write-ups: QR Ph via the Pay with Maya sandbox, wallet linking. |
| **Build part 2**, Jan 11 to Jan 22 | Task 11, Tasks 14 to 16, Task 20. Task 21 only if Maya's API arrived. | Task 18, then Task 17 from about Jan 15 (reviewed by Marco). Live wallet runs. |
| **Run-through**, Jan 25 to 29 | Runbook, regression matrix, demo | Wallet part of the demo |

- Each part has 10 working days (holidays: Dec 24 to 25, Dec 30 to 31, Jan 1). Part 1 has no slack.
- **Checkpoint Jan 15:** if cards are behind, Task 11's save-only flow moves to staging first.
- If Task 13 is not on the feature branch by Jan 8, Tasks 15 and 16 slip.

After the POC: staging smoke test and rollback drill Feb 1 to 5, then the SMOne app team integrates from about Feb 8.
