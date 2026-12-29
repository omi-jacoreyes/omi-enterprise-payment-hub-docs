# Enterprise Payment Hub (EPH): Maya POC Results

This page records what the Maya proof of concept (PRDV-24238) set out to prove and what it found. It is the results companion to "Enterprise Payment Hub (EPH): Solution Design (Maya first)" and its Technical Specification page.

The POC ran locally: EPH and the SMOP backend side by side, against Maya's public sandbox, with a test page standing in for the SMOne app. Items that need real Maya traffic (webhook delivery, the IP allowlist, a shopper who closes the browser) are marked for the staging phase.

**How to read each section:** "What to show or discuss" is the checklist agreed before the build. "Results" is filled in as each part is built, and finalized after the demo.

**Status values:** Not started · In progress · Shown (demonstrated working) · Documented (written up, not demonstrable in the sandbox) · Partly shown · Blocked · Moved to staging

## 1. Summary

| AC | Topic | Status | Where it is shown or documented |
|---|---|---|---|
| AC1 | Connections: EPH ↔ Maya, SMOP backend ↔ EPH | In progress | AC1 Results: the SMOP backend's EPH client and Maya routing switch, EPH's API keys and signed callbacks, and EPH's Maya client, proven by tests. EPH ↔ Maya shown end to end in the sandbox with Vault keys. Callback verification on the SMOP backend side and the SMOP backend ↔ EPH run still to come |
| AC2 | Creating payments (card, Maya Wallet, QR Ph) | In progress | AC2 Results: EPH's create-payment endpoint for one-time card payments and its call to Maya, proven by tests and shown in the sandbox through EPH's API: 3DS success, repeats and bad input. The Maya Wallet create, proven by tests against a reply recorded from the sandbox |
| AC3 | Endpoint spec for the app team | In progress | AC3 Results: `openapi.yaml` describes EPH's payment endpoints, their payloads, error responses and the Bearer key. The app integration spec is still to come |
| AC4 | Payment status handling | In progress | AC4 Results: EPH's callback outbox and its first delivery attempt, the "maybe charged" lookup when a Maya create times out, and the single locked status change with the shopper's return from Maya, and the SMOP backend's shared "create order once" step, proven by tests. The shopper's return and the lookup by reference shown in the sandbox. The retries, Maya's notifications, the requery, the SMOP backend's callback endpoint and the end-to-end flow with the SMOP backend still to come |
| AC5 | Errors, limits and sandbox gaps | In progress | AC5 Results: how EPH reads Maya's errors. A wrong 3DS password, a reused card token and an unknown reference are checked in the sandbox, the first two also through EPH; the other checks are still to come |
| AC6 | Recommended approach, changes, dependencies, security | In progress | AC6 Results: the data model is built with one added rule, and one change was added to the SMOP backend's change list during the build |
| AC7 | Integration requirements per method | In progress | AC7 Results: endpoints, data and key for a one-time card payment, checked in the sandbox, and for a Maya Wallet payment, built and partly run in the sandbox |
| AC8 | Refund and void | Not started | |
| AC9 | Saved cards and wallet linking | Not started | |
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
- EPH evidence: EPH tests in `tests/business_units`, `tests/api/test_authentication.py` and `tests/callbacks` (65 passed).
- EPH ↔ Maya, shown by tests with Maya mocked. The card replies are recorded from the sandbox:
  - EPH calls Maya with Basic authentication: the secret key as the username and an empty password.
  - Keys come from environment variables named per merchant account and per product (Vault for cards, Pay with Maya for the wallet). A missing secret key stops the call with a configuration error, and a key never appears when the key object is printed.
  - Every call has a connection limit of about 3 seconds and a reply limit of 10 seconds.
