# Kickoffs

One section per task: owner, when, what it depends on, the files, what to build, and the tests that prove it. Interfaces are in `CONTRACTS.md`; test rules in `TESTING.md`. Every task is test-first: write the tests, run them and see them fail, implement, run them and see them pass, then commit with the message given. **Then update the docs it affects** (table in the docs repo's `CLAUDE.md`), including `POC-RESULTS.md` for the ACs the task proves (`README.md` Section 7), and commit them in the docs repo on a `docs/PRDV-24238-<topic>` branch for a docs PR (rules in the docs repo's `CLAUDE.md`). Commits are atomic (`README.md` hard rule 9): the commit message given is the task's main commit; split it when the task holds separable changes.

Each task says which step of the build ladder it uses: 2 = reuse what's in the repo, 3 = Django/DRF/stdlib built-in, 4 = DB constraint, 5 = installed dependency, 6 = new code.

---

## EPH (`omi-enterprise-payment-hub`)

### Task 1: Repo skeleton, settings, error format, Mangum entry (Jaco, Dec 21)

Ladder 6 (new repo), 3 for everything inside.

- **Build:** `requirements*.txt` (exact `==` pins, Django 5.2.x latest patch), `pyproject.toml` (ruff, black, pytest settings), `Makefile` (targets in `LOCAL-SETUP.md` Section 3), `Dockerfile` (`python:3.12-slim`), `.dockerignore` (`.env`, `.git`), `docker-compose.yml` (`db`, `app`, `scheduler`, `demo`, and `test` with no `env_file`; `app` and `scheduler` get `extra_hosts` for `host.docker.internal`; `app`, `scheduler` and `demo` sit in the profile `stack`, and `make up` leaves `scheduler` out until Task 9; `db` uses trust auth on `127.0.0.1:5433`), `.env.example` (names only), `.gitignore`, `README.md`, `CLAUDE.md` (copied from the docs repo's `poc-team-pack/claude/eph-CLAUDE.md`), `GLOSSARY.md` and `docs/adr/0001-maya-payments-use-own-gateway-id.md` (the repo copies count from now on), `eph/settings.py`, `urls.py`, `asgi.py`, `lambda_handler.py` (`Mangum(get_asgi_application(), lifespan="off")`), `eph/api/errors.py` (`EphError(code, message, status)`, `eph_exception_handler`), `/healthz`, `/v1/schema/`, `/v1/docs/`.
- **Tests:** `test_healthz_returns_ok`, `test_eph_error_renders_code_and_message`, `test_drf_validation_error_uses_validation_error_code`, `test_not_authenticated_maps_to_unauthorized`, `test_lambda_handler_serves_healthz` (sample API Gateway v2 event from `tests/aws_events.py`).
- **Then (human runs):** `make up` and open `http://127.0.0.1:8010/healthz` from the host, to prove the stack starts in one command.
- **Commits:** `PRDV-24238 - Add EPH Project Skeleton`, `Add API Error Format`, `Add OpenAPI Schema And Swagger Docs`, `Add Lambda Entry Point`, `Add Repo Rules, Glossary And Gateway ADR`

### Task 2: Data model and constraints (Jaco, Dec 22)

Ladder 4 (the DB carries the money and tenancy rules), 3 (`TextChoices`, `CheckConstraint`).

- **Build:** models from TS Section 3 with its field names: `BusinessUnit`, `ApiKey`, `MerchantAccount`, `Payment` (plus `redirect_url`, nullable), `Refund`, `PaymentEvent`, `CallbackOutbox`, `Customer`, `SavedCard`. Migration order: business_units → cards → payments → callbacks. UUID PKs on Payment, Refund, SavedCard and the outbox `event_id`. Composite tenancy FKs as `RunSQL` with `reverse_sql`. Every foreign key is `PROTECT`. Set `Meta.db_table` to the TS Section 3 name on all 9 models. Add the four modules to `INSTALLED_APPS` in `eph/settings.py`; no `apps.py` is needed. Run `make manage ARGS="makemigrations business_units cards payments callbacks"`: without the names, Django finds no changes in a new module.
- **Tests** (each `IntegrityError` inside `pytest.raises(...)` and `transaction.atomic()`): reference unique per business unit (and allowed in another), amount positive, refunded ≤ amount, currency PHP, unknown status rejected, merchant account belongs to the business unit, saved card shares the merchant account, one outbox event per (payment, type), one open void per payment, customer unique per merchant account, provider card token unique while not removed, customer's merchant account belongs to the business unit, exactly one subject per outbox row, one outbox event per (saved card, type) and per (refund, type), merchant account unique per (provider, code), one default merchant account per business unit, business unit code unique, API key prefix unique, saved card's customer shares its merchant account, refund amount positive, refund idempotency key unique per payment, Maya payment ID unique per merchant account.
- **Commits:** `PRDV-24238 - Add Business Unit Models`, `Add Customer And Saved Card Models`, `Add Payment And Refund Models`, `Add Callback Outbox Model`

### Task 3: Business units, API keys, return URL allowlist (Jaco, Dec 23)

Ladder 3 (`hashlib`, `secrets`, `hmac.compare_digest`, DRF auth classes).

- **Build:** `create_api_key` (returns `eph_<prefix>_<secret>` once, stores prefix + sha256), `authenticate_api_key`, `revoke_api_key`, `is_allowed_return_url`, `get_merchant_account`, `get_callback_secret` (`EPH_CALLBACK_SECRET_<ref>`), `BusinessUnitApiKeyAuthentication`, `IsBusinessUnit`, `business_unit_of(request)`, and the command `eph_create_business_unit` **(human runs it; it prints the key once)**.
- **Watch:** the `--return-url` hosts must match omi-backend's `APP_BASE_URL` exactly (`127.0.0.1` is not `localhost`). The `--callback-url` uses `host.docker.internal:8000`, because EPH calls it from its container (`LOCAL-SETUP.md` Section 5).
- **Tests:** raw key stored nowhere, bearer key authenticates, revoked key rejected, two active keys both work, inactive business unit rejected, wrong secret with a valid prefix rejected, allowlist ignores the query and matches the path, other host/scheme/port/fragment rejected, default merchant account used when no code is given, malformed key rejected, a new endpoint needs a key by default, health and docs stay public, lookalike return URLs rejected, inactive or another unit's merchant account not found, missing or empty callback secret refused, the setup command saves everything or nothing.
- **Commits:** `PRDV-24238 - Add Business Unit API Keys`, `Require API Keys On EPH Endpoints`, `Add Return URL And Merchant Account Checks`, `Add Business Unit Setup Command`

### Task 4: Provider interface and Maya Vault client (Jaco, Dec 28)

Ladder 5 (`requests`) + 6.

- **Needs:** nothing to start. The six fixtures are recorded from the sandbox (`TESTING.md` Section 3). `requests` and `responses` are already pinned (added with Task 5a).
- **Build:** `eph/providers/base.py` (dataclasses, errors, protocol, `get_provider`, which imports `MayaProvider` inside the function), `maya/credentials.py`, `maya/client.py` (`MayaHttp`: Basic auth `base64("<key>:")`, global timeout, `response.json(parse_float=Decimal)`; timeout, connection error and 5xx → `ProviderTimeout`; 4xx → `ProviderError`), `maya/mapping.py` (`to_snapshot`, `to_card`, `allowlist`), `maya/provider.py` with `create` dispatching to `_create_card` (this task), `_create_saved_card` and `_create_wallet` (stubs raising `NotImplementedError`), `get_status`, `find_by_reference`.
- **Rules added while building** (`CONTRACTS.md` Section 5): an unknown reference may come back as an empty list or as `404 PY0009`, and both mean "not found"; a success reply EPH can't read, and a redirect, are unknown results; a missing key or base URL raises `ImproperlyConfigured`; the secret key is already picked by payment method, wallet included.
- **Tests:** create sends RRN, amount (`1500.5` as a JSON number) and the same return URL for success/failure/cancel; Basic auth with the Vault secret key; `get_status` maps approval code, receipt number, transaction ID, last4, brand and `paid_at` in UTC; every row of the status mapping; card state mapping; `find_by_reference` returns a list; timeout and 5xx raise `ProviderTimeout`; 4xx and a reused token raise `ProviderError` with Maya's code; the allowlist drops buyer and metadata; `float` conversion exact for 2 places; `test_snapshot_amount_parses_json_number_exactly` (`99999.99`, `1500.1` → `1500.10`).
- **Commits:** `PRDV-24238 - Add Maya API Client`, `Add Maya Payment And Card Mapping`, `Add Provider Interface And Maya Vault Client`, `Use Recorded Maya Sandbox Replies In Tests`, `Treat Unclear Maya Replies As Unknown Results`, `Treat Refused Maya Lookups As Unknown Results`, `Leave Unknown Maya Card States Unmapped`, `Keep Only The Last Four Card Digits`
- **After this task:** Kazuya branches `feature/PRDV-24238-maya-wallet` for Task 12's client part.

### Task 5a: Signed callback outbox with inline delivery (Jaco, Jan 4)

Ladder 3 (`hmac`) + 5 (`requests`, pinned in this task because Task 4 hadn't landed) + 6. Needs only Tasks 2 and 3. Built on `feature/PRDV-24238` right before Task 7, which consumes it. The sweeper is Task 5b (Kazuya, part 2).

- **Build:** `eph/callbacks/signing.py` (`sign`) and `services.py` (`enqueue`, `deliver`, `try_inline`, `cancel_pending`; see `CONTRACTS.md` Sections 3 and 5). `deliver` signs with the send-time timestamp on every attempt and sends only if the row is still `pending`.
- **Tests:** signature = HMAC-SHA256 of `timestamp.` + body; same subject and type queued twice keeps one; inline 2xx marks `sent` with valid headers (the `responses` callback recomputes the signature with the runtime secret); inline failure leaves `pending` with `last_error`; `deliver` skips a row that is no longer `pending` (no HTTP call); `cancel_pending` marks only that card's pending rows. Added during the build: a connection error and a missing callback secret each return `False` and store `last_error`; a redirect is not followed and counts as a failure; a database error on the read or the final update returns `False` instead of raising.
- **Commits:** `PRDV-24238 - Add Requests And Responses`, `Add Callback Signing`, `Add Signed Callback Outbox With Inline Delivery`, `Keep Callback Delivery From Raising On Database Errors`

### Task 5b: Callback outbox sweeper (Kazuya, Jan 13 to 14, with Task 9, reviewed by Jaco)

Ladder 3 (`select_for_update(skip_locked=True)`). Branch `feature/PRDV-24238-safety-nets`. Until it lands, a failed inline callback waits in the outbox (fine for the Jan 8 demo, which doesn't show demo 8).

- **Build:** `sweep(now, batch_size=50)`: one transaction claims due `pending` rows ordered by `next_attempt_at` with `skip_locked`, sets `attempts += 1` and the next attempt time, and commits. Only then does it send each row with `deliver(timeout=5.0)`. No lock is held during HTTP. A failed tenth attempt → `dead` and `EPH-ALERT callback dead`.
- **Tests** (`tests/callbacks/test_sweep.py`): sweep skips rows not due; sweep moves the next attempt before sending (`attempts == 1` in the DB and the `atomic_blocks` baseline at send time); tenth failure → `dead`; a delivery timeout counts the attempt and stays `pending`; `test_retry_signs_with_send_time_timestamp` (enqueue with `now` an hour back, then `sweep`: the `responses` callback sees an `X-Payment-Timestamp` within 300 s of the real time and a signature that verifies).
- **Commit:** `PRDV-24238 - Add Callback Outbox Sweeper`

### Task 6: Create payment (card, one-time) and status API (Jaco, Dec 29)

Ladder 3 (DRF, the existing unique key as the idempotency guard) + 6.

- **Build:** `eph/payments/services.py` (`create_payment`, `get_payment`, `get_payment_by_reference`, `adopt_match`), `objects.py` (`payment_object`), `eph/api/ids.py`, serializers, views and URLs for `POST /v1/payments`, `GET /v1/payments/{id}`, `GET /v1/payments?reference=`.
- **Create flow:**
  1. Validate (reference regex, amount, currency, method rules, metadata ≤ 8 KB, return URL allowlist).
  2. `request_hash` = sha256 of the canonical body.
  3. Insert a pending row in `atomic()`. On `IntegrityError`: same hash → return it (200); different → 409.
  4. Outside any transaction, call Maya with `return_url = {EPH_PUBLIC_BASE_URL}/return/pay_…`.
  5. On `ProviderTimeout`: look up by reference. Empty and no `saved_card_id` → create once more. Empty with `saved_card_id` → never again; leave pending. Not empty → `adopt_match` (`CONTRACTS.md` Section 5): exactly one match is adopted (Task 7 applies its status); otherwise it alerts and the payment stays pending. Lookup also times out → pending, `redirect_url` null.
  6. 4xx `ProviderError` → `failed` plus a `payment_event`, no outbox row. A 401, 403 or 429 also logs `EPH-ALERT create refused`.
  7. Save `provider_payment_id` and `redirect_url` in a short `atomic()`.
- **Tests:** `test_repeat_same_body_returns_same_payment_and_redirect_url` (one Maya call), `test_amount_three_decimals_rejected`, `test_timeout_lookup_foreign_amount_not_adopted_and_stays_pending`, `test_timeout_lookup_two_matching_results_alerts_and_stays_pending`, `test_repeat_while_redirect_url_null_returns_pending_and_no_second_maya_create`, `test_row_committed_before_maya_call` (`atomic_blocks` baseline), `test_repeat_different_body_409_idempotency_conflict`, reference rules (`C-1`, 37 chars, a space → 400; `FB_SMOA_RRN-1` → 201), `"1500.5"` → 400 (exactly 2 decimals), return URL not allowlisted → 400, timeout then empty lookup creates once more, timeout then one match adopts, 4xx → `failed`, `test_maya_5xx_goes_to_lookup_not_failed`, get by ID and by reference, another unit's payment → 404, missing key → 401.
- **Then:** `make schema` (three routes in `openapi.yaml`). Carry-over from the Task 3 review: a drf-spectacular authentication extension adds the Bearer scheme to `openapi.yaml`.
- **Added during the build:** a Maya `404 PY0009` lookup counts as empty; a lookup that fails (timeout, 5xx or another 4xx) leaves the payment pending; a second create that times out stays pending, and one rejected with a 4xx marks it `failed`, except a token already used (`ProviderTokenUsed`), which proves the first create reached Maya: it stays pending with `EPH-ALERT create retry token already used`; an adopted payment keeps Maya's `verificationUrl` only when the lookup returns one; a Maya rejection returns `201` with `status: failed`; `amount` must be a JSON string; `metadata` must be an object; a malformed or unknown `pay_` ID is `404`; `GET /v1/payments` without `reference` is `400`. Shared fixtures `api` and `pending_payment` are in `tests/conftest.py`. From the code review: a repeat is found by reference before the allowlist and merchant-account checks, so it still returns after either changes; a create that never reaches Maya (missing Maya key or URL, missing `EPH_PUBLIC_BASE_URL`, a method not built yet) is marked `failed` with `EPH-ALERT create not attempted`; a trailing slash on `EPH_PUBLIC_BASE_URL` is dropped; `save_card` and `saved_card_id` get `400` until Task 10 removes the guard in `eph/api/serializers/payments.py`; `adopt_match` prefers the Maya ID already saved and keeps the saved `redirect_url` when the match has none. From the PR 4 review: a create refused with 401, 403 or 429 is still `failed` and logs `EPH-ALERT create refused`; the retry create refused with 401, 403 or 429 stays pending with `EPH-ALERT create retry refused`; `amount` must match `^\d{1,9}\.\d{2}$`, so `"1500.5"` is `400`.
- **Commits:** `PRDV-24238 - Add Prefixed Public IDs`, `Add Payment Object`, `Create Card Payments Through Maya`, `Add Create Payment And Status API`, `Add Bearer Scheme To OpenAPI`, `Keep Payment Pending When Retry Token Was Already Used`, then from the PR 4 review `Merge PR 3 Review Fixes`, `Alert When Maya Refuses A Create For Key Or Rate Limit`, `Require Exactly Two Decimal Places In Amounts`, `Keep Payment Pending When Maya Refuses The Retry Create`

### Task 7: Apply provider status and return route (Jaco, Jan 4 to 5)

Ladder 6. The single locked write path for webhook, return, requery and create. Builds on Task 5a (same day).

- **Build:** `apply_provider_status` (rules in `CONTRACTS.md` Section 4: mismatch guard, duplicate-success alert, allowed transitions, `succeeded_late`; `delay_seconds = 60` for webhook and return, else 0), `append_query`, and `GET /return/{payment_id}`: decode (unknown → 404), `get_status`, apply with source `return`, `try_inline`, then `302` to `return_url` with `status=<current>`. A Maya timeout or error → the payment's stored status (`pending` unless already final). Also wire Task 6's adopt branch to `apply_provider_status(source="api")` + `try_inline`.
- **Tests:** `test_return_preserves_existing_query_and_signature` (base64 `%2B` and `%3D` unchanged, `&status=succeeded` appended), `test_return_when_maya_still_pending_redirects_pending_and_enqueues_nothing`, `test_amount_mismatch_snapshot_not_applied`, success copies fields, the return queues `payment.succeeded` 60 s out and inline marks it sent, inline failure leaves the row for the sweeper, duplicate apply keeps one outbox row, `expired`/`failed`/`cancelled` then succeeded send `succeeded_late`, succeeded then failed is ignored and audited, `test_second_success_with_other_provider_id_alerts`, `test_non_binary_amount_snapshot_applies`, `test_create_timeout_adopted_success_is_applied_and_queued`, `test_status_and_outbox_written_in_one_transaction` (`enqueue` patched to raise → still pending), unknown ID → 404, Maya timeout on return → `pending`.
- **Added during the build:** `try_inline` is queued with `transaction.on_commit`, so it can never run inside a transaction. The same status again is a no-op (no audit event). A missing reference, amount or currency counts as a mismatch. A success with no Maya payment time uses the time it was applied. A failed, expired or cancelled answer about another Maya payment with our reference changes nothing (only a success of it is applied). `adopt_match` also requires the same reference before it saves anything. The return route redirects the stored status without calling Maya when the payment has no Maya ID yet, and ignores the browser's `Accept` header. New in `eph/payments/services.py`: `find_payment` and `refresh_on_return`. `SCHEMA_PATH_PREFIX` pinned so the existing OpenAPI tags stay `payments`.
- **From the PR 5 review:** when Maya can't answer on return (timeout, error, or no Maya ID yet), the redirect carries the payment's stored status, read fresh from the database, so a payment that already failed skips the loader. A Maya status with no mapping is audited as `unmapped_status` with its raw status. Tests: `test_maya_timeout_on_return_redirects_stored_final_status`, `test_payment_without_maya_id_redirects_stored_final_status`, the two stale-object tests, `test_unmapped_status_changes_nothing_and_is_audited`, `test_unmapped_status_on_a_final_payment_keeps_it`.
- **Commits:** `PRDV-24238 - Add Return URL Query Helper`, `Match Reference Before Adopting A Lookup Result`, `Add Provider Status Transitions`, `Apply Adopted Status On Create Timeout`, `Add Return Route`, then from the PR 5 review `Merge PR 4 Review Fixes`, `Redirect The Stored Status When Maya Status Is Unknown On Return`, `Audit Unmapped Maya Statuses As Ignored Events`

### Task 8: Maya webhook endpoint and replayed-webhook tests (Kazuya, Jan 11 to 12, reviewed by Jaco)

Ladder 5 (`cryptography` for RSA) + 6. Never registered with Maya in the POC. Branch `feature/PRDV-24238-safety-nets` (`CONTRACTS.md` Section 1).

- **Build:** `eph/api/source_ip.py` (`get_source_ip`: API Gateway's `sourceIp` under Mangum, else `REMOTE_ADDR`; never `X-Forwarded-For`), `providers/maya/webhooks.py` and `verify_webhook` (signature first, with the PEM in `EPH_MAYA_{ref}_WEBHOOK_PUBLIC_KEY`; header names and signed-message format copied from Maya's "Webhook Security" page and recorded in the ticket; then the IP against `EPH_MAYA_WEBHOOK_IPS`; returns the snapshot, or `None` when verification fails), `get_merchant_account_by_code`, `apply_webhook` in `eph/payments/services.py` (`CONTRACTS.md` Section 5), and `POST /webhooks/maya/{merchant_account_code}`.
- **Behaviour:** unknown account → 404. A deactivated merchant account still gets its webhooks processed, with the same signature and IP checks; only new payments on it are refused (Task 3). Failed verification → 401, `EPH-ALERT webhook rejected`, nothing stored. Otherwise the view calls `apply_webhook`, then `try_inline` if an event was queued. It never imports `providers/maya/` or writes a table itself. A card-verification (`C-`) or unmatched reference → audit only. Always 200 after verification. Never calls Maya.
- **Tests** (`tests/api/test_maya_webhook.py`; signing helper `tests/maya_signing.py`): valid signature and IP → paid, 200; bad signature → 401, nothing stored; IP not allowlisted → 401; forged `X-Forwarded-For` ignored under Mangum; duplicate keeps one outbox row; failed after success ignored; late success after expiry → `succeeded_late`; card-verification webhook audit only; unmatched reference audited, 200; a verified body that isn't a payment audited, 200; `test_webhook_for_inactive_merchant_account_still_marks_paid`; the webhook never calls Maya.
- **Commit:** `PRDV-24238 - Add Maya Webhook Endpoint`

### Task 9: Scheduled runner and payment requery (Kazuya, Jan 13 to 14, reviewed by Jaco)

Ladder 3 (a management command; later an EventBridge Lambda). Same branch as Task 8; Task 5b's `sweep` lands with it.

- **Build:** `requery_pending_payments(now, older_than=5 min, batch_size=50)`: `get_status` by Maya ID, or `find_by_reference` and Task 6's `adopt_match` when there is none; apply with source `requery`; one timeout doesn't stop the batch. `run_once(now)` runs the payment requery, the card requery (Task 11) and `sweep`. Command `eph_run_scheduled [--loop SECONDS]`; `scheduled_handler` in `lambda_handler.py`. Import `run_once` **inside** `scheduled_handler`: a top-level import loads the models before Django is set up, which stops the whole Lambda, API included, from starting. pytest hides this.
- **Also:** add `scheduler` to `make up` in the `Makefile`, and update `LOCAL-SETUP.md` Sections 1 and 3.
- **Tests** (`tests/payments/test_requery.py`, `tests/test_scheduled.py`): skips payments younger than 5 min; a success is delivered by the sweep in the same run; stays pending while Maya is pending; never expires from our own clock (2 hours old, Maya pending → pending); continues after one timeout; no Maya ID → reference lookup; reference lookup with a foreign amount not adopted; two matches → alert, pending; adopts a saved-card payment left pending by a create timeout (no charge call); `scheduled_handler` runs once; `test_lambda_handler_imports_in_a_fresh_process` (`python -c "import eph.lambda_handler"` in a subprocess exits 0).
- **Commit:** `PRDV-24238 - Add Scheduled Requery And Sweeper Runner`

### Task 10: Pay and save, and pay with a saved card (Jaco, Jan 11 to 13)

Ladder 6, reusing Tasks 6 and 7.

- **Build:** `eph/cards/services.py` (`get_or_create_customer`, `start_pay_and_save`, `get_chargeable_card`, `refresh_card_from_provider`, `on_payment_succeeded`), `cards/objects.py` (`card_object`), provider `create_customer`, `link_card`, `get_card`, `_create_saved_card` ("Create Customer Payment").
- **Order inside `create_payment`:** (a) validation, including `get_chargeable_card`; (b) the insert, where a 200 or 409 repeat returns before any Maya call; (c) for `save_card`, only after a new insert: customer, link the card, link the payment to the card; (d) the charge. If (c) fails, by timeout or 4xx, mark the payment `failed` with a `payment_event` (source `api`) and no outbox row, as in Task 6 step 6: no charge was sent, and left pending it would stay pending forever. An unknown result from (d) stays pending. A final create response (path D) goes through `apply_provider_status(source="api")` and `try_inline` and returns `redirect_url = ""`.
- **Pay and save:** when its payment moves to `succeeded`, `apply_provider_status` registers `on_commit` → `on_payment_succeeded` (reads the card; `VERIFIED` → `card.saved`). If that read fails, Task 11's card requery catches it.
- **Tests:** call order customer → link → customer payment; `card.saved` only when verified; a failed payment sends no `card.saved`; one customer per merchant account; saved card without 3DS is final in the create response (`succeeded`, `redirect_url == ""`, outbox due now); another customer's card → 404; unverified or removed card → 404; `customer_ref` required; timeout then one match → adopted, one charge call; `test_saved_card_timeout_empty_lookup_never_recharges`; `test_maya_5xx_looks_up_before_failing`; lookup also times out → pending, no second charge; two matches → alert, adopts neither; `test_repeat_pay_and_save_links_card_once`; `test_pay_and_save_setup_failure_marks_failed_without_charging` (customer or link call, timeout or 4xx: 201 `failed`, no charge call, no outbox row, and a repeat makes no Maya call). On-commit tests run inside `django_capture_on_commit_callbacks(execute=True)`.
- **Commit:** `PRDV-24238 - Add Pay And Save And Saved Card Payments`

### Task 11: Save a card only, card return, card requery, list and remove (Jaco, Jan 14 to 18)

Ladder 6. If cards are behind at the Jan 15 checkpoint, it lands on staging during the run-through week instead.

- **Build:** `save_card` (commit a `save_only` row with a `C-` reference first, then link at Maya with redirect `/return/cards/card_…`; return the card and Maya's verification URL), `list_cards`, `remove_card` (Maya delete with **no row lock held**, a Maya 404 counts as deleted; then in one `atomic()` set `removed_at` and `cancel_pending`), `requery_cards` (`save_only` cards not final, and `pay_and_save` cards not final whose payment succeeded; only `save_only` cards expire after 15 min, sending `card.save_failed`), the card endpoints and `GET /return/cards/{card_id}`.
- **Tests:** row committed before the link call (`atomic_blocks` baseline); card return verified → `card.saved`, redirect `verified`; return failed → `card.save_failed`; `test_card_return_while_verifying_redirects_pending_and_enqueues_nothing`; Maya timeout on card return → `pending`; requery expires save-only after 15 min; `test_card_requery_verifies_pay_and_save_card_after_payment_succeeded`; pay-and-save never expired; list shows only that customer's verified, not-removed cards; remove deletes at Maya then marks removed; no lock during the Maya call; `test_remove_cancels_pending_card_saved_outbox_row`; Maya failure on remove → 502, card kept; removed then a late refresh sends no `card.saved`; re-linking the same token keeps one row; another customer's card → 404; return URL must be allowlisted.
- **Then:** `make schema`.
- **Commit:** `PRDV-24238 - Add Save Card Only And Card Management`

### Task 12: Maya Wallet one-time payment in EPH (Kazuya, Jan 4 to 5, reviewed by Jaco)

Ladder 2 (reuses `MayaHttp`, the mapping, `create_payment` and the return route). Branch `feature/PRDV-24238-task-12` from `main`, which has Tasks 6 and 7; PR into `main`.

- **Needs:** fixtures recorded by Kazuya. `pwm_create.json` is recorded; `pwm_payment_success.json` and `pwm_payment_failed.json` are still to record.
- **Build:** `_create_wallet`: `POST /payby/v2/paymaya/payments` with the Pay with Maya **public** key from `maya_public_key(merchant_account, "pwm")` (`totalAmount` with `value` and `currency`, `requestReferenceNumber`, the same EPH return URL for success/failure/cancel, no metadata). Maya's reply is only `paymentId` and `redirectUrl`. Snapshot: `provider_payment_id = paymentId`, `redirect_url = redirectUrl`, `status = None`. `get_status` / `find_by_reference` already use the Pay with Maya **secret** key when `method == "maya_wallet"` (built in Task 4). A wallet create may be retried after an unknown result: the shopper never saw the first page.
- **Tests** (`tests/providers/test_maya_wallet.py`, `tests/api/test_wallet_payments.py`): uses the Pay with Maya public key and the RRN; returns Maya's redirect URL; status uses the Pay with Maya secret key; success maps receipt and approval code when present, else `None`; insufficient balance maps to `failed`; card fields with `maya_wallet` → 400; return route marks succeeded and queues the callback.
- **Live check (Kazuya runs, own `.env`):** create a wallet payment with an `EPHPOC-` reference, pay with Maya's success account, open the return route, `GET /v1/payments/{id}`. Repeat with the insufficient-balance account. Record in the ticket whether wallet payments return `receiptNumber` / `approvalCode`.
- **Commits:**
  - `PRDV-24238 - Create Maya Wallet Payments Through Pay With Maya`: merged (EPH PR #12).
  - `PRDV-24238 - Map Maya Wallet Payment Status`: only if the success recording needs it.
  - `PRDV-24238 - Add Maya Wallet One-Time Payment`

### Task 22: Load secrets from AWS Secrets Manager (Jaco, by Jan 15)

Ladder 5 (`boto3`, new pin in `requirements.txt`). Needed before the first staging deploy on Jan 18, so it does not move if cards are behind at the Jan 15 checkpoint. Needs no AWS access and no Maya keys to build: tests use a fake client.

- **Why:** Solution Design Section 6 says EPH reads its secrets from Secrets Manager at runtime. Today the code reads only environment variables. The names and the code that reads them (`get_callback_secret`, `maya_keys`, `EPH_SECRET_KEY`) stay as they are; this task fills those variables at start-up.
- **Build:** `eph/secrets_loader.py` with `load_secrets()`, called at the top of `eph/settings.py` before anything is read, so the API, the scheduled job and `manage.py` all get it. Three plain settings, set by the deploy file:
  - `EPH_SECRET_IDS`: comma-separated entry names. Each entry is a JSON object of variable name to value, copied into `os.environ`.
  - `EPH_DATABASE_SECRET_ID`: the entry with the database role's `username` and `password`.
  - `EPH_DATABASE_ENDPOINT`: `host:port/name` of the RDS Proxy and database. With the entry above it builds `DATABASE_URL` (user and password URL-quoted, `sslmode=require`).
- **Behaviour:** with `EPH_SECRET_IDS` and `EPH_DATABASE_SECRET_ID` unset (local, tests) it does nothing, never imports `boto3`, and `.env` works as today. A missing, unreadable or malformed entry stops the start-up with an error that names the entry and never a value. Values are read once per container, so a changed secret needs a new deploy or restart. The migration runner uses the same code with the migration role's entry.
- **Tests** (`tests/test_secrets_loader.py`, values from `secrets.token_hex`): nothing set → no AWS call and the environment is unchanged; every entry is loaded; a database password with `@`, `/` and `%` survives `dj_database_url.parse`; a missing entry and invalid JSON raise with the entry name; no secret value appears in the error or the logs; `eph.settings` loads the secrets before reading them (fresh process with a fake client).
- **Docs:** add the three names to `LOCAL-SETUP.md` Section 4 as "not set locally".
- **Later:** when SM has its own Maya account, the values in the Maya entries change. The names and the code don't.
- **Commit:** `PRDV-24238 - Load Secrets From AWS Secrets Manager`

### Task 23: Table access for the app's database role (Jaco, by Jan 15)

Ladder 4 (Postgres grants). Needed for the first staging deploy, like Task 22.

- **Why:** Technical Specification Section 3 says the app's role can't update or delete `payment_event`. DevOps creates the two roles, but the tables exist only after the first migration, so the grants are ours.
- **Build:** the command `eph_grant_app_access --role <app role>` (`eph/business_units/management/commands/`), run with the **migration role** after every `migrate`. In one transaction it revokes the app role's access to EPH's tables, then grants it again:
  - `payment_event`: `SELECT` and `INSERT` only.
  - Every other EPH table (from Django's models, so a new table is covered): `SELECT`, `INSERT`, `UPDATE`. No `DELETE`, because the design marks rows removed and never deletes them.
  - The role name is quoted with `psycopg.sql.Identifier`. A role that doesn't exist fails with a clear message.
- **Watch:** a role that owns the tables ignores these grants, so the app must never connect as the migration role. Grants only cover tables that exist, so a new table is unreadable to the app until the command runs again: it belongs in the same step as `migrate`.
- **Tests** (`tests/business_units/test_grant_app_access.py`; create a role inside the test transaction and use `SET LOCAL ROLE`, no `transaction=True`): the app role adds and reads a `payment_event` row; `UPDATE`, `DELETE` and `TRUNCATE` on it are refused; it adds and updates a payment and locks it with `SELECT … FOR UPDATE`; `DELETE` on a payment is refused; an earlier `GRANT ALL` is removed; running twice gives the same result; unknown role → clear error.
- **On staging (human runs):** `migrate`, then `eph_grant_app_access`, then the setup command. Then try one `UPDATE` on `payment_event` as the app role and see it refused.
- **Commit:** `PRDV-24238 - Add App Role Table Access Command`

---

### Task 24: Support commands: recheck payments and resend callbacks (Kazuya, after Tasks 5b and 9, reviewed by Jaco)

Ladder 2 (reuses Task 9's lookup, Task 7's `apply_provider_status` and Task 5b's `sweep`). The date is set at the Jan 15 checkpoint, next to Task 17. It doesn't block "staging ready" on Jan 29, but it must be done before UAT.

- **Why:** EPH runs on Lambda, so nobody can log in and fix a payment by hand, and each new script on production needs its own request to ITSS. These two commands cover the likely payment problems without new code.
- **Build 1, `eph_recheck_payments --payment pay_… [--payment …]`** (`eph/payments/management/commands/`): asks Maya for each payment and applies the answer through `apply_provider_status` with source `requery`. Move Task 9's per-payment lookup into one function that both use. It also works on `failed`, `expired` and `cancelled` payments, which the every-minute requery skips. It never moves a `succeeded` payment back: it prints the difference for a person to look at.
- **Build 2, `eph_resend_callbacks --payment pay_… | --card card_…`** (`eph/callbacks/management/commands/`): sets that payment's or card's `dead` outbox rows to `pending`, due now, `attempts = 0`; the sweeper sends them within a minute. The `event_id` stays the same. A row already `sent` is resent only with `--include-sent`. A `card.saved` row for a removed card is skipped.
- **Both commands:** a dry run by default, which changes nothing in EPH and prints one line per ID; `--commit` applies it and then needs `--by` and `--reason`. Each commit run logs `EPH-AUDIT` with the command, the IDs, who and why. At most 100 IDs per run, to stay well under Lambda's 15 minutes. One bad ID or Maya timeout is reported and doesn't stop the rest. Never print payloads, tokens or keys.
- **Build 3, only once DevOps and ITSS agree how commands are started:** `command_handler` in `lambda_handler.py`, which runs only these two commands (any other name is refused) with the app's database role. Migrations and `eph_create_business_unit` stay out of it.
- **Tests** (`tests/payments/test_recheck_command.py`, `tests/callbacks/test_resend_command.py`, `tests/test_command_handler.py`): dry run changes no row; pending and Maya paid → `succeeded` with one event and one outbox row; `failed` and Maya paid → `payment.succeeded_late`; `succeeded` and Maya failed → unchanged and reported; a different amount is not applied; one timeout doesn't stop the rest; no Maya ID → reference lookup; `dead` → `pending` with the same `event_id`, then `sweep` sends it; `sent` skipped without `--include-sent`; removed card skipped; `--commit` without `--by` or `--reason` is refused; more than 100 IDs refused; the handler refuses a command that isn't on the list.
- **Watch:** before using `--include-sent` on `payment.succeeded_late`, check with Task 15's code that omi-backend doesn't record a second Treasury refund.
- **Commits:** `PRDV-24238 - Add Recheck Payments Command`, `PRDV-24238 - Add Resend Callbacks Command`, then `PRDV-24238 - Add Support Command Lambda Handler` once agreed.

## omi-backend (`feature/PRDV-24238`, tests with `make pytest ARGS="…"`)

### Task 13: Maya gateway, routing switch, EPH client (Kazuya, Dec 21 to 22, reviewed by Jaco)

Ladder 2 (copy the `gateways/ewallet/plugin.py` shape) + 5 (`requests`). On omi-backend's `feature/PRDV-24238` (Kazuya owns it).

- **Build:** `PaymentGatewayPluginId.MAYA` (`saleor/payment/types.py`; leave `CHOICES` unchanged: it feeds only `UserPaymentMethod.gateway`, so adding Maya would need an `account` migration, and the POC never writes a Maya `UserPaymentMethod`), `PLUGINS` and the env settings (`saleor/settings.py`), `saleor/payment/gateways/maya/{plugin,client,routing,checkout}.py`. In `checkoutPaymentCreate` (`saleor/graphql/payment/mutations.py`), right after `validate_gateway_eligibility` and before `create_payment`: `gateway = maya_gateway_for(user, gateway, channel_code) or gateway`. Add `MAYA` to the `smop_trans_id` gateway list there and to both gateway tuples in `saleor/core/utils/ipay88.py`. `MayaPlugin` is hidden from `shop.availablePaymentGateways` (`get_payment_gateway` returns `None`; `get_payment_gateway_for_checkout` still returns one). `checkoutComplete` (`saleor/graphql/checkout/mutations.py`) refuses a Maya payment, next to the iPay88 guard (DECISIONS, 2026-12-22).
- **Routing:** `MAYA` only when the user's email is on `MAYA_ENABLED_USER_EMAILS` (case-insensitive) and either Xendit cards with `CARDS` enabled, or the ewallet `PAYMAYA` channel with `PAYMAYA` enabled and no active linked Xendit PayMaya method.
- **Tests:** allowlisted card payment → Maya gateway and a 20-char `smop_trans_id`; allowlisted PAYMAYA → Maya gateway and no Xendit customer call (`checkoutPaymentCreate` never stores `channel_code`; the order gets `PAYMAYA` from the callback in Task 15); not allowlisted, linked PayMaya, channel not enabled, or empty allowlist → stays on Xendit; `perform_complete_checkout` writes `gateway_trans_id` for Maya; plugin loaded; `complete_checkout` creates an order for a Maya payment; `test_amount_str_quantizes` (`1500.5` and `1500.500` → `"1500.50"`); `test_amount_str_rejects_nonzero_third_decimal`; client timeout → `EphUnavailable`; bearer key from settings (set at runtime with `override_settings`). Added during the build: Maya hidden from the shop and checkout gateway lists; `checkoutComplete` refuses a Maya payment; `return_url_for` is `APP_BASE_URL` plus the signed check-order URL; any `requests` failure or a 2xx reply that isn't a JSON object → `EphUnavailable`; path segments quoted; the key read at call time; logs carry no key or payload.
- **Then:** `make makemigrations ARGS="--check --dry-run"` → "No changes detected". The local dev DB reports unrelated `auth` drift; the output is the same before and after Task 13.
- **Commits** (split so each one stands alone): `PRDV-24238 - Add Maya Gateway Plugin`, `PRDV-24238 - Add EPH Client`, `PRDV-24238 - Add Maya Gateway Routing`.

### Task 14: Shared "create order once" step (Kazuya, Dec 23, reviewed by Jaco)

Ladder 2: reuse, not copy. Jaco's own code from PRDV-23934, so moving it is allowed; Jaco reviews. Nothing else in the Xendit view changes.

- **Build:** `saleor/payment/paid_notifications.py` with `PaidNotification`, `create_order_once`, `record_inactive_attempt` and `handle_repeat`. The bodies move unchanged (same messages, event types, logs and responses). `_create_order`, `_inactive_attempt_notification` and `_repeat_notification` in `views/xendit.py` keep their names and become one-line delegates.
- **Baseline first:** run `test_xendit_webhooks.py`, `test_xendit_notifications.py`, `test_xendit_notification_checks.py` and `test_xendit_v3.py`, and record the pass count; it must be the same after the move.
- **Tests:** with a Maya-shaped dataclass notification: one order and the extra fields copied; a second call is a repeat; inactive attempt records the Treasury event once; a repeat with a different provider ID records a second payment. Added during the build: a repeat leaves the copied fields as they were; no extra fields keeps the card fields; the same provider ID records nothing (`saleor/tests/payment/test_paid_notifications.py`, 6 tests).
- **Baseline:** 182 passed on the four files, before and after the move. `test_xendit_webhooks.py` patched `perform_complete_checkout` and `transaction` on `saleor.payment.views.xendit`; those three patch targets now point at `saleor.payment.paid_notifications`, and nothing else in the test changed.
- **Parameters added for Maya** (Xendit passes its old values): `create_order_once(..., log_tag, created_from, extra_fields=None)`, `record_inactive_attempt(..., log_tag, alert_tag=INACTIVE_ATTEMPT_LOG_TAG)`, `handle_repeat(..., log_tag)` (`CONTRACTS.md` Section 6).
- **Commits** (the move apart from the change): `PRDV-24238 - Move Paid Notification Step Out Of The Xendit View`, `PRDV-24238 - Share Paid Notification Step Between Xendit And Maya`

### Task 15: EPH callback endpoint (Kazuya, Dec 28, reviewed by Jaco)

Ladder 2 (Task 14 functions, `perform_complete_checkout`, the existing `UserCreditCards`).

- **Build:** `saleor/payment/gateways/maya/callbacks.py` (`verify_callback`, `handle_payment_event`, `write_card_copy`, `MayaPaidNotification` with `event` and `outcome` set from the type), `saleor/payment/views/maya.py` (`EphCallbackView`), the `eph-callback` URL. Branch order in `CONTRACTS.md` Section 3.
- **From Task 14:** call `create_order_once(..., log_tag=..., created_from="maya_callback", extra_fields={"approval_code": ..., "charged_at": paid_at, "cc_brand": ..., "cc_last_digits": ...})` with those four names written out, and `record_inactive_attempt(..., alert_tag="MAYA-ALERT")`. `handle_repeat` logs under `log_tag`, so a second capture shows up under the `MAYA-ALERT` search only if `log_tag` contains it. The step's tests fake `perform_complete_checkout`; run at least one success test through the real one (as `post_real_checkout` does in `test_xendit_webhooks.py`), so the copied fields are shown to survive order creation.
- **Card copy:** `card.saved` → inside `atomic()`, lock the User (`pk=int(customer_ref)`), `update_or_create(user, token_id=card id)` with the masked number, brand, `merchant_code_type="MAYA"` and the expiry (or None); delete the user's other Maya copies with the same number and brand. Never log a copy with `%r`. `card.save_failed` and unknown types → 200, logged.
- **Tests:** bad signature → 401; old timestamp → 401; succeeded creates one order with `gateway_trans_id == smop_trans_id`, approval code, last digits, `charged_at` and a `pay_` request ID; a replayed callback creates no second order; paid inactive attempt → Treasury event, no order; `test_active_row_without_order_is_not_treated_as_inactive`; `test_expired_on_inactive_attempt_records_no_treasury_event`; `succeeded_late` → Treasury refund event, no order; `test_order_creation_failure_returns_500_then_retry_creates_one_order`; `test_maya_payment_in_flight_still_creates_order_after_rollback`; failed → no order, 200; unknown reference → 200 ignored; card copy with the marker and a missing expiry; the same card saved twice keeps the newest; a repeated `card.saved` is idempotent.
- **Commit:** `PRDV-24238 - Add EPH Callback Endpoint`

### Task 16: Card checkout branch, token ownership, check-order (Kazuya, Dec 29, reviewed by Jaco)

Ladder 2 (existing `CheckoutView`, failure redirects, `return_url_for`).

- **Pinning test first, on unchanged code:** `test_check_order_without_status_param_renders_loader_for_xendit`. `CheckOrderView` has no tests today.
- **Build:** a Maya branch before the Xendit branch in `saleor/payment/views/main.py`; the Xendit token checks there and in `views/xendit.py` gain `user=payment.checkout.user` and `.exclude(merchant_code_type="MAYA")`; `start_card_payment` in `checkout.py`; the check-order change.
- **POST params:** `card_token` (new token) with `save_card`, or `token_id` (saved card): exactly one, else `SMOP_MISSING_OR_INVALID_PARAMETER`. A saved card must be the shopper's Maya card, else `SMOP_INVALID_XENDIT_TOKEN`.
- **EPH payload:** `reference=smop_trans_id`, `amount_str(total)`, `PHP`, `method="card"`, the card fields, `customer_ref=str(user.pk)` when saving or using a saved card, `return_url_for(payment)`, `metadata={"payment_id": …}`. Outcomes: the table in `CONTRACTS.md` Section 6.
- **Tests:** new card → Maya 3DS with the signed check-order return URL; pay and save sends `customer_ref` and `save_card`; saved card without 3DS → check-order; `test_eph_pending_without_redirect_goes_to_check_order`; `test_eph_unavailable_goes_to_check_order_not_failed`; `EphRejected` → failed, except `idempotency_conflict` (409), which is looked up (tests below); `test_card_checkout_sends_two_place_amount_from_db_total`; nonzero third decimal → failed; another user's Maya token rejected; a Maya token on the Xendit path fails; another user's Xendit token rejected; own Xendit token still works; check-order `failed|expired|cancelled` → failed page; `pending` and `succeeded` → loader; `test_check_order_signature_still_valid_with_status_appended` (`get_loading_url(payment) + "&status=succeeded"` → 200).
- **Then:** run the pinning test and `test_xendit_views.py` too.
- **After review (omi-backend PR #7582):** route by EPH's `status` before using `redirect_url` (`CONTRACTS.md` Section 6). On `409 idempotency_conflict`, look the payment up with `get_payment_by_reference(smop_trans_id)` and route by its status; a failed lookup goes to check-order.
- **Tests (after review):** `test_eph_final_failure_with_maya_page_goes_to_failed_page`, `test_eph_succeeded_with_maya_page_goes_to_check_order`, `test_eph_unknown_status_with_maya_page_goes_to_check_order_with_alert`, `test_eph_rejected_without_conflict_never_looks_up`, `test_conflict_with_open_or_paid_payment_without_maya_page_goes_to_check_order`, `test_conflict_with_pending_payment_and_maya_page_goes_to_maya_page`, `test_conflict_with_final_failure_goes_to_failed_page`, `test_conflict_with_failed_lookup_goes_to_check_order`.
- **Commits:**
  - `PRDV-24238 - Add Maya Card Checkout Branch`
  - `PRDV-24238 - Check EPH Status Before The Maya Page In Card Checkout`
  - `PRDV-24238 - Look Up The Maya Card Payment When EPH Reports A Conflict`
  - `PRDV-24238 - Cover The Maya Page After A Conflict Lookup In Checkout Tests`

### Task 17: Saved Maya cards in GraphQL, save-only mutation, card landing (Kazuya, from Jan 15, reviewed by Jaco)

Ladder 2 (existing `creditCards` / `deleteCreditCard`, `BaseMutation`, `UserCreditCards`; no migration). Branch `feature/PRDV-24238-maya-wallet` in omi-backend, after Task 18.

- **Pinning test first, on unchanged code:** `test_credit_cards_lists_only_xendit_cards_for_non_maya_user`.
- **Build:** `resolve_credit_cards` adds `merchant_code_type="MAYA"` cards only when `is_maya_card_user`; `DeleteCreditCard` handles a Maya card **before** its existing lookup (that lookup filters `payment__gateway=XENDIT` and raises, and a Maya copy has no payment): find `UserCreditCards(token_id, user, merchant_code_type="MAYA")`, call `EphClient.delete_card`, then delete the copy (EPH errors → mutation error, copy kept); register `SaveMayaCard` in `saleor/graphql/account/schema.py` next to `delete_credit_card`; new `SaveMayaCard(cardToken) -> {redirectUrl, cardId}` (login required, Maya users only, return URL `APP_BASE_URL + "/api/payments/eph-card-landing"`); `GET eph-card-landing?status=` → `{"status": …}`.
- **Tests:** a Maya user sees Xendit and Maya cards, including save-only; a user moved back sees no Maya cards, and they return when re-allowed; delete calls EPH then deletes the copy (a save-only copy, `payment=None`); EPH down keeps the copy and errors; save returns the redirect and sends the user's pk; non-Maya user rejected; card landing returns the status.
- **Then:** run the existing `deleteCreditCard` tests in `saleor/tests/graphql/payment/test_payment_mutation.py`.
- **Commit:** `PRDV-24238 - Add Saved Maya Cards To Card List And Delete`

### Task 18: Maya Wallet branch in xendit-checkout (Kazuya, Jan 4)

Ladder 2 (existing `xendit-checkout` URL and verification; the app is unchanged). Branch `feature/PRDV-24238-maya-wallet` in omi-backend.

- **Build:** in `CheckoutView.get` (`views/xendit.py`), after `checkout_started_event` and before the `xendit_customer_id` check: when `payment.gateway == MAYA`, redirect to `start_wallet_payment(payment)` (EPH `method="maya_wallet"`, `reference=smop_trans_id`, `amount_str(payment.total)`, `PHP`, `return_url_for(payment)`). Failures, including a total with a nonzero third decimal, → `/api/payments/completed?status=failed`, except a `409 idempotency_conflict`: look it up with `get_payment_by_reference` and route by its status (`CONTRACTS.md` Section 6), and a failed lookup → the check-order loader. `save_payment_method=true` is ignored for Maya and logged.
- **Tests:** redirects to Maya's page; `test_maya_wallet_sends_two_place_amount_from_db_total` (saved payment, `refresh_from_db`, then the payload's amount); nonzero third decimal → failed page; needs no Xendit customer ID; EPH unavailable → failed page; `idempotency_conflict` (409) is looked up, not failed (tests below); `save_payment_method` ignored; Xendit e-wallet payment unchanged. Then run `test_xendit_v3_checkout.py`.
- **App check (read-only):** in `omi-shopper-app`, confirm the e-wallet flow after `checkoutPaymentCreate` does not branch on the returned `gateway`. Record the answer in the ticket.
- **Before `PAYMAYA` goes into `MAYA_ENABLED_CHANNELS` on a shared environment** (DECISIONS, 2026-12-22): confirm the other Xendit e-wallet views that look a payment up by `smop_trans_id` (the v3 payment-request view and the linked-account charge view in `views/xendit.py`) can't create a Xendit charge for a Maya payment.
- **Live local run (Kazuya runs, after Tasks 12, 14 and 15 are merged locally):** allowlisted user, success account → one order, check-order shows completed; insufficient balance → failed page, no order.
- **After review (omi-backend PR #7583):** route by EPH's `status` before using `redirect_url` (`CONTRACTS.md` Section 6): an unknown status goes to the failed page with an alert, since a wallet shopper never got Maya's page. On `409 idempotency_conflict`, look the payment up with `get_payment_by_reference(smop_trans_id)` and route by its status; `pending` goes to check-order, because the first try may have opened Maya's page, and a failed lookup goes to check-order.
- **Tests (after review):** `test_maya_wallet_final_failure_with_maya_page_goes_to_failed_page`, `test_maya_wallet_succeeded_with_maya_page_goes_to_check_order`, `test_maya_wallet_unknown_status_with_maya_page_goes_to_failed_page_with_alert`, `test_maya_wallet_rejected_without_conflict_never_looks_up`, `test_maya_wallet_conflict_with_open_or_paid_payment_goes_to_check_order`, `test_maya_wallet_conflict_with_pending_payment_and_maya_page_goes_to_check_order`, `test_maya_wallet_conflict_with_final_failure_goes_to_failed_page`, `test_maya_wallet_conflict_with_failed_lookup_goes_to_check_order`.
- **Commits:**
  - `PRDV-24238 - Add Maya Wallet Checkout Branch`
  - `PRDV-24238 - Check EPH Status Before The Maya Page In Wallet Checkout`
  - `PRDV-24238 - Look Up The Maya Wallet Payment When EPH Reports A Conflict`
  - `PRDV-24238 - Cover The Maya Page After A Conflict Lookup In Checkout Tests`

### Task 19: omi-backend requery backstop

Moved to staging. Locally, EPH's requery (Task 9) and outbox (Task 5) cover the same paths. On staging it needs a "late payment" flag in EPH's status API first.

### Task 20: Demo test page (Kazuya, Jan 6 to 7), run-through and regression matrix (Jaco, Jan 7 locally, Jan 25 to 28 on staging)

Ladder 6. A throwaway static page in the EPH repo's `demo/`, never deployed. For the staging run-through, point the page's base URL at staging; if staging's CORS settings block the GraphQL calls from it, use Postman for those steps.

- **Page:** served by the compose `demo` service on `http://127.0.0.1:8090`. Keys and passwords are typed at demo time into password fields and never saved. Steps: log in (`tokenCreate`), create the payment (`checkoutPaymentCreate` for a checkout prepared beforehand), tokenize at Maya with the Vault public key (fallback: tokenize with curl and paste the token), pay a new card, pay with a saved card, save a card only (`saveMayaCard`), list and remove (`me { creditCards }`, `deleteCreditCard`), Maya Wallet (signature, then the `xendit-checkout` URL).
- **For the Jan 8 demo** (items 1, 2 and 7) the page needs only: log in, create the payment, tokenize, pay a new card, and Maya Wallet. The saved-card, save-only and remove steps are for the staging run-through.
- **Runbook** (`DEMO.md` in this pack): start order (omi-backend, then EPH `make up`), env checklist (names only; the return URL host matches `APP_BASE_URL`; omi-backend's `ALLOWED_HOSTS` includes `127.0.0.1` and `host.docker.internal`; `APP_BASE_URL` is set), the demo script, reset steps (`make reset`). The script includes: **outbox (demo 8)**: start a card payment, stop omi-backend while the 3DS page is open, finish 3DS, keep omi-backend down for more than 5 minutes, start it, and confirm one order and the outbox row `sent`; then send the same payload with Postman's "Replay EPH callback" and confirm still one order; **replayed webhooks (demo 8)**: run the Task 8 tests on screen with `make test` (only Maya holds the webhook signing key, so nothing is posted to the running EPH); **removed token (demo 6)**: after `deleteCreditCard`, look the card up at Maya in your own terminal (human runs) and record Maya's error.
- **Postman (docs repo `postman/`):** import the EPH repo's `openapi.yaml` as the EPH folder, set collection auth to `Bearer {{eph_api_key}}`, and add a "Replay EPH callback" request whose pre-request script signs the body with `{{eph_callback_secret}}` (HMAC-SHA256 of `timestamp.` + body, as in `CONTRACTS.md` Section 3; demo scenario 8). Add an omi-backend folder with `tokenCreate` (saves `smop_token`), `checkoutPaymentCreate`, `saveMayaCard`, `me { creditCards }` and `deleteCreditCard`. The environment holds names only, with secret values empty (rules in the repo README). Commit: `PRDV-24238 - Add EPH Postman Collection`.
- **Run-through (human runs):** Jan 7, a rehearsal of the Jan 8 demo (card with 3DS and Maya Wallet). Jan 25 to 28 on staging: every demo scenario, the regression matrix (`TESTING.md` Section 5) and the AC4/AC5 checks (`TESTING.md` Section 4).
- **Results page:** fill the Demo scenarios table, the Summary, Risks, Next steps and the Overall recommendation in `POC-RESULTS.md`. Jaco pastes the page into Confluence from `main`: a first version after the Jan 8 demo, the final one after the staging run-through (README Section 7).
- **Commit (EPH repo, `demo/` only):** `PRDV-24238 - Add Demo Card Test Page`

### Task 21 (optional): Refunds and voids through EPH (Jaco)

Only if Maya's void/refund endpoint spec for Vault and Pay with Maya arrives by Jan 15; otherwise staging.

- **Rules:** a full amount on the payment day (`Asia/Manila`, midnight boundary) is a void; from the next day a refund (up to 180 days); a partial amount on the payment day is rejected (`refund_not_yet_allowed`). "Lock, check, commit, then call." The cap counts pending, succeeded and `manual_required`. A void rejected after the cutoff becomes a refund in place. A timeout looks up first and never resends. `Idempotency-Key` required.
- **Commit:** `PRDV-24238 - Add Refunds And Voids Through EPH`
