# Local Setup

EPH and omi-backend run side by side on your machine. Values never go in this repo: each dev keeps their own `.env` files, and Claude never reads them.

## 1. Ports and wiring

| What | Where | Port |
|---|---|---|
| EPH (Django, on the host) | `~/SCMC/omi-enterprise-payment-hub`, `make run` | `http://127.0.0.1:8010` |
| EPH Postgres (Docker) | `make up` | `5433` (separate from the omi-backend / MBOS Postgres) |
| omi-backend (Docker) | as today | `http://127.0.0.1:8000` |
| Demo page | `python3 -m http.server 8090 --directory demo` | `http://127.0.0.1:8090` |

- omi-backend runs in Docker, so it reaches EPH at `EPH_BASE_URL=http://host.docker.internal:8010`.
- EPH reaches omi-backend at `http://127.0.0.1:8000` (the callback URL).
- **The return URL hosts must match exactly.** The business unit's return URL allowlist (set by `eph_create_business_unit`) and omi-backend's `APP_BASE_URL` must use the same scheme, host and port. `127.0.0.1` and `localhost` are different hosts, so a mismatch rejects every create with `return_url_not_allowed`.

## 2. Make targets (EPH)

| Target | What | Who |
|---|---|---|
| `make up` | Start EPH Postgres | anyone |
| `make test ARGS="…"` | `DATABASE_URL="$EPH_TEST_DATABASE_URL" venv/bin/pytest`. Never loads `.env`; `tests/conftest.py` sets test secrets with `secrets.token_hex` | anyone, Claude included |
| `make run` | Loads `.env`, then runs the server on `127.0.0.1:8010` | **human only** |
| `make schema` | Re-exports `openapi.yaml` | anyone |
| `make lint` | ruff + black --check | anyone |

`EPH_TEST_DATABASE_URL` is set in your shell and points at a local test-only database role with no real password.

## 3. Env var names

**EPH `.env`** (copy `.env.example`; values are yours):
- `EPH_SECRET_KEY`, `EPH_DEBUG`, `DATABASE_URL`, `EPH_DB_PASSWORD`, `EPH_ALLOWED_HOSTS`, `EPH_PUBLIC_BASE_URL` (`http://127.0.0.1:8010`)
- `EPH_MAYA_BASE_URL` (`https://pg-sandbox.paymaya.com`), `EPH_MAYA_WEBHOOK_IPS`
- `EPH_MAYA_LOCAL_VAULT_PUBLIC_KEY`, `EPH_MAYA_LOCAL_VAULT_SECRET_KEY`, `EPH_MAYA_LOCAL_PWM_PUBLIC_KEY`, `EPH_MAYA_LOCAL_PWM_SECRET_KEY`, `EPH_MAYA_LOCAL_WEBHOOK_PUBLIC_KEY` (`LOCAL` is the merchant account's secret ref)
- `EPH_CALLBACK_SECRET_SMOP` (must equal omi-backend's `EPH_CALLBACK_SECRET`)

**omi-backend** (its env, as for other settings):
- `EPH_BASE_URL`, `EPH_API_KEY` (printed once by `eph_create_business_unit`), `EPH_CALLBACK_SECRET`
- `MAYA_ENABLED_USER_EMAILS` (your test shopper), `MAYA_ENABLED_CHANNELS` (`CARDS,PAYMAYA`)

## 4. First run (human runs)

1. `make up`, then `venv/bin/python manage.py migrate` in EPH.
2. Create the SMOP business unit and print its API key once:
   ```bash
   venv/bin/python manage.py eph_create_business_unit --code SMOP --name "SM Online" --callback-url http://127.0.0.1:8000/api/payments/eph-callback --return-url http://127.0.0.1:8000/api/payments/check-order --return-url http://127.0.0.1:8000/api/payments/eph-card-landing --callback-secret-ref SMOP --merchant-code LOCAL_SANDBOX --merchant-secret-ref LOCAL
   ```
3. Put the key in omi-backend's `EPH_API_KEY` and restart omi-backend.
4. `make run` in EPH, and in another terminal `venv/bin/python manage.py eph_run_scheduled --loop 60` (requery and sweeper).
5. Check `http://127.0.0.1:8010/healthz` and `http://127.0.0.1:8010/v1/docs/`.
