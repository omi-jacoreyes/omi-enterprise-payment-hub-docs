# Testing

## 1. Tests that can fail

Hard rule: never `TransactionTestCase` or `django_db(transaction=True)`, in omi-backend and in EPH. omi-backend tests run against the real local dev DB, so a flush wipes it. Every test runs inside one transaction that is rolled back. Two consequences to design around:

- **`on_commit` callbacks never fire on their own.** Wrap the code under test in pytest-django's `django_capture_on_commit_callbacks(execute=True)`, or in an omi-backend `TestCase`, `self.captureOnCommitCallbacks(execute=True)`. Without it, a pay-and-save `card.saved` test can't pass.
- **"The row is committed before the Maya call" can't be seen as a row,** because the test's own connection sees uncommitted rows. Record `baseline = len(connection.atomic_blocks)` at the start of the test. Inside the `responses` callback for the Maya call, assert the row exists **and** `len(connection.atomic_blocks) == baseline`. That proves no `atomic()` block is open during the HTTP call. Use the same check for "no lock held during the Maya call" and for the sweeper sending after its claim commits.
- **No real two-connection concurrency test** (for example two sweepers and `skip_locked`). That needs `transaction=True`, so it goes on the staging checklist.

Other rules:
- Generate every key and secret at runtime: `monkeypatch.setenv("EPH_MAYA_LOCAL_VAULT_SECRET_KEY", secrets.token_hex(16))`, RSA keys with `cryptography`, Django users with `password=make_password(None)`. `make test` never loads `.env`.
- Mock Maya with `responses` and the fixtures in `tests/fixtures/maya/`. A test that must prove "Maya was not called" registers no Maya routes and asserts `len(responses.calls) == 0`: an unregistered call raises `ConnectionError`, which `MayaHttp` turns into `ProviderTimeout`, so code that catches it would pass without the count. Count `responses.calls` for "one Maya call" too.
- Check alerts with `caplog` (`EPH-ALERT …`, `MAYA-ALERT …`).
- Time: pass `now` in; don't patch the clock.
- **Where EPH tests go:** `tests/<module>/`, HTTP endpoints in `tests/api/`, and tests that span modules at the `tests/` root. Every test folder has an `__init__.py`. Factories are in `tests/factories.py` (Task 2).
- **Fixtures used by more than one folder** go in `tests/conftest.py`: Task 4 adds `maya` and `merchant_account`, Task 6 adds `api` and `pending_payment`. Reuse them; don't write a second version.

## 2. The five failure modes each have a test

| Failure mode | Tests |
|---|---|
| **1. omi-backend retries a create after a timeout.** Same payment, same `redirect_url`, no second Maya call; a saved card is never charged twice; omi-backend sends a pending result to the loader | Task 6 `test_repeat_same_body_returns_same_payment_and_redirect_url`, `test_repeat_while_redirect_url_null_returns_pending_and_no_second_maya_create`; Task 10 `test_repeat_pay_and_save_links_card_once`, `test_saved_card_timeout_empty_lookup_never_recharges`, `test_maya_5xx_looks_up_before_failing`; Task 16 `test_eph_pending_without_redirect_goes_to_check_order` |
| **2. A Maya record with our reference but someone else's amount** (shared public keys): never applied or adopted; two matches → alert, pending | Task 6 `test_timeout_lookup_foreign_amount_not_adopted_and_stays_pending`, `test_timeout_lookup_two_matching_results_alerts_and_stays_pending`; Task 7 `test_amount_mismatch_snapshot_not_applied`; Task 9 `test_requery_reference_lookup_foreign_amount_not_adopted`, `test_requery_reference_lookup_two_matches_alerts_and_stays_pending` |
| **3. A return URL that already has a signed query string.** `status` is appended without re-encoding, and check-order still accepts the signature | Task 7 `test_return_preserves_existing_query_and_signature`; Task 16 `test_check_order_signature_still_valid_with_status_appended` (built from the real `get_loading_url`) |
| **4. The shopper comes back while Maya still says `FOR_AUTHENTICATION`.** No status change (one `unmapped_status` audit event), nothing queued, `status=pending`, and check-order shows the loader | Task 7 `test_return_when_maya_still_pending_redirects_pending_and_enqueues_nothing`; Task 11 `test_card_return_while_verifying_redirects_pending_and_enqueues_nothing`; Task 16 `test_check_order_pending_status_renders_loader` |
| **5. Amount precision.** `Payment.total` `1500.500` → `"1500.50"`; a nonzero third decimal is rejected; Maya's `1500.1` matches a `1500.10` row | Task 6 `test_amount_three_decimals_rejected`, `test_amount_needs_exactly_two_decimal_places`; Task 13 `test_amount_str_quantizes`, `test_amount_str_rejects_nonzero_third_decimal`; Task 4 `test_snapshot_amount_parses_json_number_exactly`; Task 7 `test_non_binary_amount_snapshot_applies`; Task 16 `test_card_checkout_sends_two_place_amount_from_db_total`; Task 18 `test_maya_wallet_sends_two_place_amount_from_db_total` |