- EPH ↔ Maya evidence: `test_maya_client.py` and `test_maya_credentials.py` in EPH's `tests/providers` (26 passed).
- EPH ↔ Maya, shown in the sandbox: a running EPH, with Vault keys from environment variables, created one-time card payments at Maya, read their status on the shopper's return, and looked them up by reference. The app log shows no tracebacks and no `EPH-ALERT` over the run. The SMOP backend was not running, so its callback delivery failed as expected (AC4).
- Findings:
  - The Maya gateway is hidden from the shop's list of payment gateways. Shoppers reach it only through the switch in `checkoutPaymentCreate`, so the app keeps sending today's values. The checkout's gateway list already left it out.
  - `checkoutComplete` refuses Maya payments, as it already does for iPay88. A Maya order is created only from EPH's callback, never on the app's word.
  - `MAYA_ENABLED_CHANNELS` is the switch for Maya. The e-wallet plugin's PayMaya toggle doesn't apply to shoppers routed to Maya.
  - `PAYMAYA` stays out of `MAYA_ENABLED_CHANNELS` on shared environments until the Maya Wallet checkout branch is built. Until then, the existing Xendit e-wallet view would handle a routed wallet payment.
- Open items:
  - Verifying EPH's callbacks on the SMOP backend side (HMAC signature with a time window).
  - An end-to-end call from the SMOP backend to a running EPH.

### AC2: Creating payments

**What to show or discuss**
- The SMOP backend asks EPH to create a Maya payment and gets back what the app needs: the Maya page to open, the reference number and the status.
- One-time card payment with 3DS, shown in the sandbox.
- Maya Wallet one-time payment, shown in the sandbox, behind the existing "Maya" e-wallet option with no app change.
- QR Ph: documented only, because Maya's sandbox cannot test it. Record whether the Pay with Maya sandbox offers it at all.
- Saved cards are covered under AC9.

**Results**
- Status: In progress
- Shown: EPH's one-time card call to Maya, proven by tests against replies recorded from the sandbox:
  - EPH sends the card token, the exact amount, the payment reference unchanged, and one EPH return address for success, failure and cancel. It sends no buyer details.
  - Maya's reply gives the page the shopper must open for 3DS, and the payment stays pending until Maya reports a final status.
  - EPH keeps only an agreed list of fields from Maya's reply. Buyer details, card tokens and metadata are dropped before anything is stored.
- Evidence: `test_maya_provider.py` and `test_maya_mapping.py` in EPH's `tests/providers` (83 passed).
- Shown: EPH's payment endpoints (`POST /v1/payments`, `GET /v1/payments/{id}`, `GET /v1/payments?reference=`) for one-time card payments, proven by tests with Maya mocked:
  - The reply gives the SMOP backend what the app needs: EPH's `pay_` payment ID, the status, and `redirect_url`, the Maya page to open for 3DS.
  - The reference is the idempotency key. The same body sent again returns the same payment (`200`), with no second call to Maya, even while the first request is still waiting on Maya. A different body with the same reference gets `409 idempotency_conflict`.
  - The reply carries `redirect_url` only while the payment is pending. A repeat after the payment succeeded or failed gets `redirect_url: null`, so a caller can't send the shopper back to a Maya page that is already used.
  - EPH saves the payment before it calls Maya, and holds no database transaction during the call.
  - Requests are checked before anything is saved: the reference format (no `C-` prefix, at most 36 characters), the amount (a string with exactly 2 decimals, from 0.01 to 999,999,999.99), `PHP` only, the card fields for each method, `metadata` up to 8 KB, and the return URL allowlist.
  - An amount without exactly 2 decimals, such as `"1500.5"` or `"1500"`, gets `400` with a message that describes the format: a string of up to 9 digits, a dot, then exactly two digits.
  - Each business unit sees only its own payments; another unit's payment is `404`.
  - A rejection from Maya (4xx) returns the payment as `failed`, recorded in the payment's audit trail. A refusal because of the key (401 or 403) or a rate limit (429) also raises an `EPH-ALERT`, so a key mix-up doesn't look like every card failing.
  - A payment EPH cannot send to Maya, because a setting is missing or the method isn't built yet, is returned as `failed` with an `EPH-ALERT`. It is never left pending.
  - A repeat returns the existing payment even if the return URL allowlist or the merchant account changed after the first request.
  - A request that names a saved card or asks to save the card gets `400` until saved cards are built (AC9).
