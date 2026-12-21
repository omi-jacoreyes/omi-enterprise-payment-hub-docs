# Enterprise Payment Hub (EPH)

EPH is the payment app SM business units call to take payments (Maya first). Django 5.2 + DRF + drf-spectacular, Python 3.12, its own Postgres, Mangum as the later AWS entry point. SMOP (`omi-backend`) is the first business unit: it calls EPH's REST API with a business-unit API key, and EPH tells it "paid" through an HMAC-signed callback.

Docs live in the sibling repo `../omi-enterprise-payment-hub-docs` (start sessions with `claude --add-dir ../omi-enterprise-payment-hub-docs`). For a POC task, read the team pack first: `poc-team-pack/README.md`, `CONTRACTS.md`, `TESTING.md`, `LOCAL-SETUP.md` and the task's section in `KICKOFFS.md`, plus the task's Maya pages in `MAYA-REFERENCES.md`. Then plan the task before writing code.

## Hard rules (paste into every subagent prompt)

1. Tests: never `TransactionTestCase` or `django_db(transaction=True)`. Use `django_capture_on_commit_callbacks(execute=True)` for on-commit code and the `connection.atomic_blocks` baseline for "committed before the call" (`TESTING.md` Section 1).
2. No hardcoded secrets anywhere, tests included. Generate keys and secrets at runtime (`secrets.token_hex`, `cryptography`); Django test users use `password=make_password(None)`.
3. No code comments, no explanatory docstrings, no section headers.
4. **Maya keys are never read, printed, logged or stored by Claude or a subagent.** Never open `.env`. Steps that need live keys are **(human runs)**.
5. Never commit `docs/superpowers/` or `docs/postman/`. Add files by name; never `git add -A` / `git add .`.
6. Never push, merge to shared branches, open PRs or touch staging/UAT/prod without the lead's go-ahead. Claude never pushes; each dev pushes their own branches.
7. Modules: only code inside a module writes its tables; other modules call its `services.py`. Reading through a foreign key is fine. Only `eph/providers/maya/` knows about Maya, except `get_provider`, which picks the provider. The layout is in `README.md`; update it when you add a folder.
8. Money: a Maya timeout, connection error or 5xx means "maybe charged": look it up by reference first, and never send a saved-card charge twice. A Maya record whose amount or currency differs from ours is never applied.

## Commands (Docker; never bare `python` / `pytest` on the host)

- Anyone, Claude included (no `.env`): `make db`, `make build` (after a requirements change), `make test ARGS="…"`, `make manage ARGS="…"`, `make schema` (after any endpoint change; commit `openapi.yaml`), `make lint`.
- Human only (loads `.env`): `make up`, `make logs`, `make down`, `make reset`.

## Commits: atomic, so the PR reads like a story

We start from scratch, so every change should be reviewable on its own.

1. One commit = one complete change that works on its own, with its tests. `make test` passes at every commit.
2. Keep refactors and file moves separate from behavior changes.
3. Order commits so each builds on the last: model/migration → logic → API → UI.
4. Message is one line: `PRDV-XXXXX - Title Case Present-Tense Description`. No trailers, no AI mention, no "Task N" or plan references. Check with `git log -1 --format=%B`.
5. Before the first push, fold typo and bug fixes into the commit they belong to.
6. Once a branch is pushed, add new commits. Don't rewrite history.
7. Don't squash-merge.

**Commit list first.** Before writing any code, show the dev the ordered list of planned commits: the exact one-line message, what each contains and its tests. Wait for their OK. If the list changes while building, proceed, and say what changed when the build is done.

The commit message in each KICKOFFS task is the task's main commit. Split a task into more commits when it holds separable changes, for example a pinning test on unchanged code first, or a model and migration before the logic that uses it.

Example:
```
PRDV-24238 - Add Payment And Refund Models With Constraints
PRDV-24238 - Add Maya Vault Client
PRDV-24238 - Create Card Payments Through Maya
PRDV-24238 - Apply Maya Status On Shopper Return
```

## Keep the docs current

Docs are part of "done". Before calling a task done, update the docs it affects in `../omi-enterprise-payment-hub-docs`, commit them there on a `docs/PRDV-XXXXX-<topic>` branch (pull `main` first; for example `docs/PRDV-24238-task-13-results`) with `PRDV-XXXXX - Update <Doc> For <What>`, and link the docs PR in the code PR description. Never commit to the docs repo's `main`. The dev pushes the branch and opens the docs PR with the other dev as reviewer; Claude never pushes or opens PRs.

**After committing, Claude ends with the hand-back:** the ready-to-run push command and the PR link, filled in for this branch, so the dev only runs one command and clicks once:

```bash
git -C ../omi-enterprise-payment-hub-docs push -u origin docs/PRDV-XXXXX-<topic>
```

PR link: `https://github.com/omi-jacoreyes/omi-enterprise-payment-hub-docs/compare/main...docs/PRDV-XXXXX-<topic>?expand=1`, with the PR title (same as the commit) and the reviewer (the other dev). If the dev has `gh` installed and logged in, give `gh pr create --repo omi-jacoreyes/omi-enterprise-payment-hub-docs --base main --head docs/PRDV-XXXXX-<topic> --title "<commit message>" --reviewer <other dev's GitHub username>` instead of the link. Claude never runs these itself.

| When this happens | Update (in the docs repo unless noted) |
|---|---|
| A decision changes scope, approach, a contract or a rule | `poc-team-pack/DECISIONS.md` (date, decision, why, what it changes). If it would be costly to reverse, also an ADR in this repo's `docs/adr/`. Then every file it changes below |
| An interface, endpoint, callback, status rule or error code changes | `poc-team-pack/CONTRACTS.md`. For endpoints also `openapi.yaml` here (`make schema`) and `postman/` |
| The design changes (flow, data model, API shape, security, AWS) | `design/solution-design.md` / `design/technical-specification.md` |
| A task is committed, or a write-up or human-run check is done | `poc-team-pack/POC-RESULTS.md` (team pack README Section 7) |
| Maya behaves differently from its docs, or the sandbox can't test something | The AC's Findings in `POC-RESULTS.md`; `poc-team-pack/TESTING.md` if it changes how we test |
| Ports, env var names, make targets or start order change | `poc-team-pack/LOCAL-SETUP.md` (names only) and this repo's `.env.example` |
| A task's owner, dates, files or tests change | `poc-team-pack/KICKOFFS.md` |
| A new domain term | `GLOSSARY.md` in this repo |

`design/` and `POC-RESULTS.md` go to Confluence: no dates, no people's names or roles, "Section 5.4" not "§5.4", no secrets or commercial figures.
