# Maya POC Team Pack (PRDV-24238)

**Links:** tickets [PRDV-24238](https://mallsdigital.atlassian.net/browse/PRDV-24238) (POC), [PRDV-24343](https://mallsdigital.atlassian.net/jira/browse/PRDV-24343) (Dev 1, Jaco) and [PRDV-24344](https://mallsdigital.atlassian.net/jira/browse/PRDV-24344) (Dev 2, Kazuya); branches and commits use `PRDV-24238`. Repos: EPH [sm-omi/omi-enterprise-payment-hub](https://github.com/sm-omi/omi-enterprise-payment-hub), docs [omi-jacoreyes/omi-enterprise-payment-hub-docs](https://github.com/omi-jacoreyes/omi-enterprise-payment-hub-docs), and `omi-backend`.

How we build the Enterprise Payment Hub (EPH) and the omi-backend changes **locally**, so leadership sees Maya Wallet and Maya card payments (saved cards included) create real SMOP orders on Maya's public sandbox.

Set up Claude once: EPH's committed `CLAUDE.md` comes from `claude/eph-CLAUDE.md` (Task 1). For omi-backend, copy `claude/omi-backend-CLAUDE.local.md` to your omi-backend checkout as `CLAUDE.local.md` and add it to `.git/info/exclude` (never commit it). Open sessions in the code repo with the docs repo added: `claude --add-dir ../omi-enterprise-payment-hub-docs`.

Start every Claude session with:

> Read `poc-team-pack/README.md`, `CONTRACTS.md`, `TESTING.md`, `LOCAL-SETUP.md` and Task N's section in `KICKOFFS.md` in `omi-enterprise-payment-hub-docs`, plus Task N's Maya pages in `MAYA-REFERENCES.md`. Follow the hard rules in the README. Then plan Task N before writing code: show me the ordered list of commits you plan to make (the exact one-line message, what each contains and its tests) and wait for my OK. If the list changes while building, proceed, and tell me what changed when you're done building. When Task N is committed, update the docs it affects (table in the docs repo's `CLAUDE.md`), including `POC-RESULTS.md` for the ACs it proves (README Section 7).