- Evidence: EPH tests in `tests/payments`, `tests/api/test_payments_api.py` and `tests/api/test_ids.py` (134 passed).
- Shown in the sandbox, through EPH's API with a 3DS test card:
  - Create: `201`, `pending`, a `pay_` ID and `redirect_url`, Maya's 3DS page. After the right 3DS password the payment is `succeeded`, with Maya's paid time, approval code, receipt number, transaction ID, card brand and last 4 digits. No first six digits are stored anywhere (payment, audit events, callbacks).
  - The same body again: `200`, the same payment, and no second Maya payment. The same reference with another amount, or another card token, gets `409 idempotency_conflict`: the token is part of the request.
  - Bad input: an amount of `"1500.5"` gets `400 validation_error`, a return URL on another host `400 return_url_not_allowed`, no API key `401`, an unknown payment ID `404`. None of them creates a payment.
- Sandbox evidence: the first end-to-end run of EPH against the Maya sandbox, four checks (3DS success, wrong 3DS password, repeats, bad input), all passed.
- Shown: EPH's Maya Wallet call to Pay with Maya, proven by tests against a reply recorded from the sandbox:
  - EPH sends the exact amount, the payment reference unchanged, and one EPH return address for success, failure and cancel. It sends no buyer details and no metadata.
  - It uses the Pay with Maya public key. A missing or blank key stops the payment before Maya is called, and the error names the setting.
  - Maya's reply gives only the payment ID and the page the shopper must open. The payment stays pending until Maya reports a final status.
  - A reply without both of those is treated as an unknown result, so EPH looks the payment up by reference before trying again.
- Evidence: `test_maya_wallet.py` and `test_maya_credentials.py` in EPH's `tests/providers` (34 passed).
- Findings:
  - The sandbox run found that a repeat of a payment that had already succeeded returned the used 3DS page. The SMOP backend checks `redirect_url` before the status, so a shopper could have been sent back to a dead Maya page. EPH now returns `redirect_url` only while the payment is pending (tests in `tests/api/test_payments_api.py`); the SMOP backend also checks the status first, as a safety net.
  - The sandbox run also found that a bad amount got DRF's generic "A valid number is required." It now says the rule.
  - Maya accepts a one-time card payment with no buyer details: EPH sends none.
  - Maya's documentation shows amounts as text in its examples and as numbers in its field list. EPH reads both exactly and never rounds.
  - A Maya rejection is returned as a `201` with the payment `failed`, not as an error, because the payment exists and its status is final.
  - Maya's wallet create takes the amount as `totalAmount.value`. Some of Maya's pages show `amount`.
  - Pay with Maya keys from a payment facilitator merchant reject a request without `metadata.pf` (`PYBY0001`). Keys from a merchant that is not a payment facilitator need no metadata, and EPH sends none.
  - Right after a wallet payment is created, Maya's lookup by reference already finds it, as `PENDING_TOKEN` and without the page to open. After a create timeout, EPH therefore adopts a pending wallet payment that has no page, and the SMOP backend shows the failed page.
- Open items:
  - The Maya Wallet status mapping and the end-to-end run with the success and insufficient-balance accounts. Record whether wallet payments return a receipt number and approval code.
  - Whether a wallet payment adopted after a create timeout, with no page to open, is acceptable for the POC.
  - Whether the production merchant will be a payment facilitator. If so, the wallet request must send `metadata.pf`.

### AC3: Endpoint spec for the app team

