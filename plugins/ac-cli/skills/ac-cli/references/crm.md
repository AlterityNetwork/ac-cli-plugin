# CRM Quick Reference

For full flag tables see `commands.md` (CRM section).

## Companies

```bash
ac crm companies list [--limit 100] [--offset 0] \
  [--approved | --unapproved] [--added-by-type user|agent] [--added-by-user <user-id>] \
  [--lead-score-min 7] [--signal-type hiring] [--employee-band 51-200] [--source sonar_v1] \
  [--view full|options]  # --view options (or --lean) = slim selector payload (ENG-933)
  [--section relationships|prospects] [--has-open-opportunity | --no-open-opportunity]
ac crm companies get <company-id>
ac crm companies create --name "Acme Corp" [--website https://acme.com] \
  [--industry Technology] [--lifecycle-stage lead] [--tags "hot,enterprise"]
ac crm companies update <company-id> --industry "SaaS"
ac crm companies update <company-id> --lead-score 8 --lead-reason "Strategic account"
ac crm companies update <company-id> --reset-lead-score-to-auto
ac crm companies update <company-id> --linkedin-url https://www.linkedin.com/company/acme
ac crm companies update <company-id> --clear-linkedin-url   # drop a wrong page (sets null)
ac crm companies approve --ids id1,id2,id3        # mark human-approved (ENG-819)
ac crm companies unapprove --ids id1,id2,id3      # clear approval
ac crm companies mark-actioned --ids id1,id2,id3 [--note "..."]   # ENG-912 Actioned (note → crm_activities)
ac crm companies delete <company-id> [--delete-people] [--yes]
ac crm companies bulk-delete --ids id1,id2,id3 [--delete-people] [--yes]
ac crm companies enrich <url> [--provider hunter|fullenrich]   # provider-agnostic autofill
```

> **Company autofill**: `ac crm companies enrich <url>` runs the configured structured provider (Hunter by default, override with `--provider fullenrich`) and falls through to a homepage scrape on miss. Response carries the enriched fields plus `source` (`hunter` / `fullenrich` / `scrape`) telling you who produced the data. Pair with `--json | jq` to script.

## People (Contacts)

```bash
ac crm people list [--company-id <id>] [--company-ids id1,id2] [--limit 100] \
  [--approved | --unapproved] [--added-by-type user|agent] [--added-by-user <user-id>] \
  [--section relationships|prospects]
ac crm people get <person-id>
ac crm people by-ids --ids id1,id2 [--include-deleted]
ac crm people create [--email jane@acme.com] --full-name "Jane Smith" \
  [--current-title "VP Sales"] [--company-id <id>] [--tags "decision-maker"]
ac crm people update <person-id> --current-title "CRO"
ac crm people approve --ids id1,id2,id3           # mark human-approved (ENG-819)
ac crm people unapprove --ids id1,id2,id3         # clear approval
ac crm people mark-actioned --ids id1,id2,id3 [--note "..."]   # ENG-1127 Actioned (note → crm_activities)
ac crm people mark-relationship <person-id | --person-name "Jane Smith"> --type client|former_client|lost_pitch|partner|former_colleague|other
ac crm people unmark-relationship <person-id | --person-name "Jane Smith">
ac crm people delete <person-id> [--yes]
ac crm people bulk-upsert --file people.json
ac crm people bulk-delete --ids id1,id2,id3 [--yes]
```

> **Relationships**: a marked person is someone the customer already knows (`--type` says how). A company sits in Relationships when any person there is marked; otherwise it sits in Prospects. `--section` filters on this. `unmark-relationship` moves a company back when nobody else there is marked. `lists mark-relationship` marks the unmarked people on the list and leaves already-marked people as they are. `lists unmark-relationship` clears the list type only; people keep their marks. Get output carries `section` and, for people, `relationship_type`.

> **Bulk vs single rule**: when the user names **more than one** id for delete or upsert, ALWAYS use `bulk-delete --ids id1,id2,id3` or `bulk-upsert --file <path>`. Do not loop single `delete` calls — slower and breaks atomicity.

