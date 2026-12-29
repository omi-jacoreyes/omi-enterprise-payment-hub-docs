# Enterprise Payment Hub (EPH): Technical Specification (Maya first)

**Status:** Draft · **Ticket:** PRDV-24238 · **Owner:** SMOP backend team

The build details behind **Enterprise Payment Hub (EPH): Solution Design** (the parent page): saved cards in detail, the API contract, the data model and the changes in omi-backend. Section numbers that start with "Solution Design" point to the parent page. Sources are listed in Solution Design, Section 12.

## 1. Saved cards (Maya Vault)

**In the POC,** because the SMOne app needs it. Saved Xendit cards aren't imported, so shoppers add their cards again on Maya.

**Where the shopper types card details.**
- The SMOne app team builds the card form, the 3DS screen, "save this card" and the save-only screen. The app sends the card to Maya's "Create Payment Token" with Maya's public key and passes only the single-use token to omi-backend. omi-backend serves no card page.
- **For the demo,** a throwaway test page stands in for the app: it tokenizes a sandbox card the same way and calls our real endpoints, so the demo proves the backend the app team will use, saved cards included. It is never shipped.
- PCI stays SAQ A-EP, with the card form in the app (Solution Design, Section 7). The app integration spec hands the app team the endpoints, parameters and return URLs.