**What to show or discuss**
- EPH's API as `openapi.yaml`, viewable on the Swagger page: endpoints, request and response payloads, error responses and error codes.
- The app integration spec: which SMOP backend calls the SMOne app makes for each flow, the webview journey (open Maya's page, return to the check-order page), card tokenization with Maya's public key, and which statuses the app shows.

**Results**
- Status: In progress
- Shown: EPH's `openapi.yaml`, on the Swagger page at `/v1/docs/`, describes the payment endpoints: request and reply shapes, the `{"code", "message"}` error reply for each error status, and the Bearer API key that every endpoint needs.
- Evidence: `tests/api/test_docs.py` in EPH (4 passed), including a check that the committed `openapi.yaml` matches the code.
- Findings:
- Open items:
  - Card and wallet endpoints from later tasks.
  - The app integration spec.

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
- Evidence: EPH tests in `tests/callbacks` (12 passed). SMOP backend: `make pytest ARGS="saleor/tests/payment/test_paid_notifications.py"` (6 passed); the Xendit tests `test_xendit_webhooks.py`, `test_xendit_notifications.py`, `test_xendit_notification_checks.py` and `test_xendit_v3.py` give 182 passed before and after the move.
- Shown: what EPH does when a Maya create times out or Maya answers with a server error ("maybe charged"), proven by tests with Maya mocked:
  - EPH looks the payment up at Maya by reference before doing anything else. It never marks the payment failed for a timeout.
  - Maya finds nothing: EPH creates the one-time payment once more, because an unpaid 3DS page charges nothing. For a saved card it never creates again, because that charge needs no 3DS; the payment stays pending for the requery.
  - Maya refuses that second create because the card token was already used (`PY0007`, which Maya gives once the first payment has failed or been paid, AC5): the first create did reach Maya, so the result is unknown, not failed. The payment stays pending for the requery, with an `EPH-ALERT`, so the shopper isn't asked to pay twice.
  - Maya refuses that second create because of the key (401 or 403) or a rate limit (429): that says nothing about the first create, so the payment also stays pending for the requery, with an `EPH-ALERT`.
  - Maya finds exactly one payment with our reference, amount and currency: EPH takes its Maya ID and applies its status through the same locked status change as every other path, so a payment Maya already shows as paid is confirmed at once and its callback is queued.
  - Maya finds payments with another reference, amount or currency (the public sandbox keys are shared), or more than one match: EPH takes none of them, raises an `EPH-ALERT`, and leaves the payment pending.
  - The lookup fails too: the payment stays pending with no Maya page, and the SMOP backend shows the shopper the check-order loader.
  - Maya's lookup can lag behind a create, so EPH may create a second unpaid Maya payment with the same reference and the same card token (Maya accepts the token again while the first payment waits on 3DS, AC5). A later lookup that finds both keeps the Maya ID EPH already saved, so the duplicate doesn't block the payment.
- Evidence: `tests/payments/test_create_payment.py` in EPH (53 passed).
- Shown: one locked status change shared by every way EPH learns a payment's status (the shopper's return, the create lookup, and later Maya's notification and the requery), proven by tests with Maya and the SMOP backend mocked:
  - The status, an audit event and the callback are written in one database transaction, with the payment's row locked. If queuing the callback fails, the status change is rolled back too.
  - A Maya answer whose reference, amount or currency differs from ours, or is missing, is never applied. EPH records it as an audit event and raises an `EPH-ALERT`. Maya's `1500.1` matches our `1500.10`.
  - A Maya status with no EPH meaning (the shopper is still on the 3DS page, or a status such as voided or refunded) changes nothing and queues nothing. EPH records it as an ignored audit event with Maya's status, so it leaves a trace.
  - Allowed changes: pending to succeeded, failed, expired or cancelled; and failed, expired or cancelled to succeeded, which sends `payment.succeeded_late` and raises an `EPH-ALERT` so the SMOP backend records a refund instead of an order. Any other change, such as succeeded to failed, is recorded as ignored and changes nothing.
  - The same answer twice changes nothing and keeps one callback. A second success with another Maya payment ID is recorded and raises an `EPH-ALERT`; voiding the extra charge is manual in the POC.
  - When a create is retried after a timeout, two Maya payments can share one reference. A failure, expiry or cancellation of the other Maya payment is recorded and changes nothing, so the abandoned first attempt expiring can't mark the real payment expired and turn the shopper's success into a refund. A success of the other Maya payment is still applied, because the money was taken.
  - Callbacks from the shopper's return (and later Maya's notifications) are first sent after 60 seconds; the create lookup's (and later the requery's) at once.
