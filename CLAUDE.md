# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A small long-running Node/TS service that categorises new ZenMoney
transactions: payee habit, else TypeSafe Jev (with merchant receipts from
Gmail for look-alike charges — Glovo, Amazon), marks them viewed, and asks
in Telegram (inline buttons) only when unsure. Personal use; see README.md
for the behaviour.

CI publishes `ghcr.io/maxmaxme/zen-autotag:latest` (+ `:sha-<short>`,
arm64) on every push to `main`. Deployment is someone else's job.

## Commands

```bash
npm install                       # also installs git hooks (lefthook)
npm run check                     # format:check + lint + knip + typecheck + test — what CI runs
npm run knip                      # unused files, exports, dependencies
npm run format                    # oxfmt
npm run lint                      # oxlint (incl. Sonar cognitive complexity)
npm test                          # vitest run
DRY_RUN=1 node src/main.ts        # reads .env next to package.json
```

Hooks: pre-commit formats and lints the staged files, pre-push runs the
full check. The complexity rule is loaded on its own from
`tools/oxlint-complexity.mjs` — the whole eslint-plugin-sonarjs needs the
TypeScript JS API, which TypeScript 7 doesn't have.

Dependencies: Renovate (`renovate.json`) opens update PRs; dev-only
patch/minor ones automerge once CI passes. Node and `@types/node` stay on
24.x (the runtime). CI runs tests with coverage and fails below the floor in
`vitest.config.ts` — raise it when tests grow, never lower it to pass.
TypeScript runs with `noUncheckedIndexedAccess`.

The image runs as `node` (uid 1000) so bind-mounted data stays owned by the
host user, and has a Docker `HEALTHCHECK` — the main loop touches `HEARTBEAT_FILE` every turn;
the check fails if it is older than 10 minutes.

## Critical conventions

**Keep it small and sequential.** One loop in `main.ts`: scan every
SCAN_MINUTES, Telegram long polling in between. No timers, no HTTP server,
no queue. A tap and a scan never run at the same time. Resist adding state:
ZenMoney's `viewed` flag is the "done" marker, Telegram messages carry their
own state (UUIDs packed as 22-char base64url in `callback_data`, ≤64 bytes;
the "Other" list keeps the original buttons above « Back). The service's own
data — start date and category hints, nothing about transactions — is a
small SQLite (`src/store.ts`, `node:sqlite`, append-only migrations in
PRAGMA user_version); hints are re-read every scan.

**Functions stay under Sonar's cognitive complexity of 15** (`npm run lint`
enforces it) — split into
named steps (see `scan.ts`: newTransactions → loadContext → gather → choose
→ decide → notice) rather than growing one function.

**This repo is public and must not reveal what its user spends on.** No
categories, hints, shops or real receipts in code, docs, tests or commit
messages. Tests use neutral made-up data; `tests/fixtures.ts` reproduces
the receipt templates' structure with fake content. Real data only under
`data/` and `.env` (gitignored).

**Writing to ZenMoney replaces the whole object** — always start from the
transaction just fetched, change only `tag`, `viewed`, `comment` (only
when empty or the bank's copy of the payee — a prefix of `originalPayee`; a
matched receipt's items go there) and `changed`. Never touch: transfers
(incomeAccount ≠ outcomeAccount), viewed transactions, anything before
`startDate`, a comment you wrote.

**Everything from outside is parsed with a valibot schema**, never cast
with `as` — API responses, database rows, env choices. ZenMoney
transactions use `v.looseObject` so unknown fields survive the write-back;
a Telegram update that doesn't parse is skipped (offset still advances).

**Never guess on failure.** A Jev 5xx skips that transaction (retried next
pass, nothing marked); 401/403 fails the pass (Telegram alert). An email
that doesn't parse is logged and skipped. A look-alike merchant's charge
with no receipt waits RECEIPT_WAIT_HOURS, then is asked about with the payee
history as buttons — never sent to Jev (it would guess from the name alone).
A receipt below its charge (`matchReceipts`) is used only if it's the single
unclaimed one ≥60% of the charge; Jev gets `receipt_note` saying so.

**Tests check behaviour that can go wrong** (wrong total picked from a
receipt, a field lost on write, a tie matched at random, a tap from another
chat) — not formatting trivia.

**APIs:** ZenMoney `POST /v8/diff/` (any past `serverTimestamp` works as a
sliding window) — <https://github.com/zenmoney/ZenPlugins/wiki/ZenMoney-API>.
TypeSafe Choice question — <https://docs.typesafe.ai/api>. Gmail over IMAP
with an app password, "All Mail" found by the `\All` flag (name is
localised), Gmail search syntax via `X-GM-RAW` (matches whole words).

## Adding a merchant

Append to `MERCHANTS` in `src/receipts.ts`: payee regex, context for Jev,
Gmail queries, `maxDaysApart` (charge vs email day), and parsers returning
`{ store, items, totalCents, day }`. Parse the HTML with `node-html-parser`
(selectors, `cellAfter(root, 'Total')`), not regexes over markup — anyone can
email a look-alike receipt, and the parser stays linear on any input; keep
regexes for short plain strings like amounts. Add a fixture that mirrors the
real template's structure and a test for the total, the items and a near-miss.