> For a read of multiple known person IDs, use `people by-ids`; do not loop
> `people get`. The endpoint preserves caller order and silently omits unknown
> or inaccessible IDs. Add `--include-deleted` when the user asks for
> soft-deleted records.

> **Provenance & approval**: every company/person carries `created_by_user_id` (who added it manually or via CSV), `discovered_via_agent` (agent provenance; empty for manual, CSV and app adds), and `approved_by`/`approved_at` (human vetting). Manual and CSV adds are auto-approved. Every app add starts unapproved: a Signals promotion, and the rows Company Search and People Search add to the CRM. A row becomes approved when a user approves it, marks it actioned, or adds the person to a sequence in the Sequences app. An enrolment an agent makes approves nothing. Filter the lists with `--approved`/`--unapproved`, `--added-by-type user|agent` (`agent` matches rows with agent provenance), and `--added-by-user <user-id>`. Mark app finds as vetted with `ac crm companies approve --ids ...` / `ac crm people approve --ids ...` (bulk-friendly; use `unapprove` to reverse).

> **Actioned**: `approved_by` / `approved_at` doubles as the Actioned stamp. Any of {note added, manual outbound comm logged, list-add, sequence-enrol} stamps it forward. `ac crm companies mark-actioned` / `ac crm people mark-actioned --ids ... [--note "..."]` are the explicit bulk actions behind the Mark-done button in Company Search and People Search. With `--note` each also writes a `crm_activities` row (`type=note`, `source_app=manual`) per company/person. Without `--note` each only stamps.

## Deals

```bash
ac crm deals list [--stage qualified] [--company-id <id>] [--owner-id <id>] [--no-company] [--limit 100] [--offset 0]
ac crm deals pipeline-stats            # server-side totals per currency, overall + per stage
ac crm deals get <deal-id>
ac crm deals create --name "Acme Enterprise" --stage qualified \
  [--amount 50000] [--currency USD] [--company-id <id>] \
  [--expected-close-date 2026-04-15] [--tags "q2,enterprise"] \
  [--next-step-due-date 2026-04-20] [--next-step-type action|waiting|meeting]
ac crm deals update <deal-id> --amount 75000
ac crm deals update <deal-id> --clear-next-step-due-date   # remove the due date
ac crm deals move <deal-id> --stage negotiation
ac crm deals order --stage qualified --deal-ids id1,id2,id3
ac crm deals delete <deal-id> [--yes]
```

`deals list` returns an offset-paginated envelope (`{data, total, limit, offset, has_more}`); page past `--limit` by advancing `--offset`. `deals pipeline-stats` returns totals over **every** deal, not just the loaded page — use it for accurate pipeline value/weighted figures rather than summing a `list` page.

## Activities (Tasks)

```bash
ac crm activities list [--deal-id <id>] [--type call] [--status pending]
ac crm activities get <activity-id>
ac crm activities create --type call --title "Follow up with Jane" \
  [--due-date 2026-03-20] [--priority high] [--deal-id <id>] [--contact-id <id>]
ac crm activities update <activity-id> --priority urgent
ac crm activities complete <activity-id>
ac crm activities delete <activity-id> [--yes]
```

## Communications (Email & Messages)

```bash
ac crm comms list [--company-id <id>] [--contact-id <id>] [--type email] \
  [--folder inbox|sent|drafts|archived|scheduled]
ac crm comms thread <thread-id>
ac crm comms unread
ac crm comms mark-read <thread-id>
ac crm comms draft-email --contact-id <id> --subject "Intro" --content "Hi..."
ac crm comms generate-draft --mode compose --recipient-name "Jane" \
  [--company-name "Acme"] [--recipient-title "VP Sales"] \
  [--sender-name "John"] [--user-draft-subject "Intro"] \
  [--user-draft-body "Draft to refine..."]
ac crm comms contact-by-email jane@acme.com
ac crm comms resolve-contact <email> [--name "Jane"] [--company-id <id>]
ac crm comms unread-thread-ids
ac crm comms archive --thread-id <id> | --comm-id <id>
ac crm comms unarchive --thread-id <id> | --comm-id <id>
ac crm comms delete <communication-id> [--yes]

# Scheduled send (status scheduled -> sending -> sent, or failed)
ac crm comms list --folder scheduled          # your scheduled emails, send-time order
ac crm comms schedule <communication-id> --at 2030-01-07T09:00:00+00:00
ac crm comms unschedule <communication-id>    # back to Drafts
ac crm comms send-now <communication-id>      # scheduled or failed email

# Approval workflow (awaiting_approval status)
ac crm comms pending-approvals [--sequence-id <id>] [--step-id <id>]
ac crm comms approve <communication-id>
ac crm comms reject <communication-id> --action skip_send [--reason "..."]
ac crm comms regenerate <communication-id> [--instruction "..."] \
  [--apply-to-sequence] [--apply-to-writing-style] [--scope draft|step]
```

