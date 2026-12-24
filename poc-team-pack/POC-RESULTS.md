# Enterprise Payment Hub (EPH): Maya POC Results

This page records what the Maya proof of concept (PRDV-24238) set out to prove and what it found. It is the results companion to "Enterprise Payment Hub (EPH): Solution Design (Maya first)" and its Technical Specification page.

The POC ran locally: EPH and the SMOP backend side by side, against Maya's public sandbox, with a test page standing in for the SMOne app. Items that need real Maya traffic (webhook delivery, the IP allowlist, a shopper who closes the browser) are marked for the staging phase.

**How to read each section:** "What to show or discuss" is the checklist agreed before the build. "Results" is filled in as each part is built, and finalized after the demo.

**Status values:** Not started · In progress · Shown (demonstrated working) · Documented (written up, not demonstrable in the sandbox) · Partly shown · Blocked · Moved to staging

## 1. Summary

| AC | Topic | Status | Where it is shown or documented |
|---|---|---|---|
| AC1 | Connections: EPH ↔ Maya, SMOP backend ↔ EPH | In progress | AC1 Results: the SMOP backend's EPH client, Maya routing switch and check of EPH's signed callbacks, and EPH's API keys and callback signing, proven by tests. EPH ↔ Maya still to come |
| AC2 | Creating payments (card, Maya Wallet, QR Ph) | In progress | AC2 Results: the SMOP backend's card and Maya Wallet checkout branches, proven by tests against a mocked EPH. QR Ph and the end-to-end flow still to come |
| AC3 | Endpoint spec for the app team | Not started | |
| AC4 | Payment status handling | In progress | AC4 Results: EPH's callback outbox and its first delivery attempt, and the SMOP backend's endpoint for EPH's callbacks with its shared "create order once" step, proven by tests, and the check-order page's handling of the shopper's return. Status changes, the retries and the end-to-end flow still to come |
| AC5 | Errors, limits and sandbox gaps | Not started | |
| AC6 | Recommended approach, changes, dependencies, security | In progress | AC6 Results: the data model is built with one added rule, and one change was added to the SMOP backend's change list during the build |
| AC7 | Integration requirements per method | In progress | AC7 Results: what the card and Maya Wallet checkouts send to EPH and how each reply is handled, proven by tests. QR Ph still to come |
| AC8 | Refund and void | Not started | |
| AC9 | Saved cards and wallet linking | In progress | AC9 Results: the SMOP backend keeps a display copy of each card EPH reports saved, lists and removes saved Maya cards, and starts saving a card without paying, proven by tests; saved-card tokens are limited to the shopper's own cards. The end-to-end run against EPH still to come |
| AC10 | SMOP payment data and MBOS | Not started | |
| AC11 | Authorize now, capture later (cards) | Not started | |
| AC12 | Maya environments | Not started | |

**Overall recommendation:** _To be filled after the demo._

## 2. Demo scenarios

| # | Scenario | Expected | Result | Notes |
|---|---|---|---|---|
| 1 | Maya Wallet, one-time: success account, then insufficient-balance account | One order and the completed page; then the failed page and no order | | |
| 2 | Card with 3DS: right password, then wrong password | One order; then the failed page and no order | | |
| 3 | Pay and save | One order; the card appears in the shopper's card list | | |
| 4 | Pay with the saved card | No 3DS, straight to the completed page, one order. Record whether the sandbox asked for 3DS or CVC | | |
| 5 | Save a card only | Maya's ₱10 verification; the card landing page says verified; the card is in the list | | |
| 6 | Remove the card | Gone from the list; Maya's token no longer works | | |
| 7 | EPH API | Payment found by reference; Swagger page shows the API | | |
| 8 | Safety nets | SMOP backend stopped: the callback waits and is delivered once it is back (one order). A replayed callback creates no second order. Replayed-webhook tests pass | | |
| 9 | Rollback | Allowlist emptied: the payment in flight still creates its order; new checkouts go to Xendit; Maya cards are hidden | | |

## 3. Results per acceptance criterion

### AC1: Connections

