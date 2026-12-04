# Common Workflow Recipes

Multi-step recipes for non-core flows. Core recipes (CRM company+contact+deal, bulk import, sequence launch, draft approval, schedule, env switch) are in the main `SKILL.md`.

## CRM: Check engagement

```bash
# Engagement metrics for the last 30 days
ac crm engagement-dashboard

# Custom period (60 days)
ac crm engagement-dashboard --period 60

# Raw data for analysis
ac crm engagement-dashboard --json | jq '{open_rate, click_rate, reply_rate}'
```

## Sequences: Manage inbox

```bash
ac sequences inbox list --status open --json
ac sequences inbox messages <thread-id>
ac sequences inbox reply <thread-id> --body "Thanks for your interest!"
ac sequences inbox complete <thread-id>
```

## Workflows: Trigger and monitor a run

```bash
ac workflows runs create <workflow-id> --input '{"param":"value"}' --json
ac workflows runs get <workflow-id> <run-id> --json
ac workflows runs logs <workflow-id> <run-id> --json
```

## Workflows: Parse CSV and review discovered companies

```bash
# 1. Parse the CSV
ac workflows csv-parse leads.csv --json

# 2. Trigger a run that discovers companies
ac workflows runs create <workflow-id> --input '{"source":"csv"}' --json

# 3. List discovered companies
ac workflows run-companies list <workflow-id> --json

# 4. Add promising ones to CRM
ac workflows run-companies add-to-crm <workflow-id> --company-ids id1,id2
```

## Signals: search for signals on a list of companies

```bash
# 1. Start a Signals search over a watch list of up to 25 companies
ac agentic runs start --key signals.search \
  --input '{"query":"Leadership changes","filters":{"signal_types":["executive_change","new_marketing_leader"],"recency":"6m"},"companies":[{"domain":"acme.com"},{"name":"Globex"}]}' \
  --idempotency-key signals-watch-42 --json

# 2. Read the signal rows and the check of each watched company
ac agentic runs get <run-id> --json | jq '.result.signals_search | {status, items, last_checks}'

# 3. Hand off: find people at the companies, or enrich them, as separate runs
ac agentic runs start --key people.search \
  --input '{"query":"Heads of marketing","filters":{"companies":["Acme","Globex"],"target":10}}' --json
ac agentic runs start --key company.enrich \
  --input '{"subjects":[{"kind":"domain","value":"acme.com"}]}' --json
```

## Workflows: Review and import discovered people

```bash
# 1. List discovered people
ac workflows run-people list <workflow-id> --json

# 2. Preview company matches BEFORE importing
ac workflows run-people company-match-preview <workflow-id> --person-ids id1,id2

# 3. (optional) Search for a specific company match
ac workflows run-people company-search <workflow-id> --query "acme"

# 4. Add to CRM (optionally with overrides)
ac workflows run-people add-to-crm <workflow-id> --person-ids id1,id2

# 5. Verify count
ac workflows run-people crm-count <workflow-id>
```

## Admin: Check AI token usage

```bash
ac admin ai-usage summary --start-date 2026-03-01 --json
ac admin ai-usage users --start-date 2026-03-01 --sort total_tokens --order desc --page-size 10 --json
ac admin ai-usage user <user-id> --start-date 2026-03-01 --json
ac admin ai-usage by-model --start-date 2026-03-01 --json
```

## Admin: Onboard a customer

```bash
# 1. Create the onboarding record. Add --comped for a free account: the
#    customer's setup wizard then has no card step.
ac admin onboarding create --email "newcustomer@example.com" \
  --first-name "Jane" --last-name "Smith" \
  --org-name "Acme Corp" --website-url "https://acme.com" --json

# 2. Optional: create the subscription. Pick ONE of the two commands.
#    A paid customer (created without --comped) gets a Stripe-mode row, and
#    activate-billing charges the saved card:
ac admin subscriptions create --org-id <org-id> --plan-id <plan-id> \
  --billing-period monthly --started-at <YYYY-MM-DD>
#    A comped customer (created with --comped) gets a manual, active,
#    zero-price row. activate-billing refuses a comped organization, so
#    activate it with `ac admin onboarding activate` instead:
ac admin subscriptions create --org-id <org-id> --plan-id <plan-id> \
  --billing-period monthly --started-at <YYYY-MM-DD> \
  --billing-mode manual --status active --custom-price-cents 0
#    To reverse a comped flag: ac admin orgs update <org-id> --no-comped

# 3. Send the onboarding link
ac admin onboarding send-link <org-id> --send-email

# 4. Check status. The detail carries has_card and link_used_at.
ac admin onboarding get <org-id> --json
ac admin onboarding list --status pending --json

# 5. Activate when the customer is in pending. Access only:
ac admin onboarding activate <org-id> --send-password-reset
#    Access plus billing, when a Stripe-mode subscription exists:
ac admin subscriptions activate-billing <subscription-id>
```

## Admin: Check queue health

```bash
ac admin queues health --json
ac admin queues stats --json
ac admin queues queue-stats <queue-name> --json
```

## Platform: Upload image, install app, train writing style

```bash
# Upload an organization logo
ac files images upload ./logo.png --category organization_logos --json

# Install and configure an app
ac apps install my-app --json
ac apps configs my-app --json
ac apps update-config my-app api_key --value "sk-..." --json

# Train a writing style
ac styles create --name "Sales Outreach" --sample-email "Hi Jane, I noticed your team..." --json
ac styles train <style-id> --num-examples 3 --json     # note session.id and generated_emails[].id
ac styles feedback <session-id> --email-id <email-id> --rating 3 --comments "Good but too formal"
ac styles iterate <session-id> --email-id <email-id> --feedback "Make it more conversational"
```
