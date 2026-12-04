# Admin Quick Reference

Admin commands require super admin privileges. Verify with `ac whoami` (look for `superadmin` role). For full flag tables see `commands.md` (Admin section).

## Users

```bash
ac admin users list [--query "jane"] [--sort created_at] [--order desc] [--page 1] [--page-size 50] [--copilots]
ac admin users get <user-id>
ac admin users organizations <user-id> [--json]           # every organisation the user belongs to, current first
ac admin users create --email jane@example.com --password "secret123" [--full-name "Jane Smith"]
ac admin users update <user-id> [--full-name "Jane Doe"] [--is-superadmin] [--copilot/--no-copilot]
ac admin users delete <user-id> [--yes]
ac admin users auth-search --email jane@example.com
ac admin users search --email jane@example.com
ac admin users reset-password <user-id> [--yes]
ac admin users require-tos-resign <user-id> [--yes] [--json]
ac admin users impersonate <user-id>
ac admin users exit-impersonation
ac admin users impersonation-status --session-id <session-id>     # Check active session
ac admin users impersonation-end    --session-id <session-id>     # End session by ID
ac admin users generate-link <user-id>
```

## CRM Hard-Delete (super admin, destructive)

Bypasses soft-delete. Unrecoverable. Pair with `--yes` to skip the confirm; refuse without explicit instruction.

```bash
ac admin crm hard-delete-company <company-id> [--yes]
ac admin crm hard-delete-person  <person-id>  [--yes]
```

## Organizations

```bash
ac admin orgs list [--query "acme"] [--sort created_at] [--order desc] [--limit 50] [--offset 0]
ac admin orgs get <org-id>                                                                  # "Searches paused since" when scheduled searches paused for inactivity
ac admin orgs create --name "Acme Corp" [--icps-file icps.json]
ac admin orgs update <org-id> [--name "New Name"] [--logo-url "https://..."] [--target-locations GB,IE] [--icps-file icps.json] [--comped/--no-comped] [--prospect-emails-per-day N | --clear-prospect-emails-per-day]
ac admin orgs delete <org-id> [--yes]
ac admin orgs members <org-id> [--page 1] [--page-size 50]
ac admin orgs add-member <org-id> --user-id <user-id> [--role member]
ac admin orgs create-user <org-id> --email jane@example.com --first-name Jane --last-name Smith \
  [--role member] [--job-title "Head of BD"] [--send-email/--no-send-email | --return-link]   # new user, added to an active org
ac admin orgs update-member <org-id> <user-id> --role admin
ac admin orgs remove-member <org-id> <user-id> [--yes]
ac admin orgs transfer-ownership <org-id> --new-owner-id <user-id> [--yes]
ac admin orgs suspend    <org-id> --reason <trial_expired|non_payment|misconduct> [--yes]   # blocks all members except billing
ac admin orgs unsuspend  <org-id>                                                          # restores member access
```

`--icps-file` reads an array of ideal customer profiles. Each profile has a required
`name`, optional `description`, and `country_codes` (two-letter uppercase country codes).
An optional UUID `id` keeps a profile's identity on updates. On `orgs update`, pass `[]` to clear all ICPs.

```json
[{"name":"UK software companies","description":"Software teams in the UK","country_codes":["GB"]}]
```

## Copilots

A copilot is a user with the copilot flag, set with `ac admin users update <user-id> --copilot`.
A copilot seat is a membership whose role is `copilot`. A superadmin gives an AgencyCore
copilot user a seat in each customer organization the copilot works in. The customer sees the
label set with `--copilot-display-label` (default `Copilot`) in their team list.

```bash
ac admin copilots list                                  # every flagged copilot, seated or not, with the organizations they hold
ac admin copilots assign <user-id> <org-id> [--json]    # refused with 400 when the user is not flagged or already holds a membership there
ac admin copilots unassign <user-id> <org-id> [--yes] [--json]   # removes a copilot seat only; any other role answers 400
```

