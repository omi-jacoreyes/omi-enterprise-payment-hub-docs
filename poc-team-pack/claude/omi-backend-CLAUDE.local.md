# omi-backend: Maya POC work (PRDV-24238), personal instructions

Personal file: copy it to the root of your omi-backend checkout as `CLAUDE.local.md` and add it to `.git/info/exclude`. **Never commit it**: omi-backend is shared, and anything on a feature branch reaches `main` with the release.

This ticket adds Maya payments to omi-backend through the Enterprise Payment Hub (EPH). Docs live in `../omi-enterprise-payment-hub-docs` (start sessions with `claude --add-dir ../omi-enterprise-payment-hub-docs`). For a POC task, read the team pack first: `poc-team-pack/README.md`, `CONTRACTS.md`, `TESTING.md`, `LOCAL-SETUP.md` and the task's section in `KICKOFFS.md`, plus the task's Maya pages in `MAYA-REFERENCES.md`. Then plan the task before writing code.

## Hard rules (paste into every subagent prompt)

1. Never `TransactionTestCase` or `django_db(transaction=True)`. Tests run against the real local dev DB, so a flush wipes it. Use `TestCase` / `django_db()`, and `self.captureOnCommitCallbacks(execute=True)` for on-commit code.
2. No hardcoded secrets anywhere, tests included. Use env vars or runtime values (`override_settings`, `secrets.token_hex`); Django test users use `password=make_password(None)`.
3. No new code comments. Keep the comments that already exist.
4. Don't remove existing logs or prints, even noisy ones.
5. Never commit `docs/superpowers/` or `docs/postman/`. Add files by name; never `git add -A` / `git add .`.
6. Never push, merge, open PRs, cherry-pick onto env branches, or touch staging/UAT/prod without the lead's go-ahead. Claude never pushes; each dev pushes their own branches.
7. Maya keys and the EPH API key are never read, printed, logged or stored by Claude or a subagent. Never open `.env`.
8. Existing files someone else wrote: keep the diff minimal and list restructuring as a follow-up.

## Commands and gotchas

- Docker only: `make pytest ARGS="path/to/test.py"`, `make makemigrations ARGS="…"`, `make migrate ARGS="…"`; never bare `python` / `pytest`.
- Dependency pins: edit `requirements.txt` and `pyproject.toml` by hand; no `pdm lock` / `pdm install`.
- URL patterns are unanchored regexes: new route names must not contain `checkout`, `completed` or `xendit`.
- Branches (Kazuya owns both): `feature/PRDV-24238` (Tasks 13 to 16), `feature/PRDV-24238-maya-wallet` (Tasks 18 and 17). Push only on the lead's go-ahead; omi-backend is the shared production repo. The POC adds no model changes; if one ever appears, it goes on `migration/PRDV-24238` from `migrations` first.

## Commits: atomic, so the PR reads like a story

1. One commit = one complete change that works on its own, with its tests.
2. Keep refactors and file moves separate from behavior changes (the shared "create order once" move is its own commit, with no behavior change).
3. Order commits so each builds on the last: model/migration → logic → API → UI.
4. Message is one line: `PRDV-XXXXX - Title Case Present-Tense Description`. No trailers, no AI mention, no "Task N" or plan references. Check with `git log -1 --format=%B`.
5. Before the first push, fold typo and bug fixes into the commit they belong to.
6. Once a branch is pushed, add new commits. Don't rewrite history.
7. Don't squash-merge.

**Commit list first.** Before writing any code, show the dev the ordered list of planned commits: the exact one-line message, what each contains and its tests. Wait for their OK. If the list changes while building, proceed, and say what changed when the build is done.

The commit message in each KICKOFFS task is the task's main commit. Split it when it holds separable changes; a pinning test on unchanged code goes in its own commit first.

## Keep the docs current

Docs are part of "done". Before calling a task done, update the docs it affects in `../omi-enterprise-payment-hub-docs`, commit them there on a `docs/PRDV-XXXXX-<topic>` branch (pull `main` first; for example `docs/PRDV-24238-task-13-results`) with `PRDV-XXXXX - Update <Doc> For <What>`, and link the docs PR in the code PR description. Never commit to the docs repo's `main`. The dev pushes the branch and opens the docs PR with the other dev as reviewer; Claude never pushes or opens PRs.

**After committing, Claude ends with the hand-back:** the ready-to-run push command and the PR link, filled in for this branch, so the dev only runs one command and clicks once:

```bash
git -C ../omi-enterprise-payment-hub-docs push -u origin docs/PRDV-XXXXX-<topic>
```

PR link: `https://github.com/omi-jacoreyes/omi-enterprise-payment-hub-docs/compare/main...docs/PRDV-XXXXX-<topic>?expand=1`, with the PR title (same as the commit) and the reviewer (the other dev). If the dev has `gh` installed and logged in, give `gh pr create --repo omi-jacoreyes/omi-enterprise-payment-hub-docs --base main --head docs/PRDV-XXXXX-<topic> --title "<commit message>" --reviewer <other dev's GitHub username>` instead of the link. Claude never runs these itself.

| When this happens | Update (in the docs repo) |
|---|---|
| A decision changes scope, approach, a contract or a rule | `poc-team-pack/DECISIONS.md` (date, decision, why, what it changes), then every file it changes below |
| A callback, EPH call, redirect rule or setting changes | `poc-team-pack/CONTRACTS.md` |
| The design changes (flow, omi-backend change list, security) | `design/solution-design.md` / `design/technical-specification.md` |
| A task is committed, or a write-up or human-run check is done | `poc-team-pack/POC-RESULTS.md` (team pack README Section 7) |
| Maya behaves differently from its docs, or the sandbox can't test something | The AC's Findings in `POC-RESULTS.md`; `poc-team-pack/TESTING.md` if it changes how we test |
| Env var names or local wiring change | `poc-team-pack/LOCAL-SETUP.md` (names only) |
| A task's owner, dates, files or tests change | `poc-team-pack/KICKOFFS.md` |

`design/` and `POC-RESULTS.md` go to Confluence: no dates, no people's names or roles, "Section 5.4" not "§5.4", no secrets or commercial figures.