| File | Read it for |
|---|---|
| `README.md` (this file) | What and why, done means, scope, decisions, hard rules, who does what |
| `CONTRACTS.md` | What your task depends on and what it must deliver: interfaces, API rules, callback signing, branches and merge dates |
| `KICKOFFS.md` | One section per task: owner, dates, files, what to build, the tests that prove it |
| `TESTING.md` | How to write tests that can fail, fixtures, sandbox checks, regression matrix |
| `LOCAL-SETUP.md` | Running EPH and omi-backend together on your machine |
| `MAYA-REFERENCES.md` | The Maya developer hub pages each task builds on: flows, endpoints, webhooks, errors, sandbox credentials |
| `DEMO.md` | The demo runbook: env checklist, start order, demo script, reset (Task 20) |
| `DECISIONS.md` | Decisions made during the build, newest first, with what each one changes |
| `claude/` | `eph-CLAUDE.md` (becomes EPH's committed `CLAUDE.md`) and `omi-backend-CLAUDE.local.md` (personal, never committed) |
| `POC-RESULTS.md` | The "POC Results" Confluence page: per AC, what to show or discuss, then the results. **Updated after every task** (Section 7) |

Design background: `design/solution-design.md` (SD) and `design/technical-specification.md` (TS). Terms: `GLOSSARY.md` in the app repo.

**Where this pack and `design/` differ, this pack wins for the POC.** On purpose: a `payment.redirect_url` column (TS Section 3 has none); a Maya record whose amount or currency differs from ours is never applied; `failed → succeeded` and `cancelled → succeeded` also send `payment.succeeded_late`; the card requery also covers `pay_and_save` cards whose payment succeeded; save-only is the GraphQL mutation `saveMayaCard`; no `channel_code` migration and `PaymentGatewayPluginId.CHOICES` unchanged; refund IDs use `rfd_`; the omi-backend requery backstop moves to staging (Task 19).

---

## 1. What and why

- SM is replacing Xendit with Maya. Instead of putting Maya inside omi-backend, we build **EPH**: a separate Django + DRF app with **its own Postgres database**, which omi-backend calls over REST with a business-unit API key.
- EPH owns payments: creating them at Maya, confirming them, saved cards, and the records needed to reconcile. **omi-backend keeps orders**: EPH tells it "paid" through an HMAC-signed callback, and omi-backend creates the order once, with the same lock-and-create step it already uses for Xendit V3. MBOS keeps reading omi-backend only.
- SMOP is the first business unit. Others connect later with their own merchant account and API key.
- The POC is **built locally**: Maya's public sandbox keys and a throwaway demo page in place of the SMOne app. It is deployed to staging (still on the public keys) from Jan 18, so the SMOne app team can start in February (Section 6).

## 2. Done means

The Jan 8 leadership demo shows items 1, 2 and 7, run locally against Maya's public sandbox. The POC is done when **both** are true: the staging run-through (Jan 25 to 28) shows all of these, still on Maya's public sandbox, **and** the "POC Results" page is complete in Confluence (Section 7). Both devs write it:

1. **Maya Wallet, one-time:** the success account pays, omi-backend creates one order and shows the completed page. The insufficient-balance account shows the failed page and creates no order.
2. **Card with 3DS:** the right 3DS password passes; a wrong one fails.
3. **Pay and save:** the card then appears in the shopper's existing card list.
4. **Pay with the saved card:** no 3DS, straight to the completed page, one order.
5. **Save a card only:** Maya's ₱10 verification, the card landing page says verified, the card is in the list.
6. **Remove the card:** gone from the list, and Maya's token no longer works.
7. **EPH API:** `GET /v1/payments?reference=…` and the Swagger page at `/v1/docs/`.
8. **Safety nets:** with omi-backend stopped, the callback waits in the outbox and the sweeper delivers it once omi-backend is back (one order). A replayed callback creates no second order. The replayed-webhook tests (the Task 8 pytest suite, run on screen) pass: bad signature, wrong IP, duplicate, out of order, late success.
9. **Rollback:** start a Maya payment, empty `MAYA_ENABLED_USER_EMAILS` and restart. The payment in flight still creates its order; new checkouts go to Xendit, and Maya cards are hidden.

The demo says plainly that real webhook delivery and retries, the IP allowlist on real traffic and the "shopper closed the browser" case are tested once SM's own Maya account is set up on staging, before UAT.

## 3. Scope

**In:** Maya Wallet one-time payment (Pay with Maya), Vault cards (one-time with 3DS, pay and save, pay with a saved card, save only, list, remove), return routes, status API, callback outbox and sweeper, payment and card requery, Maya webhook endpoint (proven by replayed payloads), omi-backend checkout branches, callback endpoint, saved Maya cards in GraphQL, demo page. For the staging deploy: loading secrets from Secrets Manager and the app database role's table access (Tasks 22 and 23). After the demo: two support commands, recheck payments and resend callbacks (Task 24).

**Only if Maya's void/refund API spec arrives by Jan 15:** refunds and voids through EPH (Task 21). Otherwise they move to staging.

**Out (don't build):**
- Registering a Maya webhook on the public keys. They are shared with other people: we would overwrite theirs or receive their events.
- AWS resources and the deploy file before the staging deploy. Mangum is wired and tested with a sample event only; Jaco writes the deploy file with DevOps from Jan 18.
- The omi-backend requery backstop (Task 19, moved to staging).
- QR Ph, wallet linking, authorize-and-capture: Kazuya write-ups only.
- MBOS, Webtool and Treasury refund changes for the new gateway ID (staging list in `CONTRACTS.md` Section 7).
- Restructuring existing omi-backend code beyond what a task needs. List ideas as follow-ups.

## 4. Decisions already made (don't reopen)

- **EPH is its own app with its own database**, built as a modular monolith: `business_units`, `payments`, `cards`, `providers.maya`, `callbacks`, plus `api`. Only code inside a module writes its tables; other modules call its `services.py`. Foreign keys may cross modules, and reading through one is fine, in either direction. Only `providers/maya/` knows about Maya (`get_provider` picks it). The folder layout is in the EPH repo's `README.md`.
- **Django 5.2 + DRF + drf-spectacular**, Python 3.12, psycopg 3, Mangum as the AWS entry point (later).
- **Maya payments use their own gateway ID** in omi-backend, `smop.payments.maya` (ADR 0001 in the app repo). A minimal Maya plugin is required, because `complete_checkout` looks up the plugin by `payment.gateway`.
- **The reference sent to Maya is `smop_trans_id`**, unchanged, as `requestReferenceNumber` (Maya echoes it; underscores confirmed in sandbox).
- **Routing switch stays in omi-backend:** `MAYA_ENABLED_USER_EMAILS` and `MAYA_ENABLED_CHANNELS`. The wallet keeps channel `PAYMAYA`; Maya cards leave `channel_code` blank, as Xendit cards do. No channel-code migration in the POC.
- **The SMOne app tokenizes cards** with Maya's public key; in the POC the demo page does it. Card numbers never touch SMOP or EPH.
- **Saved cards:** EPH owns the Maya tokens. omi-backend keeps a display copy in the existing `UserCreditCards` table, filtered by `merchant_code_type="MAYA"`; only the `card.saved` callback writes it. Save-only is the GraphQL mutation `saveMayaCard`.
- **Unknown-result rule:** a Maya timeout, connection error or 5xx on create means "maybe charged". Look it up by reference first. A saved-card charge is never sent twice. For a card payment, omi-backend sends an unknown result to the check-order loader, never to the failed page. For a Maya Wallet payment, `EphUnavailable` goes to the failed page, because the shopper never reached Maya's page (`CONTRACTS.md` Section 6).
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
5. Never commit `docs/superpowers/` or `docs/postman/` in omi-backend or EPH. The docs repo's top-level `postman/` is the exception: it is committed on purpose (Task 20), with secret variables empty and test card numbers as variables (rules in the repo README). Never `git add -A` / `git add .`: add files by name.
6. No AI watermark in git. A commit message is exactly one line, `PRDV-24238 - Title Case Present-Tense Description`, with no trailers. Check with `git log -1 --format=%B` after every commit.
7. Never push, merge to shared branches, open PRs, or touch staging/UAT/prod without the lead's go-ahead.
8. **Maya keys are never read, printed, logged or stored by Claude or a subagent.** Each dev puts them in their own `.env`. Steps that need live keys are marked **(human runs)**. `make test` never loads `.env`.
9. **Atomic commits, so the PR reads like a story.** One commit = one complete change with its tests; refactors and moves apart from behavior; ordered model/migration → logic → API → UI. Fold fixes into their commit before the first push; after that, add new commits and never rewrite history. No squash-merge. Show the dev the planned commits before writing code; if they change while building, proceed and report the changes at the end. Details in `claude/eph-CLAUDE.md`.
10. **Docs are part of "done".** Before a task is done, the same session updates the docs it affects in the docs repo (table in its `CLAUDE.md`: decisions, contracts, design, POC results, setup), commits them on a `docs/PRDV-XXXXX-<topic>` branch, and Claude hands the dev the push command and PR link; the dev opens the docs PR with the other dev as reviewer, so both of you see new docs. Never commit to the docs repo's `main` directly. The code PR links the docs PR.

Repo gotchas:
- omi-backend runs in Docker: `make pytest ARGS="…"`, `make makemigrations ARGS="…"`; never bare `python` / `pytest`. Dependency pins: edit `requirements.txt` and `pyproject.toml` by hand.
- omi-backend URL patterns are unanchored regexes: new route names must not contain `checkout`, `completed` or `xendit`.
- EPH runs in Docker too: `make db`, `make test ARGS="…"`, `make manage ARGS="…"`, `make schema` after any endpoint change (commit `openapi.yaml`); never bare `python` / `pytest` on the host. `make up` / `down` / `reset` load `.env` and are human-only. EPH's containers reach omi-backend at `host.docker.internal:8000` (see `LOCAL-SETUP.md`).

## 6. Who does what, and when

| Part | Jaco | Kazuya |
|---|---|---|
| **Demo slice**, Dec 21 to Jan 7 (card with 3DS and Maya Wallet, end to end, locally) | **EPH core:** Task 1 (Dec 21), Task 2 (Dec 22), Task 3 (Dec 23), Task 4 (Dec 28), Task 6 (Dec 29), Task 5a and Task 7 (Jan 4 to 5). Records the Vault fixtures. Reviews Tasks 12 to 16 and 18. Jan 6: integration with Kazuya; Jan 7: rehearsal. | **omi-backend:** Task 13 (Dec 21 to 22), Task 14 (Dec 23), Task 15 (Dec 28), Task 16 (Dec 29), Task 18 (Jan 4); tests mock EPH from `CONTRACTS.md`. **EPH:** Task 12 (client part Jan 4, wiring Jan 5 after Task 7). Records the Pay with Maya fixtures (`TESTING.md` Section 3). The Task 20 demo page (Jan 6 to 7) and integration on Jan 6. |
| **Leadership demo**, Jan 8, local | Runs the card part. After the demo, pastes the first version of the results page into Confluence | Runs the wallet part |
| **Complete the build**, Jan 11 to Jan 22 | Task 10 (Jan 11 to 13), Task 11 (Jan 14 to 18), Tasks 22 and 23 (secrets loading and database role access, by Jan 15, before the first deploy), app integration spec (Jan 19 to 22). Staging deploy with DevOps, alongside (Jan 18 to 22). Task 21 only if Maya's API arrived by Jan 15. Write-ups: refunds and voids (AC8), Maya environments (AC12), the settlement-report reference check (AC10). Reviews Tasks 8, 9, 5b, 17 and 24. | **EPH:** Task 8 (Jan 11 to 12), Task 9 with Task 5b, the outbox sweeper (Jan 13 to 14). **omi-backend:** Task 17 from Jan 15 (reviewed by Jaco). **EPH:** Task 24, the support commands (date set at the Jan 15 checkpoint). Live wallet runs. Write-ups: QR Ph (check whether the Pay with Maya sandbox supports it; otherwise on paper), wallet linking (AC9), authorize and capture (AC11). |
| **Staging run-through**, Jan 25 to 28 | Task 20 runbook, regression matrix and rollback drill on staging. Staging ready Jan 29. After the run-through, pastes the final results page into Confluence | Wallet part of the run-through |
| **App team session prep**, Jan 25 to 29 | Final spec, deck and script; spec sent to the SMOne app team about Jan 27 | Allowlisted test shoppers, Postman |
| **Tech discussion with the SMOne app team**, Feb 2 or 3 | Presents how the app consumes the flows | Joins for the wallet and saved-card questions |

- The demo slice has 9 working days (holidays: Dec 24 to 25, Dec 30 to 31, Jan 1) and no slack. **Check Jan 5:** if the slice is behind, the Jan 8 demo shows cards only and the wallet follows on staging.
- **Tests in the slice:** each slice task ships the tests that guard money (idempotent create, order created once, callback signature, amount format, the timeout lookup). Its other kickoff tests land by the Jan 15 checkpoint.
- **Checkpoint Jan 15:** if cards are behind, Tasks 11 and 17 (save a card only) land on staging during the run-through week instead. Tasks 22 and 23 don't move: the first deploy needs them. Also set the date for Task 24 (support commands, Kazuya); it doesn't block staging ready, but it must be done before UAT.
- **Split by repo, so neither dev waits on the other in the demo slice.** Jaco owns the EPH core; Kazuya owns omi-backend and builds against `CONTRACTS.md`, mocking EPH in tests. Kazuya also works in EPH: Task 12 (wallet) in the slice, and Tasks 8, 9, 5b and 24 plus the demo page. The one remaining cross-wait is Task 12's wiring on Task 7 (Jan 5); the Jan 5 check covers it (cards-only demo).
- **Integration days:** Jan 6 (card and wallet end to end, locally), Jan 15 (checkpoint, now also saved cards), Jan 22 (everything). Between them, pull the other dev's branch only when a task builds on it.
- **Contract changes:** any change to `CONTRACTS.md` Sections 2, 3 or 6 gets a `DECISIONS.md` entry and a same-day chat to the other dev. The request, response and callback examples in `CONTRACTS.md` are the test fixtures on both sides.

After the tech discussion: staging hardening (Task 19 and the gateway follow-ups) from Feb 1, and SM's own Maya account with real webhooks before UAT.

## 7. Keep `POC-RESULTS.md` current (every task, every stage)

`POC-RESULTS.md` is pasted into Confluence as the "POC Results" page, so it must always show where the POC stands. It is never written all at once at the end.

**Writing and pasting:** both devs write their results here, in the repo. **Only Jaco pastes into Confluence**, always from `main`, so nobody overwrites the page: a first version after the Jan 8 demo, and the final one after the Jan 25 to 28 staging run-through. Never edit the Confluence page directly; change it here and paste again.

**When:** after a task's commit lands (and after each write-up or human-run check), the same session updates the sections the task proves, then commits in this docs repo: `PRDV-24238 - Update POC Results For Task N`.

**What to fill in each section's Results block:**
- **Status:** one of the values at the top of the page.
- **Shown:** what was demonstrated or proven by tests.
- **Evidence:** test names, the command that ran them and its pass count, or "human-run check" with what was observed. Screenshots go to the Confluence page later; name them here.
- **Findings:** what we learned that the SD/TS or the app team needs (Maya behaviour, gaps, surprises). Also update the Summary table row and, at Task 20, the Demo scenarios table.
- **Open items:** questions for Maya or the business, and anything moved to staging.

**Which task fills which section:**

| Task or work | Sections |
|---|---|
| Tasks 3, 4, 13, 22 | AC1 (connections, keys, auth) |
| Tasks 4, 6, 12, 16, 18; QR Ph write-up | AC2, AC7 |
| Tasks 6, 11 (`openapi.yaml`); app integration spec | AC3 |
| Tasks 5a, 5b, 7, 8, 9, 15, 24; Task 20 human-run checks | AC4 |
| Task 4 error mapping; Task 20 human-run checks (`TESTING.md` Section 4) | AC5 |
| Any change to `design/`; Task 23 | AC6 |
| Task 21 or the refund write-up (Jaco) | AC8 |
| Tasks 10, 11, 17; wallet-linking write-up | AC9 |
| Task 15 (fields copied to the SMOP payment); settlement-report reference check (Jaco) | AC10 |
| Authorize-and-capture write-up (Kazuya) | AC11 |
| Maya environment and merchant-account answers (Jaco) | AC12 |
| Task 20 run-through | Demo scenarios table, Summary, Risks, Next steps, Overall recommendation |

**Rules (the page goes to Confluence):** no dates and no people's names or roles ("the PO decided"): state results impersonally. Write "Section 5.4", never "§5.4". No keys, `.env` values, test card numbers or passwords, and no commercial figures. Keep the "What to show or discuss" lists as agreed; if scope changes, change the list and say why under Findings.
