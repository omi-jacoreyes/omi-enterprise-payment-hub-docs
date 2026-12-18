# EPH docs repo

Design docs, team packs and the Postman collection for the Enterprise Payment Hub (EPH). Code lives in `omi-enterprise-payment-hub` (EPH) and `omi-backend`. Read `README.md` for what lives where.

## Rules for every change here

- **This repo is the source of truth.** Edit it, never a local copy or a Confluence draft.
- `design/` and `poc-team-pack/POC-RESULTS.md` are pasted into Confluence: no dates, no people's names or roles ("the PO decided"; state decisions impersonally), and "Section 5.4", never "§5.4". Dates and owners belong in the team pack and Jira.
- Never write secrets: no Maya keys, `.env` values, API keys, callback secrets, passwords or test card numbers. Name env vars; never give their values. No commercial figures (vendor costs, savings).
- `postman/` is committed on purpose: secret variables stay `""`, test card numbers stay variables.
- Commits: one line, `PRDV-XXXXX - Title Case Present-Tense Description`, no trailers, no AI mention; check with `git log -1 --format=%B`. Add files by name; never `git add -A` / `git add .`. One topic per commit.
- **Docs reach `main` only through a PR from a `docs/PRDV-XXXXX-<topic>` branch** (for example `docs/PRDV-24238-task-13-results`; the topic keeps two devs' open docs PRs apart). Pull `main` first, branch, and commit (`PRDV-XXXXX - Update <Doc> For <What>`). The dev pushes the branch and opens the PR, titled like the commit, with the other dev as reviewer, so both devs see every new decision, contract change and result. Claude creates the branch and commits but never pushes or opens the PR. One topic per PR, merged without squashing; a change to `CONTRACTS.md` Sections 2, 3 or 6 waits for the other dev's approval. Never commit to `main` directly.

**After committing, Claude ends with the hand-back:** the ready-to-run push command and the PR link, filled in for this branch, so the dev only runs one command and clicks once:

```bash
git push -u origin docs/PRDV-XXXXX-<topic>
```

PR link: `https://github.com/omi-jacoreyes/omi-enterprise-payment-hub-docs/compare/main...docs/PRDV-XXXXX-<topic>?expand=1`, with the PR title (same as the commit) and the reviewer (the other dev). If the dev has `gh` installed and logged in, give `gh pr create --repo omi-jacoreyes/omi-enterprise-payment-hub-docs --base main --head docs/PRDV-XXXXX-<topic> --title "<commit message>" --reviewer <other dev's GitHub username>` instead of the link. Claude never runs these itself.

## Keep the docs current (the workflow for every code change)

Docs are part of "done". The session that makes a code change updates the docs it affects **before the task is called done**, in this repo, on a `docs/PRDV-XXXXX-<topic>` branch with its own commit (`PRDV-XXXXX - Update <Doc> For <What>`), sent as a PR (rule above). The code PR description links the docs PR.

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