## Queues

```bash
ac admin queues health
ac admin queues stats
ac admin queues queue-stats <queue-name>
ac admin queues metrics
ac admin queues send-to-sentry
ac admin queues job-performance <job-id>
```

**Standard "queue health" recipe** — when the user reports unhealthy queues, chain the diagnostic steps in one call:

```bash
ac admin queues health --json && \
ac admin queues stats --json && \
ac admin queues metrics --json
```

## Onboarding

```bash
ac admin onboarding create --email user@example.com --first-name "Jane" \
  --last-name "Smith" --org-name "Acme Corp" [--website-url "https://acme.com"] \
  [--country US] [--timezone "America/New_York"] [--locale en] [--currency USD] \
  [--job-title "CEO"] [--bio "..."] [--linkedin "https://..."] \
  [--contact-email "alt@example.com"] [--calendly-url "https://..."] [--comped]
ac admin onboarding list [--status pending] [--query "acme"] [--page 1] [--page-size 25]
ac admin onboarding get <org-id>
ac admin onboarding delete <org-id>
ac admin onboarding send-link <org-id> [--send-email]
ac admin onboarding impersonate <org-id>
ac admin onboarding end-impersonation <org-id>
ac admin onboarding activate <org-id> [--send-password-reset] (default: sends reset email)
ac admin onboarding deactivate <org-id>
ac admin onboarding update-config <org-id> [--show-calendly] [--calendly-url "https://..."]
ac admin onboarding get-settings
ac admin onboarding update-settings [--terms-html "<p>...</p>"] \
  [--calendly-url "https://..."] [--calendly-enabled/--no-calendly-enabled] \
  [--copilot-display-label "Copilot"] [--copilot-account-limit 10] \
  [--framework-template-file ./template.md]
```

## App Usage

```bash
ac admin app-usage summary [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
ac admin app-usage users [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>] \
  [--sort total_events] [--order desc] [--limit 50] [--offset 0] [--search "jane"]
ac admin app-usage user <user-id> [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
```

## AI Usage

```bash
ac admin ai-usage summary [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
ac admin ai-usage users [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>] \
  [--sort total_tokens] [--order desc] [--page 1] [--page-size 50] [--search "jane"]
ac admin ai-usage user <user-id> [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
ac admin ai-usage by-model [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
ac admin ai-usage by-workflow [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
ac admin ai-usage by-app [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
ac admin ai-usage details [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>] \
  [--limit 50] [--offset 0] [--model-id <id>] [--user-id <id>] [--workflow-run-id <id>]
```

## Platform Activity

> Sort key for `users` is **`total_events`** (NOT `event_count` / `events` / `activity`). Use the exact string `total_events`.

```bash
ac admin platform-activity summary [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
ac admin platform-activity users [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>] \
  [--sort total_events] [--order desc] [--limit 50] [--offset 0] [--query "jane"]
ac admin platform-activity user <user-id> [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
```

## Searches: Sonar (legacy) and Headhunter (legacy)

Cross-org analytics. Responses are PII-scrubbed: people rows omit names, emails, LinkedIn URLs, avatars, free-text summaries; only role, country, quality scores remain. `trigger_data` on runs is sanitized the same way.

```bash
ac admin searches summary [--source sonar|headhunter|both] \
  [--start-date 2026-04-01] [--end-date 2026-04-27] \
  [--org-id <id>...] [--user-id <id>...]

ac admin searches runs [--source sonar|headhunter|both] \
  [--org-id <id>...] [--user-id <id>...] [--status completed|failed|running|pending] \
  [-q "VPs of Eng"] [--limit 25] [--offset 0] [--all]

ac admin searches run <run-id>

ac admin searches companies [--source sonar|headhunter|both] \
  [--org-id <id>...] [--user-id <id>...] [-q "acme"] \
  [--limit 25] [--offset 0] [--all]

ac admin searches people [--source headhunter] \
  [--org-id <id>...] [--user-id <id>...] [--limit 25] [--offset 0] [--all]
```

