---
name: ac-cli
description: >
  AgencyCore platform via `ac` CLI: CRM (companies, contacts, deals, pipelines,
  activities, follow-ups, communications, lists, imports, engagement); sequence
  automation (Sequences app sequences, recipients, outbox drafts, inbox
  replies, signals, battlecards, playbooks, cold emails); workflows (runs,
  schedules, cron, presets, CSV, discovered companies/people); admin (users,
  organizations, queues, failed jobs, customer onboarding, AI/app/platform
  usage, cross-org Sonar (legacy)/Headhunter (legacy) searches, legal docs, subscriptions);
  platform (file/image upload, knowledge base PDF resources, apps,
  agentic saved searches, prospect review, Outreach agent campaigns, web chat conversations, writing styles, Nylas email, profiles,
  environment switching). Use when user mentions "ac"/"AgencyCore", any record
  (deal, contact, sequence, draft, queue), wants to draft a cold email, schedule
  a workflow, upload a PDF to the knowledge base, install an app, switch envs,
  check queue health, onboard a customer, or script AgencyCore with JSON+jq.
when_to_use: >
  Fires on: "ac"/"AgencyCore"; CRM verbs on companies/contacts/deals/activities;
  "draft/approve/reject email", "cold email"; "sequence", "Sequences", "playbook",
  "battlecard", "signal"; "inbox", "needs a reply", "waiting for a reply",
  "reply on LinkedIn", "reply by email", "AI draft a reply", "mark done";
  "Outreach", "Outreach campaign", "Envoy" (the old name of Outreach), "enrollment", "Review queue";
  "schedule workflow", "cron", "preset", "discovered",
  "csv parse"; admin ops on users/orgs/queues/onboarding/usage/searches/legal/
  subscriptions; "saved search", "prospect review", "watch prospect", "dismiss prospect",
  "knowledge base", "upload PDF", "writing style",
  "web chat conversation", "Nylas", "install app", "switch env"; ids like wf-*/seq-*.
  Run install+auth first if not done.
allowed-tools:
  - Bash(ac *)
  - Bash(pip *)
  - Bash(uv *)
  - Bash(pipx *)
  - Bash(jq *)
  - Bash(echo *)
argument-hint: "[command or question about the AgencyCore CLI]"
---

# AgencyCore CLI

The `ac` CLI manages CRM, outreach, workflows, admin, and platform from the terminal. This file is the entrypoint guide. Domain command lists live in `references/<domain>.md`; the full flag reference is `references/commands.md`.

## Operating Rules (MUST follow on every invocation)