**What to show or discuss**
- EPH connects to the Maya sandbox, and the SMOP backend connects to EPH (shown in the local demo).
- Which Maya keys are used for each product (Vault for cards, Pay with Maya for the wallet) and how they are stored: environment variables locally, a secrets store in AWS later; never in code or logs.
- How the SMOP backend authenticates to EPH (business-unit API key) and how EPH's callbacks to the SMOP backend are verified (HMAC signature with a time window).

**Results**
- Status: In progress
- Shown: the SMOP backend side of the SMOP backend ↔ EPH connection, proven by tests against a mocked EPH:
  - The SMOP backend authenticates to EPH with the business-unit API key as a Bearer token. The key comes from an environment variable and is read on every call, so a rotated key takes effect without a code change.
  - Every call has a 10-second timeout. A timeout, a connection error, a 5xx or a success reply that can't be read means "result unknown", so the payment is never treated as failed. A 4xx is a rejection carrying EPH's error code.
  - Logs carry only the method, path, status and error code, never the key or the request body.
  - Amounts go to EPH with exactly two decimals. A total with a nonzero third decimal is refused, never rounded.
  - The routing switch sends a shopper to Maya only when their email is on the allowlist (case-insensitive) and the channel (cards or Maya Wallet) is enabled. Shoppers with a linked Xendit PayMaya account stay on Xendit for the wallet. Everyone else stays on Xendit, unchanged.
- Evidence: SMOP backend tests, run with `make pytest` (63 passed):
  - `test_maya_client.py` (32): bearer key read at call time, timeout, quoted path segments, "result unknown" and rejection mapping, logs without the key or payload, amount formatting.
  - `test_maya_routing.py` (18): every allowlist, channel and linked-account case.
  - `test_maya_plugin.py` (8): gateway loaded, hidden from the shop and checkout gateway lists, order creation, `gateway_trans_id` written.
  - `test_maya_checkout_payment_create.py` (3): Maya gateway and a 20-character `smop_trans_id`, no Xendit customer call, non-allowlisted shopper unchanged.
  - `test_maya_checkout_complete.py` (1): `checkoutComplete` refuses a Maya payment.
  - `test_maya_checkout.py` (1): the return URL is the signed check-order URL.
  - The existing payment and Xendit regression tests give the same result before and after the change.
- EPH side, shown by tests:
  - Every EPH endpoint needs a business-unit API key by default; only the health check and the API docs are public. A missing, wrong or revoked key gets `401 unauthorized`.
  - EPH stores only a hash of each key. Two keys can be active at once, so a key can be rotated without downtime.
  - A return URL must match the business unit's list exactly (scheme, host, port and path). URLs written to look like an allowed one are rejected.
  - EPH refuses to sign a callback when its secret is missing or empty.
  - EPH signs every callback with the business unit's secret: an HMAC-SHA256 of the send-time timestamp and the exact body, in the `X-Payment-Timestamp` and `X-Payment-Signature` headers. A test recomputes the signature the way the SMOP backend will and checks the timestamp is current.
- EPH evidence: EPH tests in `tests/business_units`, `tests/api/test_authentication.py` and `tests/callbacks` (63 passed).
- Shown: the SMOP backend checks every callback from EPH before reading it, proven by tests:
  - It recomputes the HMAC-SHA256 of the timestamp and the exact body with the shared secret, and compares the two in constant time. A wrong signature, or a body changed after signing, gets `401`.
  - A timestamp more than 5 minutes old, or more than 5 minutes ahead, gets `401`, so a captured callback can't be replayed later.
  - With no secret set, every callback gets `401` and an alert is logged, because an empty key could be forged.
  - Logs carry only IDs and the event type, never the secret, the signature or the body.