Notes:
- `--org-id` and `--user-id` are repeatable for multi-value filters.
- `--all` walks every page (page-size 100) and emits a single JSON array. Capped at 50,000 items — narrow filters if you hit the cap.
- Pipe with `--json | jq` for ad-hoc analysis. Examples:
  - `ac admin searches summary --source headhunter --json | jq '.success_rate'`
  - `ac admin searches runs --status failed --all | jq 'group_by(.organization_id) | map({org: .[0].organization_id, count: length})'`

## Legal Documents

```bash
ac admin legal-docs list [--document-type terms_of_service]
ac admin legal-docs get <document-id>
ac admin legal-docs create --document-type terms_of_service --version "1.0" --title "Terms of Service" \
  [--content-html "<p>...</p>"]
ac admin legal-docs update <document-id> [--title "Updated Title"] [--content-html "<p>...</p>"]
ac admin legal-docs delete <document-id> [--yes]
ac admin legal-docs set-current <document-id>
```

## Analytics Overview (unified summary)

```bash
ac admin analytics-overview [--start-date 2026-01-01] [--end-date 2026-03-23] [--org-id <id>]
```

## Cache Stats

```bash
ac admin cache-stats
```

## Subscriptions

```bash
ac admin subscriptions list [--org-id <id>] [--status active] [--limit 50] [--offset 0]
ac admin subscriptions get <subscription-id>   # includes dunning detail: decline/advice codes, attempt count, next retry, live Stripe amount

# `create` requires ALL FOUR: --org-id, --plan-id, --billing-period, --started-at.
# --billing-mode is stripe (default) or manual. A manual subscription is comped/
# offline/legacy: admin-set status, no Stripe object, no Activate, never reconciled.
# Per-org custom pricing (kept off the shared catalogue): --custom-price-cents is
# the NET price in cents; Stripe adds VAT on top at invoice time.
ac admin subscriptions create --org-id <id> --plan-id <id> --billing-period monthly \
  --started-at 2026-04-01 [--billing-mode manual] [--status active] [--ended-at 2026-12-31] [--trial-ends-at 2026-04-15] \
  [--custom-price-cents 25000] [--currency gbp] [--coupon FOUNDER50]

# `status` is webhook-authoritative and the stripe ids are system-managed, so
# neither is settable on update (and the stripe ids are not settable on create).
ac admin subscriptions update <subscription-id> [--plan-id <id>] [--billing-period annual] \
  [--billing-mode manual] [--started-at 2026-04-01] [--ended-at 2026-12-31] [--trial-ends-at 2026-04-15] \
  [--custom-price-cents 25000 | --clear-custom-price] [--currency gbp] [--coupon FOUNDER50]
# --clear-custom-price removes the custom price, so the plan price applies again.
# A zero custom price on a Stripe plan is not a comp; use switch-comped for that.
ac admin subscriptions delete <subscription-id> [--yes]

# Activate: ONE action grants the org account access AND starts billing
# off-session (charges the first period now). If the charge needs authentication
# it stays incomplete and the customer is emailed the hosted payment link; the
# org then appears under `worklists` stuck.
ac admin subscriptions activate-billing <subscription-id> [--yes]

# Card setup link: Activate charges a saved card, and it now refuses to grant
# access when the org has none. For an org awaiting activation with no card,
# create a link to a Stripe-hosted page where the customer saves a card. The
# customer does not sign in. The link is valid for 24 hours, and each call
# creates a new one. Without --email it prints the link to copy. With --email
# it emails the account owner and prints the link only if the email failed.
# `subscriptions get` shows Card On File and Card Last 4 once it is saved
# (`list --json` carries has_card too); then run activate-billing. Refuses
# manual subscriptions and comped orgs.
ac admin subscriptions send-card-link <subscription-id> [--email] [--yes]

# Link an EXISTING Stripe subscription to this local row. Distinct from
# activate-billing: linking never creates a Stripe object and never charges. It
# adopts the live Stripe status and stamps our ids into the Stripe metadata.
# Safeguards: refuses a manual subscription, blocks a Stripe sub already linked
# elsewhere or one owned by a different customer, and is idempotent (re-linking
# the same pair is a no-op). Use `ac admin billing stripe-subscriptions` to find
# orphaned Stripe subscription ids.
ac admin subscriptions link <subscription-id> --stripe-subscription-id <sub_id> [--yes]

# Clear the Stripe link (leaves the Stripe subscription itself running).
ac admin subscriptions unlink <subscription-id> [--yes]

# Pause / resume billing. Pause stops Stripe collection (held invoices are
# voided, the customer is not billed) and the status reads paused; resume
# returns to the normal cycle. Only active subs pause; only paused subs resume.
ac admin subscriptions pause <subscription-id> [--yes]
ac admin subscriptions resume <subscription-id> [--yes]

# Downgrade to free/comped: cancels the Stripe subscription immediately, flags
# the org comped (kept out of billing worklists and auto-suspend), and converts
# the local row to a manual active subscription.
ac admin subscriptions switch-comped <subscription-id> [--yes]

# Email the account owner the hosted invoice link for an overdue payment and
# record the send (visible as Manual Reminders / Last Reminder on `get`).
# Requires status past_due/unpaid/incomplete and a hosted invoice link.
ac admin subscriptions send-reminder <subscription-id> [--yes]

# Revenue-leakage guard: the awaiting-activation queue + the stuck / needs-
# attention bucket (activation_stuck, no_plan_assigned, unbilled_access).
ac admin subscriptions worklists [--json]  # buckets: payment overdue, awaiting activation, stuck
```