1. **Run, do not narrate.** When the user asks for a multi-step recipe, execute every step in **one response** by chaining bash invocations. Do not stop after the first step and ask the user "should I continue?". If a later step depends on output from an earlier one (id substitution), pipe via `--json | jq` or run them in a single `&&`-chained bash call.
2. **Co-required flags must appear together.** Never emit half a command. See [Co-required flags](#co-required-flags) below.
3. **Preview before any irreversible mutation.** Run the preview/list command before `commit` / `add-to-crm` / `launch` / `delete`. See [Dry-Run / Preview Patterns](#dry-run--preview-patterns).
4. **Look up reference files for any non-obvious flag.** Read `references/<domain>.md` instead of guessing — Claude may have stale memory of older flag names.
5. **Legacy chat is gone.** Do not run `ac chat ...` or `ac admin chat-escalations ...`; web chat conversations use `ac agentic conversations ...`. To create, send, then check a reply:
   `CONV_ID=$(ac agentic conversations create --title "Q3 strategy" --json | jq -r '.id') && ac agentic conversations send "$CONV_ID" "What's my top priority?" --json && ac agentic conversations messages "$CONV_ID" --json`

---

## Step 0 -- Ensure CLI Is Installed (always run first)

The package is public on PyPI. **Do NOT ask the user where the source is.**

```bash
pip install --upgrade agencycore-cli
```

If `pip` is unavailable, fall back to `uv pip install --upgrade agencycore-cli` or `pipx upgrade agencycore-cli`. Verify:

```bash
ac --help
```

If the user is inside the `agencycore` monorepo and prefers source, `cd ac-cli && uv sync` then prefix every command with `uv run`. PyPI install is the default.

---

## Step 1 -- Authenticate

```bash
ac whoami
```

- Authenticated → user/org info appears. Proceed.
- Not authenticated → ask the user for their email and password, then run login for them. Do NOT instruct the user to run it themselves.

```bash
ac login --email "user@example.com" --password "their-password"
```

The CLI defaults to **staging**. Server URLs are built in. For local dev only:

```bash
ac login --dev --email "user@example.com" --password "their-password"
```

Verify with `ac whoami`.

### Claude Code on the web (cloud VM)

The CLI is not pre-installed on cloud VMs — install from PyPI as above. If `ac login` fails with a connection error, the VM may need network access. Tell the user to enable **Full network access** in their project settings, or at minimum allowlist:
- `api.agencycore.dev`
- `tjzxfwiqommgrzxaflar.supabase.co`

---

## Output Modes

Every command supports two styles:

- Default — Rich tables/panels for humans
- `--json` — Raw JSON for piping into `jq`

```bash
ac crm companies list             # Pretty table
ac crm companies list --json      # Raw JSON
```

`--json` also makes errors structured: `{"error": true, "status_code": 404, "detail": "..."}`.

---

## Domain Map -- Find the Right Commands

For the command list of a domain, **read the matching reference file** before composing commands.

| Domain | Covers | Reference |
|--------|--------|-----------|
| CRM | companies, people, deals, activities, communications, lists, import, search, dashboards, signals (buying signals) | [`references/crm.md`](references/crm.md) |
| Inbox (`ac inbox`) | one row per person for email and LinkedIn, timeline, done, read state, intent, reply, new message, AI draft, Sent/Drafts/Scheduled, badge counts | [`references/inbox.md`](references/inbox.md) |
| Sequences (`ac sequences`; it is not the Outreach agent app) | sequences, steps, recipients, outbox (drafts), inbox (replies), battlecards, playbooks, recipient sales signals | [`references/sequences.md`](references/sequences.md) |
| Workflows | runs, schedules, presets, CSV, discovered companies/people | [`references/workflows.md`](references/workflows.md) |
| Admin | users, orgs, copilots, queues, onboarding, app/AI/platform usage, cross-org searches, legal docs, subscriptions, plans, entitlement grants, credit prices, intelligence (global intel_companies/intel_people viewer + CRUD), CRM hard-delete, impersonation sessions (requires `superadmin`) | [`references/admin.md`](references/admin.md) |
| Platform | agentic saved searches, prospect review, Outreach agent app strategies, campaigns, enrollments and their research, the organization stop, email drafts and the replies to Outreach messages (`ac agentic outreach strategies|campaigns|enrollments|organization|drafts|replies`), web chat conversations, organization analytics, Launchpad preferences, files/images, apps, writing styles, Nylas email, resources, profiles, notifications | [`references/platform.md`](references/platform.md) |
| Agentic Definitions and Runs | Start a startable definition by key (`ac agentic definitions startable`); start one definition; read Run identity, detail and children on agentic-platform; read one person's cached work history and affiliations (`ac agentic people profile`) | [`references/agentic-runs.md`](references/agentic-runs.md) |
| Auth & Env | login, logout, whoami, health, env list/show/use | [`references/auth-env.md`](references/auth-env.md) |

For definition input and retry rules, read `references/agentic-runs.md`. Use
`ac agentic runs start --key <definition-key> --input '<JSON>' --idempotency-key <delivery-key> --json`.
`--idempotency-key` is optional (the CLI mints one). Preserve the user's delivery key on a retry.
Start a published definition with
`ac agentic runs start --definition <definition-id> --input '<JSON>' --json`.
Only `--definition` is required. The CLI mints the delivery key when
`--idempotency-key` is absent. A draft definition returns 409.
Read a Run with `ac agentic runs get <run-id> --json`. Read its children with
`ac agentic runs list --parent <run-id> --json`.
For search progress across child agents, use
`ac agentic runs progress <root-run-id> --json`.

For exhaustive flag tables see [`references/commands.md`](references/commands.md). For multi-step recipes beyond the 6 in this file, see [`references/workflows-recipes.md`](references/workflows-recipes.md).

---

## Common Pitfalls / Prompt → Command Map

These misroutes happen often. **Read this table FIRST** before composing any `ac` command — it is faster than `--help` exploration. Memorize. Do not search the source. Do not loop single commands when a bulk command exists.

| User says | Correct command | Wrong guesses to avoid |
|-----------|----------------|------------------------|
| "start a run of an agentic definition (agent or workflow definition ID)" | `ac agentic runs start --definition <definition-id>` | `ac workflows runs create <workflow-id>` — a different runtime that takes a workflow ID, not an agentic definition ID |
| "saved search" / "repeat this search" | `ac agentic saved-searches …` (name the product with `--key`) | `ac platform agentic-saved-searches` · workflow schedules (schedule a Signals saved search with `ac agentic saved-searches schedule set`, not a workflow schedule) |
| "my scheduled searches stopped running" / "Signals schedules paused" | `ac agentic saved-searches schedule paused`, then `ac agentic saved-searches schedule resume` (a schedule pauses after a period with no activity in the organization, 30 days by default) | `schedule set` on each search one by one · `ac workflows schedules …` |
| "switch / change active organization to X" | `ac profiles set-organization X` | `ac env use` (envs are local/staging/production) · `ac admin orgs` (manages records) · `ac apps … --org-id` (per-app) |
| "delete the 3 people IDs p-100, p-101, p-102" / any list of 2+ ids | `ac crm people bulk-delete --ids p-100,p-101,p-102` (single call, comma-separated) | NEVER loop `ac crm people delete <id>` per-id — even with `AC_YES=1`, this is wrong because (a) bulk-delete exists, (b) the loop is non-atomic |
| "fetch these people IDs" / read multiple known person IDs | `ac crm people by-ids --ids p-100,p-101,p-102` (add `--include-deleted` when soft-deleted records are requested) | looping `ac crm people get <id>` — the batch read exists and preserves caller order |
| "JSON file of people, bulk upsert / import" | `ac crm people bulk-upsert --file <path>` | `ac crm import preview --file <path>` is for the CSV-style CRM import flow; for a JSON file of people use `bulk-upsert` |
| "subscription plan" / "create a plan" (admin) | `ac admin subscription-plans …` (full word) | `ac admin plans` — does not exist |
| "move existing customers to the new plan price" (admin) | `ac admin subscription-plans reprice-subscriptions <plan-id> --period monthly --from-price-cents <old>` | `subscription-plans update` alone (changes the price for new subscriptions only) · `subscriptions update` per organization |
| "credit price" / "price book" / "change what an action costs" (admin) | `ac admin credit-prices list` · `ac admin credit-prices create` (a change is a new version) · `ac admin credit-prices costs` (what each action cost us in USD) | `ac admin prices` (does not exist) · `credit-prices update` / `delete` (do not exist) · `subscription-plans` (plan prices in cents, not credits) |
| "top up credits" / "add credits" / "buy credits" (admin) | `ac admin billing top-up --org-id <id> --credits <n>` (credits at GBP 0.01, landed when Stripe reports paid) | `ac admin credits add` (does not exist) · `credit-prices create` (changes a price, adds no credits) |
| "who is low on credits" / "credit usage per organization" (admin) | `ac admin billing credit-usage [--attention]` | `ac profiles usage` (your own organization only) |
| "daily email limit" / "send cap" for one organization (admin) | `ac admin limit-overrides set --org-id <id> --value <n>` · `list` · `clear` | `entitlement-grants` (keys, no numbers) · `subscription-plans update` (changes the plan for every organization on it) |
| "how many credits will this search use" / "what will this run cost" | `ac agentic definitions startable-estimate signals.search --units <n>` · `--saved-search-id <id> [--cron …]` (per run, and per 30 days on a schedule) | `ac profiles usage` (the balance, not the price of a run) · `ac admin credit-prices` (the price book) |
| "credit balance" / "credits left" / "how many credits did we spend" | `ac profiles usage` (the Credits line; `--json` gives the `credits` block) | `ac admin ai-usage …` (token cost, not credits) · `ac admin credit-prices` (prices, not the balance) |
| "reply to Ada" / "what needs a reply" / "inbox" (email and LinkedIn) | `ac inbox list --needs-reply` · `ac inbox show <thread-id>` · `ac inbox reply <thread-id> --channel email\|linkedin --body …` | `ac sequences inbox …` (sequence replies only) · `ac crm comms …` (raw email rows) |
| "how many threads in the Sequences inbox" | `ac sequences inbox-count` (threads that need a response) · `ac inbox counts --sequence any` (the unread badge of the Sequences Inbox tab) | `ac inbox counts` with no `--sequence` is the badge of the whole inbox, not the Sequences tab |
| "signals for recipient X" | `ac sequences signals for X` (positional) | `ac sequences signals list --recipient-id` · `ac sequences signals X` — neither exists |
| "list / create / attach buying signals on company X" (CRM-side) | `ac crm signals list --company-id X` · `ac crm signals create --signal-type funding --description "..." --company-id X` | `ac sequences signals` — that path is recipient-scoped sales signals, not CRM signal CRUD |
| "delete 3 companies c1,c2,c3" | `ac crm companies bulk-delete --ids c1,c2,c3` | looping `ac crm companies delete` per-id — non-atomic and slower |
| "remove 5 people from list L" | `ac crm lists bulk-remove-members L --member-type person --ids p1,p2,p3,p4,p5` | looping `ac crm lists remove-member` per-id |
| "move people from list A to list B" | `ac crm lists bulk-move-members A --target-list-id B --member-type person --ids p1,p2` | composing `add-members` + `bulk-remove-members` (the move command is one call and reports duplicates) |
| "pursue these Signals people" / "add Signals results to a sequence or campaign" | Ask which app when the person names none (Sequences or Outreach, as the Pursue button does). Sequences, one call that saves to the CRM: `ac sequences recipients add <sequence-id> --signals-prospect <prospect-id>` (`--signals-person P:PERSON`, `--signals-named P:SIGNAL`). Outreach, one call: `ac agentic outreach campaigns enroll-batch <campaign-id> --person prospect.person:<person-id>` | `--prospect-ids <signals id>` (takes CRM person ids only) · `prospects promote` then `recipients add` (two writes) |
| "sequences containing prospect P" | `ac sequences sequences for-prospect P` | `ac sequences sequences list \| grep` — does not filter by prospect |
| "hard delete / nuke company in DB" (super admin) | `ac admin crm hard-delete-company <id> --yes` | `ac crm companies delete` (soft-delete only, recoverable) |
| "in-app notifications" / "mark all read" / "notification preferences" | `ac notifications …` (list / unread-count / read / read-all / preferences / set-preference / signals-settings / set-signals-settings) | `ac chat …` / Sequences inbox (`ac sequences inbox`): different surfaces |
| "remember that I …" / "add to my memory" / "my standing instructions" | `ac settings memory add --text "…"` (`--applies-to email` for the email writer only); `list` / `edit` / `remove` | `ac settings dossier …` (a read-only summary of what the apps know, not your own memory lines) |
| "what has the app learned from my edits" / "memory suggestions" | `ac settings memory suggestions list`; `accept <id>` (`--text` to change it) / `dismiss <id> --yes`; `refresh` reads the recent edits again | `ac settings memory list` (only the lines you already keep) |
| "board seats" / "advisory roles" / "affiliations" / "work history" of a person | `ac agentic people profile --linkedin-url <url>` (free read); for a fresh deep dive, `ac agentic runs start --key people.enrich` with `"fields":[..., "affiliations"]` and `"preset":"standard"` (see `references/agentic-runs.md`) | `ac crm people get` (CRM record, no affiliations) · `ac admin intelligence …` (super admin only) |
| "web chat conversation" / "AI chat thread" (user-facing) | `ac agentic conversations …` | `ac chat …` was removed; admin chat triage no longer exists |
| "switch environment" (deployment) | `ac env use staging\|production\|local` then `ac login` | not the same as switching active org (above) |
| "platform-activity sort by activity" | `--sort total_events` (exact string) | `--sort event_count` / `--sort events` / `--sort activity` |
| "cache stats" / "cache hit rate" / "cache hit ratio" | `ac admin cache-stats` (top-level admin command) | `ac admin ai-usage summary` (token cache) is not the same — `cache-stats` covers platform cache, ai-usage covers Anthropic prompt cache |
| "approve email draft" (CRM-side) | `ac crm comms approve` for CRM-side awaiting_approval; `ac sequences outbox approve` for sequence drafts; `ac agentic outreach drafts approve` for Outreach campaign drafts | three surfaces — match the user's context; `ac agentic approvals` refuses an Outreach draft (exit 5) |

## Co-required flags

Some commands are validated server-side and reject the request if a paired flag is missing. **Always emit these flags together**:

| Command | Required-together flags |
|---------|-------------------------|
| `ac workflows schedules create` | `--cron` AND `--timezone` (omitting timezone makes the schedule fire in server-default tz, which is rarely what the user wants) |
| `ac workflows schedules preview` | `--cron` AND `--timezone` AND `--count` (count drives example output; the API returns at most 5 times) |
| `ac admin subscriptions create` | `--org-id` AND `--plan-id` AND `--billing-period` AND `--started-at` |
| `ac admin subscription-plans create` | `--slug` AND `--name` AND `--monthly-price-cents` AND `--annual-price-cents` (dollars × 100; "$9/mo" → 900) |
| `ac admin billing top-up` | `--org-id` AND `--credits` (100 to 1,000,000) |
| `ac admin limit-overrides set` | `--org-id` AND `--value` |
| `ac admin credit-prices create` | `--action-key` AND `--unit` AND `--credits` (`--effective-from` at least 60 seconds from now when given) |
| `ac admin onboarding create` | `--email` AND `--first-name` AND `--last-name` AND `--org-name` |
| `ac sequences steps create` (type=delay) | `--type delay` AND `--delay-value` AND `--delay-unit` |
| `ac sequences steps create` (template email) | `--type message` AND `--message-mode template` AND `--message-template` |
| `ac sequences outbox reject` | `--action` (`regenerate`, `remove_recipient`, `skip_send`, or `manual_edit`) |
| `ac files images upload` | path AND `--category` |
| `ac resources upload` | path AND `--name` |
| `ac admin legal-docs create` | `--document-type` AND `--version` AND `--title` |

If the user asks for a "weekday" / "Eastern" / "ET" cron, translate to `--cron "0 9 * * 1-5" --timezone America/New_York` (or the right tz). Do not omit `--timezone` even when the user phrases it as a weekday.

## Important Patterns

### Tags
Comma-separated string; the CLI splits automatically:
```bash
--tags "enterprise,hot-lead,q2"
```

### Dates
ISO format always:
```bash
--due-date 2026-03-20
--expected-close-date 2026-04-15
```

### Pagination
List commands accept `--limit` and `--offset`:
```bash
ac crm people list --limit 50 --offset 100
```

### Period flag (dashboards / usage / engagement)
Dashboards default to a 30-day window. **Always pass `--period N`** when the user names a different timeframe ("last 60 days", "this quarter", "the past two weeks"). Translate weeks/quarters to days (60, 90, 180):

```bash
ac crm engagement-dashboard --period 60
ac crm dashboard --period 14
```

### Cron expressions
Standard 5-field (`minute hour dom month dow`):
- `0 9 * * 1` — every Monday 9 AM
- `0 9 * * 1-5` — every weekday 9 AM
- `0 */6 * * *` — every 6 hours
- `30 8 1 * *` — 1st of each month 8:30 AM

**Always pass `--timezone`** (e.g. `America/New_York`, `Europe/London`, `UTC`) when creating or previewing schedules — without it the server defaults may surprise you. Mention timezone explicitly even when the user says "ET" / "Eastern" / "PT".

```bash
ac workflows schedules create wf-77 --cron "0 9 * * 1-5" --timezone America/New_York
```

### JSON input for workflows
```bash
--input '{"company_id": "abc123", "mode": "incremental"}'
--config '{"batch_size": 50}'
```

### Workflow ID is positional
All `ac workflows ...` subcommands take `<workflow-id>` as their first positional arg.

### Org auto-resolution
`ac apps ...` resolves `--org-id` from your session. Only pass `--org-id` to operate on a different org.

### Upload constraints
- Images (`ac files images upload`): max 1 MB; .jpg/.jpeg/.png/.gif/.webp/.svg/.avif
- Resources (`ac resources upload`): max 10 MB; .pdf/.txt/.md/.docx; `--name` required

---

## Dry-Run / Preview Patterns

Before any irreversible mutation, prefer the preview/list command first.

| Mutation | Preview first |
|----------|---------------|
| `ac crm import commit --preview-file <preview.json>` | `ac crm import preview --file <path> --json > preview.json` |
| `ac workflows schedules create ... --cron "..."` | `ac workflows schedules preview ... --cron "..." --count 5` |
| `ac sequences sequences launch <id>` | `ac sequences sequences impact-preview <id> --step-id <id>` |
| `ac workflows run-people add-to-crm` | `ac workflows run-people company-match-preview` |
| Any `delete` | `get` / `list` to confirm target id |

### Skipping confirmations (scripts/agents)

`delete` commands ask for confirmation. Either:
- Pass `--yes` per-command, or
- Set `AC_YES=1` once for the session/script:

```bash
AC_YES=1 ac crm companies delete abc123
AC_YES=1 ac admin users delete user-123
```

---

## Exit Codes

The CLI uses semantic exit codes so agents can branch on failure type:

| Code | Meaning | HTTP |
|------|---------|------|
| 0 | Success | 2xx |
| 1 | General/unknown error | 500, connection errors |
| 2 | Validation error | 422, or a flag refused before the request — see the flag's own row |
| 3 | Not found | 404 |
| 4 | Auth / permission denied | 401, 403 |
| 5 | Conflict | 409 |
| 6 | Plan refusal: a module the plan does not hold, a lapsed subscription, a full seat count, or used-up credits (`credits_exhausted`). The error prints the message and the remedy | 402 |

```bash
ac crm companies get bad-id
echo $?    # 3
```

Pair `--json` (structured error body) with `$?` (typed code) for robust scripting.

---

## JSON-First Scripting

Canonical pattern for agents:

```bash
# IDs only
ac crm deals list --stage qualified --json | jq -r '.[].id'

# Counts
ac crm people list --company-id abc123 --json | jq length

# Aggregations
ac admin searches runs --status failed --all \
  | jq 'group_by(.organization_id) | map({org: .[0].organization_id, count: length})'

# Subset of fields
ac crm engagement-dashboard --json | jq '{open_rate, click_rate, reply_rate}'
```

`--all` walks every page (page-size 100) and emits a single JSON array; capped at 50,000 items — narrow filters if you hit the cap.

---

## Common Workflows (Core 6)

The other 9 multi-step recipes live in [`references/workflows-recipes.md`](references/workflows-recipes.md).

> **Multi-step execution rule**: when a user request maps to a recipe with N steps, run **all N steps in one response** (chain them in a single bash invocation with `&&` if outputs feed forward, or run sequentially). Do not stop after the first step and ask the user "ready for the next step?" — chain the whole flow, then summarize results.

### CRM: Company + contact + deal in one go

```bash
ac crm companies create --name "Acme Corp" --website https://acme.com \
  --industry Technology --lifecycle-stage lead

# Note the company id from output, then:
ac crm people create --email jane@acme.com --full-name "Jane Smith" \
  --current-title "VP Sales" --company-id <company-id>

ac crm deals create --name "Acme Enterprise" --stage discovery \
  --amount 50000 --company-id <company-id> --contact-id <person-id>
```

### CRM: Bulk import (preview → commit)

```bash
ac crm import preview --file contacts.json --json > preview.json
# If preview looks right:
ac crm import commit --preview-file preview.json
```

### Sequences: Launch a sequence

```bash
# 1. Create
ac sequences sequences create --name "Q2 Enterprise" \
  --writing-style-id <style-id> --playbook-id <playbook-id> --json

# 2. Steps
ac sequences steps create <sequence-id> --type message \
  --prompt "Write a cold intro email" --step-order 1
ac sequences steps create <sequence-id> --type delay \
  --delay-value 3 --delay-unit days --step-order 2
ac sequences steps create <sequence-id> --type message \
  --prompt "Write a follow-up" --step-order 3

# 3. Recipients (re-adding someone previously removed needs --reenroll; see references/sequences.md)
ac sequences recipients add <sequence-id> --prospect-ids id1,id2,id3

# 4. Launch
ac sequences sequences launch <sequence-id> --workflow-id <workflow-id>
```

### Sequences: Review and approve drafts

```bash
ac sequences outbox pending --json
ac sequences outbox approve <draft-id>
# OR
ac sequences outbox reject <draft-id> --action regenerate --reason "Too formal"
ac sequences outbox sent --json
```

### Workflows: Schedule a recurring run

```bash
# Always preview the cron interpretation first
ac workflows schedules preview <workflow-id> \
  --cron "0 9 * * 1" --timezone "America/New_York" --count 5

ac workflows schedules create <workflow-id> \
  --cron "0 9 * * 1" --timezone "America/New_York" --json

ac workflows schedules list <workflow-id> --json
```

### Platform: Switch environments

```bash
ac env list                           # See available envs + login status
ac env use staging                    # Switch
ac env show                           # Confirm
ac login --email "..." --password "..."   # Re-auth on the new env
```

---

## Agent-Friendly Features

- **Structured JSON errors** — `--json` returns `{"error": true, "status_code": ..., "detail": "..."}` instead of pretty text
- **Non-interactive mode** — `AC_YES=1` skips every confirmation prompt
- **Semantic exit codes** — see Exit Codes table above
- **Pagination + `--all`** — page through then aggregate; respects the 50k cap

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `Command not found: ac` | `pip install --upgrade agencycore-cli` (PyPI is public — never ask the user for source) |
| `Not authenticated` | `ac login --email ... --password ...` |
| 401 after long idle | Token refresh failed — re-run `ac login` |
| 403 / Forbidden | Account lacks role; admin commands need `superadmin` (verify via `ac whoami`) |
| 402 `credits_exhausted` (exit 6) | The organisation used all of its credits for the period. `ac profiles usage` shows the balance; an owner or admin adds credits |
| `ac env use <x>` "no effect" | Expected — env switched but you must `ac login` again on the new env |
| Connection refused | `ac health check`; if cloud VM, enable **Full network access** in project settings |
| Cloud VM blocks API | Allowlist `api.agencycore.dev` and `tjzxfwiqommgrzxaflar.supabase.co` |
| `ac --json` parse error in jq | Confirm exit code; on non-zero the body is `{"error": true, ...}` not your expected shape |
| Image upload fails | File >1 MB or unsupported format (.jpg/.jpeg/.png/.gif/.webp/.svg/.avif) |
| Resource upload fails | File >10 MB or unsupported format (.pdf/.txt/.md/.docx); `--name` is required |
| App install returns 409 | Already installed for this org |
| Nylas OAuth fails | Browser must reach the redirect; ensure network allows OAuth flows |
| No drafts in outbox | Sequence must be launched and steps must have generated drafts |
| Reject fails | `--action` must be `regenerate`, `remove_recipient`, `skip_send`, or `manual_edit` |
| Queue commands return empty | Queues may not be running — start with `ac admin queues health` |
| AI usage shows no data | Date range covers no AI activity — widen `--start-date` |
| Run stuck in pending | Check workflow service health and queue status |
| Schedule not triggering | Verify timezone + cron with `ac workflows schedules preview` |
| Invalid cron expression | Use 5-field format (`minute hour dom month dow`) |
| Wrong env results | `ac env show` to confirm; `ac env use <env>` then re-login |