## 3. Fixtures and sandbox

**Fixtures** in the EPH repo's `tests/fixtures/maya/`: response **bodies only, never headers**, recorded by a human from sandbox runs.
- **The six Task 4 fixtures are recorded from the sandbox:** `vault_create_payment.json`, `vault_payment_success.json`, `vault_payment_failed.json`, `payment_rrn_list.json`, `payment_rrn_not_found.json` (a lookup that finds nothing) and `vault_token_reused_error.json`. Card tokens are replaced with `sample-payment-token`, and the first six card digits with `XXXXXX`. Do the same after a new recording. Tests read expected values from the file, so a failure after a new recording means Maya changed its reply.
- Load one with `maya_reply("<name>")` from `tests/maya_replies.py`.
- Jaco: `vault_create_payment.json`, `vault_payment_success.json`, `vault_payment_failed.json` (wrong 3DS password), `payment_rrn_list.json`, `payment_rrn_not_found.json`, `customer_create.json`, `card_link.json`, `card_verified.json`, `card_preverification.json`, `customer_card_payment_success_no3ds.json`, `webhook_payment_success.json` (Maya's documented sample), `vault_token_reused_error.json`. A just-created payment appeared in `GET /payment-rrns/{rrn}` on the first try, under 0.4 seconds after the create reply (two payments).
- Kazuya: `pwm_create.json`, `pwm_payment_success.json`, `pwm_payment_failed.json`.
- Before committing a fixture, check it has no buyer details you wouldn't want in the repo. Sandbox test data only.

**Sandbox:**
- Base URL `https://pg-sandbox.paymaya.com`; Basic auth `base64("<key>:")`.
- **Vault keys** (cards) and **Pay with Maya keys** (wallet) are different products with different keys. Using Vault keys on Pay with Maya returns `K007`.
- The public keys, test cards, 3DS passwords and e-wallet test accounts (one success, one insufficient balance) are on Maya's Sandbox Credentials page. Use them from there; don't copy them into this repo.
- **Never register a Maya webhook on the public keys.** They are shared with other people.
- References that aren't a `smop_trans_id` start with `EPHPOC-`. A lookup by reference can return other people's payments, so keep references unique.
- Before coding against a Maya endpoint, open its page in `MAYA-REFERENCES.md`, check the path and fields, and record any difference in the ticket.

## 4. Human-run checks (AC4 and AC5 evidence)

Run during the Task 20 run-through and record results in the ticket:
- **Status lookup:** pay a card, but stop EPH before Maya redirects back. Restart EPH, wait more than 5 minutes, let `eph_run_scheduled` run, and confirm exactly one order.
- **Reused card token:** recorded. Once the first payment has failed or been paid, Maya answers `400 PY0007`. While the first payment still waits on 3DS, Maya accepts the token again and creates a second payment with its own 3DS page. After that second payment was paid, the right 3DS password on the first left it at `AUTHENTICATING`, unpaid: one token did not pay twice. The token is not the double-charge guard; the lookup by reference before a second create is (`POC-RESULTS.md` AC5).
- **Expired 3DS:** leave a 3DS page open until it expires; record the status Maya returns, or "sandbox can't".
- **Saved card, second payment:** record whether the sandbox asked for 3DS or CVC. For SM's own account, both stay off if Maya allows it (Solution Design, Section 11).
- **Rate limits** are not tested on shared public keys; they go on paper under AC5 as a question for Maya.
- **Wallet:** whether wallet payments return `receiptNumber` / `approvalCode` (Task 12).

## 5. Regression matrix (local run-through, again on staging)

Xendit stays live, so the run-through also proves nothing else moved:
- Users not on the allowlist: PayMaya, ShopeePay and GrabPay on Xendit V2 and V3.
- An allowlisted user with and without a linked PayMaya account.
- Xendit cards (new, saved, delete), GCash, Treasury refunds and order-cancellation refunds unchanged.
- Maya cards: one-time with 3DS (pass and wrong password), pay and save, pay with a saved card, save only, list, remove, the same card saved twice leaves one, a user moved back to Xendit sees no Maya cards (and sees them again when re-allowed), an empty expiry in the card list.
- Rollback: a Maya payment in flight still creates its order after the allowlist is emptied; new checkouts go to Xendit.
