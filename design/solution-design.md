# Enterprise Payment Hub (EPH): Solution Design (Maya first)

**Status:** Draft for architecture review · **Ticket:** PRDV-24238 · **Owner:** SMOP backend team

Build details (saved cards in detail, API contract, data model, changes in omi-backend) are in the child page **Enterprise Payment Hub (EPH): Technical Specification**.

## 1. Summary

| Topic | Summary |
|---|---|
| What | SM is replacing Xendit with Maya. Instead of putting Maya inside omi-backend, we build the **Enterprise Payment Hub (EPH)**: a separate app with **its own database**, which omi-backend calls. Inside, EPH's code is split into modules (payments, cards, the Maya connection, callbacks), the same modular-monolith style planned for omi-backend's modernization. |
| Who uses it | **SMOP is the first business unit** to connect. It uses the same API any other business unit would use later ("request a merchant account from Finance, then connect to the service"). |
| EPH owns | Payments: creating them with Maya, receiving Maya's webhooks, status, refunds and voids, and the records needed to reconcile. |
| omi-backend keeps | Orders. EPH tells it "paid" through a signed HTTPS callback, backed by a status API. omi-backend creates the order once, using the same rules as today's Xendit V3 flow, including abandoned payment attempts, and copies the result onto its existing Payment row, so **MBOS keeps reading omi-backend only**. |
| Hosting | AWS Lambda behind API Gateway, PostgreSQL on RDS, Maya keys in Secrets Manager, alerts through CloudWatch and SNS. |
| POC scope | Maya Wallet, one-time card payments and saved cards (Maya Vault). Saved cards are in, because the SMOne app needs them. Refunds are tried through the service API if Maya sends its refund API in time. |
| POC path | A local demo of card with 3DS and Maya Wallet first, then the rest of the build, deployed to staging as it lands. A tech discussion with the SMOne app team on how the app consumes it, then the app team integrates on staging. |
| Decided | The SMOne app team builds the card screens, and the app tokenizes cards with Maya's public key (Section 7). We build and demo the backend, then hand the app team the app integration spec (Technical Specification, Section 2). |
| Decision needed | The web framework. We recommend Django + Django REST Framework (DRF) with drf-spectacular (Section 10). |
| Decision needed: Finance | Which settlement report column to reconcile on: **"Merchant RRN"** (our `smop_trans_id`, confirmed by Maya) or Maya's "Transaction Reference Number". We propose Merchant RRN, so `gateway_trans_id` keeps today's meaning (Section 11). |

## 2. Context and goals

**Today:**
- omi-backend talks to Xendit directly. Xendit code, webhooks and refunds live in `saleor/payment`.
- Treasury refunds start in MBOS, which calls omi-backend.
- Every new provider so far has been added the same way.

**Why change the approach:** payments should be a capability other SM business units can use, not something only SMOP can reach. A package or a module inside omi-backend can't be shared without giving other teams access to omi-backend.

**Goals**
1. Replace Xendit with Maya for SMOP, starting with Maya Wallet and cards (Maya Vault).
2. One API that any SM business unit can use, with its own merchant account and keys.
3. omi-backend never creates an order twice for one payment, never loses a confirmed payment, and never charges or refunds twice because of a retry.
4. MBOS keeps working from omi-backend's data.