## Billing

```bash
# List live Stripe subscriptions cross-referenced with local rows. Each Stripe
# sub shows its plan name (from the catalogue), billing interval, next bill date
# (current period end), lifetime total paid, its linked local subscription id (or
# that it is an orphan); `broken_links` flags local rows whose Stripe subscription
# no longer exists. Use this to find the Stripe subscription id to pass to
# `subscriptions link`. The Stripe list is paginated; broken-links is complete.
ac admin billing stripe-subscriptions [--limit 50] [--offset 0] [--json]

# Refund a Stripe charge, fully or partially. Admin-audited.
ac admin billing refund <charge-id> [--amount-cents N] [--reason duplicate|fraudulent|requested_by_customer] [--yes]

# Import active Stripe products + recurring prices into the plan catalogue.
# Idempotent: each active product with a recurring price is matched to a plan by
# stripe_product_id (prices / name updated) or created as a new plan; products
# with no recurring price are skipped. Reports imported / updated / skipped counts
# plus notes (e.g. a product missing a monthly or annual price). Requires --yes to
# skip the confirmation prompt. Use when plans were set up in the Stripe dashboard
# rather than via `subscription-plans create`.
ac admin billing import-stripe-products [--yes] [--json]

# Credit top-up: charge credits to the organization's saved payment method.
# The invoice is the credits at GBP 0.01 each, with any VAT on top, and the
# organization needs a card on file. --credits is 100 to 1,000,000. The credits
# land when Stripe reports the invoice paid, not when the command returns, and
# they count in the current credit period only. The command makes a new
# --request-id per run and prints it before the charge; after a lost answer,
# pass the same one again to retry without a second charge. A declined card
# exits 6 (code top_up_payment_failed) and voids the invoice. No card on file,
# or an organization whose subscription is not in GBP, exits 5.
ac admin billing top-up --org-id <org-id> --credits 2500 [--request-id <uuid>] [--yes] [--json]

# The credit balance of every organization in its current period, most used
# first. --attention keeps only those at 80 percent of their credits or more
# (state warning or exhausted). The card column shows whether a top-up can run.
# It ends with a note when some balances did not load (`unread_count`).
ac admin billing credit-usage [--attention] [--json]
```