**Flows** (Maya's Vault flows, from the Developer Reference):

| Flow | What happens |
|---|---|
| Save a card only | The app sends a card token to a new omi-backend save-card endpoint. omi-backend sends it to the service, which creates the Maya customer if this shopper has none, links the card with a service-generated reference, and returns Maya's 3DS page. Maya charges ₱10 to verify the card and voids it the same day. Maya sends the shopper back to the service's card return route (below). |
| Pay and save | A card payment with "save this card". Maya links the card before the payment, and the payment's own 3DS verifies it, so there is no ₱10 charge. After the payment succeeds, the service reads the card from Maya and sends `card.saved` only if it is `VERIFIED`. If the payment fails, no `card.saved` is sent and nothing shows in the app. The unverified card at Maya can't be charged; cleaning it up at Maya is a later improvement. |
| Pay with a saved card | omi-backend sends the saved card's ID with the shopper's `customer_ref`. 3DS and CVC re-entry stay off on repeat payments (Solution Design, Section 11), so the result comes back in the create response (Solution Design, Section 5.2 path D). If Maya ever requires 3DS, it is a redirect like any other. |
| Remove a card | omi-backend asks the service to delete it; Maya's card token stops working. |

**How the service learns a card is verified.** Maya sends no card webhook, and the payment paths in Solution Design, Section 5.2 don't cover cards. So:
- The service gives Maya `GET /return/cards/{card_id}` as the card's redirect. That route reads the card's state from Maya, sends `card.saved` or `card.save_failed`, then redirects the shopper to omi-backend's card landing URL with `status` added.
- The requery also checks cards still `PREVERIFICATION` or `VERIFYING` for up to 15 minutes, then marks them `EXPIRED` and sends `card.save_failed`. That covers a shopper who closes the browser.
- Webhooks for the ₱10 verification charge name a Maya payment with no `payment` row. The handler recognises them by our `requestReferenceNumber` on `saved_card` and ignores them: no `payment` row, no callback, no alarm, only an audit event.

**Who may use a card:**
- `customer_ref` is the SMOP user's ID, which never changes (not the email, which can). It is unique per merchant account, because a Maya customer and its cards belong to one Maya account.
- The service charges a saved card only if it belongs to the given `customer_ref` within that business unit and is `VERIFIED`; otherwise `404`.
- omi-backend looks up the card by `token_id` **and** the logged-in user **and** the Maya marker before calling the service. Today's checks match on `token_id` alone (`views/main.py`, `views/xendit.py`), so they also gain the user filter, and the Xendit path rejects Maya cards with the existing `SMOP_INVALID_XENDIT_TOKEN`.
- When an SMOP account is deleted, its Maya customer is deleted too.

**omi-backend's display copy:**
- EPH is the only owner of Maya customer IDs and card tokens.
- omi-backend keeps a display copy in its existing `UserCreditCards` table: masked number, brand, expiry if Maya returns it, EPH's card ID as `token_id`, and `merchant_code_type = "MAYA"` as the marker. That field is free text, so there is no migration. `payment` stays empty for cards saved without paying.
- The app keeps using its existing card list and delete calls (`creditCards` and `deleteCreditCard` in GraphQL). Both filter on `payment__gateway` today, which would hide cards saved without paying, so they use the user plus the marker instead.
- **Which cards a shopper sees:** a shopper on Maya for cards (allowlist and the card channel) sees only their Maya cards, because their card payments go through the service, which can't charge a Xendit card. Everyone else sees their Xendit cards as today. That is also how saved Maya cards are hidden after a rollback, and how the Xendit cards come back (Solution Design, Section 9).
- **One writer:** only the `card.saved` callback writes the copy, for both save flows. It finds the user by `customer_ref` and, inside `transaction.atomic()`, locks the User row and runs `update_or_create` on user plus `token_id`. If the same shopper already has a Maya card with the same masked number and brand, the newest one is kept.
- The service checks the card's state before sending `card.saved` and skips cards already removed, so a late retry can't bring a removed card back.
- Removing a card calls the service first, then deletes the copy. If the service is down, the copy stays and the app shows an error.

**Why a copy and not a live read:** the GraphQL card type is built on that table. Serving cards straight from the service would mean a new GraphQL type, plus an app change to use it.

**Card regression tests** (local and staging; part of the regression matrix in Solution Design, Section 9). A test pins today's `creditCards` behaviour before the resolver changes; today only `deleteCreditCard` has tests.
- A user not on the allowlist lists, pays with and removes Xendit cards as before.
- An allowlisted user sees only Maya cards per the "which cards a shopper sees" rule above.
- A user moved back sees no Maya cards; a Maya `token_id` on the Xendit path fails cleanly; moved to Maya again, the cards return.
- Shopper A checks out with shopper B's `token_id` and is rejected, in omi-backend and in the service.
- The same card saved twice leaves one card.
- Pay and save with failed 3DS leaves no card.
- A card removed, then a repeated `card.saved`, leaves no card.
- Removing a card while the service is down keeps it and shows an error.
- A repeat saved-card payment without 3DS goes straight to check-order and creates one order.

## 2. API contract outline (v1)

**General rules**
- **Style:** REST, JSON over HTTPS, with an OpenAPI spec generated from the code. The SMOne app never calls this API; it keeps using omi-backend's existing GraphQL and REST endpoints.
- **Auth:** every business-unit call needs `Authorization: Bearer <api key>`.
- **Idempotency:**
  - `POST /v1/payments`: the `reference` (unique per business unit) is the key. It is up to 36 characters (Maya's `requestReferenceNumber` limit), letters, digits, `_` and `-`, and may not start with `C-`, so it is sent to Maya as is. A repeat with the same body returns the current payment; a different body returns `409`.
  - Refunds: they need an `Idempotency-Key`, with the same behaviour.
- **Amounts:** decimal strings in pesos with exactly 2 decimals (`"1500.50"`), currency `PHP`. Any other form, `"1500.5"` included, is rejected.
- **IDs:** UUIDs with a type prefix (`pay_…`, `card_…`), so the unauthenticated return URLs can't be guessed.
- **Merchant account:** payment and card calls may pass a `merchant_account_code`; without it, the business unit's default account is used.
- **`metadata`:** up to 8 KB, and no personal data.
- **Errors:** JSON `{"code": "...", "message": "..."}`.

**Business unit → EPH**

| Endpoint | Purpose |
|---|---|
| `POST /v1/payments` | Create a payment. Request: `reference`, `amount`, `currency`, `method` (`maya_wallet`, `card`), and for cards either `card_token` (new card, with optional `save_card`) or `saved_card_id`. `customer_ref` is required with `save_card` and with `saved_card_id`; a saved card that isn't that customer's, or isn't `VERIFIED`, returns `404`. Also `return_url` and `metadata`. Response: the payment object below, plus `redirect_url`, Maya's page, `null` once the payment is final (a saved-card payment that completes without 3DS, or a repeat request after the payment settled), and it can be `null` while `pending` too. Check `status` first. |
| `GET /v1/payments/{id}` and `GET /v1/payments?reference=` | The payment object. |
| `POST /v1/customers/{customer_ref}/cards` | Save a card: `card_token`, `return_url`. Returns the card object and Maya's 3DS `redirect_url`. |
| `GET /v1/customers/{customer_ref}/cards` | List a shopper's saved cards (card objects). |
| `DELETE /v1/customers/{customer_ref}/cards/{id}` | Remove a saved card. |
| `POST /v1/payments/{id}/refunds` | Request: `amount`, `reason`, `requested_by`. Response: `refund_id`, `kind` (`void`/`refund`), `status` (`pending`, `succeeded`, `failed`, `manual_required`), `provider_refund_id`. Errors: `refund_not_yet_allowed`, `amount_exceeds_refundable`, `refund_in_progress`, `idempotency_conflict` (409). |

**The payment object** is the same in `GET` and in every callback, so there is one shape to build and test:

```json
{
  "id": "pay_…",
  "reference": "<business unit's payment reference>",
  "status": "succeeded",
  "amount": "1500.50",
  "refunded_amount": "0.00",
  "currency": "PHP",
  "method": "card",
  "channel": "…",
  "provider": "maya",
  "provider_payment_id": "…",
  "approval_code": "…",
  "provider_receipt_number": "…",
  "provider_transaction_id": "…",
  "paid_at": "<ISO 8601, UTC>",
  "card": { "brand": "visa", "last4": "1111" },
  "refunds": []
}
```

**Maya → EPH**

| Endpoint | Purpose |
|---|---|
| `POST /webhooks/maya/{merchant_account_code}` | Maya webhooks for that merchant account. |
| `GET /return/{payment_id}` | Where Maya sends the shopper back. The service asks Maya for the status, then redirects to the business unit's `return_url` with `status` added. If Maya can't answer, `status` is the payment's stored status. |
| `GET /return/cards/{card_id}` | Where Maya sends the shopper back after saving a card. The service reads the card's state from Maya, sends `card.saved` or `card.save_failed`, then redirects to the `return_url` given when saving, with `status` added. |

**EPH → business unit (callback)**
- `POST {callback_url}` with body `{"event_id", "type", "occurred_at", "payment": <payment object>}`, or `"card": <card object>` for card events.
- **The card object:** `id`, `customer_ref`, `brand`, `masked_number`, `expiry_month` and `expiry_year` (empty if Maya doesn't return them), `state`, `default`.
- Headers: `X-Payment-Signature` (HMAC-SHA256 of `timestamp.body` with the business unit's callback secret) and `X-Payment-Timestamp`.
- The receiver checks the signature on the raw body before reading it, rejects timestamps more than 5 minutes old or ahead, and replies 2xx once it has handled the event, even when it was a duplicate or ignored. It never reads the routing switch, so a payment started before Maya is switched off still gets its order.
- Event types: `payment.succeeded`, `payment.succeeded_late`, `payment.failed`, `payment.expired`, `payment.cancelled`, `refund.succeeded`, `refund.failed`, `card.saved`, `card.save_failed`. omi-backend dispatches on `type`: payment events go through the Solution Design, Section 5.2 branch order; card events write or skip the display copy (Section 1) and need no Payment row.

**Return URL check:** `return_url` must match a per-business-unit allowlist on scheme, host, port and path. The query string changes per payment, so it isn't part of the match.

### omi-backend ↔ SMOne app (app integration spec)

| Step | Maya Wallet | Card |
|---|---|---|
| Create the payment (`checkoutPaymentCreate`) | Same values as today ("Maya" e-wallet option, `PAYMAYA`); omi-backend switches allowlisted users to Maya | Gateway and channel values for Maya cards (to define) |
| Start | `xendit-checkout`, unchanged URL | `POST /api/payments/checkout` with `ref_no` and either a new Maya card token (plus "save this card") or a saved card's `token_id`. Opens Maya's 3DS page, or goes straight to check-order when no 3DS is needed |
| Saved cards | n/a | The existing `creditCards` list and `deleteCreditCard` mutation, returning only Maya cards for shoppers on Maya. `expirationDate` can be empty for Maya cards. Saving a card without paying is a new GraphQL mutation, `saveMayaCard(cardToken)`, that returns Maya's verification page (`redirectUrl`) and EPH's card ID (`cardId`), and ends on the card landing URL `/api/payments/eph-card-landing` with `status` (`verified`, `failed`, `expired` or `pending`) |
| Card tokenization | n/a | The app calls Maya's "Create Payment Token" with Maya's public key. How the app gets the key (an omi-backend config endpoint or the app's own config) is decided in the app integration spec. Maya's hosted 3DS pages are on `*.maya.ph` (sandbox: `payments-web-sandbox.maya.ph`), for the app's webview allowlist |
| Return | check-order page, then `payments/completed`, unchanged format | Same. Saving a card only ends on the card landing URL |
| Test data | Allowlisted staging accounts, Maya sandbox wallet | Maya sandbox cards: a 3DS card (pass with the right password; fail with a wrong password or cancel), a non-3DS card for repeat payments without 3DS, a saved card used twice. Decline, expired and failed verification wait for Maya's mock-card list (Solution Design, Section 11) |

**App change needed:**
- **Maya Wallet:** none.
- **Cards:** the card form and tokenization, the new parameters, "save this card", the save-only screen, the ₱10 verification notice and an empty expiry in the card list. Gate it by minimum app version, as for the Xendit switch.

## 3. Data model (EPH database)

![EPH data model](diagrams/4-data-model.png)

| Table | Key fields |
|---|---|
| `business_unit` | id, code, name, `callback_url`, return URL allowlist, callback secret reference, active |
| `api_key` | id, business unit, key prefix, key hash, created at, revoked at (two active keys allowed during rotation) |
| `merchant_account` | id, business unit, provider (`maya`), code (Maya's MID, the settlement report's MID column), label, default for the business unit, Secrets Manager reference for its keys (one public and secret pair per Maya product: Vault and Pay with Maya keys are scoped separately), active (an inactive account takes no new payments, but its webhooks are still processed, so a payment already started can finish) |
| `payment` | id (UUID), business unit, merchant account, saved card (optional), `reference`, request hash, amount, `refunded_amount`, currency, method, channel, status, `provider_payment_id`, `request_reference_number` (the reference sent to Maya, equal to `reference`; refunds and saved cards have their own), `provider_receipt_number`, `provider_transaction_id`, `approval_code`, `card_brand`, `card_last4`, `return_url`, `paid_at` (Maya's payment time, not when we heard), metadata, created at, updated at |
| `refund` | id (UUID), payment, idempotency key, request hash, our `request_reference_number`, kind (`void`/`refund`), amount, status (`pending`, `succeeded`, `failed`, `manual_required`), `provider_refund_id`, reason, requested by, created at, updated at |
| `payment_event` | id, merchant account, payment (empty for a signature-valid webhook we can't match, such as the ₱10 verification), refund (optional), from, to, source (`webhook`, `return`, `requery`, `api`), provider payload (allowlisted fields only), created at. Append-only audit |
| `callback_outbox` | `event_id` (UUID), business unit, `type`, payment or saved card or refund (exactly one), payload, status (`pending`, `sent`, `dead`), attempts, next attempt at, last error, created at. A work queue, kept apart from the audit |
| `customer` | id, business unit, merchant account (a provider customer and its cards belong to one provider account), `customer_ref` (the business unit's user ID), `provider_customer_id`, created at, removed at |
| `saved_card` | id (UUID), customer, merchant account, `provider_card_token`, our `request_reference_number` (save-only flow), `origin` (`save_only`/`pay_and_save`), `return_url`, masked number, brand, expiry month and year if Maya returns them, default (copied from Maya), state, created at, updated at, removed at |

**Idempotency:** storing it on the payment and refund rows is safe because `reference` is unique per business unit and the row is committed before Maya is called.

**Keys and constraints** (all in the first migration; changing them after go-live means rewriting data):
- **IDs:** UUID for `payment`, `refund`, `saved_card` and the outbox `event_id`, because they appear in unauthenticated return URLs and in values omi-backend stores. The other tables use bigint.
- **Table names** are exactly the names in the table above (`payment`, `merchant_account`), not the framework's defaults, so hand-written SQL and database grants match this page.
- **Unique:**
  - `business_unit`: `code`
  - `api_key`: key prefix
  - `merchant_account`: (provider, code), because the webhook URL identifies the account by its code alone. At most one default account per business unit
  - `payment`: (business unit, `reference`); (merchant account, `request_reference_number`); (merchant account, `provider_payment_id`) where set
  - `refund`: (payment, idempotency key); `request_reference_number` and `provider_refund_id` where set
  - `customer`: (merchant account, `customer_ref`)
  - `saved_card`: `request_reference_number` where set; (merchant account, `provider_card_token`) while not removed
  - `callback_outbox`: (payment, type), (saved card, type) and (refund, type) where set, so the same event can't be queued twice
  - Card-verification references are generated by the service with a `C-` prefix, and a business unit's reference may not start with `C-`, so a webhook's reference matches only one table.
- **Tenancy:** composite foreign keys make a payment's merchant account belong to its business unit, a customer's merchant account belong to its business unit, a saved card's customer belong to the same merchant account as the card, and a payment's saved card belong to the same merchant account as the payment. Django has no composite foreign key, so these are `RunSQL` in the first migration.
- **Money:** `NUMERIC(12,2)`. CHECKs: `amount > 0`; `0 <= refunded_amount <= amount`; `currency = 'PHP'`; refund `amount > 0`. A partial unique index allows at most one open void per payment; open means `pending` or `manual_required`, so a failed void can be retried.
- **`refunded_amount`** changes only in the transaction that moves a refund to `succeeded`, under the payment row lock. `manual_required` may later move to `succeeded` or `failed` by an admin action; v1 builds no flow for it.
- **Statuses, kinds and callback types** are text with CHECK constraints (Django `TextChoices` plus `CheckConstraint`), not Postgres enums, so migrations stay backward-compatible. The callback `type` CHECK holds the event types in Section 2, so a mistyped event fails in the service instead of being accepted and ignored by omi-backend. A new event type needs a migration.
- **`payment_event`** is append-only: the app's database role has no `UPDATE` or `DELETE` on it. Webhooks with a bad signature are logged and alarmed, never stored.
- **Deletes:** every foreign key is `PROTECT`, so no delete can remove a payment, a card or their history by cascade. Customers and cards are deleted at Maya, then marked removed here.
- **Indexes:** pending payments by created at; save-only cards in `PREVERIFICATION` or `VERIFYING` by created at; pending outbox rows by next attempt at.

**Writes and locks:**
- Maya calls happen outside database transactions. Then a short transaction locks the row (`SELECT … FOR UPDATE`), re-checks its status, and writes the change, the `payment_event` row and the outbox row together.
- The sweeper claims outbox rows with a lease: one statement takes rows with `FOR UPDATE SKIP LOCKED`, adds an attempt and moves `next_attempt_at` forward, then commits. It sends after the commit and marks the row `sent`. No lock is held during an HTTP call, and a Lambda timeout still counts the attempt.
- Outbox rows written on the webhook and return paths start 60 seconds out, so the sweeper doesn't race the inline attempt.
- A `card.saved` row whose card has since been removed is marked `dead`.
- The resend command sets a `dead` row back to `pending`, due now, with zero attempts, and the sweeper sends it. The `event_id` stays the same, and a `card.saved` row for a removed card is never resent.
- Removing a card and the card return route lock the card row.
- The card requery scans only `save_only` cards; a pay-and-save card follows its payment's result.

**Payment status covers collecting the money only.** Refunds are refund rows plus `refunded_amount`.

| From | To | When |
|---|---|---|
| `pending` | `succeeded`, `failed`, `cancelled` | Maya's webhook, return page or requery |
| `pending` | `expired` | Only when Maya's status API says so, never from our own clock |
| `expired`, `failed`, `cancelled` | `succeeded` | Maya confirms money was taken after EPH called the payment final. Sends `payment.succeeded_late` and raises an alert |

A Maya record whose reference, amount or currency differs from the payment, or is missing, is never applied; it is logged in `payment_event` with an alert. The same status again is not a change and writes nothing. When the payment already has a Maya payment ID, a failure, expiry or cancellation of another Maya payment with the same reference is logged and ignored; a success of it is applied. Any other change is logged in `payment_event` and ignored. A Maya status with no meaning here (for example voided, refunded, or still waiting for 3DS) is logged in `payment_event` with Maya's raw status and changes nothing. For omi-backend, `charge_status` (fully or partly refunded) comes from comparing `refunded_amount` with the amount paid.

## 4. Changes in omi-backend

| Change | Where it lands |
|---|---|
| Allowlist check, and the Maya gateway recorded on the Payment row | `checkoutPaymentCreate` (`graphql/payment/mutations.py`) |
| A minimal Maya Saleor plugin, so the gateway passes the existing gateway checks. It is hidden from the shop's and the checkout's gateway lists: shoppers reach Maya only through the allowlist check | New `saleor/payment/gateways/maya/plugin.py`, added to the plugin list in settings, enabled per environment |
| `checkoutComplete` refuses a Maya payment, as it does for iPay88: a Maya order is created only from the service's callback | `CheckoutComplete` (`graphql/checkout/mutations.py`) |
| Maya Wallet branch, before the Xendit customer check. It requires the `PAYMAYA` channel, ignores and logs `save_payment_method`, and sends the shopper to Maya's page, the check-order loader (a `succeeded` reply with no usable page) or the failed page (anything else, including the service being unavailable, because nothing is paid before Maya's page). When the service reports that a payment with this reference already exists, the branch looks it up and routes by its status; a payment still pending, or a lookup that fails, goes to the check-order loader | Existing `xendit-checkout` view. Users with a linked Xendit PayMaya account stay on Xendit (`xendit-subsequent-charge`), because wallet linking is out of scope |
| The Xendit charge views refuse a Maya payment before any Xendit call, so a crafted request can't create a Xendit charge on a payment recorded as Maya | `ChargeView` (`xendit/charge`) and `SubsequentChargeView` (`xendit-subsequent-charge`) in `views/xendit.py` |
| Card branch: accepts the app's Maya card token (with "save this card") or a saved card's `token_id`; a saved card is looked up by `token_id`, the logged-in user and the Maya marker, then charged through the service | Existing `POST /api/payments/checkout` view. The Xendit checks there and in the Xendit card view also gain the user filter and reject Maya cards |
| Maya added to the gateway list that generates `smop_trans_id` | `checkoutPaymentCreate` (`graphql/payment/mutations.py`): today `smop_trans_id` is only generated for the gateways in that list, and it is the reference sent to Maya |
| Maya cards in the existing card list; removing a card calls the service first | `resolve_credit_cards` (`graphql/account/types.py`): only `merchant_code_type="MAYA"` cards for shoppers on Maya for cards, Xendit cards as today for everyone else. `DeleteCreditCard` (`graphql/account/mutations/account.py`): branch on the marker before it reads `payment.checkout` |
| Display copy of saved Maya cards, written only from the `card.saved` callback | Existing `UserCreditCards` table, no migration. `UserCreditCards.__repr__` assumes an expiry, so Maya copies are never logged with `%r` |
| Save-a-card-only endpoint (takes a card token, returns Maya's 3DS page) and the card landing URL | New views; route names avoid `checkout`, `completed` and `xendit` |
| Maya added to the gateway lists that write `gateway_trans_id` | `perform_complete_checkout` (`core/utils/ipay88.py`) |
| Maya channel codes in `channel_code` choices | Migration, on a `migration/` branch first |
| Thin HTTP client for EPH | New small module in `saleor/payment` |
| Callback endpoint: payment events with the Solution Design, Section 5.2 branch order, card events write the display copy | New view, using `perform_complete_checkout`; route name avoids `checkout`, `completed` and `xendit` (the URL patterns are unanchored) |
| check-order sends a `failed`, `expired` or `cancelled` return straight to the failed page; `pending`, `succeeded` and returns with no status still show the loader | Existing check-order view, small change |
| Requery of pending Maya payments through the status API | New task following the GCash `query_order_task` pattern |
| Refunds (staging dependency, not POC) | Maya branch in `treasury-refund` and `treasury-refund-status`; Maya branch for order cancellation (`order/actions.py`) |

**Fields copied onto omi-backend's Payment row** (all already exist in `saleor/payment/models.py`):

| omi-backend field | Value |
|---|---|
| `gateway` | Maya gateway (`smop.payments.maya`, placeholder) |
| `payment_method_type` | Kept as set at checkout (MBOS checks `card` for card fees) |
| `channel_code` | Maya channel |
| `gateway_trans_id` | `smop_trans_id`, as Xendit V3 stores today, matching the settlement report's "Merchant RRN" column (confirmed by Maya). If Finance reconciles on "Transaction Reference Number" (Maya's ID) instead, copy the matching Maya ID here (Solution Design, Section 11). Other report columns we already store, for cross-checks: Auth Code = `approval_code`, Card Number (masked) = `card_last4`, Transaction Amount = `amount`, MID = the merchant account. Settlement Currency Amount is net of Maya's fees, a Finance and MBOS concern |
| `gateway_payment_request_id` | EPH payment ID (which leads to Maya's payment ID) |
| `gateway_refund_request_id` | Maya void or refund ID, set on the cancellation path only, which matches what the MBOS sync expects today |
| `charge_status` | Fully or partly refunded, from `refunded_amount` |
| `approval_code`, `charged_at`, `cc_brand`, `cc_last_digits` | From the payment object |

**MBOS dependency** (needed whichever architecture we pick; tracked apart from this design):
- A Maya channel code and refund processor. MBOS lists only Xendit and BillEase today, and its sync records every refund as a full Xendit cancellation.
- Card refunds allowed in MBOS (omi-finance-be and omi-finance-fe). Today only e-wallet and online banking can be refunded.
- Maya's fee model. MBOS hardcodes a card gateway fee.

**New omi-backend settings** (one DevOps request):
- `EPH_BASE_URL`
- `EPH_API_KEY`
- `EPH_CALLBACK_SECRET`
- `MAYA_ENABLED_USER_EMAILS`
- `MAYA_ENABLED_CHANNELS` (for the per-method rollout)
- `MAYA_PUBLIC_KEY`, only if omi-backend gives the app Maya's publishable key (decided in the app integration spec; SMOP has one Maya merchant account)

Maya's secret keys never go to omi-backend.

**Reuse, not copy:** the lock-and-create, inactive-attempt and repeat steps used to sit inside the Xendit view (`_create_order`, `_inactive_attempt_notification`, `_repeat_notification`). The Maya callback needs the same steps, so the build moved them unchanged into `saleor/payment/paid_notifications.py` (`create_order_once`, `record_inactive_attempt`, `handle_repeat`), which both call. The Maya callback passes its own `created_from`, the card details to copy onto the Payment, and its own alert tag. The Xendit view's methods now only call the shared functions, and Xendit keeps calling them until it's switched off and removed. Nothing else in the Xendit view is restructured.
