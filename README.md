# Enterprise Payment Hub (EPH): Docs

Design documents and team packs for the **Enterprise Payment Hub (EPH)**. EPH is the app SM business units call to take payments (Maya first). Its code lives in `omi-enterprise-payment-hub`; this repo holds everything the developers read.

## What lives where

| Path | What | Who changes it |
|---|---|---|
| `design/solution-design.md` | Solution Design: why EPH exists, architecture, payment flows, AWS, security, failure handling, rollout, open questions | Source of the Confluence page "Enterprise Payment Hub (EPH): Solution Design (Maya first)" |
| `design/technical-specification.md` | Technical Specification: saved cards, API contract, data model, omi-backend changes | Source of the Confluence child page |
| `design/diagrams/` | Architecture, "paid" sequence, refund/void sequence, data model (SVG source + PNG for Confluence) | Re-render the PNG whenever its SVG changes |
| `poc-team-pack/` | The PRDV-24238 Maya POC team pack: how we build the local POC, task by task | Archived after the POC demo |
| `CLAUDE.md` | Rules for Claude sessions in this repo, and the docs-update workflow every code change follows | Change the two templates in `poc-team-pack/claude/` with it |
| `postman/` (started in Task 6, completed in Task 20) | `EPH.postman_collection.json` (EPH API, a signed-callback request, omi-backend GraphQL calls for the Maya flows) and `EPH-local.postman_environment.json` (variable names; secret values empty) | Update it in the same PR as any endpoint change, like `openapi.yaml` |

The glossary (`GLOSSARY.md`) and architecture decision records (`docs/adr/`) live in the **app repo**, `omi-enterprise-payment-hub`, next to the code they name.

## How changes are made

- **This repo is the source of truth.** Earlier copies outside it (local files, Confluence drafts, files sent in chat) are out of date as soon as this repo changes.
- **Docs reach `main` only through a PR from a `docs/PRDV-XXXXX-<topic>` branch** (for example `docs/PRDV-24238-task-13-results`; the topic keeps two devs' open docs PRs apart). Pull `main` first, branch, and commit (`PRDV-XXXXX - Update <Doc> For <What>`). The dev pushes the branch and opens the PR, titled like the commit, with the other dev as reviewer, so both devs see every new decision, contract change and result. Claude creates the branch and commits but never pushes or opens the PR. One topic per PR, merged without squashing; a change to `CONTRACTS.md` Sections 2, 3 or 6 waits for the other dev's approval. Never commit to `main` directly.
- Commit messages are one line: `PRDV-XXXXX - Title Case Present-Tense Description`. No trailers and no AI mention.
- The `design/` pages are pasted into Confluence. Before you paste: no dates, no "the PO/SA decided" (state decisions impersonally), and "Section 5.4", never "§5.4". Dates and owners belong in the team pack and the Jira ticket.
- **Never put secrets here:** no Maya keys, `.env` values, API keys, callback secrets or passwords, not even sandbox ones. Name env vars; never give their values.
- Commercial figures (vendor costs, savings) stay out of this repo.
- **Postman:** keys, tokens and secrets are variables (`{{eph_api_key}}`, `{{eph_callback_secret}}`, `{{maya_vault_public_key}}`, `{{smop_token}}`). Put your values in Postman's *current value* only, and keep the committed environment's secret variables empty. Before committing, open the exported JSON and check that every secret variable's `value` is `""`. Maya's test card numbers and 3DS passwords stay on Maya's Sandbox Credentials page: use `{{test_card_number}}`, never the number.

## Starting a Claude session for a POC task

> Read `poc-team-pack/README.md`, `poc-team-pack/CONTRACTS.md`, `poc-team-pack/TESTING.md`, `poc-team-pack/LOCAL-SETUP.md` and Task N's section in `poc-team-pack/KICKOFFS.md` in `omi-enterprise-payment-hub-docs`, plus Task N's Maya pages in `poc-team-pack/MAYA-REFERENCES.md`. Follow the hard rules in the team pack README. Then plan Task N before writing code. When Task N is committed, update the docs it affects (table in this repo's `CLAUDE.md`), including `poc-team-pack/POC-RESULTS.md` for the ACs it proves (team pack README Section 7).

Open the session in the code repo with this repo added: `claude --add-dir ../omi-enterprise-payment-hub-docs`.

Use `design/technical-specification.md` when the task needs the exact API shape, table columns or omi-backend change list. Where it differs from the team pack, the pack wins (list in `poc-team-pack/README.md`).