## Subscription Plans

> Subcommand is **`subscription-plans`** (full word), NOT `plans`. `ac admin plans` does not exist.

> **Pricing in cents.** When user says "$9/mo" → `--monthly-price-cents 900`. "$99/yr" → `--annual-price-cents 9900`. "$49.99/mo" → `--monthly-price-cents 4999`. Always multiply dollars × 100. The `--slug` is lowercase kebab of the user's plan name (e.g. "Starter" → `--slug starter`).

```bash
ac admin subscription-plans list
ac admin subscription-plans get <plan-id>

# Required flags: --slug, --name, --monthly-price-cents, --annual-price-cents
ac admin subscription-plans create --slug pro --name "Pro" \
  --monthly-price-cents 4900 --annual-price-cents 49000 \
  [--description "..."] [--features '{"keys":["crm","chat"],"credits_monthly":10000,"limits":{"seats":3,"email_sends_per_day":200}}'] [--active/--inactive]

# Example: "Starter $9/mo $99/yr"
ac admin subscription-plans create --slug starter --name "Starter" \
  --monthly-price-cents 900 --annual-price-cents 9900

ac admin subscription-plans update <plan-id> [--name "Pro Plus"] [--features '{"keys":["crm"],"credits_monthly":500,"limits":{"seats":25}}']
ac admin subscription-plans delete <plan-id> [--yes]

# Move the subscriptions that still pay an old price to the current plan price.
# Run it after `update` changes a price. Only live Stripe subscriptions on that
# billing period, at exactly --from-price-cents, with no custom price and not
# cancelling, move. Each pays the new price from its next renewal, with no
# proration. Reports moved and failed counts. A second run moves nothing.
ac admin subscription-plans reprice-subscriptions <plan-id> --period monthly|annual \
  --from-price-cents 25000 [--yes] [--json]
```

> **A price change does not move existing customers.** `subscription-plans update --monthly-price-cents …` changes the price for new subscriptions only. Each live subscription keeps its price until `reprice-subscriptions` moves it.

> **`--features` is a typed template.** The top-level fields are `keys`, `credits_monthly` and `limits`. `limits` holds `seats` and `email_sends_per_day`. `keys` holds commercial keys: `crm`, `companies`, `people`, `signals`, `sequences`, `outreach`, `chat`, `mcp`, `inbox`, `agent_builder`, `network`, `analytics`. The API refuses any other field or key. A given template replaces the stored one whole.

## Entitlement Grants

> Per-organization changes to the plan template. A `grant` row adds one key, a `revoke` row removes one, and a trial is a grant with `--expires-at`. `list` also prints the resolved snapshot: plan keys plus active grants minus active revokes, with expiry compared at read time. It also prints `Enforced` (no until billing enforcement starts for the organization; until then no check refuses anything) and `Seats` (seats used / the plan limit).

```bash
ac admin entitlement-grants list --org-id <org-id> [--json]

# --source is plan_addon, trial or comp. --mode defaults to grant.
# A trial needs --expires-at (ISO 8601 with a timezone, later than now).
ac admin entitlement-grants create --org-id <org-id> --key network --source comp
ac admin entitlement-grants create --org-id <org-id> --key chat --source trial --expires-at 2027-01-01T00:00:00+00:00
ac admin entitlement-grants create --org-id <org-id> --key crm --source comp --mode revoke

ac admin entitlement-grants delete <grant-id> --org-id <org-id> [--yes] [--json]
```

## Limit Overrides

> Per-organization values of the numeric plan limits. Today only `email_sends_per_day` takes an override: the daily email cap of the organization, counted per UTC day across every send path. An override replaces the plan value, and clearing it returns to the plan value. A cap refuses a send only once billing enforcement starts for the organization. At the cap an Outreach send waits for the next UTC day, and every other send is refused. The per-mailbox Outreach cap of 50 and the daily prospect cap of each mailbox are separate.