- Evidence: `tests/payments/test_apply_status.py` in EPH (44 passed).
- Shown: the shopper's return from Maya's page (`GET /return/{payment_id}`), proven by tests:
  - EPH asks Maya for the payment's status, applies it, sends the callback after the change is committed, then sends the shopper back to the SMOP backend's return URL with `status` added.
  - The SMOP backend's signed check-order URL keeps its query and signature exactly as they were; `status` is only appended.
  - A shopper who comes back while Maya still waits for 3DS (back button or cancel) goes back with `status=pending`, and nothing is queued, so the SMOP backend shows the loader and not the failed page.
  - A Maya timeout, connection error or error reply, or a payment with no Maya ID yet, sends the shopper back with the payment's status as EPH has it: `pending` while nothing is known, and the final status when it already has one, so a payment that already failed goes straight to the failed page instead of the loader. An unknown payment ID gets a 404.
  - The route needs no API key, and it answers whatever the shopper's browser says it accepts.
  - A callback that fails its first attempt stays waiting with the reason recorded, for the retries.
- Evidence: `tests/api/test_return_route.py` (26 passed) and `tests/api/test_redirects.py` (3 passed) in EPH.
- Shown in the sandbox: the shopper's return and the lookup by reference, with a running EPH:
  - Right 3DS password: Maya's page sends the browser to EPH's return route, EPH applies `succeeded`, writes one audit event from the return, queues one `payment.succeeded` callback, and redirects to the SMOP backend's return URL with `status=succeeded`.
  - Wrong 3DS password: the same path ends with `failed`, one audit event, one `payment.failed` callback, and `status=failed`.
  - The callback was signed and then failed to connect, because the SMOP backend was not running, and stays waiting for the retries. A failure at create (a used card token) writes no callback: the business unit learns it from the `201` reply.
  - Lookup by reference right after a create: in 3 runs, looked up 0, 0.5, 1, 2, 5 and 10 seconds after EPH's reply, Maya found exactly one payment with EPH's Maya ID every time, status `FOR_AUTHENTICATION`.
- Findings:
  - Maya's lookup by reference shows a new payment as soon as the create reply is back; no lag was seen in the sandbox. This cannot reproduce a create still in flight during a real timeout, so an empty lookup still means "not there yet", and EPH still never sends a saved-card charge twice. Production timing may differ.
  - Maya's lookup by reference does not return the 3DS page (`verificationUrl`) for an unpaid payment, before or after 3DS. A payment EPH takes over after a timeout therefore has no Maya page to open: EPH replies `pending` with `redirect_url: null`, and the shopper waits on the check-order loader until the requery. The create reply's page address follows a pattern, but Maya does not document it, so EPH does not build it.
  - Callbacks are delivered at least once: the same callback can arrive more than once, so the SMOP backend treats a repeat as a no-op. It already does, because an order is created only once per payment.
  - The first delivery attempt runs only after the status change is committed. Sending inside the transaction would tell the SMOP backend about a change that isn't saved yet, while holding the payment's lock during the HTTP call.
  - The sandbox recordings confirm that Maya's payment record carries `requestReferenceNumber`, `amount` and `currency`, which the status change needs before it applies anything. Maya sends the amount as a string without trailing zeros (`"1500.5"`), and it still matches our `1500.50`. A wrong 3DS password gives `AUTH_FAILED`, which becomes `failed`.
  - In the POC, a Maya payment records the same "charge started" event type as Xendit, because the shared step moved unchanged. Reports that count that event by name will see Maya payments under it.
- Open items:
  - Status changes from Maya's notifications and the requery (they reuse the locked status change).
  - Which status Maya shows when a shopper cancels on the 3DS page or presses back. EPH expects `FOR_AUTHENTICATION` or `AUTHENTICATING` (the shopper goes back with `status=pending`); not recorded yet.
  - Retries with backoff for callbacks that failed their first attempt.
  - The SMOP backend's endpoint for EPH's callbacks, which uses the shared step.
  - The end-to-end flow with the SMOP backend: Maya, then EPH, then the SMOP backend creating the order once. Maya to EPH is shown in the sandbox.

### AC5: Errors, limits and sandbox gaps

**What to show or discuss**
- Declines, a wrong 3DS password, an expired 3DS page, a reused card token, timeouts and Maya server errors: what Maya returns, what EPH records and what the shopper sees.
- Rate limits: Maya's published limits, or the question raised with Maya (not tested on the shared public keys).
- What the sandbox cannot test, and where each gap gets tested instead.