**Not in this design (now)**
- Onboarding a second business unit. The data model supports it; only SMOP is set up.
- Moving Xendit into the service. Xendit stays in omi-backend until the Xendit contract ends.
- Automating QR Ph refunds (manual in Maya's docs), Maya Mini App, Google Pay, importing saved Xendit cards.
- Authorize-and-capture in production (cards only, sandbox only until it is decided with Finance).
- Changing how MBOS gets its data. MBOS still needs new Maya values and refund branches; these are listed in Technical Specification, Section 4 as a dependency.

## 3. Options considered

| Option | What it means | Verdict |
|---|---|---|
| A. Python package (`omi-maya-client`) used by omi-backend | Maya code is a library; gateway logic in omi-backend | **Dropped.** Fine for SMOP alone, but every other business unit would run its own copy, keys and webhooks. |
| B. Payment module inside omi-backend, shared database | Modular monolith inside omi-backend | **Rejected.** Other business units would have to call omi-backend, and payments would be coupled to SMOP's deploys and database. |
| C. EPH with its own database, modules inside | One new deployable, owned by our team | **Chosen.** Shareable, isolated data, one team can run it. |
| D. Microservices (one per provider or per function) | Several deployables | **Rejected.** Needs a team per service, and we are one team. |

Option C supersedes the earlier ADR decision (package plus gateway in omi-backend). A new ADR will record it after this review.

## 4. Architecture

![EPH architecture](diagrams/1-architecture.png)

**Who does what**

| Part | Responsibility |
|---|---|
| SMOne app | Calls omi-backend only, as today. Owns the card screens: it tokenizes cards with Maya's public key, so card numbers never reach our servers (Section 7). Opens Maya's page (wallet approval or card 3DS) and comes back to omi-backend's existing check-order page. |
| omi-backend | Checkout, orders, rollout switch, Xendit (until contract end). Calls EPH, receives its callbacks, creates the order once, copies results to its Payment row, passes Treasury refunds on. |
| EPH | Payments, refunds and voids, Maya calls, Maya webhooks, status, callbacks to business units, reconciliation records. Knows nothing about orders, stores or tenants. |
| Maya | Provider and acquirer. Charges, 3DS, webhooks, settlement to SM's bank account. |
| MBOS | Reads omi-backend only. Starts Treasury refunds through omi-backend, as today. |

**Modules inside EPH**

| Module | Owns |
|---|---|
| `api` | The business-unit-facing HTTP endpoints, auth and idempotency checks |
| `business_units` | Business units, API keys, merchant accounts, callback settings |
| `payments` | Payments and their refunds and voids. One module, because a refund must lock and read its payment |
| `cards` | Shoppers' provider customers and saved cards (`customer`, `saved_card`), the card return route and the card requery |
| `providers.maya` | Every Maya call, Maya's rules (void vs refund cutoff, manual-refund methods) and webhook checks. Other modules use it only through a provider interface: `create`, `get_status`, `find_by_reference`, `reverse` (void or refund), `verify_webhook`, and for cards `create_customer`, `link_card`, `get_card`, `delete_card` |
| `callbacks` | The outbox and delivery to business units |

The requery is a scheduled entry point that calls `payments`; it is not a module of its own.

**Module rules:**
- Only code inside a module writes its tables. Other modules call its public functions (one `services` file per module).
- Foreign keys may cross modules (for example `payment` → `saved_card`), and reading through one is fine, in either direction. For example, the card requery checks whether the card's payment succeeded.
- Only `providers.maya` contains Maya-specific code, so a second provider later is a new module behind the same interface. The provider interface picks the provider for a merchant account; that is the only other place that names Maya.
- These rules are enforced in code review for v1.

## 5. Payment flows

### 5.1 Start a payment

1. **Payment row.** The app calls `checkoutPaymentCreate` (GraphQL) as today. For a user on the rollout allowlist, omi-backend records the Maya gateway on the new Payment row on the server side.
   - Older attempts are deactivated, as today.
   - For Maya Wallet, the app sends the same values as today (the "Maya" e-wallet option, channel `PAYMAYA`).
   - **Maya APIs:** Maya Wallet uses Pay with Maya's "Create Single Payment" (`POST /payby/v2/paymaya/payments`, public key), which returns Maya's `paymentId` and a page URL. Cards use Vault ("Create Payment" or "Create Customer Payment", secret key). Both are read back through the same "Retrieve Payment" endpoints (by ID or by `requestReferenceNumber`) and send the same `PAYMENT_*` webhooks, so one payment model covers both.
2. **Entry point.** The app calls the existing entry point for the method, which gets a Maya branch: `xendit-checkout` for Maya Wallet, `POST /api/payments/checkout` for cards (a new card token or a saved card's `token_id`; no card page). Details in Technical Specification, Section 4.
3. **Create.** omi-backend calls `POST /v1/payments` on EPH with:
   - its own payment reference (`smop_trans_id`, unique per attempt)
   - its signed check-order URL as `return_url`
4. **Save, then call Maya.** EPH saves the payment as `pending` and commits **before** calling Maya. It sends the business unit's own reference as Maya's `requestReferenceNumber` (for SMOP, `smop_trans_id`: 20 characters, within Maya's 36; its underscores were accepted in sandbox). It returns Maya's page URL (`redirect_url`).
5. **Shopper approves.** omi-backend returns that URL to the app, which opens it. The shopper approves in Maya: wallet login or card 3DS.

A retry by the shopper is a new omi-backend attempt with a new reference. The old Maya page can still be paid for up to an hour, which is why Section 5.2 handles abandoned attempts.

### 5.2 Learn that it is paid

![How "paid" reaches omi-backend](diagrams/2-payment-confirmed.png)

There are four paths to the same result. Whichever arrives first wins; the others find the work already done.

1. **(A) Webhook.**
   - Maya calls EPH's webhook, up to 4 attempts over about an hour.
   - The service checks the signature and source IP, then updates the payment and writes an outbox row **in the same database transaction**.
   - It tries the callback inline with a 2-second timeout, then replies 200, inside Maya's 5-second limit.
   - Lambda can't keep working after replying, so a failed callback is left to the outbox.
2. **(B) Return page.**
   - Maya redirects the shopper to the service's `/return`.
   - The service asks Maya for the status, saves it the same way, and tries the callback. If Maya doesn't answer, it uses the status it already has, so a payment that is already final isn't shown as pending.
   - It then redirects the shopper to omi-backend's signed check-order URL with `status` added.
   - On success or `pending`, check-order waits for the order (3 checks, 5 seconds apart, as today) and then shows the completed page. On `failed`, `expired` or `cancelled`, it goes straight to `completed?status=failed`.
   - The `status` parameter only picks the page; only the signed callback creates an order.
3. **(C) Sweeper and requery.**
   - Every minute, the sweeper resends outbox rows that failed.
   - The requery asks Maya about payments pending longer than 5 minutes, until Maya says they are final.
   - omi-backend's own requery calls the status API as the last backstop, following the GCash `query_order_task` pattern.
4. **(D) The create response.**
   - A saved-card payment that Maya runs without 3DS returns its final status in the create response.
   - The service saves that status and writes the outbox row in one transaction, the same as a webhook, and tries the callback.
   - With no Maya page to open, omi-backend sends the app straight to its own signed check-order URL.

**Webhooks for the ₱10 card-verification charge** match a saved card, not a payment, so they are only audited (Technical Specification, Section 1).

**omi-backend on a callback** (same branch order as Xendit V3's `PaymentChargedWebhookView`):
1. **The Payment row is inactive (abandoned attempt):** create no order. Record the "paid on inactive attempt" event for a Treasury refund, as in PRDV-23934, so the existing Treasury query finds Maya cases too.
2. **The row already has an order:** treat it as a repeat. If it carries a different provider payment ID, record a "second payment for a paid order" event for Treasury.
3. **Otherwise:** lock the row (`select_for_update` inside `transaction.atomic()`), check `order_id` again, create the order with `perform_complete_checkout`, and copy the result fields (Technical Specification, Section 4).
4. **`payment.succeeded_late`:** create no order; record it for a Treasury refund.

omi-backend replies 2xx in all four cases, so the outbox doesn't keep retrying. If creating the order fails, it replies 500, so the outbox retries. The row lock and the order check stop doubles, so omi-backend needs no separate `event_id` table.

### 5.3 Refund or void

![Refund or void](diagrams/3-refund-void.png)

**Entry points (production):**
- Treasury refunds start in MBOS, which calls omi-backend's `treasury-refund`. That view and its status view get a Maya branch.
- Order cancellations (`order/actions.py`) get a Maya branch too. A same-day full cancellation becomes a void.

**In the POC:** refunds are called on the EPH API directly and marked "assessed" (AC8). Maya's void and refund API for Vault and Checkout isn't public yet. The MBOS and omi-backend refund branches are a dependency for staging (Technical Specification, Section 4).

**Rules inside EPH:**
1. **Lock, check, commit.** Lock the payment row. Check that pending, succeeded and `manual_required` refunds plus the new amount don't go over the amount paid (a manual refund is still money owed). Save the refund as `pending` and commit before calling Maya.
2. **Void or refund (in `providers.maya`), using `Asia/Manila` time with one boundary at 00:00:**
   - A full-amount request on the payment day is a **void**.
   - From the next day it is a **refund**, up to 180 days, partial allowed.
   - A partial amount on the payment day is rejected with `refund_not_yet_allowed`.
   - A void is rejected while a refund exists, and a refund is rejected while a void is pending.
3. **Result.** Maya answers synchronously, with no webhook. The service saves the result and returns it.
   - If Maya rejects a void because the cutoff passed, the service decides again: it becomes a refund. The refund row's `kind` is updated in place and the change is logged in `payment_event`.
4. **Timeout.** Look the refund up at Maya first, by our own reference number on the refund (assumed, until Maya publishes its refund API, Section 11). Never send it again blindly. A retry runs the decision again; it doesn't repeat the original call.
5. **Manual methods.** Methods Maya refunds by hand (QR Ph, per Maya's docs) return `manual_required`, so Treasury gets them on a list, like today's GCash report.

**Stable idempotency keys:**
- MBOS `reference_id` for Treasury refunds.
- Payment ID plus `cancel` for order cancellations.

Today's refund code makes a new `uuid4` per call. That would defeat retries, so it isn't reused.

### 5.4 Saved cards (Maya Vault)

**In the POC,** because the SMOne app needs it. Saved Xendit cards aren't imported, so shoppers add their cards again on Maya. The full design is in Technical Specification, Section 1.

- **Card entry:** the SMOne app team builds the card screens and tokenizes cards with Maya's public key, so only a single-use token reaches omi-backend and the service (PCI SAQ A-EP, Section 7). For the demo, a throwaway test page stands in for the app and calls our real endpoints.
- **Flows:** save a card only (Maya charges ₱10 to verify the card and voids it the same day), pay and save, pay with a saved card, and remove a card. 3DS and CVC re-entry stay off on repeat saved-card payments, so the result comes back in the create response (Section 5.2, path D).
- **One merchant account:** SMOP uses one Maya merchant account for both General Merchandise and Food & Beverage, so a shopper's saved card works on both.
- **Verification:** Maya sends no card webhook, so the service learns a card's state from its card return route and the card requery.
- **Who may use a card:** only its owner. omi-backend checks the logged-in user, and the service checks the shopper's `customer_ref`.
- **What the app shows:** the app keeps its existing card list. omi-backend keeps a display copy of Maya cards, written only by the service's `card.saved` callback. Shoppers on Maya for cards see only their Maya cards, since their card payments go through the service, which can't charge a Xendit card.
- **Risk to watch:** a saved-card charge without 3DS is the fastest path to a double charge. The look-up-first rule on timeouts (Section 8) and the abandoned-attempt handling (Section 5.2) apply in full, and both are tested with saved cards.

## 6. AWS deployment

| Component | Choice |
|---|---|
| API | API Gateway HTTP API on a custom domain → Lambda (Python 3.12, ap-southeast-1) through an ASGI adapter (Mangum, as ParkMate uses). Provisioned concurrency in production to avoid cold starts on checkout |
| Scheduled work | EventBridge schedule every minute → sweeper and requery Lambda. `reservedConcurrency: 1`, timeout under 60s, outbox rows claimed with `SELECT … FOR UPDATE SKIP LOCKED`, and an HTTP timeout on every Maya and callback call |
| Database | PostgreSQL. Early stages: a separate database on an existing server. Production: its own RDS instance, Multi-AZ. RDS Proxy in front, because Lambda opens many connections. To keep the proxy from pinning connections: UTC time zone in the parameter group, statement and lock timeouts set on the database role, no server-side cursors, no advisory locks |
| Secrets | Secrets Manager: Maya keys per merchant account and per Maya product (sandbox returns `K007` "Invalid key scope" when a Vault key calls Pay with Maya), callback secrets per business unit. Read at runtime through NAT or a Secrets Manager VPC endpoint, cached per container |
| Network | Lambda in private subnets with NAT for outbound calls to Maya and to business-unit callbacks |
| Monitoring | CloudWatch Logs and alarms; SNS email to the team (Teams through AWS Chatbot if DevOps sets it up) |
| Deploys | Versioned functions with an alias, so a bad deploy rolls back by moving the alias. Migrations stay backward-compatible for one release |

**Environments:** local (Docker Postgres and Maya's public sandbox keys), staging, UAT, production.

**Running commands without a server**
- The service has no server to log in to, so its commands are Django commands started through a small Lambda. Each run is limited to 15 minutes.
- **Most problems need no command.** The sweeper and the requery repair missed callbacks and unfinished payments every minute, and known data changes ship with a release as data migrations.
- **Two support commands cover the rest:** one asks Maya again about given payments and applies the answer; the other sends a callback to the business unit again. Both show what they would do first and change nothing until told to.
- The Lambda runs only the commands on an approved list, with the app's database role, and logs who ran each one and why. Migrations run apart from it, because they need the migration role.
- Payment history is never edited. A correction adds a new `payment_event` row.

**Who defines what**
- **Our repo:** the Lambda functions, API Gateway routes, EventBridge schedule, CloudWatch alarms and SNS topic. They go in the service's deploy file, following the team's pattern: `serverless.yml` `resources:` in seven repos today, and AWS SAM in one.
- **DevOps, in their own tool:** the HTTP API, custom domain and certificate, the Lambda execution role (limited to that environment's secrets and RDS Proxy), RDS and RDS Proxy, VPC and NAT (or a VPC endpoint), and the Secrets Manager entries, as for ParkMate and MBOS today.
- **No Terraform from us.** No omi repo uses Terraform today, and two tools defining the same resources would conflict. If DevOps uses Terraform and wants a pull request, we write it then.
- **To raise with DevOps:**
  - All our repos are on Serverless Framework v3. Our understanding, from public announcements and not yet checked for SM, is that v3 no longer gets updates and v4 needs a paid license for a company of SM's size.
  - AWS SAM is free and already used in `omi-epos-file-encryptor`.
  - DevOps picks the deploy tool for the new service.
  - How database migrations run on staging and production: is there a runner with access to the database? If not, we add a small function that runs them. The command that creates a business unit prints its API key once, so it must not run anywhere that logs its output.
  - The deployed package contains only the application code, `manage.py` and the production requirements. The demo page and the tests stay out.

**Cost:**
- The main cost drivers are Multi-AZ RDS and RDS Proxy, not Lambda.
- Lambda with provisioned concurrency is expected to cost less than an always-on ECS Fargate service at our traffic.
- Estimate both in the AWS Pricing Calculator before the DevOps request.

## 7. Security

- **Business-unit auth:**
  - One API key per business unit, stored only as a hash and shown once at creation.
  - Rotatable, with two keys active at a time.
- **Callbacks out:**
  - HMAC-SHA256 with a per-business-unit secret and a timestamp.
  - Receivers reject old timestamps.
- **Maya webhooks in:**
  - Check Maya's webhook signature first.
  - Then check the source IP against Maya's published webhook IPs. Take the IP from API Gateway's `requestContext.http.sourceIp`, never from `X-Forwarded-For`: Zappa's handling of that header can be faked behind an HTTP API.
  - Staging includes a test where a forged header must be rejected.
- **Return page:** check-order re-checks the payment itself and doesn't trust the `status` in the URL. Return URLs are allowlisted per business unit.
- **Card data (PCI):**
  - Card numbers and expiry go from the SMOne app straight to Maya's tokenization; only the single-use token reaches omi-backend and the service.
  - A card form in the app puts SM in SAQ A-EP.
  - CVC re-entry on repeat payments would pass the CVC through our servers, so it stays off (Section 11).
- **Saved cards:** charged only for the owning `customer_ref` and the logged-in user (Section 5.4).
- **Isolation:** every query is filtered by the API key's business unit.
- **Logs and stored data:** payment and reference IDs only in logs; no card data, keys or full customer details. Full card numbers and CVC are never stored. Provider payloads are stored with an allowlist of fields (IDs, status, amounts, the card's brand and last 4 digits, times), so buyer contact details aren't kept.

## 8. Failure handling

| What fails | What happens |
|---|---|
| Maya's webhook never arrives | The return page and the requery get the status from Maya. omi-backend's requery calls the status API as the backstop. |
| Maya sends the same webhook twice | The second one changes nothing (Technical Specification, Section 3 transitions). |
| Callback to omi-backend fails | The outbox row stays. The sweeper retries every minute with backoff and alerts after about 10 failures. omi-backend's requery still finds the payment. |
| Two sweeper runs overlap | `SKIP LOCKED` gives each outbox row to one run; `reservedConcurrency: 1` stops overlap in the first place. |
| omi-backend gets "paid" twice | Row lock plus the `order_id` check: one order. It replies 2xx so the outbox stops. |
| Paid abandoned attempt, second payment for a paid order, or payment after Maya expired it | No order; recorded for a Treasury refund (Section 5.2). A late payment also raises an alert. |
| The service crashes after updating a payment | Status and outbox row were saved in one transaction, so the callback still goes out. |
| Saved-card failures (abandoned card save, failed pay and save, repeated `card.saved`, another shopper's card, removal while the service is down) | Handled in the card flows; see Technical Specification, Section 1. |
| EPH is down at checkout | For a card payment the result is unknown, so omi-backend shows the check-order loader and the requery and callback finish it. For a Maya Wallet payment the shopper never reached Maya's page, so omi-backend shows the failed page and the shopper retries as a new attempt. |
| Our call to Maya times out or returns a 5xx (create, saved cards included) | The pending row is already saved. Look the payment up at Maya by `requestReferenceNumber` first (Maya returns a list, since it doesn't enforce unique references); only a result with the same reference, amount and currency counts. Create it again only if the list is empty and the payment opens a Maya page (a new card with 3DS, or a wallet payment). A saved-card payment charges at once, so it is never created again; it stays pending until the requery finds it. If Maya has two payments for one reference, raise an alert; voiding the extra is manual until Maya's void API is available. If Maya refuses that second create because the card token was already used, or because of the key or a rate limit, the payment stays pending with an alert: the refusal says nothing about whether the first create went through. |
| Maya refuses a create because of the key or a rate limit (401, 403, 429) | The payment is failed and an alert is raised, so a wrong key or a rate limit shows in monitoring instead of looking like declined cards. |
| Refund call times out | The refund stays `pending` and is looked up at Maya first (Section 5.3). Treasury sees it as pending, not failed. |
| Database failover (Multi-AZ) | A short burst of errors; callers retry. |

**Alarms:**
- Lambda errors and the API 5xx rate
- outbox rows older than 10 minutes
- webhook signature failures
- `payment.succeeded_late`
- paid-on-inactive-attempt events
- duplicate Maya payments for one reference
- Maya refusing a create because of the key or a rate limit

## 9. Rollout

1. **Local POC:** service, its database, omi-backend changes, local demo.
2. **Staging:** deployed while the build completes, on Maya's public sandbox keys. No webhook is registered on them, because they are shared, so staging relies on the return page and requery. Gate: DevOps' HTTP API, domain and role in place. Run-through and regression matrix on staging, then a tech discussion with the SMOne app team. **The SMOne app team integrates on staging.**
3. **SM's own Maya account, before UAT:** staging switches to SM's own sandbox keys with the staging webhook URL registered, and real webhook delivery, Maya's retries and the IP allowlist are tested. If the account isn't ready, webhook tests move to UAT.
4. **Rollback drill on staging, before UAT:**
   - flip the switch and restart
   - check that a pending Maya payment still completes
   - check that new checkouts go to Xendit
5. **UAT**, then production in two phases:
   - first behind `MAYA_ENABLED_USER_EMAILS` (internal users)
   - then opened per payment method with `MAYA_ENABLED_CHANNELS`
6. **Xendit off** when its contract ends.

**Rollback:**
- Empty the allowlist (or the channel list) and omi-backend routes new payments back to Xendit.
- Both are env vars, so a rollback is a DevOps change plus an omi-backend restart, not instant. Plan for that in the runbook.
- EPH, omi-backend's callback endpoint and its requery stay on, so pending Maya payments and refunds still complete.
- Saved Maya cards are hidden from users moved back to Xendit, since only Maya can charge them, and show again if they return. Their Xendit cards, hidden while they were on Maya, show again (Technical Specification, Section 1).

**Regression matrix** (local and staging, since Xendit stays live):
- Users not on the allowlist: PAYMAYA, ShopeePay and GrabPay on Xendit V2 and V3.
- An allowlisted user with and without a linked PayMaya account.
- Xendit cards, GCash, Treasury refunds and order-cancellation refunds unchanged.
- **Cards:** the saved-card cases are listed in Technical Specification, Section 1.

## 10. POC scope, phases and the framework decision

**In the POC (local):**
- Maya Wallet one-time payment.
- Card payments through Maya Vault, with a demo test page standing in for the app's card form: one-time, pay and save, pay with a saved card, save a card only, remove a card (Section 5.4).
- Return-page confirmation (payments and cards), card requery, status API, callback outbox and sweeper.
- On omi-backend: the checkout branches, callback endpoint and order creation, including abandoned attempts.
- Refunds and voids through the service API, **only if Maya sends its void and refund API docs by the build's halfway checkpoint**. Otherwise they move to the staging phase.

**Tested locally without a public address:**
- Webhook handling, by replaying Maya's sample payloads in automated tests: signature pass and fail, IP reject, duplicates and out-of-order delivery, late success, and the outbox row written in the same transaction.
- The local demo confirms payments and saved cards through the return routes asking Maya, and says so.

**Staging only:**
- Real webhook delivery and Maya's retries.
- The "shopper closed the browser" case.

**On paper only:** QR Ph (Maya's sandbox can't test it), wallet linking, authorize-and-capture beyond sandbox.

The plan assumes **2 developers**; with one, Maya Wallet follows cards and the demo moves out by about two weeks. Saved cards add roughly 4 to 6 days across the service and omi-backend and use most of the build's slack. If they fall behind halfway through the build, save-a-card-only moves to the staging phase first.

| Phase | Step |
|---|---|
| Review | This review |
| Requests | DevOps request before the build starts, covering the staging AWS setup, so staging is ready while the build completes. Confirm the SMOne app team's session date. Follow up Maya on the settlement report questions (Section 11) |
| Demo slice | Service skeleton, its database, business-unit auth, card with 3DS and Maya Wallet end to end: the omi-backend checkout branches, the callback and the order created once, the status API and Swagger. Tests that guard money first. Local leadership demo |
| Complete the build | Pay and save, pay with a saved card, save a card only, list and remove. Maya webhook endpoint, requery, outbox sweeper, the remaining failure and replay tests, refunds if Maya's API arrived. **App integration spec (omi-backend ↔ SMOne app), including saved cards** |
| Staging | Deployed while the build completes, on Maya's public sandbox keys. Run-through, regression matrix and rollback drill on staging |
| App integration | Tech discussion with the SMOne app team on how the app consumes the flows; the spec is sent ahead. Then the app team integrates on staging |
| SM's own Maya account | Staging switches to SM's sandbox keys and registers webhooks; real webhook delivery tested before UAT |

The staging start depends on the ready date DevOps confirms.

### Framework decision

| | Django + Django REST Framework (recommended) | FastAPI |
|---|---|---|
| Team experience | omi-backend (Django 5.2) and MBOS (Django 5.2 on Lambda) are where the team works every day | Two FastAPI repos (ParkMate, `omi-auth-provider`), both quiet in recent months |
| Database and migrations | Django ORM and migrations, admin for support screens | SQLAlchemy and Alembic, no admin |
| API docs | drf-spectacular generates OpenAPI from the serializers; custom actions need `@extend_schema` annotations, checked in code review | Built in |
| Maturity and hiring | The most widely used Django API framework: large community, easy to hire for and hand over | Widely used, but a second stack for the team |
| Lambda | Runs through Mangum (ASGI) like ParkMate. Slower cold start, covered by provisioned concurrency | Runs through Mangum. Faster cold start |
| Fit with omi-backend's modernization | Same Django stack and modular style as the planned omi-backend modular monolith | A second stack to maintain |

Lighter alternative: Django Ninja, which writes endpoints as typed functions and generates OpenAPI from the same types, with less boilerplate but a smaller community. Either way, use Mangum rather than Zappa for this service, because of the IP issue in Section 7.

## 11. Open questions

| Question | Owner | How we know / status |
|---|---|---|
| Maya's void and refund API for Vault and Checkout, and whether QR Ph refunds have any API | Maya | Confirmed gap: only the P3 platform's refund and void are public. Maya's docs list QR Ph refunds as manual |
| Do Maya's create, void and refund calls accept an idempotency key, can we list a payment's refunds, and can we look up a void or refund by our own reference number? | Maya | Maya's docs say `requestReferenceNumber` is not enforced as unique; refund lookup by our reference is assumed in Section 5.3 |
| How long payment, refund and event rows are kept | Finance | Not decided |
| Can SM's merchant account keep 3DS and CVC re-entry **off** on repeat saved-card payments? | Maya | Decided: both off if Maya allows it. Maya's docs: both off by default, and Maya can turn either on per merchant. If Maya requires CVC, it would pass through our servers in a server-side call (`card.cvc`), and saved cards go back to Product |
| Do Maya Wallet payments return `receiptNumber` and `approvalCode` like Vault cards, and accept `_` in the reference? | Us, in sandbox | Maya's schema documents `approvalCode` and `receiptNo` "for card and PayMaya Account payments"; a top-level `receiptNumber` for wallet payments is unconfirmed. Underscores are confirmed for Vault cards (sandbox). Vault sandbox keys return `K007` (key scope) on Pay with Maya; Maya publishes separate public Pay with Maya sandbox keys, so both are checked with those |
| Does Retrieve Card return the card's expiry? | Us, in sandbox | Maya's Create Card response has no expiry; Retrieve Card not checked yet |
| Do the ₱10 card-verification voids appear in the settlement report? | Maya, then Finance | Inferred that a same-day void doesn't reach settlement; asked with the Merchant RRN question |
| Wording for the ₱10 card-verification charge in the app | Product | Confirmed from Maya's docs for the save-a-card-only flow |
| Will Finance reconcile on the report's "Merchant RRN" (our `smop_trans_id`, no change to `gateway_trans_id`) instead of "Transaction Reference Number" (Maya's ID)? | Finance, Maya | Finance's sample report has Merchant RRN, Transaction Reference Number and Acquirer Reference Number columns. Maya confirmed that Merchant RRN is our `requestReferenceNumber`. If Finance keeps Transaction Reference Number, ask Maya whether it is `id` or `receipt.transactionId` (both stored). The sample rows look like in-store terminal sales, so also ask Maya whether online Vault payments land in the same report with our reference as Merchant RRN, and whether voids and refunds appear as their own rows with the refund's reference |
| Our own sandbox keys, UAT test cases, Maya's full mock-card list (decline, expired, failed verification), and separate sandbox accounts for staging and UAT (one account means only one environment gets webhooks) | Product, Maya | Waiting on SM naming the merchant account. Maya's public sandbox page lists 6 cards, none labelled for failures |
| How the app gets Maya's public key: an omi-backend config endpoint or the app's own config | SMOne app team, us | Needed for the app integration spec. PCI: the card form in the app is SAQ A-EP; ask security whether SM has a current SAQ A-EP (today's Xendit card page is served by omi-backend) |
| Can Maya Checkout, or another page Maya hosts, save a card to a Vault customer? | Maya | Not needed for the POC (the app team builds the card form, and the demo uses a test page). Worth knowing later, because Maya's hosted page would be SAQ A |
| Deploy tool for the new service (Section 6); whether CloudFront fronts the custom domain | DevOps | Ask with the DevOps request |
| How database migrations and the business unit setup command run on staging and production (Section 6) | DevOps | Our design names no runner yet. Ask with the DevOps request |
| Who may start the support commands on production, and can that be approved once instead of for every run (Section 6)? | ITSS, DevOps | Production pipelines belong to ITSS. Not asked yet |
| Is Sentry still active, and should the service use it? | DevOps | `SENTRY_DSN` exists in omi-backend settings; whether it is live is unconfirmed |
| SMOne app team's integration date | Product | Not confirmed yet |

## 12. Terms

| Term | Meaning |
|---|---|
| Business unit | An SM business that connects to EPH (SMOP is the first) |
| Merchant account | A business unit's account with a provider, with its own keys and settlement |
| Provider | The company that processes the payment (Maya) |
| Payment | One attempt to collect money from a shopper for one business-unit reference |

**Sources:**
- Maya Integration Developer Reference (Maya's public developer docs and Maya's emails to SM).
- A Maya sandbox card payment with a known reference (Vault, public sandbox keys).
- A sample Maya settlement report from Finance (column headers and reference formats only).
- omi-backend `saleor/payment`, `graphql/payment`, `core/utils/ipay88.py` and `order/actions.py`.
- omi-finance-be refund code, and the omi-finance-storeorder-sync sync code.
- The Lambda repos' deploy configs.
- Three internal reviews: the design, saved cards and the data model.