```bash
# The overrides, the plan limits and the limits they resolve to.
ac admin limit-overrides list --org-id <org-id> [--json]

# --limit defaults to email_sends_per_day. --value 0 refuses every send.
ac admin limit-overrides set --org-id <org-id> --value 500 [--limit email_sends_per_day] [--json]

ac admin limit-overrides clear --org-id <org-id> [--limit email_sends_per_day] [--yes] [--json]
```

## Credit Prices

> The platform price book: the credits one action costs, per unit. A price is never changed in place. A new price is a new version of the action key, and the API gives it the next version number. There is no update and no delete command. An action key with no price row is free.

```bash
# The latest version of each action key (default), one key, or every version.
ac admin credit-prices list [--action-key people.search] [--all-versions] [--json]

# Required flags: --action-key, --unit, --credits.
# --unit is run, row, company, entity, thousand_tokens, draft, message or call.
# A priced action keeps its unit (people.search is company). A new action
# takes call, thousand_tokens, message or draft; the API refuses another unit.
# --minimum-credits applies only to people.search (per run) and front_door.turn
# (per message); the API refuses a minimum on any other action.
# --credits 0 is valid (email.send is free). --minimum-credits is the least one
# charge costs (the chat minimum per message, the People Search minimum per run).
# --effective-from is ISO 8601 with a timezone, at least 60 seconds from now.
# Without it the version starts 60 seconds from now. A start in the past or
# inside 60 seconds is a 422 (exit 2).
ac admin credit-prices create --action-key people.search --unit company --credits 35 --minimum-credits 150 --effective-from 2026-12-01T00:00:00+00:00

# Two writes for the same key at the same time: the second is a 409 (exit 5).
# Run `list --action-key <key>` again and retry.

# What each action cost us in USD and charged in credits, across every
# organization, over the last --days days (1 to 365, default 30). The cost is
# the sum of the metered model and provider calls of the action. Per unit and
# per credit are that cost divided by the units and the credits charged. A run
# minimum adds credits and no units. A hyphen means no recorded cost: the
# action had no usage row, or no units, in the window. --json adds usage_rows
# and charges.
ac admin credit-prices costs [--days 90] [--json]
```

The seeded action keys are `company.search` (run), `company.search.supplied` (row,
no longer charged), `signals.search` (run), `people.search` (company, minimum per run), `company.enrich` and
`people.enrich` (entity), `front_door.turn` (thousand_tokens, minimum per message),
`definition.run` (thousand_tokens), `email.draft` (draft) and `email.send` (message).
A charge uses the version in effect when its run started, so a new version does not
change the charges of a run already in flight.

## Agency Matching (read-only except the paid model calls)

> Profiles of each agency and ranked matches between agencies, for future collaboration. Read-only, except that `scan-website`, `scan-websites` and `collaboration` start paid page fetches or model calls and store the results in Redis; `scan-websites` does this for every listed agency. Ask before you run them. The responses hold CRM data of more than one agency, so never pass them to an agency.
> Every match carries two scores. The complementary score rewards the same market with different services (a joint pitch or a referral). The similar score rewards the same market with the same services (overflow work). `--lens` only picks the sort order. Corbel's own organisations are left out.
> Six factors: same industries (CRM), same search targets (the industries, countries and company sizes in Signals and Sonar search filters), same countries (CRM), service fit, client size fit (under 50, 50 to 249, 250 or more staff) and shared CRM. Different client sizes raise the complementary score; the same sizes raise the similar score. The complementary score rewards the same search targets. The similar score reads the same industries, services and client size only, so it is also the competitor score: a pair is flagged as a competitor at 70% or more. Countries and search targets count in the complementary score only.
> Each weight is 0 to 1. A weight you leave out keeps the default (`--w-market 0.25 --w-searches 0.1 --w-geography 0.15 --w-services 0.25 --w-size 0.15 --w-accounts 0.1`). At least one weight must be above 0.