**Results**
- Status: In progress
- Shown: how EPH reads Maya's errors, proven by tests with Maya mocked. The used card token, the unknown reference and `AUTH_FAILED` are recorded from the sandbox; the other rows follow Maya's documentation:

  | What Maya does | How EPH reads it |
  |---|---|
  | No reply in time, connection lost, server error (5xx), request timeout (408), a redirect, or a success reply that can't be read or has a field in an unexpected format | Result unknown, maybe charged. Never read as failed |
  | Rejects the request (any other 4xx) | Rejected, with Maya's code kept. A card token whose payment has already failed or been paid is `PY0007`. A create refused because of the key (401 or 403) or a rate limit (429) also raises an alert; on the second create after a timeout, that refusal and `PY0007` are result unknown (AC4) |
  | Finds no payment for our reference (an empty list, or 404 with `PY0009`) | Not found |
  | Refuses a lookup because of the key (401 or 403) or a rate limit (429) | Result unknown, never "not found" and never failed |
  | Any other error on a lookup | An error, never "not found" |
  | Reports `PAYMENT_FAILED` or `AUTH_FAILED` | Payment failed |

- Evidence: EPH tests in `tests/providers` (109 passed).
- Shown in the sandbox, through EPH:
  - Wrong 3DS password: Maya's page shows `PY0100`, the payment ends `AUTH_FAILED` at Maya, and EPH marks it `failed`.
  - A card token that was already used: Maya refuses the create with `PY0007` (HTTP 400). EPH answers `201` with the payment `failed`, no Maya ID and `redirect_url: null`, and records Maya's code in the audit trail.
- Findings:
  - A card token is not used up by the create. While the first payment still waits on 3DS (`FOR_AUTHENTICATION`), Maya accepts the same token again and creates a second payment with its own 3DS page. Once the first payment has failed (`AUTH_FAILED`) or been paid, the same token gets `PY0007`, so a retry after a failed 3DS always needs a new token.
  - One token did not pay twice (sandbox): after the second payment was paid, the right 3DS password on the first one left it at `AUTHENTICATING`, unpaid, and it had not moved a few minutes later.
  - So after a create timeout, the token is not what stops a double charge on a one-time card. What does: EPH looks the payment up by reference before any second create; only the create reply carries the 3DS page, so the shopper can only open the page of the payment EPH saved, and a first payment whose reply was lost can't be authenticated; a saved-card charge, which needs no 3DS, is never sent twice; and a repeat create with the same reference never reaches Maya again (`200` for the same body, `409 idempotency_conflict` for another, which the SMOP backend looks up instead of showing the failed page). The extra unpaid Maya payment stays at Maya; a lookup that finds both keeps the Maya ID EPH saved (AC4).
  - Once a payment has failed, Maya's lookup also carries `errorCode` and `errorMessage`.
  - Maya answers 404 with `PY0009`, not an empty list, when no payment has our reference (sandbox). EPH accepts both.
  - A failed 3DS also comes with Maya's error `PY0100`, "Authentication failed." EPH does not keep this code yet.
  - Maya lists payment statuses that EPH has no rule for yet: `PAYMENT_INVALID`, `ACCOUNT_ABUSE`, `AUTHORIZED`, `CAPTURED`, `DONE` and `CAPTURE_HOLD_EXPIRED`. EPH leaves the payment unchanged when it sees one.
  - The sandbox's Pay with Maya create returned `503 Service Temporarily Unavailable` for a long period while the rest of the sandbox answered. EPH reads a 503 as an unknown result: it looks the payment up by reference and never assumes it failed.
  - The sandbox has one success wallet account, shared by every Maya developer, and it was locked for a time after failed logins. Maya's [Sandbox Health Page](https://developers.maya.ph/page/sandbox-health) shows the status of its sandbox services.
