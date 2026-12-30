# Demo runbook

How to run the POC demo locally (and later on staging) with the demo page in the EPH repo's `demo/` (Task 20). The leadership demo shows items 1, 2 and 7 of README Section 2; the staging run-through shows all of them. Every step here is **human runs**: it needs your own `.env` files, keys and test accounts.

Values never go in this file. Keys, test cards, 3DS passwords and the sandbox wallet accounts are on Maya's Sandbox Credentials page (`MAYA-REFERENCES.md`); type them into the page's password fields or Postman's current values at demo time.

## 1. Before the demo

**omi-backend env** (names only; `LOCAL-SETUP.md` Section 4 has the rest):
- `EPH_BASE_URL`, `EPH_API_KEY`, `EPH_CALLBACK_SECRET`
- `MAYA_ENABLED_USER_EMAILS` holds the demo shopper; `MAYA_ENABLED_CHANNELS` is `CARDS,PAYMAYA`
- `ALLOWED_HOSTS` includes `127.0.0.1` and `host.docker.internal`
- `APP_BASE_URL` is `http://127.0.0.1:8000`, the same host as the business unit's return URLs
- `CORS_ALLOWED_ORIGINS` includes `http://127.0.0.1:8090`, or the browser blocks the page's GraphQL calls

**EPH env:** `LOCAL-SETUP.md` Section 4. `EPH_CALLBACK_SECRET_SMOP` equals omi-backend's `EPH_CALLBACK_SECRET`.

**Shopper and checkouts:**
- The demo shopper is on `MAYA_ENABLED_USER_EMAILS` and has **no linked PayMaya account** (a linked one keeps Maya Wallet on Xendit).
- Prepare one checkout per payment you plan to show (items, address and shipping set), the way you prepare one for Xendit testing, and note each checkout ID. A checkout that already has a payment or an order can't be used again.

**Postman:** import `postman/EPH.postman_collection.json` and `postman/EPH-local.postman_environment.json`, and fill the secret variables' current values only.

## 2. Start

1. Start omi-backend as usual on `http://127.0.0.1:8000`.
2. In the EPH repo: `make up`, then `make manage ARGS="migrate"`.
   - If port `5433` is taken on your machine (another Postgres), start the stack with a local compose override that clears the `db` ports (`services: db: ports: !reset []`, kept outside the repo): `docker compose -f docker-compose.yml -f <override> up -d --build db app demo`.
3. First run or after a reset: create the SMOP business unit and put its key in omi-backend (`LOCAL-SETUP.md` Section 5, steps 3 and 4).
4. Check `http://127.0.0.1:8010/healthz`, `http://127.0.0.1:8010/v1/docs/` and the demo page on `http://127.0.0.1:8090`.

## 3. Demo script

### Card with 3DS (item 2)

1. On the demo page, **log in** as the demo shopper.
2. **Create the payment** with the **Card** button selected and a prepared checkout ID. The page must say "routed to Maya, CARDS"; if not, check the allowlist and channels, then use a new checkout.
3. **Tokenize** with the Vault public key and a 3DS test card. If the browser blocks the call, make the token with curl (`demo/README.md`) and paste it.
4. **Pay.** Maya's 3DS page opens. Enter the right 3DS password: omi-backend's check-order page shows completed, with one order.
5. Repeat with a new checkout and a **wrong** 3DS password: the failed page, and no order.

### Maya Wallet (item 1)

1. **Create the payment** with the **Maya Wallet** button and a new checkout. The page must say "routed to Maya, PAYMAYA".
2. **Get the signature.** omi-backend's CORS settings don't allow the `SMOP-Publishable-Key` header, so the browser blocks the button: run the curl command the page shows in your own terminal, with the key exported as `SMOP_PUBLISHABLE_KEY`, and paste the signature it prints.
3. **Open Maya Wallet.** Log in with Maya's **success** wallet account and pay: check-order shows completed, with one order.
4. Repeat with a new checkout and the **insufficient-balance** account: the failed page, and no order.

### EPH API (item 7)

1. In Postman, **Get payment by reference** with the payment's reference (shown on the demo page) as `payment_reference`.
2. Open the Swagger page on `http://127.0.0.1:8010/v1/docs/`.

### Safety nets (item 8, staging run-through; needs Tasks 5b, 8 and 9)

- **Outbox:** start a card payment and stop omi-backend while the 3DS page is open. Finish 3DS, keep omi-backend down for more than 5 minutes, then start it. Confirm one order, and the outbox row `sent`:
  ```bash
  docker compose exec db psql -U postgres -d eph -c "select event_id, type, status, attempts from callback_outbox order by created_at desc limit 5"
  ```
- **Replayed callback:** copy that row's payload into Postman's `callback_body` and send **Replay EPH callback**:
  ```bash
  docker compose exec db psql -U postgres -d eph -At -c "select payload from callback_outbox order by created_at desc limit 1"
  ```
  omi-backend answers `2xx` and there is still one order.
- **Replayed webhooks:** run the Task 8 tests on screen with `make test ARGS="<Task 8 test files>"`. Only Maya holds the webhook signing key, so nothing is posted to the running EPH.

### Saved cards (items 3 to 6, staging run-through; needs EPH Tasks 10 and 11)

omi-backend's side (Task 17: `saveMayaCard`, Maya cards in `me { creditCards }`, `deleteCreditCard`) is built; the demo page gets the pay-and-save, saved-card, save-only and remove steps once EPH's card endpoints are merged. Until then use Postman's omi-backend folder. For **removed token (item 6)**: after `deleteCreditCard`, look the card up at Maya in your own terminal and record Maya's error in the ticket.

### Rollback (item 9, staging run-through)

Start a Maya payment, empty `MAYA_ENABLED_USER_EMAILS` and restart omi-backend. The payment in flight still creates its order; new checkouts go to Xendit, and Maya cards are hidden.

## 4. After the demo

- Record what you saw in `POC-RESULTS.md`: the Demo scenarios table and the AC rows (README Section 7).
- Human-run checks for AC4 and AC5: `TESTING.md` Section 4.

## 5. Reset

- `make reset` wipes the local EPH database. Then `make up`, `make manage ARGS="migrate"`, and create the business unit again: its API key is new, so update omi-backend's `EPH_API_KEY` and restart omi-backend.
- Prepare new checkouts: used ones can't be paid again.