## Lists

A list holds people and companies. `members --member-type` reads one kind.

```bash
ac crm lists list
ac crm lists get <list-id>
ac crm lists create --name "Q2 Targets" [--type static]
ac crm lists add-member <list-id> --person-id <id>
ac crm lists add-members <list-id> --member-type person --ids id1,id2,id3
ac crm lists remove-member <list-id> --person-id <id> [--yes]
ac crm lists members <list-id> [--member-type person|company] [--include-person-details] [--include-company-details]
ac crm lists update <list-id> [--name ...] [--description ... | --clear-description]
ac crm lists lists-for-member --person-id <id> [--limit N] [--offset N]   # every list without --limit
ac crm lists lists-for-member --company-id <id> [--limit N] [--offset N]
ac crm lists bulk-remove-members <list-id> --member-type person --ids id1,id2,id3 [--yes]
ac crm lists bulk-remove-members <list-id> --member-type company --ids id1,id2,id3 [--yes]
ac crm lists bulk-move-members <list-id> --target-list-id <id> --member-type person --ids id1,id2,id3 [--yes]
ac crm lists bulk-move-members <list-id> --target-list-id <id> --member-type company --ids id1,id2,id3 [--yes]
ac crm lists mark-relationship <list-id> --type client|former_client|lost_pitch|partner|former_colleague|other   # marks the unmarked people on the list
ac crm lists unmark-relationship <list-id>   # clears the list type; people keep their marks
ac crm lists delete <list-id> [--yes]
```

## Import

```bash
ac crm import preview --file contacts.json --json > preview.json  # Preview and save it
ac crm import commit --preview-file preview.json                   # Apply the saved preview
```

Always `preview` first; `commit` is irreversible.

## Search & Dashboard

```bash
ac crm search "acme"                    # Search across companies, contacts, deals
ac crm dashboard [--period 30]          # Pipeline metrics for the last N days
```

## Engagement Dashboard

```bash
ac crm engagement-dashboard [--period 30]    # Email engagement metrics
```

Returns: emails sent (current/previous/change), open rate, click rate, reply rate, bounce rate, email health score, top clicked links.

## Signals (buying signals)

```bash
ac crm signals list [--signal-type funding] [--company-id <id>] [--person-id <id>] \
  [--company-ids id1,id2] [--section relationships|prospects] [--limit 50] [--offset 0]
ac crm signals get <signal-id>
ac crm signals create --signal-type funding --description "Series B raised" \
  --company-id <id> [--signal-date 2026-05-01] [--source-url <url>] [--snippet "..."] \
  [--workflow-run-id <id>] [--source-agent manual] [--attach-score 80]
ac crm signals create --signal-type hiring --description "..." --person-id <id>
ac crm signals attach <signal-id> --company-id <id> [--score 80]
ac crm signals attach <signal-id> --person-id <id> [--score 80]
ac crm signals delete <signal-id> [--yes]
```

`signal_type` enum: `hiring`, `tech_stack`, `funding`, `content`, `leadership`, `growth`, `competitor`, `compliance`, `event`, `news`, `product`, `expansion`, `partnership`.

> **`crm signals` vs `sequences signals`**: `ac crm signals` is the CRM signals store (CRUD on standalone signal records attached to companies/people). `ac sequences signals for <recipient-id>` returns sales signals for a sequence recipient. Different APIs — do not conflate.