- Open items:
  - Whether `PAYMENT_INVALID` and `ACCOUNT_ABUSE` are final failures (question for Maya). Until then, such a payment stays pending.
  - Sandbox check: expired 3DS page.
  - Question for Maya: confirm that in production one card token can never pay two payments, and whether an unpaid payment left at `FOR_AUTHENTICATION` or `AUTHENTICATING` expires on its own.
  - What the shopper sees for each case.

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
- Shown: the one-time card payment, with all four calls run in the sandbox:

  | Step | Maya endpoint | Key | Data needed |
  |---|---|---|---|
  | Turn the card into a token (app) | `POST /payments/v1/payment-tokens` | Vault public | Card number, expiry, CVC |
  | Create the payment | `POST /payments/v1/payments` | Vault secret | Card token, amount, currency, our reference, return addresses |
  | Read the payment | `GET /payments/v1/payments/{paymentId}` | Vault secret | Maya's payment ID |
  | Find the payment by our reference | `GET /payments/v1/payment-rrns/{reference}` | Vault secret | Our reference |

- Evidence: `test_maya_provider.py` in EPH's `tests/providers` covers the last three calls.
- Shown: the Maya Wallet one-time payment, built and tested against a reply recorded from the sandbox. The create and the lookup by reference were run in the sandbox:

  | Step | Maya endpoint | Key | Data needed |
  |---|---|---|---|
  | Create the payment | `POST /payby/v2/paymaya/payments` | Pay with Maya public | Amount (`totalAmount.value`, `currency`), our reference, return addresses (`success`, `failure`, `cancel`) |
  | Read the payment | `GET /payments/v1/payments/{paymentId}` | Pay with Maya secret | Maya's payment ID |
  | Find the payment by our reference | `GET /payments/v1/payment-rrns/{reference}` | Pay with Maya secret | Our reference |

  The shopper pays on Maya's page and comes back through EPH's return route, which reads the status from Maya.
- Evidence: `test_maya_wallet.py` in EPH's `tests/providers` covers the create.
- Findings:
- Open items: Maya Wallet: reading the payment after the shopper pays, and the shopper's return. Pay and save, saved card, save only, and QR Ph.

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
- The saved card list shows Xendit and Maya cards together for shoppers on Maya, and only Xendit cards for everyone else.
- Cards saved with Xendit are not moved: shoppers add them again.
- Wallet linking: assessment only.
- 3DS and CVC on repeat saved-card payments: decided to keep both off if Maya allows it. The sandbox behaviour is recorded in the demo; Maya confirms SM's own account. CVC re-entry would pass the CVC through our servers (Solution Design, Section 11).

**Results**
- Status: Not started
- Shown:
- Evidence:
- Findings:
- Open items:

### AC10: SMOP payment data and MBOS

**What to show or discuss**
- How a Maya payment maps to the SMOP backend's current payment fields (transaction reference, approval code, card details, paid time), copied onto the existing payment record so MBOS keeps reading from SMOP only.
- Which value Maya puts in its settlement report's "Transaction Reference Number" column, so Finance can reconcile.
- What Finance needs in MBOS for the new gateway.

**Results**
- Status: In progress
- Shown:
- Evidence: Maya confirmed in writing that the settlement report's "Merchant RRN" column is the `requestReferenceNumber` we send, which for SMOP is `smop_trans_id`.
- Findings: Finance can reconcile on Merchant RRN, so `gateway_trans_id` keeps storing `smop_trans_id` as Xendit V3 does today, and MBOS needs no change for the reference.
- Open items: Finance's choice of column. Only if Finance reconciles on "Transaction Reference Number" instead: which Maya ID fills it (`id` or `receipt.transactionId`; both are stored). Whether online Vault payments, voids and refunds appear in the same report.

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
| 1 | The sandbox has one success wallet account, shared by every Maya developer, and other users can lock it | The Maya Wallet demo scenario can't run while it is locked | | Open |
| 2 | The sandbox's Pay with Maya service can be unavailable (503) for long periods | The Maya Wallet demo scenario and its recordings can't run until it recovers | | Open |
| 3 | A wallet payment adopted after a create timeout has no page to open | The shopper sees the failed page and has to start again | | Open |

## 5. Next steps

- Staging phase: _to be filled_ (deploy on Maya's public sandbox keys, run-through and rollback drill; then SM's own Maya account with real webhooks, and the SMOP backend status backstop).
- Follow-up tickets: _to be filled_ (backend, SMOne app, MBOS, DevOps).
