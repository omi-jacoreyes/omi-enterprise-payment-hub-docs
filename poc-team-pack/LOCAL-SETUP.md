# Local Setup

EPH and omi-backend both run in Docker on your machine. Values never go in this repo: each dev keeps their own `.env` files, and Claude never reads them.

## 1. What runs where

| What | How | Address |
|---|---|---|
| EPH `db` (Postgres 16) | EPH compose | `127.0.0.1:5433` (separate from the omi-backend / MBOS Postgres) |
| EPH `app` (Django runserver, code mounted, reloads on save) | EPH compose | `http://127.0.0.1:8010` |
| EPH `scheduler` (`eph_run_scheduled --loop 60`: requery and sweeper; `make up` starts it from Task 9 on) | EPH compose | none |
| EPH `demo` (the demo page, never deployed) | EPH compose | `http://127.0.0.1:8090` |
| EPH `test` (pytest and manage commands; profile `tools`, no `.env`) | `make test` / `make manage` | none |
| omi-backend | its own Docker setup, as today | `http://127.0.0.1:8000` |

## 2. Wiring between the containers

- **omi-backend → EPH:** `EPH_BASE_URL=http://host.docker.internal:8010`.
- **EPH → omi-backend:** `http://host.docker.internal:8000`. Inside a container, `127.0.0.1` is the container itself. The `app` and `scheduler` services set `extra_hosts: ["host.docker.internal:host-gateway"]`.
- **omi-backend's `ALLOWED_HOSTS` must include `127.0.0.1` and `host.docker.internal`** (for example `localhost,127.0.0.1,host.docker.internal`). The code default `localhost,127.0.0.1` applies only when the variable is unset, and omi-backend's `env.example` sets it without `127.0.0.1`. Without `host.docker.internal` every EPH callback gets 400; without `127.0.0.1` the shopper's return to check-order gets 400. Local env only; no code change.
- **EPH's `EPH_ALLOWED_HOSTS`** must include `host.docker.internal`, `127.0.0.1` and `localhost`.
- **Browser-facing URLs stay on the host:** `EPH_PUBLIC_BASE_URL=http://127.0.0.1:8010` (Maya sends the shopper back there) and the return URLs on `http://127.0.0.1:8000`.
- **The return URL hosts must match exactly.** The business unit's return URL allowlist and omi-backend's `APP_BASE_URL` (`http://127.0.0.1:8000`, no trailing slash; it has no default) must use the same scheme, host and port. `127.0.0.1` and `localhost` are different hosts, so a mismatch rejects every create with `return_url_not_allowed`.
- The local `db` uses `POSTGRES_HOST_AUTH_METHOD=trust`, bound to `127.0.0.1` only, so there is no database password anywhere.

## 3. Make targets (EPH)

| Target | What | Who |
|---|---|---|
| `make db` | Start only the database | anyone, Claude included |
| `make build` | Rebuilds the `test` image. Run it after pulling a change to `requirements*.txt` | anyone, Claude included |
| `make test ARGS="…"` | `docker compose run --rm test pytest`. No `.env`: the `test` service generates `EPH_SECRET_KEY` at start, and `tests/conftest.py` sets test secrets with `secrets.token_hex` | anyone, Claude included |
| `make manage ARGS="…"` | `python manage.py …` in the `test` service (`makemigrations`, `migrate`, …). No `.env` | anyone, Claude included |
| `make schema` | Re-exports `openapi.yaml` | anyone, Claude included |
| `make lint` | ruff + black --check in the `test` service | anyone, Claude included |
| `make up` | Builds and starts `db`, `app` and `demo`, with `.env` (Task 9 adds `scheduler`) | **human only** |
| `make logs` / `make down` | Follow logs / stop the stack | **human only** |
| `make reset` | `docker compose down -v`: wipes the local EPH database (for a clean demo rehearsal) | **human only** |

`app`, `scheduler` and `demo` are in the compose profile `stack`, so the targets that need no `.env` also work when the file is missing. For a direct `docker compose` command on the stack, add `--profile stack`.

