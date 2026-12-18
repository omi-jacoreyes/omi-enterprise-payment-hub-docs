# EPH docs repo

Design docs, team packs and the Postman collection for the Enterprise Payment Hub (EPH). Code lives in `omi-enterprise-payment-hub` (EPH) and `omi-backend`. Read `README.md` for what lives where.

## Rules for every change here

- **This repo is the source of truth.** Edit it, never a local copy or a Confluence draft.
- `design/` and `poc-team-pack/POC-RESULTS.md` are pasted into Confluence: no dates, no people's names or roles ("the PO decided"; state decisions impersonally), and "Section 5.4", never "§5.4". Dates and owners belong in the team pack and Jira.
- Never write secrets: no Maya keys, `.env` values, API keys, callback secrets, passwords or test card numbers. Name env vars; never give their values. No commercial figures (vendor costs, savings).
- `postman/` is committed on purpose: secret variables stay `""`, test card numbers stay variables.
- Commits: one line, `PRDV-XXXXX - Title Case Present-Tense Description`, no trailers, no AI mention; check with `git log -1 --format=%B`. Add files by name; never `git add -A` / `git add .`. One topic per commit.
- Never push. Changes reach `main` by pull request, and the lead pushes.

## Keep the docs current (the workflow for every code change)

Docs are part of "done". The session that makes a code change updates the docs it affects **before the task is called done**, in this repo, with its own commit (`PRDV-XXXXX - Update <Doc> For <What>`). The code PR description lists those docs commits.

| When this happens | Update |
|---|---|
| A decision changes scope, approach, a contract or a rule | `poc-team-pack/DECISIONS.md` (date, decision, why, what it changes). If it would be costly to reverse, also an ADR in the EPH repo's `docs/adr/`. Then every file it changes below |
| An interface, endpoint, callback, status rule or error code changes | `poc-team-pack/CONTRACTS.md`. For endpoints also `openapi.yaml` in EPH (`make schema`) and `postman/` |
| The design changes (flow, data model, API shape, security, AWS) | `design/solution-design.md` / `design/technical-specification.md` |
| A task is committed, or a write-up or human-run check is done | `poc-team-pack/POC-RESULTS.md` (team pack README Section 7) |
| Maya behaves differently from its docs, or the sandbox can't test something | The AC's Findings in `POC-RESULTS.md`; `poc-team-pack/TESTING.md` if it changes how we test |
| Ports, env var names, make targets or start order change | `poc-team-pack/LOCAL-SETUP.md` (names only) and EPH's `.env.example` |
| A task's owner, dates, files or tests change | `poc-team-pack/KICKOFFS.md` (and team pack README Section 6 for dates) |
| A new domain term | `GLOSSARY.md` in the EPH repo |

When you change this table or the commit rules, update the two templates in `poc-team-pack/claude/` and the EPH repo's `CLAUDE.md` in the same pass.