```bash
# Every real agency with its service tags, coverage, best complementary and best similar match. Demo organisations are left out unless you ask.
ac admin matching agencies [--include-demo] [--w-market 0.25] [--w-searches 0.1] [--w-size 0.15] [--json]

# The factors, their sources, the default weights, the competitor rule, the client size tiers, the service tags and what is left out.
ac admin matching algorithm [--json]

# Model-written points on how two agencies could work together (cached for each pair).
ac admin matching collaboration <org-a> <org-b> [--json]

# The Company profile of one agency, as its Memory page shows it, without acting as the agency.
ac admin matching profile <org-id> [--json]

# Every pair of agencies once, with both scores, best complementary first (the data of the pair map).
ac admin matching pairs [--include-demo] [--w-market 0.25] [--w-searches 0.1] [--w-geography 0.15] [--w-services 0.25] [--w-size 0.15] [--w-accounts 0.1] [--json]

# One agency: its profile and every other agency ranked, with the factor breakdown.
ac admin matching agency <org-id> [--include-demo] [--lens similar] [--w-market 0.25] [--w-searches 0.1] [--w-geography 0.15] [--w-services 0.25] [--w-size 0.15] [--w-accounts 0.1] [--json]

# Scan the homepage of one agency, or of every listed agency. Each scan is a paid page fetch and model call that runs on the server for 20 to 30 seconds; the command starts it, then waits for the result. The result feeds the service tags and is kept in Redis for 30 days, not in the database.
ac admin matching scan-website <org-id> [--json]
ac admin matching scan-websites [--include-demo] [--json]
# Status of the last scan: none, pending, scanned, empty or failed, with what it found.
ac admin matching scan-status <org-id> [--json]

# One pair: shared industries and countries, service gaps and shared CRM domains, as seen from the first agency.
ac admin matching pair <org-a> <org-b> [--lens complementary] [--w-market 1] [--json]
```

Most CRM rows are Sonar prospects, so two agencies with similar searches share many CRM domains without a relationship. Read `engaged_shared_account_count` for the domains that one side holds past the prospect stage.

## Intelligence (global intel_companies / intel_people)

> Superadmin viewer + CRUD over the **global, org-free** intelligence tables
> (deny-all RLS — only this admin path can read them). Two entities: `companies`
> and `people`; each supports `list` / `get` / `create` / `update` / `delete` /
> `bulk-delete`.
> `get` also returns provenance `sources` (provider / kind / cost / fetched).

```bash
# List. Search covers name/domain/industry (companies) and name/title/company/
# LinkedIn (people). --sort + --order (asc/desc) take the whitelisted columns.
ac admin intelligence companies list [-q "acme"] [--sort last_enriched_at] [--order desc] [--limit 50] [--offset 0] [--json]
ac admin intelligence people list [-q "cto"] [--limit 50] [--offset 0] [--json]

# Get one row + its provenance sources.
ac admin intelligence companies get <company-id> [--json]
ac admin intelligence people get <person-id> [--json]

# Create. Company needs at least one of --name/--domain/--linkedin.
ac admin intelligence companies create [--name "Acme"] [--domain acme.com] \
  [--linkedin URL] [--website URL] [--industry "..."] [--country US] [--description "..."]
# Person: --linkedin is the required identity key.
ac admin intelligence people create --linkedin URL [--name "Jane Doe"] \
  [--title "CTO"] [--company "Acme"] [--email a@b.com] [--country US] [--location "..."]

# Update (only provided fields change).
ac admin intelligence companies update <company-id> [--name "..."] [--industry "..."]
ac admin intelligence people update <person-id> [--title "..."] [--email "..."]

# Delete.
ac admin intelligence companies delete <company-id> [--yes]
ac admin intelligence people delete <person-id> [--yes]

# Bulk delete (one request; --id repeats). Backs the table multi-select delete.
ac admin intelligence companies bulk-delete --id <id> [--id <id> ...] [--yes]
ac admin intelligence people bulk-delete --id <id> [--id <id> ...] [--yes]
```