Never run bare `python` or `pytest` on the host for EPH.

## 4. Env var names

**EPH `.env`** (copy `.env.example`; values are yours):
- `EPH_SECRET_KEY`, `EPH_DEBUG`, `DATABASE_URL` (`postgres://postgres@db:5432/eph`), `EPH_ALLOWED_HOSTS`, `EPH_PUBLIC_BASE_URL` (`http://127.0.0.1:8010`)
- `EPH_MAYA_BASE_URL` (`https://pg-sandbox.paymaya.com`), `EPH_MAYA_WEBHOOK_IPS`
- `EPH_MAYA_LOCAL_VAULT_PUBLIC_KEY`, `EPH_MAYA_LOCAL_VAULT_SECRET_KEY`, `EPH_MAYA_LOCAL_PWM_PUBLIC_KEY`, `EPH_MAYA_LOCAL_PWM_SECRET_KEY`, `EPH_MAYA_LOCAL_WEBHOOK_PUBLIC_KEY` (`LOCAL` is the merchant account's secret ref)
- **Where the Maya values come from:** Maya's public sandbox keys are on [Sandbox Credentials and Cards](https://developers.maya.ph/reference/sandbox-credentials-and-cards). The `VAULT` pair comes from one of the Vault merchants listed as "Sandbox Party" (take the public and secret key of the same party). The `PWM` pair comes from the "Sandbox Non-payment" row under "Sandbox Pay with Maya Credentials". Don't use the merchant labelled "PAY WITH MAYA (w/ QRPh)": it is a payment facilitator, and its keys reject a request without `metadata.pf` (`PYBY0001`). Vault keys don't work on Pay with Maya (`K007`). The same page lists the test cards, 3DS passwords and sandbox wallet accounts. These keys are shared by every Maya developer: register no webhooks on them, and start our references with `EPHPOC-`. Other Maya pages per task: `MAYA-REFERENCES.md`.
- `EPH_CALLBACK_SECRET_SMOP` (must equal omi-backend's `EPH_CALLBACK_SECRET`; EPH refuses to sign callbacks while it is empty)

**omi-backend** (its env, as for other settings):
- `EPH_BASE_URL`, `EPH_API_KEY` (printed once by `eph_create_business_unit`), `EPH_CALLBACK_SECRET`
- `MAYA_ENABLED_USER_EMAILS` (your test shopper), `MAYA_ENABLED_CHANNELS` (`CARDS,PAYMAYA`)
- `ALLOWED_HOSTS`: include `127.0.0.1` and `host.docker.internal`
- `CORS_ALLOWED_ORIGINS`: include `http://127.0.0.1:8090`, so the demo page's GraphQL calls aren't blocked by the browser (`DEMO.md`)
- `APP_BASE_URL`: `http://127.0.0.1:8000`, no trailing slash (no default; `return_url_for` and `saveMayaCard` build the return URLs from it)

## 5. First run (human runs)

1. Start omi-backend as usual, with `127.0.0.1` and `host.docker.internal` in `ALLOWED_HOSTS` and `APP_BASE_URL=http://127.0.0.1:8000`.
2. In EPH: `make up`, then `make manage ARGS="migrate"`.
3. Create the SMOP business unit and print its API key once:
   ```bash
   docker compose exec app python manage.py eph_create_business_unit --code SMOP --name "SM Online" --callback-url http://host.docker.internal:8000/api/payments/eph-callback --return-url http://127.0.0.1:8000/api/payments/check-order --return-url http://127.0.0.1:8000/api/payments/eph-card-landing --callback-secret-ref SMOP --merchant-code LOCAL_SANDBOX --merchant-secret-ref LOCAL
   ```
   The callback URL uses `host.docker.internal` because EPH calls it from its container. The return URLs use `127.0.0.1` because the shopper's browser follows them.
4. Put the key in omi-backend's `EPH_API_KEY` and restart omi-backend.
5. Check `http://127.0.0.1:8010/healthz`, `http://127.0.0.1:8010/v1/docs/` and `http://127.0.0.1:8090`, and watch `make logs` for the scheduler's runs.