- Evidence: SMOP backend `make pytest ARGS="saleor/tests/payment/test_maya_callbacks.py"` (signature and timestamp cases) and `test_eph_callback_view.py` (the endpoint's `401` cases).
- Findings:
  - The Maya gateway is hidden from the shop's list of payment gateways. Shoppers reach it only through the switch in `checkoutPaymentCreate`, so the app keeps sending today's values. The checkout's gateway list already left it out.
  - `checkoutComplete` refuses Maya payments, as it already does for iPay88. A Maya order is created only from EPH's callback, never on the app's word.
  - `MAYA_ENABLED_CHANNELS` is the switch for Maya. The e-wallet plugin's PayMaya toggle doesn't apply to shoppers routed to Maya.
  - The Maya Wallet checkout branch is now built, so the condition for `PAYMAYA` in `MAYA_ENABLED_CHANNELS` is met in code. It can go into the setting on a shared environment once the branch is merged and deployed and the live local run (success account, insufficient-balance account) has passed.
  - With the card checkout branch built, adding `CARDS` to `MAYA_ENABLED_CHANNELS` sends allowlisted shoppers' card payments through EPH. Before that branch, `CheckoutView` sent every Maya payment to the failed page.
- Open items:
  - EPH ↔ Maya connection and Maya key handling, in EPH.
  - An end-to-end call from the SMOP backend to a running EPH.
  - The live local run of the Maya Wallet branch (see AC2), before `PAYMAYA` goes into `MAYA_ENABLED_CHANNELS` on a shared environment.

### AC2: Creating payments

**What to show or discuss**
- The SMOP backend asks EPH to create a Maya payment and gets back what the app needs: the Maya page to open, the reference number and the status.
- One-time card payment with 3DS, shown in the sandbox.
- Maya Wallet one-time payment, shown in the sandbox, behind the existing "Maya" e-wallet option with no app change.
- QR Ph: documented only, because Maya's sandbox cannot test it. Record whether the Pay with Maya sandbox offers it at all.
- Saved cards are covered under AC9.

**Results**
- Status: In progress
- Shown: the SMOP backend's card checkout branch, proven by tests against a mocked EPH. `POST /api/payments/checkout` sends a Maya payment to the branch after the existing amount checks and before the Xendit branch:
  - It calls EPH `POST /v1/payments` with the SMOP reference as `reference`, the total with exactly two decimals, `PHP`, method `card`, and the return URL set to the signed check-order URL. The payment's ID goes in `metadata`.
  - A new card sends the card token; with "save this card" it also sends `save_card` and the shopper's `customer_ref`. A saved card sends the saved card's ID and `customer_ref`. Without a saved card or "save this card", no `customer_ref` is sent.
  - The reply decides where the shopper goes (`CONTRACTS.md` Section 6): a `redirect_url` is opened (Maya's 3DS page); a `succeeded` or `pending` reply without one goes to the check-order loader; `failed`, `expired` and `cancelled` go to the failed page. A timeout or other "result unknown" answer from EPH goes to the loader, never the failed page, so a payment that may still complete is never shown as failed. A rejection from EPH goes to the failed page.
  - A total with a nonzero third decimal goes to the failed page without calling EPH.
  - The "checkout started" event is recorded before the EPH call. Logs carry IDs only, never the card token.
- Evidence: SMOP backend `make pytest ARGS="saleor/tests/payment/test_check_order_view.py saleor/tests/payment/test_saved_card_tokens.py saleor/tests/payment/test_maya_card_checkout.py"`: 42 new tests (`test_maya_card_checkout.py` 26, `test_check_order_view.py` 8, `test_saved_card_tokens.py` 8). Among them: `test_eph_pending_without_redirect_goes_to_check_order`, `test_card_checkout_sends_two_place_amount_from_db_total`. The wider payment run gave 409 passed; the 13 failures (`test_payment_mutation.py` 2, `test_payment_views.py` 2, `test_xendit_views.py` 9) fail the same way on the base commit.
- Shown: the SMOP backend's Maya Wallet checkout branch, proven by tests against a mocked EPH. `xendit-checkout` (`CheckoutView.get`) sends a Maya payment to the branch after the request signature check and the "checkout started" event, and before the Xendit customer check, so no Xendit customer ID is needed and no Xendit call is made, even when the shopper has one:
  - It requires `channel_code=PAYMAYA`; any other channel goes to the failed page.
  - It calls EPH `POST /v1/payments` with the SMOP reference as `reference`, the total with exactly two decimals, `PHP`, method `maya_wallet`, the signed check-order URL as the return URL, and the payment's ID in `metadata`. No card fields are sent.
  - A `redirect_url` that is a string starting with `https://` is opened (Maya's wallet page). A `succeeded` reply without a usable redirect goes to the check-order loader. Everything else goes to the failed page: EPH unavailable or rejecting the call; `failed`, `expired` or `cancelled`; `pending` without a redirect; a nonzero third decimal (no EPH call); a redirect that isn't `https://`; an unknown or missing status. The last two, and a `succeeded` reply with a non-`https` redirect, also log `MAYA-ALERT`.
  - Unlike the card branch, an unreachable EPH goes to the failed page, because nothing is paid before the shopper reaches Maya's page.
  - `save_payment_method=true` is ignored and logged. Logs go under `MAYA-WALLET-CHECKOUT` and carry IDs only.
  - The card branch and the wallet branch share one request builder and one `https` check. The 27 card tests pass unchanged across that refactor.
- Shown: the Xendit charge views refuse a Maya payment, proven by tests. `ChargeView.post` (`xendit/charge`) returns `400` with status `FAILED` and error code `SMOP_UNHANDLED_ACTION`, and `SubsequentChargeView.get` (`xendit-subsequent-charge`) redirects to its failed URL, in both cases before any Xendit call or event.
- Evidence: SMOP backend `make pytest ARGS="saleor/tests/payment/test_xendit_charge_views_maya.py saleor/tests/payment/test_maya_wallet_checkout.py"`: 27 new tests (`test_maya_wallet_checkout.py` 22, `test_xendit_charge_views_maya.py` 5). Among them: the channel guard, an unknown status, a non-`https` redirect, `succeeded` with a non-`https` redirect, a Maya shopper who has a Xendit customer ID, logs under the wallet tag, and a single "checkout started" event. `test_xendit_v3_checkout.py` passes. The wider payment run gave 436 passed; the 13 failures (`test_payment_mutation.py` 2, `test_payment_views.py` 2, `test_xendit_views.py` 9) fail the same way on the base commit.
- Findings:
  - A Maya card payment and a Maya Wallet payment can't be told apart at checkout, because `checkoutPaymentCreate` stores no channel. The card branch therefore treats every Maya payment as a card. The wallet uses `xendit-checkout`, which carries `channel_code`, and the wallet branch requires `PAYMAYA`.
  - A gap was found in the Xendit charge views: `ChargeView.post` and `SubsequentChargeView.get` looked a payment up by its reference with no gateway check. A crafted request with a Maya payment's reference (and, for the subsequent charge, its valid signature) could have created a real Xendit charge on a payment recorded as Maya, which refunds would miss. Both views now refuse a Maya payment. The other paths were checked and are safe: the payment redirect view only redirects; the account linking view looks up by shopper and handles only e-wallet and direct-debit linking; refunds, card deletes and customer creation are gated by gateway; no background job creates Xendit charges.
  - The SMOne app needs no change. It gets the `xendit-checkout` signature from `POST payments/signatures`, which signs with the payment's gateway read from the database (Maya after the reroute), and the checkout view verifies it the same way. The app chooses the e-wallet path from the shopper's chosen option, not from the returned gateway. A shopper with a linked PayMaya is never rerouted, so the saved-method path stays on Xendit.
  - Optional follow-up: the Xendit card page (`xendit/payment`) still renders the Xendit card form for a Maya payment. It creates no charge, because the charge view refuses it.
  - A retry with a new card token, or with "save this card" toggled, changes the body EPH sees. EPH answers `409 idempotency_conflict`, which the SMOP backend treats as a rejection and shows the failed page, while the first attempt may still finish 3DS and be paid; the callback still creates the order. Open question: whether `idempotency_conflict` should go to the loader instead.
  - A double submit of the same body is covered by EPH's idempotency. The EPH payment ID isn't stored at create; the callback stores it.
  - A `redirect_url` that isn't a string starting with `https://`, or a reply with no `redirect_url` and an unknown or missing status, goes to the loader and logs `MAYA-ALERT`.
- Open items:
  - End-to-end against a running EPH (EPH Tasks 6, 7 and 10).
  - The live local run of the Maya Wallet branch, once EPH's Maya Wallet payment creation is merged locally: a success account gives one order and the check-order page shows completed; an insufficient-balance account gives the failed page and no order.
  - QR Ph.

### AC3: Endpoint spec for the app team

**What to show or discuss**
- EPH's API as `openapi.yaml`, viewable on the Swagger page: endpoints, request and response payloads, error responses and error codes.
- The app integration spec: which SMOP backend calls the SMOne app makes for each flow, the webview journey (open Maya's page, return to the check-order page), card tokenization with Maya's public key, and which statuses the app shows.

**Results**
- Status: Not started
- Shown:
- Evidence:
- Findings:
- Open items:

### AC4: Payment status handling

**What to show or discuss**
- Maya tells EPH, EPH tells the SMOP backend, and the SMOP backend creates the order exactly once.
- Shown in the demo: the status is confirmed when the shopper returns from Maya's page, and the order is created.
- Shown by automated tests: Maya notifications that are fake, repeated, out of order or late.
- The safety nets: EPH's status lookup for missed updates, the callback outbox and its retries, and what happens when a Maya call times out ("maybe charged": look up first, never charge a saved card twice).
- What happens when a shopper pays an attempt they had abandoned (recorded for a Treasury refund, no order).
- How status works for each method (QR Ph on paper).
- For staging: real Maya notifications and a shopper who closes the browser.

**Results**
- Status: In progress
- Shown: EPH's callback outbox and its first delivery attempt, proven by tests with a mocked SMOP backend:
  - A callback is queued in the same database transaction as the status change. Queuing the same event for the same payment or card twice keeps one row, so the SMOP backend never gets the same event as two different events.
  - EPH tries each callback once, straight away, with a 2-second timeout. A 2xx reply marks it sent. Any other reply, a timeout, a connection error or a missing secret leaves it waiting with the reason recorded, for the retries to pick up. The first attempt never raises an error to the caller.
  - A redirect reply counts as a failure and is not followed, so a callback is never re-sent somewhere else.
  - A callback that is already sent, or cancelled because its card was removed, is never sent again.
  - Removing a saved card cancels only that card's waiting callbacks.
- Shown: the SMOP backend's "create order once" step is shared by Xendit and Maya, proven by tests with a Maya-shaped "paid" message:
  - The first "paid" message creates one order and copies the card details (approval code, paid time, card brand, last digits) onto the payment in the same transaction. A repeated message creates no second order and leaves those details as they were.
  - A "paid" message for an abandoned attempt records one Treasury refund event and no order, however often it arrives.
  - A second "paid" message with a different provider payment ID records an invalid-payment event instead of a second order.
  - Xendit's behaviour is unchanged: the step moved out of the Xendit view as it was, and the Xendit tests give the same result before and after.
- Shown: the SMOP backend's endpoint for EPH's callbacks, proven by tests that send signed callbacks to it:
  - A "succeeded" callback creates one order, with the SMOP reference as the transaction reference and EPH's payment ID, approval code, paid time, card brand and last digits on the payment. One test runs the real order step, so these details are shown to survive order creation.
  - A repeated callback creates no second order. If order creation fails, the endpoint replies `500`, EPH retries, and the retry creates one order.
  - A paid callback for an abandoned attempt, or a late payment EPH reports after giving up on it, records a Treasury refund event and no order, with a `MAYA-ALERT` log. A failed, expired or cancelled callback records why no order was made.
  - A second paid callback with a different EPH payment ID records an invalid-payment event and logs `MAYA-ALERT`.
  - A callback for an unknown reference, or for a payment that isn't a Maya payment, is acknowledged and ignored with an error log, so EPH stops retrying it.
  - A payment started before Maya is switched off still gets its order: the endpoint never reads the routing switch.
- Shown: the check-order page, the shopper's return from Maya, proven by tests:
  - A return with no `status` (every Xendit return), `pending` or `succeeded` shows the loader, as before. A pinning test passed on the unchanged page first.
  - A `failed`, `expired` or `cancelled` status goes straight to the failed page.
  - The signature still verifies when EPH appends `status` to the signed return URL, built from the real signed URL.
- Evidence: `test_check_order_view.py` (8 passed): `test_check_order_without_status_param_renders_loader_for_xendit`, `test_check_order_pending_status_renders_loader`, `test_check_order_signature_still_valid_with_status_appended`, and the failed-status and bad-signature ordering cases.
- Evidence: EPH tests in `tests/callbacks` (10 passed). SMOP backend: `make pytest ARGS="saleor/tests/payment/test_paid_notifications.py"` (6 passed); the Xendit tests `test_xendit_webhooks.py`, `test_xendit_notifications.py`, `test_xendit_notification_checks.py` and `test_xendit_v3.py` give 182 passed before and after the move. Callback endpoint: `test_maya_callbacks.py`, `test_eph_callback_view.py` and `test_maya_card_copy.py` (94 passed); with the earlier SMOP backend tests, 345 passed.
- Findings:
  - The first delivery attempt runs only after the status change is committed. Sending inside the transaction would tell the SMOP backend about a change that isn't saved yet, while holding the payment's lock during the HTTP call.
  - In the POC, a Maya payment records the same "charge started" event type as Xendit, because the shared step moved unchanged. Reports that count that event by name will see Maya payments under it.
  - A detail too long for its payment column (for example an approval code over 20 characters) is stored empty with an alert, so a paid shopper still gets an order. A signed callback that isn't readable, or a payment without a reference or EPH payment ID, gets `400`, so EPH retries it and then raises its own alert.
  - The endpoint doesn't compare the paid amount with the payment's total. EPH creates the payment from that total, so the POC relies on EPH's own check.
  - Any other `status` value on the check-order return also shows the loader.
  - Follow-ups on existing code, not changed: `CheckOrderView.get` returns `500` on a signature that isn't valid base64, and `CheckOrderView.post` logs its signature check but doesn't act on it.
- Open items:
  - Status changes from Maya's answer, the shopper's return and the requery.
  - Retries with backoff for callbacks that failed their first attempt.
  - The end-to-end flow: Maya, then EPH, then the SMOP backend creating the order once.

### AC5: Errors, limits and sandbox gaps

**What to show or discuss**
- Declines, a wrong 3DS password, an expired 3DS page, a reused card token, timeouts and Maya server errors: what Maya returns, what EPH records and what the shopper sees.
- Rate limits: Maya's published limits, or the question raised with Maya (not tested on the shared public keys).
- What the sandbox cannot test, and where each gap gets tested instead.

**Results**
- Status: Not started
- Shown:
- Evidence:
- Findings:
- Open items:

### AC6: Recommended approach, changes, dependencies and security

**What to show or discuss**
- Points to the Solution Design and Technical Specification pages: the recommended approach (EPH as a separate app with its own database) and why not the alternatives; the changes in EPH and in the SMOP backend; dependencies (Maya keys and merchant account, AWS setup, SMOne app work, MBOS changes); security (card details go from the app straight to Maya, key storage, message verification); the web framework.
- Anything the build changed or confirmed in those pages.

**Results**
- Status: In progress
- Shown: the EPH data model from the Technical Specification, Section 3, runs in its own database, and the database itself rejects duplicate references, wrong amounts and records that mix merchant accounts.
- Evidence: `make test ARGS=tests/test_constraints.py` (27 passed); the migrations run forward, back and forward again on an empty database.
- Findings: the data model gained one rule during the build: a saved card's customer must belong to the same merchant account as the card. The build also added one change to the SMOP backend's change list (Technical Specification, Section 4): `checkoutComplete` refuses a Maya payment, so a Maya order is created only from EPH's callback. The Maya plugin is also hidden from the shop's and the checkout's gateway lists.
- Open items:

### AC7: Integration requirements per method

**What to show or discuss**
- For cards (one-time, pay and save, saved card, save only) and Maya Wallet: the Maya endpoints used, the data each needs, authentication (which key), and the transaction flow.
- QR Ph from Maya's documentation.

**Results**
- Status: In progress
- Shown: for cards, the call the SMOP backend makes to EPH and the handling of each reply, proven by tests (details under AC2): the request fields for a new card, pay and save, and a saved card; the two-place amount; the signed check-order return URL; and where each EPH reply sends the shopper. For Maya Wallet, the same call with method `maya_wallet`, no card fields, the two-place amount, the signed check-order return URL and the payment's ID in `metadata`, and where each reply sends the shopper (details under AC2).
- Evidence: see AC2.
- Findings: the card token comes from the app and passes through the SMOP backend to EPH once; it is never logged. Saved-card payment needs only the saved card's ID and `customer_ref`.
- Open items:
  - Maya's endpoints and keys per method, in EPH.
  - The live local run of Maya Wallet (see AC2).
  - QR Ph.

### AC8: Refund and void

**What to show or discuss**
- Per method: refund and void by API or manual only, how long the money takes to return, the void cutoff, and what Maya has not yet provided.
- Shown through EPH only if Maya's refund documentation arrives in time; otherwise moved to staging.

**Results**
- Status: Not started
- Shown:
- Evidence:
- Findings:
- Open items:

### AC9: Saved cards and wallet linking

**What to show or discuss**
- Shown in the sandbox: save a card only (Maya's ₱10 verification, cancelled the same day), pay and save, pay with a saved card, and remove a card. The demo uses a test page; the SMOne app team builds the real screens.
- The saved card list shows only Maya cards for shoppers on Maya for cards, and only Xendit cards for everyone else. A shopper moved back to Xendit sees their Xendit cards again.
- Cards saved with Xendit are not moved: shoppers add them again.
- Wallet linking: assessment only.
- 3DS and CVC on repeat saved-card payments: decided to keep both off if Maya allows it. The sandbox behaviour is recorded in the demo; Maya confirms SM's own account. CVC re-entry would pass the CVC through our servers (Solution Design, Section 11).

**Results**
- Status: In progress
- Shown: the SMOP backend's display copy of saved cards, proven by tests that send signed `card.saved` callbacks:
  - Each card EPH reports saved is copied into the SMOP backend's existing saved-card table: masked number, brand, expiry when Maya gives one, and EPH's card ID, marked as a Maya card. No database change was needed.
  - The same callback twice leaves one copy. A newer card with the same masked number and brand replaces the older copy for that shopper. Xendit cards, other shoppers' cards and other Maya cards are never touched.
  - A callback for an unknown shopper is acknowledged and logged, and a failed save writes nothing.
- Evidence: SMOP backend `make pytest ARGS="saleor/tests/payment/test_maya_card_copy.py"` (21 passed).
- Shown: saved-card tokens belong to the shopper, proven by tests:
  - On the Xendit path, a saved-card token must belong to the checkout's user, and Maya copies are excluded. On the Maya path, only the checkout user's Maya copies are accepted; a Xendit card, another shopper's Maya card, or a checkout with no user is refused with the failed page.
  - Paying with a saved card sends only that card's ID and the shopper's `customer_ref` to EPH (details under AC2).
- Evidence: `test_saved_card_tokens.py` (8 passed) and `test_maya_card_checkout.py` (26 passed).
- Shown: the saved card list, removing a card and saving a card without paying, in the SMOP backend, proven by tests against a mocked EPH:
  - The existing card list (`creditCards`) shows a shopper on Maya for cards only their own Maya cards, including cards saved without paying. Everyone else sees exactly the Xendit cards they saw before. A shopper moved back sees their Xendit cards; moved to Maya again, their Maya cards return.
  - The existing remove call (`deleteCreditCard`) removes a Maya card at EPH first, then deletes the copy, also after the shopper has left Maya. If EPH is down or refuses, the copy stays and the app gets an error. If EPH no longer has the card, the copy is deleted. Another shopper's card is refused without calling EPH, and Xendit cards are removed as before.
  - A new call, `saveMayaCard(cardToken)`, saves a card without paying: it sends the card token, the shopper's `customer_ref` and the card landing URL to EPH, and returns Maya's verification page and EPH's card ID. Only shoppers on Maya for cards may use it. It writes no copy: the copy comes only from EPH's `card.saved` callback. The card token is never logged.
  - The card landing URL (`/api/payments/eph-card-landing`) returns the `status` EPH adds (`verified`, `failed`, `expired` or `pending`), and `unknown` for anything else.
- Evidence: SMOP backend `make pytest ARGS="saleor/tests/graphql/account/test_maya_credit_cards.py saleor/tests/graphql/account/test_save_maya_card.py saleor/tests/payment/test_maya_card_landing.py"` (25 passed).
- Findings:
  - "Newest" means the last `card.saved` callback to arrive. If EPH retries an older card's callback after a newer one has landed, the older copy comes back and the newer one is dropped from the app, while both stay saved at EPH. No money is at risk; comparing the callback's time before replacing a copy would close it.
  - A replaced copy's card stays saved at EPH. The shopper no longer sees it in the app, so they can't remove it there.
  - Before this change, both Xendit token checks accepted another shopper's saved Xendit token. They now reject it. This is a behaviour change on the Xendit path, found while building the Maya branch.
  - The Maya Wallet branch ignores `save_payment_method=true` and logs it, so a wallet payment never starts account linking. Wallet linking stays an assessment only.
  - Follow-ups on existing code, not changed: `ChargeView.post` (`views/xendit.py`) takes a POSTed Xendit token with no ownership check, and `delete_payment_method` deletes a saved-card row by token alone.
  - A shopper on Maya for cards doesn't see their Xendit cards. Their card payments go through EPH, which can't charge a Xendit card, so a listed Xendit card could never be used. The Xendit cards stay saved and return if the shopper is moved back.
  - Removing a card works after the shopper has left Maya, but the list no longer shows Maya cards then, so the app can't offer it. The cards stay saved at EPH and return when the shopper is moved to Maya again.
  - EPH refusing a save because of our own setup (the landing URL not allowed, or a bad API key) is reported to the app as "try again later" with a `MAYA-ALERT` log, not as a refused card.
  - Two quick taps on "save" start two saves at EPH and two ₱10 verifications at Maya; EPH's card endpoint has no idempotency. The app should disable the button while a save is running.
- Open items:
  - Saving a card, paying and saving, paying with a saved card, and removing a card, end to end against EPH. The SMOP backend's side of each is built and tested against a mocked EPH; EPH's card endpoints are still to come.

### AC10: SMOP payment data and MBOS

**What to show or discuss**
- How a Maya payment maps to the SMOP backend's current payment fields (transaction reference, approval code, card details, paid time), copied onto the existing payment record so MBOS keeps reading from SMOP only.
- Which value Maya puts in its settlement report's "Transaction Reference Number" column, so Finance can reconcile.
- What Finance needs in MBOS for the new gateway.

**Results**
- Status: Not started
- Shown:
- Evidence:
- Findings:
- Open items:

### AC11: Authorize now, capture later (cards only)

**What to show or discuss**
- How authorize, full and partial capture, and void work at Maya. Shown in the sandbox only if Maya's endpoints work on the public keys. Not connected to SMOP orders in this POC.
- How Maya's hold period (6 days, or 29 days for a Mastercard pre-authorization) fits store acceptance and delivery times, and how it works when one order is split across stores.
- A recommendation for Finance and Product.

**Results**
- Status: Not started
- Shown:
- Evidence:
- Findings:
- Open items:

### AC12: Maya environments

**What to show or discuss**
- Maya has only sandbox and production.
- Whether SMOP staging and UAT can each have their own sandbox merchant account (each with its own webhook URL), and what production needs.
- One merchant account for both General Merchandise and Food & Beverage (decided): a saved card works on both, and both settle in one account.

**Results**
- Status: Not started
- Shown:
- Evidence:
- Findings:
- Open items:

## 4. Risks and open questions

| # | Risk or question | Impact | Owner role | Status |
|---|---|---|---|---|
| | | | | |

## 5. Next steps

- Staging phase: _to be filled_ (deploy on Maya's public sandbox keys, run-through and rollback drill; then SM's own Maya account with real webhooks, and the SMOP backend status backstop).
- Follow-up tickets: _to be filled_ (backend, SMOne app, MBOS, DevOps).
