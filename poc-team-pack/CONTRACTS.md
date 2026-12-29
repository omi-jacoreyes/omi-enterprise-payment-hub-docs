# Contracts

What each task depends on and what it must deliver. If you need to change a name or signature listed here, agree it with the other dev first and update this file in the same PR.

## 1. Repos, branches and merge points

| Repo | Branch | Who | Notes |
|---|---|---|---|
| `omi-enterprise-payment-hub` (EPH) | `feature/PRDV-24238` | Jaco | Task 1: clone [sm-omi/omi-enterprise-payment-hub](https://github.com/sm-omi/omi-enterprise-payment-hub) (empty), one empty initial commit on `main`, then the feature branch. Migrations live on the feature branch (the new repo has no `migrations` branch). |
| `omi-enterprise-payment-hub` | `feature/PRDV-24238-task-12` | Kazuya | From `main`, which has Tasks 6 and 7, for Task 12. PR into `main`, reviewed by Jaco. |
| `omi-enterprise-payment-hub` | `feature/PRDV-24238-safety-nets` | Kazuya | From `feature/PRDV-24238` after the demo slice, for Tasks 8, 9 and 5b. PR into `feature/PRDV-24238`, reviewed by Jaco. |
| `omi-backend` | `feature/PRDV-24238` from `main` | Kazuya (Tasks 13 to 16) | Jaco reviews and pulls it for integration on Jan 6. Its PR targets `main`, but it is not merged until the MVP release: omi-backend's `main` ships to prod. A model change goes on `migration/PRDV-24238` (cut from `migrations`) first. |
| `omi-backend` | `feature/PRDV-24238-maya-wallet` | Kazuya | From `feature/PRDV-24238` after Task 16, for Tasks 18 and 17; merged back after Jaco's review. |

Both new repos are on GitHub: EPH at [sm-omi/omi-enterprise-payment-hub](https://github.com/sm-omi/omi-enterprise-payment-hub), docs at [omi-jacoreyes/omi-enterprise-payment-hub-docs](https://github.com/omi-jacoreyes/omi-enterprise-payment-hub-docs) (Jaco adds Kazuya as a collaborator). Each dev pushes their own branches; Claude never pushes. A task branch reaches the shared feature branch through a PR the other dev reviews, merged without squashing. omi-backend is the shared production repo: Kazuya pushes its branches on Jaco's go-ahead.

**EPH pull requests into `main`:** one PR per task, reviewed by the other dev, normal merge (no squash). From PR 3 on the task PRs are stacked: each task has its own branch (`feature/PRDV-24238` for Task 4, then `feature/PRDV-24238-task-<n>`), and each PR's base is the branch of the task below it. The stack is merged bottom up: PR 3 into `main`, then PR 4, then PR 5. Review fixes on an open PR are new commits, never a rebase or force push; a lower PR's fixes reach the PR above through a normal merge commit. The local `temp/PRDV-24238-task-<n>` branches used before are retired. A task branch (`maya-wallet`, `safety-nets`) first merges into `feature/PRDV-24238`, then reaches `main` with the next PR.

| PR | Tasks | When |
|---|---|---|
| 1 | Tasks 1 to 3 | Merged Dec 22 |
| 2 | Task 5a | Merged Dec 23 |
| 3 | Task 4 | Merged. Its fixtures are recorded from the sandbox. |
| 4 | Task 6, stacked on PR 3 | Merged |
| 5 | Task 7, stacked on PR 4 | Merged |
| 11 | Reverts the Task 12 create commit, pushed to `main` without a PR | Merged |
| 12 | Task 12, the Maya Wallet create | Merged |
| Later | Tasks 8, 9 and 5b (from `safety-nets`), 10, 11, 22, 23 and 24, one PR per task as each lands | By Jan 22 |

**Shared files, one owner per part:**
- `eph/providers/maya/provider.py`: `create` dispatches by method to `_create_card` (Task 4), `_create_saved_card` (Task 10) and `_create_wallet` (Task 12). Key choice (Vault or Pay with Maya) lives in `get_status` / `find_by_reference`.
- `saleor/payment/gateways/maya/checkout.py`: one function per task: `return_url_for` (Task 13), `start_card_payment` (Task 16), `start_wallet_payment` (Task 18).
- `saleor/payment/views/xendit.py`: Task 14 moves the shared order step out; Task 16 adds the Maya-token filter at the token check; Task 18 adds the wallet branch in `CheckoutView.get` and also guards `ChargeView` and `SubsequentChargeView` (they refuse a Maya payment). Keep each change small and rebase before merging.

## 2. API rules (EPH REST, TS Section 2)

- **Auth:** `Authorization: Bearer eph_<prefix>_<secret>`, one key per business unit. Missing or bad key → `401 unauthorized`.
- **Reference:** `^(?!C-)[A-Za-z0-9_-]{1,36}$`, unique per business unit, sent to Maya as `requestReferenceNumber` unchanged. SMOP sends `smop_trans_id`. Test references that are not a `smop_trans_id` start with `EPHPOC-`. `C-` is reserved for EPH's card-verification references.
- **Idempotency:** a repeat `POST /v1/payments` with the same body returns the payment as it is now (`200`), including `pending` with `redirect_url: null` while the first request is still running. `redirect_url` is set only while `status` is `pending`: a repeat after the payment succeeded, failed, expired or was cancelled gets `redirect_url: null`. A different body with the same reference → `409 idempotency_conflict`.
- **Amounts:** decimal strings with exactly 2 places (`"1500.50"`, pattern `^\d{1,9}\.\d{2}$`), `0 < amount <= 999999999.99`, currency `PHP` only. Anything else (`"1500.5"`, `"1500"`, 3 places, a JSON number) → `400 validation_error`, message `amount: Must be a string like "1500.50": up to 9 digits, a dot, then exactly two digits.` (the range and currency keep their own messages). EPH sends Maya a JSON number (`float(amount)` at the HTTP edge) and reads Maya's JSON with `parse_float=Decimal`.
- **IDs:** `pay_<uuid hex>`, `card_<uuid hex>`, `rfd_<uuid hex>`; the outbox `event_id` is a plain UUID.
- **Errors:** `{"code": "...", "message": "..."}`. Codes: `unauthorized` 401, `validation_error` 400, `return_url_not_allowed` 400, `not_found` 404, `saved_card_not_found` 404, `idempotency_conflict` 409. `POST /v1/payments` never answers `502 provider_error`: a Maya rejection is `201` with `status: failed` and `redirect_url: null` (table above).
- **Return URLs** must be on the business unit's allowlist: scheme, host, port and path match exactly; the query is ignored; fragments are rejected.
- **Time** is stored in UTC. `Asia/Manila` only for the void/refund cutoff (Task 21).
- **Timeouts:** Maya `(3.05, 10)`; inline callback 2 s; sweeper callback 5 s; omi-backend → EPH 10 s.
- **Logs** carry IDs only: never card data, keys or buyer details. Alerts start with `EPH-ALERT` (EPH) or `MAYA-ALERT` (omi-backend).
- Every endpoint change re-exports `openapi.yaml` with `make schema`, committed with the change.

**Endpoints:**

| Endpoint | Task | Notes |
|---|---|---|
| `GET /healthz` | 1 | `{"status": "ok"}` |
| `POST /v1/payments` | 6, 10, 12 | `201` new, `200` repeat. Body: `reference`, `amount` (a JSON string, never a number), `currency`, `method` (`card` or `maya_wallet`), `return_url`, `metadata` (an object, optional), optional `merchant_account_code`, card fields (`card_token` or `saved_card_id`, `save_card`, `customer_ref`). `maya_wallet` takes none of the card fields (`400 validation_error`). Reply: the payment object plus `redirect_url`, Maya's page, `null` unless `status` is `pending`, also on a `200` repeat (the stored page is kept, never returned once the payment is final). It can also be `null` while `pending`: the first request is still running, or a Maya timeout EPH couldn't resolve or that it resolved by lookup (the lookup has no Maya page). The SMOP backend checks `status` before `redirect_url`. A Maya rejection is still `201`, with `status: failed` and `redirect_url: null`, and so is a payment EPH could not send to Maya (a missing setting, or a method not built yet). `save_card` and `saved_card_id` get `400 validation_error` until Task 10. A Maya timeout that EPH couldn't resolve is `201` with `status: pending` and `redirect_url: null`: send a card shopper to the loader; a wallet shopper never got Maya's page, so the failed page (Section 6). |
| `GET /v1/payments/{id}`, `GET /v1/payments?reference=` | 6 | Scoped to the business unit; another unit's payment, an unknown ID or a malformed ID → 404. `reference` missing → 400 |
| `GET /return/{payment_id}` | 7 | No auth. Asks Maya, applies, then `302` to the `return_url` with `status=` appended. On a Maya timeout or error, or before the payment has a Maya ID, `status` is the payment's stored status (`pending` unless it is already final). Ignores the browser's `Accept` header; an unknown ID → `404` JSON |
| `POST /webhooks/maya/{merchant_account_code}` | 8 | Signature then IP check. Always `200` after verification. Never calls Maya |
| `POST /v1/customers/{customer_ref}/cards` | 11 | `201` with the card object plus `redirect_url` (Maya's verification page) |
| `GET /v1/customers/{customer_ref}/cards`, `DELETE …/cards/{id}` | 11 | List verified, not-removed cards; delete → `204` |
| `GET /return/cards/{card_id}` | 11 | Reads the card at Maya, then `302` with `status=verified|failed|expired|pending` |
| `/v1/schema/`, `/v1/docs/` | 1 | OpenAPI and Swagger |

The payment object and card object shapes are in TS Section 2. They are the same in `GET` and in every callback.

## 3. Callback: EPH → omi-backend

- **URL:** the business unit's callback URL (locally `http://host.docker.internal:8000/api/payments/eph-callback`, because EPH runs in a container).
- **Headers:** `X-Payment-Timestamp` (unix seconds) and `X-Payment-Signature` = hex HMAC-SHA256 of `f"{timestamp}."` + raw body, with the business unit's callback secret. EPH takes the timestamp and signs when it sends, on every attempt (inline or sweeper); the outbox row never stores headers or a signature. The receiver rejects timestamps more than 300 s old or more than 300 s ahead, checks the signature on the raw body before parsing it, and compares with `hmac.compare_digest`. With no callback secret set, it rejects every callback.
- **Body:** `{"event_id", "type", "occurred_at", "payment" | "card" | "refund": {object}}`.
- **Types:** `payment.succeeded`, `payment.succeeded_late`, `payment.failed`, `payment.expired`, `payment.cancelled`, `card.saved`, `card.save_failed` (and `refund.*` only with Task 21).
- **Delivery:** an outbox row is written in the same transaction as the status change. EPH tries it inline (2 s), and the sweeper retries due rows with backoff `1, 2, 4, 8, 15, 30, 60, 60, 60, 60` minutes, 10 attempts, then marks it `dead` and logs `EPH-ALERT callback dead event_id=<id>`. Webhook and return rows start 60 s out; API and requery rows are due at once.
- **One event per (subject, type):** a duplicate is a no-op.
- **At least once:** the same callback (same `event_id`) can arrive more than once, for example when a 2xx reply is lost, or when the sweeper picks up a row while the inline attempt is still sending it. The receiver treats a repeat as a no-op and replies `2xx`.
- **omi-backend replies:** `2xx` = done (including "ignored"); `400` = a signed body that isn't a JSON object, or a payment object without `reference` or a `pay_` ID (the outbox retries, then marks it `dead`); `401` = bad signature, a timestamp outside the window, or no secret set; `500` = order creation failed, so the outbox retries.

**omi-backend branch order for payment events** (Task 15, same lookups as Xendit V3):
1. Look up the **active** Payment with `smop_trans_id = reference` and gateway `smop.payments.maya`. Only for `payment.succeeded` / `payment.succeeded_late`, fall back to the newest inactive row. None → `200 ignored` plus an error log.
2. `payment.succeeded_late` → `record_inactive_attempt` (Treasury refund record, no order), `MAYA-ALERT`.
3. `payment.succeeded` on a row with `not is_active` and (no order or `NOT_CHARGED`) → `record_inactive_attempt`.
4. Row already has an order → `handle_repeat`. A paid event whose `pay_` ID differs from the stored one is a second capture: the endpoint logs `MAYA-ALERT second capture` first.
5. Not `payment.succeeded` → `NO_ORDER_CREATED` event with the type, `200`.
6. Else → `create_order_once(created_from="maya_callback")`, copying `approval_code`, `charged_at = paid_at`, `cc_brand`, `cc_last_digits` and `gateway_payment_request_id` (EPH's `pay_` ID). `channel_code` comes from the payment object's `method`: `maya_wallet` → `PAYMAYA`, `card` → none (as Xendit cards). A value longer than its column is stored empty with a `MAYA-ALERT` log; the order is still created. No amount check in the POC.

**Card events:** `card.saved` → `write_card_copy` (one display copy per user and EPH card ID; a newer card with the same masked number and brand replaces the older copy). An unknown user or a bad `customer_ref` → `200 ignored` plus an error log. `card.save_failed`, `refund.*` and unknown types → `200 ignored`, logged.

## 4. Payment status rules (EPH)

| Maya status | EPH status |
|---|---|
| `PAYMENT_SUCCESS` | `succeeded` |
| `PAYMENT_FAILED`, `AUTH_FAILED` | `failed` |
| `PAYMENT_EXPIRED` | `expired` |
| `PAYMENT_CANCELLED` | `cancelled` |
| anything else (`PENDING_TOKEN`, `PENDING_PAYMENT`, `FOR_AUTHENTICATION`, `AUTHENTICATING`, `AUTH_NOT_ENROLLED`, `AUTH_SUCCESS`, `PAYMENT_PROCESSING`, `VOIDED`, `REFUNDED`) | no change |

Card states: `PREVERIFICATION` → `preverification`, `VERIFYING` → `verifying`, `VERIFIED` → `verified`, `EXPIRED` → `expired`, `VERIFICATION_FAILED` → `failed`, anything else (Maya's `ADDED` included) → no change.

`apply_provider_status` (Task 7) is the single locked write path that the webhook, return, requery and create (path D) all use:
1. Reference, amount or currency differ from our row → audit event, `EPH-ALERT snapshot mismatch`, no change.
2. Maya's status maps to no EPH status (the snapshot's status is `None`: `VOIDED`, `REFUNDED`, `AUTHORIZED`, a status Maya adds later, and the 3DS waits `FOR_AUTHENTICATION` and `AUTHENTICATING`) → audit event `unmapped_status` with Maya's raw status, no change, nothing queued.
3. `succeeded` again with a different Maya payment ID → audit event, `EPH-ALERT duplicate provider payment`, no change.
4. Allowed: `pending → succeeded | failed | cancelled | expired`, and `expired | failed | cancelled → succeeded` (sends `payment.succeeded_late`). Anything else is audited and ignored.

A missing reference, amount or currency counts as a mismatch. The same status again (with the same Maya ID) is a no-op with no audit event. When the payment already has a Maya ID and the answer is about another Maya payment, only `succeeded` is applied (it takes that Maya ID); `failed`, `expired` or `cancelled` is audited as `other_provider_payment` and changes nothing. An audit event for an answer that is not applied has `from_status = to_status` and the payload `{"ignored": "snapshot_mismatch" | "duplicate_provider_payment" | "other_provider_payment" | "transition_not_allowed" | "unmapped_status", "snapshot": {…}}`; `unmapped_status` also carries `"raw_status"`, Maya's status as sent; an applied change stores Maya's kept fields as the payload. Fields are copied only when Maya sends them, and a success with no Maya payment time gets `paid_at` = the time it was applied.

Payload fields kept from Maya (everything else is dropped before storing): `id`, `status`, `requestReferenceNumber`, `amount`, `currency`, `totalAmount`, `receiptNumber`, `approvalCode`, `createdAt`, `updatedAt`, `paymentAt`, `fundSource.type`, `fundSource.details.{scheme,last4}`, `canVoid`, `canRefund`, `receipt.transactionId`.

## 5. EPH interfaces between tasks

**Task 4 (`eph/providers/base.py`):**
- `ProviderPayment` (frozen dataclass): `provider_payment_id`, `request_reference_number`, `status` (EPH status or `None`), `raw_status`, `amount: Decimal`, `currency`, `paid_at`, `receipt_number`, `transaction_id`, `approval_code`, `card_brand`, `card_last4`, `channel`, `redirect_url`, `payload`.
- `ProviderCard`: `provider_card_token`, `state` (EPH card state or `None`; `None` changes nothing), `masked_number`, `brand`, `expiry_month`, `expiry_year`, `is_default`, `verification_url`.
- `CreatePaymentRequest`: `merchant_account`, `method`, `reference`, `amount`, `return_url`, `card_token`, `provider_customer_id`, `provider_card_token`.
- `ProviderTimeout` (timeout, connection error, **5xx or 408**: the result is unknown) and `ProviderError(code, message, http_status)` (any other 4xx). On the lookups (`get_status`, `find_by_reference`), 401, 403 and 429 are `ProviderTimeout` too, because a key problem or a rate limit says nothing about the payment; on `create` they stay `ProviderError`. A redirect, or a success reply EPH can't read, that has no payment ID or that has a field in an unexpected format, is also `ProviderTimeout`. A 4xx with no Maya code gets the code `http_<status>`. `ProviderTokenUsed` (a `ProviderError` subclass) is raised when Maya says the card token was already used (`PY0007`).
- `find_by_reference` returns `[]` when Maya has no payment for the reference: an empty list or `404` with code `PY0009`. Every other reply raises, so a wrong key is never read as "not found".
- Neither Maya's lookup by reference nor its read by payment ID returns the page to open for an unpaid payment (sandbox). Only the create reply has it, so `redirect_url` is `None` on every `get_status` and `find_by_reference` result for a card or a wallet payment.
- `amount` has 2 places and is never rounded: `1500.504` stays `1500.504`, so it can't match a `1500.50` row. `payload` holds amounts as strings, so it can be stored as JSON. `channel` is Maya's `fundSource.type`. `paid_at` is set only for `PAYMENT_SUCCESS`: `paymentAt`, else `updatedAt`.
- `PaymentProvider` protocol: `create`, `get_status(merchant_account, method, provider_payment_id)`, `find_by_reference(merchant_account, method, reference) -> list`, `verify_webhook(merchant_account, headers, body, source_ip) -> ProviderPayment | None`, `create_customer`, `link_card`, `get_card`, `delete_card`.
- `verify_webhook` returns `None` only when verification fails. A verified body that isn't a payment returns a snapshot with `status=None` and no reference, so it is audited and gets a 200.
- `get_provider(merchant_account)` imports `MayaProvider` inside the function: `maya/provider.py` imports `base.py`, so a top-level import is circular.
- `credentials.maya_keys(merchant_account, "vault" | "pwm")` reads `EPH_MAYA_{secret_ref}_{VAULT|PWM}_{PUBLIC|SECRET}_KEY`. A missing secret key raises `ImproperlyConfigured`; a missing public key is `None`.
- `credentials.maya_public_key(merchant_account, "vault" | "pwm") -> str` (Task 12) reads `EPH_MAYA_{secret_ref}_{VAULT|PWM}_PUBLIC_KEY` and raises `ImproperlyConfigured` naming the variable when it is missing or blank. The Pay with Maya create uses it.

**Task 3 (`eph/api/authentication.py`):** every DRF view needs a business-unit API key by default. `business_unit_of(request)` returns the `BusinessUnit`. A public DRF view (return routes in Tasks 7 and 11, the webhook in Task 8) opts out with `authentication_classes = []` and `permission_classes = [AllowAny]`.

**Task 3 (`eph/business_units/services.py`):** `is_allowed_return_url(business_unit, url) -> bool`; `get_callback_secret(business_unit) -> str`, which raises `ImproperlyConfigured` when the secret is missing or empty; and, for active accounts only, `get_merchant_account(business_unit, code | None)`. Task 8 adds `get_merchant_account_by_code(provider, code)`, because the webhook URL has no business unit. It finds **inactive accounts too**, so a payment started before the account was deactivated can still become paid.

**Task 5 (`eph/callbacks/services.py`): Task 5a (Jaco) builds `sign`, `enqueue`, `deliver`, `try_inline` and `cancel_pending`; Task 5b (Kazuya) builds `sweep`.**
- `enqueue(business_unit, type, object_key, object_payload, *, payment=None, saved_card=None, refund=None, delay_seconds=0, now) -> UUID | None`, called inside the caller's `transaction.atomic()`; a duplicate returns `None`. `object_key` is `"payment"`, `"card"` or `"refund"`, the body key in Section 3.
- `deliver(event_id, timeout) -> bool` never raises (any error, a database error included, is logged with its class and returns `False`) and sends only if the row is still `pending`. It does not follow redirects: only a 2xx marks the row `sent`. `last_error` is `HTTP <status>` or `<ExceptionName>: <message>`.
- Call `try_inline` only **after** the caller's `atomic()` has committed (Task 7: `apply_provider_status` returns the `event_id`; the view or job then calls `try_inline`). Inside the block, it would send a change that isn't committed yet and hold the row lock during the HTTP call.
- `try_inline(event_id) -> bool` = `deliver(event_id, timeout=2.0)`: a failure stores only `last_error` (`attempts` and `next_attempt_at` change only in `sweep`). `sweep(now, batch_size=50) -> int`. `cancel_pending(*, saved_card) -> int` marks that card's `pending` rows `dead` (there is no `cancelled` status).
- `sign(secret, timestamp, body) -> str` in `signing.py`.

**Tasks 6 and 7 (`eph/payments/services.py`), used by Tasks 8 to 12:**
- `create_payment(business_unit, CreatePaymentInput) -> (Payment, created: bool)`, `get_payment`, `get_payment_by_reference`; `payment_object(payment) -> dict` in `eph/payments/objects.py`.
- `adopt_match(payment, results: list[ProviderPayment]) -> ProviderPayment | None` (Task 6, reused by Task 9): exactly one result with the same reference, amount and currency → saves its Maya ID and `redirect_url` and returns it. When the payment already has a Maya ID, a match with that ID wins over the others; the saved `redirect_url` is kept when that match has none. Results but not exactly one match → `EPH-ALERT rrn mismatch`, returns `None`. An empty list → `None`, no alert; each caller decides what empty means. The caller applies the returned status.
- How `create_payment` reads Maya's errors (Task 6): a 4xx on the create marks the payment `failed`; a 401, 403 or 429 also logs `EPH-ALERT create refused … http_status=… code=…`, so a key mix-up or a rate limit shows as an alert, not as cards failing. After a timeout and an empty lookup EPH creates once more. A 4xx on that retry marks the payment `failed`, except a used card token (`ProviderTokenUsed`) or a 401, 403 or 429: those say nothing about the first create, so the payment stays `pending` with `redirect_url` null and `EPH-ALERT create retry token already used` or `EPH-ALERT create retry refused`, for the requery.
- `apply_provider_status(payment_id, snapshot, source, now) -> UUID | None` (the outbox `event_id` to try inline). Callers queue the send with `transaction.on_commit(partial(try_inline, event_id))`, which runs at once outside a transaction and after the commit inside one.
- `find_payment(payment_id) -> Payment` (any business unit, 404 when unknown) and `refresh_on_return(payment) -> str` (Task 7): asks Maya for the status, applies it with source `return`, queues the send, and returns the status to put in the redirect. On a Maya timeout or error, or when the payment has no Maya ID yet, it returns the payment's stored status, read fresh from the database (a webhook or the create may have made it final since the row was loaded).
- `apply_webhook(merchant_account, snapshot, now) -> UUID | None` (Task 8, Kazuya adds it as its own function): finds the payment by merchant account and reference and calls `apply_provider_status` with source `webhook`. No match, a `C-` reference included → one audit `payment_event` with no payment, returns `None`.
- `encode_id(prefix, uuid)` / `decode_id(prefix, str)` in `eph/api/ids.py`; `append_query(url, **params)` in `eph/api/redirects.py` (never re-encodes the existing query).

**Task 10 (`eph/cards/services.py`), used by Task 11:** `get_or_create_customer`, `start_pay_and_save`, `get_chargeable_card`, `refresh_card_from_provider(card_id, source, now)`, `on_payment_succeeded`; `card_object` in `eph/cards/objects.py`.

## 6. omi-backend interfaces between tasks

**Task 13 (Kazuya), used by Tasks 15 to 18:**
- `PaymentGatewayPluginId.MAYA = "smop.payments.maya"` and `MayaPlugin`, registered in `PLUGINS`. Hidden from `shop.availablePaymentGateways` and the checkout gateway list; a payment gets the Maya gateway only from the reroute in `checkoutPaymentCreate`. `checkoutComplete` refuses a Maya payment: Maya orders come only from the EPH callback (Task 15).
- `routing.maya_gateway_for(user, gateway, channel_code) -> str | None` and `routing.is_maya_card_user(user) -> bool`.
- `client.EphClient`: `create_payment(payload)`, `get_payment_by_reference(reference)`, `save_card(customer_ref, card_token, return_url)`, `delete_card(customer_ref, card_id)`. Bearer `EPH_API_KEY` (read on every call), 10 s timeout, `customer_ref` and `card_id` quoted as path segments. `EphUnavailable` (result unknown) for timeouts, connection errors, any other `requests` failure, 5xx, and a 2xx reply that isn't a JSON object; `EphRejected(code, status)` for 4xx, with `code` `None` when the body has no string `code`. `delete_card` returns `None` for any 2xx.
- `client.amount_str(Decimal) -> str`: exactly 2 places; `Payment.total` has 3 places, so `1500.500` → `"1500.50"`, and a nonzero third decimal raises `ValueError` (never rounded), as does any value it can't quantize (NaN, infinity, overflow).
- `checkout.return_url_for(payment)` = `APP_BASE_URL` + the signed check-order URL from `XenditV3PaymentRequestMixin.get_loading_url`. Import the mixin inside `return_url_for`, not at the top of `checkout.py`: `views/main.py` (Task 16) and `views/xendit.py` (Task 18) import `checkout.py`, and `views/xendit.py` already imports `views/main.py`.

**Task 14 (Kazuya), used by Task 15:** `saleor/payment/paid_notifications.py` with `PaidNotification` (protocol: `event`, `reference_id`, `payment_request_id`, `channel_code`, `outcome`; Xendit's `PaymentNotification` already fits it). Each returns the `JsonResponse` the Xendit webhook returned (200, or 500 when order creation failed so the sender retries). Xendit's behaviour is unchanged.
- `create_order_once(request, notification, payment, body, *, log_tag, created_from, extra_fields=None)`: locks the payment; with no order yet, saves `channel_code`, `gateway_payment_request_id` (from `notification.payment_request_id`) and each `extra_fields` item (a Payment field name → value) in one save, then `perform_complete_checkout`, then the `ORDER_CREATED` event with `created_from`. With an order already, it calls `handle_repeat` and copies nothing. Build `extra_fields` from fixed field names, never from the payload: an unknown name fails the save, which returns 500.
- `record_inactive_attempt(notification, payment, *, log_tag, alert_tag="[XENDIT_PAID_INACTIVE]")`: one Treasury refund `NO_ORDER_CREATED` event per `payment_request_id`, logged at error level with `alert_tag` first; no order.
- `handle_repeat(notification, payment, *, log_tag)`: same or no stored provider ID → "order already created"; a different one on a paid message → `INVALID_PAYMENT` "second capture" event.
- Logs come from the `saleor.payment.paid_notifications` logger (before Task 14, `saleor.payment.views.xendit`).

**Task 15 (Kazuya), used by Task 17 and the staging requery:** in `saleor/payment/gateways/maya/callbacks.py`:
- `verify_callback(body, timestamp, signature, now=None) -> bool`.
- `handle_payment_event(request, event_type, payment_obj) -> JsonResponse`: the branch order in Section 3.
- `parse_payment_object(event_type, payment_obj) -> MayaPaidNotification` (raises `ValueError`); `MayaPaidNotification` is a frozen dataclass that fits `PaidNotification`, plus `approval_code`, `paid_at`, `card_brand`, `card_last4`.
- `write_card_copy(card_obj) -> UserCreditCards | None` (`None` = ignored).
- `MAYA_CARD_MARKER = "MAYA"` (the `merchant_code_type` of a Maya copy; Tasks 16 and 17 import it from here), `MAYA_ALERT_TAG`, `LOG_TAG = "MAYA-EPH-CALLBACK"`.
- `EphCallbackView` in `saleor/payment/views/maya.py`, at `eph-callback`. Logs carry IDs only, never the body, the signature or a card number.

**Task 16 (Kazuya), used by Tasks 17 and 18:** in `saleor/payment/gateways/maya/checkout.py`:
- `start_card_payment(payment, *, card_token, saved_card_id, save_card) -> CardPaymentStart`; `CardPaymentStart` is a frozen dataclass with `next_url` and `failed_status_code` (exactly one is set).
- `LOG_TAG = "MAYA-CARD-CHECKOUT"`. Logs carry IDs only, never the card token.
- `POST /api/payments/checkout` params for a Maya payment: `card_token` (a new card), `save_card` (`"true"` saves it) and `token_id` (a saved card's ID). Exactly one of `card_token` and `token_id`. The saved card must be the checkout user's Maya copy. `customer_ref=str(user.pk)` is sent only with `save_card` or a saved card.
- Failed-page codes: neither or both card params, or `save_card` without a checkout user → `SMOP_MISSING_OR_INVALID_PARAMETER`; a saved card that isn't the shopper's Maya copy → `SMOP_INVALID_XENDIT_TOKEN`; a nonzero third decimal → `SMOP_INVALID_XENDIT_AMOUNT`; any `EphRejected` but `idempotency_conflict` → `SMOP_SERVER_ERROR`; EPH `failed`, `expired` or `cancelled` → `SMOP_NO_ORDER_CREATED`.
- On `409 idempotency_conflict`, the payment is looked up with `get_payment_by_reference(smop_trans_id)` and routed by its status (table below); a failed lookup (`EphUnavailable` or any `EphRejected`) goes to the loader.
- A `redirect_url` is followed only while the status is `pending`, and only if it is a string starting with `https://`; any other `redirect_url` on a `pending` reply goes to the loader plus a `MAYA-ALERT` log.
- `CheckoutView` treats every Maya payment as a card: checkout can't tell a card from a wallet payment, because no channel is stored at create. The wallet goes through `xendit-checkout` (Task 18).
- `start_card_payment` and `start_wallet_payment` share one request builder and one `https` check (a refactor in Task 18 that changed no behaviour).
- The Xendit token checks in `views/main.py` and `views/xendit.py` filter on the checkout user and exclude Maya copies.

**Task 18 (Kazuya):** in `saleor/payment/gateways/maya/checkout.py` and `saleor/payment/views/xendit.py`:
- `start_wallet_payment(payment) -> str` returns the URL to send the shopper to. It sends EPH `POST /v1/payments` with `reference` = `smop_trans_id`, the two-place amount, `PHP`, method `maya_wallet`, `return_url` = `return_url_for(payment)` and `metadata` `{"payment_id": payment.pk}`; no card fields.
- `WALLET_LOG_TAG = "MAYA-WALLET-CHECKOUT"`; logs carry IDs only. `WALLET_FAILED_URL` is the failed page, `/api/payments/completed?status=failed`.
- `CheckoutView.get` (`xendit-checkout`) takes the wallet branch for a Maya payment after `verify_payment_request` and `checkout_started_event` (recorded by the view only) and before the Xendit customer check, so no Xendit customer ID is needed and no Xendit call is made.
- The branch requires `channel_code=PAYMAYA`; any other channel goes to the failed page. `save_payment_method=true` is ignored and logged.
- `ChargeView.post` (`xendit/charge`) refuses a Maya payment with `400`, status `FAILED` and error code `SMOP_UNHANDLED_ACTION`. `SubsequentChargeView.get` (`xendit-subsequent-charge`) redirects to its failed URL before writing any event. Both refuse before any Xendit call.

**Task 17 (Kazuya):** in `saleor/payment/gateways/maya/cards.py`, `saleor/graphql/account/mutations/maya_cards.py` and `saleor/payment/views/maya.py`:
- `creditCards`: a shopper on Maya for cards (`is_maya_card_user`) gets only their `merchant_code_type="MAYA"` copies; everyone else gets the Xendit cards as before.
- `deleteCreditCard(tokenId)`: the shopper's Maya copy is removed with EPH `DELETE /v1/customers/{user.pk}/cards/{tokenId}` first, then deleted. EPH `404` (`not_found` or `saved_card_not_found`) also deletes it; any other `EphRejected` or `EphUnavailable` → `GRAPHQL_ERROR` on `token`, copy kept. Works whether or not the shopper is still on Maya.
- `saveMayaCard(cardToken) -> {redirectUrl, cardId}`: only for a logged-in shopper on Maya for cards (otherwise a permission error, no EPH call). Sends EPH `POST /v1/customers/{user.pk}/cards` with `card_token` and `return_url` = `APP_BASE_URL + "/api/payments/eph-card-landing"`. Errors on `cardToken`: empty → `REQUIRED`; `EphRejected` → `INVALID`, except `return_url_not_allowed` and `unauthorized` → `GRAPHQL_ERROR` with `MAYA-ALERT`; `EphUnavailable`, or a reply without a card `id` or without an `https://` `redirect_url` → `GRAPHQL_ERROR` (the reply case logs `MAYA-ALERT`). Writes no copy.
- `GET /api/payments/eph-card-landing?status=…` → `200 {"status": …}`: `verified`, `failed`, `expired` or `pending`, else `unknown`. No login.
- `LOG_TAG = "MAYA-CARDS"`; logs carry the user's pk and EPH's card ID only, never the card token.

**What omi-backend does with EPH's create reply** (Task 16 cards, Task 18 wallet):

| EPH reply | omi-backend sends the shopper to |
|---|---|
| `failed`, `expired` or `cancelled`, even with a `redirect_url` | the failed page |
| `pending` with a `redirect_url` starting with `https://` | that URL (Maya's 3DS or wallet page) |
| `succeeded` (a saved card without 3DS, path D, or a repeat after the payment succeeded) | the check-order loader |
| `pending` with no `redirect_url`, or `EphUnavailable`, on a card payment | the check-order loader (the result is unknown; EPH finishes it) |
| An unknown or missing `status`, or `pending` with a `redirect_url` that doesn't start with `https://`, on a card payment | the check-order loader, plus a `MAYA-ALERT` log |
| `EphRejected` with code `idempotency_conflict` (409: a payment with this reference already exists, so the first attempt may still be paid) | look it up with `get_payment_by_reference` and route by its status with this table, except that a wallet payment still `pending` goes to the check-order loader (its Maya page may still be open); if the lookup fails (`EphUnavailable`, or any `EphRejected`, such as `not_found` or a `401`), the check-order loader |
| Any other `EphRejected`, a total with a nonzero third decimal, or, on a wallet payment, `pending` with no `redirect_url` or `EphUnavailable` (the shopper never reached Maya's page, so nothing was paid) | the failed page |
| On a wallet payment, an unknown or missing `status`, or a `redirect_url` that doesn't start with `https://` on any status but `succeeded` | the failed page, plus a `MAYA-ALERT` log |
| On a wallet payment, `succeeded` with a `redirect_url` that doesn't start with `https://` | the check-order loader, plus a `MAYA-ALERT` log |

The status decides before `redirect_url`: Maya's page is used only while the payment is `pending`.

check-order: `status` in `failed`, `expired` or `cancelled` → failed page; `pending`, `succeeded`, any other value or no `status` (every Xendit return) → the loader, as today.

**Env settings (omi-backend):** `EPH_BASE_URL`, `EPH_API_KEY`, `EPH_CALLBACK_SECRET`, `MAYA_ENABLED_USER_EMAILS`, `MAYA_ENABLED_CHANNELS`. Same names as TS Section 4. `MAYA_ENABLED_CHANNELS` is the only switch for Maya (the ewallet plugin's PayMaya toggle doesn't apply to routed shoppers); `PAYMAYA` can go into it on a shared environment once Task 18 is merged and deployed and the live local run (success account, insufficient-balance account) has passed. `CARDS` can be added once Task 16 is deployed: before it, `CheckoutView` sent every Maya payment to the failed page.

## 7. Known staging work from the new gateway ID (not in the POC)

- Webtool order filters CARD / EWALLET_PAYMAYA filter on `payments__gateway`, so Maya orders don't show under them.
- `treasury-refund` accepts only the ewallet and direct_debit gateways.
- Auto-refund on cancel and the manual-refund event key on `XENDIT_GATEWAY`.
- MBOS refunds hardcode `processor=XENDIT` (`omi-finance-storeorder-sync`, `omi-finance-be`).
- The omi-backend requery backstop needs a "late payment" flag in EPH's status API first; today a late payment reads as `succeeded` and would create an order.
- Maya `VOIDED` / `REFUNDED` mapped to refund rows; a same-day alert route to Treasury before the 11:59 PM Manila void cutoff.

The app is unaffected by the new gateway ID: it reads only `smopTransId`.
