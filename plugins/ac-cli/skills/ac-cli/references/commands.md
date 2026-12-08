# AgencyCore CLI -- Command Reference

Complete flag reference for all `ac` CLI commands. All commands require
authentication (`ac login`) unless noted otherwise.

For domain-scoped quick references (just the common commands per domain), see:
- [`crm.md`](./crm.md) · [`sequences.md`](./sequences.md) · [`inbox.md`](./inbox.md) · [`workflows.md`](./workflows.md) · [`admin.md`](./admin.md) · [`platform.md`](./platform.md) · [`auth-env.md`](./auth-env.md) · [`workflows-recipes.md`](./workflows-recipes.md)

## Table of Contents

1. [CRM](#crm)
   - [Companies](#companies)
   - [People](#people)
   - [Deals](#deals)
   - [Activities](#activities)
   - [Communications](#communications)
   - [Lists](#lists)
   - [Import](#import)
   - [Search & Dashboard](#search--dashboard)
   - [Engagement Dashboard](#engagement-dashboard)
2. [Sequences (`ac sequences`)](#sequences-ac-sequences)
   - [Sequences](#sequences)
   - [Steps](#steps)
   - [Recipients](#recipients)
   - [Outbox](#outbox)
   - [Inbox](#inbox)
   - [Battlecards](#battlecards)
   - [Playbooks](#playbooks)
   - [Dashboard, Signals & Inbox Count](#dashboard-signals--inbox-count)
3. [Workflows](#workflows)
   - [Runs](#runs)
   - [Presets](#presets)
   - [CSV Parse and Check](#csv-parse)
   - [Run Companies](#run-companies)
   - [Run People](#run-people)
4. [Admin](#admin)
   - [Users](#users)
   - [Organizations](#organizations)
   - [Copilots](#copilots)
   - [Queues](#queues)
   - [Onboarding](#onboarding)
   - [App Usage](#app-usage)
   - [AI Usage](#ai-usage)
   - [Platform Activity](#platform-activity)
   - [Legal Documents](#legal-documents)
   - [Analytics Overview](#analytics-overview)
   - [Cache Stats](#cache-stats)
   - [Subscriptions](#subscriptions)
   - [Subscription Plans](#subscription-plans)
   - [Entitlement Grants](#entitlement-grants)
   - [Limit Overrides](#limit-overrides)
   - [Credit Prices](#credit-prices)
5. [Platform](#platform)
   - [Outreach Campaigns](#outreach-campaigns)
   - [Outreach Drafts](#outreach-drafts)
   - [Organization Analytics](#organization-analytics)
   - [Launchpad](#launchpad)
   - [Settings](#settings)
   - [Files (Images)](#files-images)
   - [Apps](#apps)
   - [Writing Styles](#writing-styles)
   - [Nylas (Email Integration)](#nylas-email-integration)
   - [Agentic Conversations](#agentic-conversations)
   - [Resources (Knowledge Base)](#resources-knowledge-base)
   - [Profiles](#profiles)
6. [Auth & Environment](#auth--environment)
   - [Auth](#auth)
   - [Environment](#environment)
   - [Health](#health)

---

## CRM

### Companies

#### `ac crm companies list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 100 | Max results to return |
| `--offset` | int | 0 | Skip this many results |
| `--approved` / `--unapproved` | flag | -- | Filter by approval state (human-vetted vs not yet approved) |
| `--added-by-type` | str | -- | Filter by who added: `agent` matches rows that the legacy Sonar and Headhunter apps added, the only writers of agent provenance. `user` matches every other row: manual, CSV, and rows that Signals, Company Search or People Search added |
| `--added-by-user` | str | -- | Filter to records added by a specific user ID |
| `--lead-score-min` | int | -- | Minimum lead score (1-10); returns companies with `lead_score >= value`. Omit to include all companies |
| `--signal-type` | str | -- | Companies with at least one live signal of this type (e.g. `hiring`, `funding`) |
| `--employee-band` | str | -- | Canonical employee-count band (e.g. `51-200`, `10001+`); sent as `employee_count_band` |
| `--source` | str | -- | Acquisition source; matches the `sources` array (e.g. `sonar_v1`, `csv_import`) |
| `--view` | `full`\|`options` | `full` | Projection: `full` returns the wide CRM-table shape; `options` returns the slim selector / hover-card payload (id, name, logo, industry, location, lifecycle_stage). ENG-933. |
| `--lean` | flag | off | Shortcut for `--view options`. |
| `--json` | flag | off | Output raw JSON |

#### `ac crm companies get <company-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Output raw JSON |

#### `ac crm companies create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Company name |
| `--website` | str | no | Company website URL |
| `--industry` | str | no | Industry category |
| `--lifecycle-stage` | str | no | e.g. lead, customer, churned |
| `--tags` | str | no | Comma-separated tags |
| `--location` | str | no | City/region |
| `--country` | str | no | Country |
| `--description` | str | no | Free-text description |
| `--json` | flag | no | Output raw JSON |

#### `ac crm companies update <company-id>`
Same optional flags as `create`. Only provided fields are updated.

| Flag | Type | Description |
|------|------|-------------|
| `--lead-score` | int (0-10) | Manual lead score override |
| `--lead-reason` | str | Reason for the lead score |
| `--reset-lead-score-to-auto` | flag | Clear the manual score lock so automatic scoring can update it |
| `--linkedin-url` | str | LinkedIn company page |
| `--clear-linkedin-url` | flag | Set `linkedin_url` to null. Mutually exclusive with `--linkedin-url` |

#### `ac crm companies delete <company-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--delete-people` | flag | Also soft-delete the people attached to this company |
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Output raw JSON |

#### `ac crm companies bulk-delete`
| Flag | Type | Description |
|------|------|-------------|
| `--ids` | str (req) | Comma-separated company IDs |
| `--delete-people` | flag | Also soft-delete the people attached to the deleted companies |
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Output raw JSON |

Single atomic call. Always prefer over looping `delete`. By default attached
people are kept (they lose their company); `--delete-people` cascades the
soft delete to them and the response reports `deleted_people_count`.

#### `ac crm companies approve` / `ac crm companies unapprove`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--ids` | str | yes | Comma-separated company IDs |
| `--json` | flag | no | Output raw JSON |

`approve` stamps the acting user as `approved_by` (human-vetted); `unapprove` clears it. Bulk-friendly — pass all ids in one call. Used to vet agent-discovered companies (ENG-819).

#### `ac crm companies mark-actioned`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--ids` | str | yes | Comma-separated company IDs |
| `--note` | str | no | Optional free-text note. Saved as a `crm_activities` row (`type=note`, `source_app=manual`) per company. |
| `--json` | flag | no | Output raw JSON |

Bulk-capable. Stamps `approved_by` / `approved_at` and (with `--note`) writes a note activity per company. Backs the Actioned button in Sonar (legacy) and Company Search. Any of {note, manual outbound comm, list-add, sequence-enrol} also stamps `approved_*` implicitly. This command is the explicit version.

#### `ac crm companies enrich <url>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--provider` | enum | no | `hunter` or `fullenrich`. Omit to use the configured default (`hunter`). |
| `--json` | flag | no | Output raw JSON |

Provider-agnostic autofill. Returns `{ data, source }`. `source` is the provider that produced the data (`hunter` or `fullenrich`), or `scrape` when the provider missed and the homepage-scrape fallback ran.

---

### People

#### `ac crm people list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--company-id` | str | -- | Filter by company |
| `--company-ids` | str | -- | Comma-separated company IDs; matches people attached to any of them |
| `--limit` | int | 100 | Max results |
| `--offset` | int | 0 | Skip results |
| `--approved` / `--unapproved` | flag | -- | Filter by approval state (human-vetted vs not yet approved) |
| `--added-by-type` | str | -- | Filter by who added: `agent` matches rows that the legacy Sonar and Headhunter apps added, the only writers of agent provenance. `user` matches every other row: manual, CSV, and rows that Signals, Company Search or People Search added |
| `--added-by-user` | str | -- | Filter to records added by a specific user ID |
| `--json` | flag | off | Output raw JSON |

#### `ac crm people get <person-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Output raw JSON |

#### `ac crm people by-ids`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--ids` | str | yes | Comma-separated person IDs, up to 200 |
| `--include-deleted` | flag | no | Include soft-deleted people in the results |
| `--json` | flag | no | Output raw JSON |

#### `ac crm people create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email` | str | no | Contact email |
| `--full-name` | str | no | Full name |
| `--current-title` | str | no | Job title |
| `--company-id` | str | no | Link to company |
| `--lifecycle-stage` | str | no | e.g. lead, customer |
| `--tags` | str | no | Comma-separated tags |
| `--linkedin-url` | str | no | LinkedIn profile URL |
| `--location` | str | no | City/region |
| `--country` | str | no | Country |
| `--json` | flag | no | Output raw JSON |

#### `ac crm people update <person-id>`
Same optional flags as `create`. Only provided fields are updated.

#### `ac crm people delete <person-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Output raw JSON |

#### `ac crm people bulk-upsert`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--file` / `-f` | str | yes | Path to JSON file containing people array |
| `--json` | flag | no | Raw JSON output |

Bulk upserts people from a JSON file. The file must contain a JSON array of person objects.

#### `ac crm people bulk-delete`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--ids` | str | yes | Comma-separated people IDs to delete |
| `--yes` | flag | no | Skip confirmation prompt |

#### `ac crm people approve` / `ac crm people unapprove`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--ids` | str | yes | Comma-separated people IDs |
| `--json` | flag | no | Output raw JSON |

`approve` stamps the acting user as `approved_by` (human-vetted); `unapprove` clears it. Bulk-friendly. Used to vet agent-discovered people (ENG-819).

#### `ac crm people mark-actioned`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--ids` | str | yes | Comma-separated people IDs |
| `--note` | str | no | Optional free-text note. Saved as a CRM activity per person. |
| `--json` | flag | no | Output raw JSON |

Bulk-capable. Stamps `approved_by` / `approved_at` and (with `--note`) writes a note activity per person. Backs the Mark done button in Headhunter (legacy) and People Search. Any of {note, manual outbound comm, list-add, sequence-enrol} also stamps `approved_*` implicitly. This command is the explicit version.

---

### Deals

#### `ac crm deals list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--stage` | str | -- | Filter by pipeline stage |
| `--company-id` | str | -- | Filter by company |
| `--owner-id` | str | -- | Filter by deal owner |
| `--limit` | int | 100 | Max results per page |
| `--offset` | int | 0 | Skip results (offset pagination) |
| `--json` | flag | off | Output raw JSON |

Returns an offset-paginated envelope: `{data, total, limit, offset, has_more}`. Page past `limit` by advancing `--offset`; `has_more` is true while more rows remain.

#### `ac crm deals pipeline-stats`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Output raw JSON |

Server-side pipeline totals (count / value / weighted) per currency, overall and per stage, computed over **every** deal (not just a loaded page). Response: `{by_currency: [{currency, total_deals, total_value, total_weighted}], by_stage: [{stage, currency, deal_count, total_amount, weighted_amount}]}`.

#### `ac crm deals get <deal-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Output raw JSON |

#### `ac crm deals create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Deal name |
| `--stage` | str | no | Pipeline stage |
| `--amount` | float | no | Deal value |
| `--currency` | str | no | Currency code (e.g. USD) |
| `--company-id` | str | no | Link to company |
| `--contact-id` | str | no | Link to primary contact |
| `--expected-close-date` | str | no | ISO date (e.g. 2026-04-15) |
| `--tags` | str | no | Comma-separated tags |
| `--next-steps` | str | no | Free-text next steps |
| `--json` | flag | no | Output raw JSON |

#### `ac crm deals update <deal-id>`
Same optional flags as `create`. Only provided fields are updated.

#### `ac crm deals move <deal-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--stage` | str | yes | Target pipeline stage |
| `--json` | flag | no | Output raw JSON |

#### `ac crm deals order`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--stage` | str | yes | Pipeline stage to reorder |
| `--deal-ids` | str | yes | Comma-separated deal IDs in desired order |
| `--json` | flag | no | Output raw JSON |

#### `ac crm deals delete <deal-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Output raw JSON |

---

### Activities

#### `ac crm activities list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--deal-id` | str | -- | Filter by deal |
| `--company-id` | str | -- | Filter by company |
| `--contact-id` | str | -- | Filter by contact |
| `--type` | str | -- | Filter by type (call, meeting, email, task, note) |
| `--status` | str | -- | Filter by status (pending, completed) |
| `--sort-by` | str | -- | Sort field (due_date, created_at) |
| `--limit` | int | 100 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Output raw JSON |

#### `ac crm activities get <activity-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Output raw JSON |

#### `ac crm activities create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--type` | str | yes | Activity type (call, meeting, email, task, note) |
| `--title` | str | yes | Activity title |
| `--due-date` | str | no | ISO date |
| `--priority` | str | no | Priority level (low, medium, high, urgent) |
| `--deal-id` | str | no | Link to deal |
| `--company-id` | str | no | Link to company |
| `--contact-id` | str | no | Link to contact |
| `--description` | str | no | Free-text description |
| `--json` | flag | no | Output raw JSON |

#### `ac crm activities update <activity-id>`
All flags from `create` are optional. Only provided fields are updated.

#### `ac crm activities complete <activity-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Output raw JSON |

#### `ac crm activities delete <activity-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Output raw JSON |

---

### Communications

#### `ac crm comms list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--company-id` | str | -- | Filter by company |
| `--contact-id` | str | -- | Filter by contact |
| `--deal-id` | str | -- | Filter by deal |
| `--type` | str | -- | Filter by type (email, etc.) |
| `--direction` | str | -- | Filter by direction (inbound, outbound) |
| `--status` | str | -- | Filter by status |
| `--folder` | choice | -- | `inbox`, `sent`, `drafts`, `archived`, `scheduled`. Overrides `--direction` and `--status`. `scheduled` lists your own scheduled emails in send-time order |
| `--limit` | int | 20 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Output raw JSON |

#### `ac crm comms schedule <communication-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--at` | str | yes | Send time, ISO 8601 with a UTC offset. At least 2 minutes and at most 12 months from now |
| `--json` | flag | no | Output raw JSON |

Schedules a draft, changes the time of a scheduled email, or schedules a failed email again. A time with no offset is refused. Only the user who wrote the email can schedule it.

#### `ac crm comms unschedule <communication-id>`
Cancels a scheduled or failed email and returns it to Drafts. The owner, or an org owner or admin, can cancel it. Returns 409 once the send started.

#### `ac crm comms send-now <communication-id>`
Sends a scheduled or failed email immediately. Owner only. Returns 409 once the send started.

#### `ac crm comms thread <thread-id>`
Shows all messages in a conversation thread.

#### `ac crm comms unread`
Shows unread thread counts. No flags required.

#### `ac crm comms unread-thread-ids`
Returns list of unread thread IDs (useful for scripting).

#### `ac crm comms mark-read <thread-id>`
Marks all messages in a thread as read.

#### `ac crm comms contact-by-email <email>`
Look up a CRM contact by their email address.

#### `ac crm comms resolve-contact <email>`
| Flag | Type | Description |
|------|------|-------------|
| `--name` | str | Contact name (if creating new) |
| `--job-title` | str | Job title |
| `--company-id` | str | Link to company |

Finds or creates a contact record for the given email.

#### `ac crm comms draft-email`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--contact-id` | str | yes | Recipient contact |
| `--subject` | str | yes | Email subject |
| `--content` | str | yes | Email body |
| `--company-id` | str | no | Related company |
| `--deal-id` | str | no | Related deal |
| `--to-emails` | str | no | Comma-separated recipient emails |
| `--from-email` | str | no | Sender email override |
| `--json` | flag | no | Output raw JSON |

#### `ac crm comms generate-draft`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--mode` | str | yes | Draft mode (compose, reply) |
| `--recipient-name` | str | yes | Recipient's name |
| `--recipient-email` | str | no | Recipient's email |
| `--company-name` | str | no | Recipient's company |
| `--sender-name` | str | no | Your name |
| `--original-subject` | str | no | Subject of email being replied to |
| `--recipient-title` | str | no | Recipient's job title |
| `--user-draft-subject` | str | no | Draft subject to refine |
| `--user-draft-body` | str | no | Draft body to refine |
| `--json` | flag | no | Output raw JSON |

#### `ac crm comms update <communication-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--subject` | str | Update subject |
| `--content` | str | Update content |
| `--status` | str | Update status |
| `--tags` | str | Comma-separated tags |
| `--json` | flag | Output raw JSON |

#### `ac crm comms archive`
| Flag | Type | Description |
|------|------|-------------|
| `--thread-id` | str | Archive entire thread |
| `--comm-id` | str | Archive single message |
| `--json` | flag | Output raw JSON |

One of `--thread-id` or `--comm-id` is required.

#### `ac crm comms unarchive`
Same flags as `archive`.

#### `ac crm comms delete <communication-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation |
| `--json` | flag | Output raw JSON |

#### `ac crm comms delete-thread <thread-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation |
| `--json` | flag | Output raw JSON |

#### `ac crm comms pending-approvals`
List communications in `awaiting_approval` status.

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--sequence-id` | str | — | Filter by sequence |
| `--step-id` | str | — | Filter by step |
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Output raw JSON |

#### `ac crm comms approve <communication-id>`
Approve a pending communication so it sends.

#### `ac crm comms reject <communication-id>`
Reject a pending communication.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--action` | str | yes | One of: `regenerate`, `remove_recipient`, `skip_send`, `manual_edit` |
| `--reason` | str | no | Optional free-text reason |
| `--json` | flag | no | Output raw JSON |

#### `ac crm comms regenerate <communication-id>`
Regenerate a pending communication's draft.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--instruction` | str | no | Feedback for the new draft |
| `--apply-to-sequence` | flag | no | Also save the feedback on the sequence for every later draft |
| `--apply-to-writing-style` | flag | no | Also rewrite your writing style for this sequence with the feedback, before the drafts regenerate. You must own the style |
| `--scope` | `draft` \| `step` | no | `step` also regenerates every other waiting draft of the same step, and discards any manual edits on those drafts |
| `--json` | flag | no | Output raw JSON |

---

### Lists

#### `ac crm lists list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 100 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Output raw JSON |

#### `ac crm lists get <list-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Output raw JSON |

#### `ac crm lists create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | List name |
| `--type` | str | no | static only. The API rejects `dynamic` with 400 |
| `--description` | str | no | List description |
| `--json` | flag | no | Output raw JSON |

#### `ac crm lists update <list-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--name` | str | New name |
| `--description` | str | New description |
| `--clear-description` | flag | Remove the description. Do not use it with `--description` |
| `--type` | str | static only. The API rejects `dynamic` with 400 |
| `--json` | flag | Output raw JSON |

A list that does not exist returns 404. A blank `--name` returns 422.

#### `ac crm lists members <list-id>`
A list holds people and companies. Omit `--member-type` to read both kinds.
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 100 | Max results |
| `--offset` | int | 0 | Skip results |
| `--member-type` | enum (`person`\|`company`) | (omit) | Read one kind of member. Omit it to read both kinds. The total counts the kind you read |
| `--include-person-details` | flag | off | Add the person row to each member |
| `--include-company-details` | flag | off | Add the company row to each member. With `--member-type person`, it is the employer |
| `--json` | flag | off | Output raw JSON |

#### `ac crm lists lists-for-member`
List the CRM lists that contain a given person or company.
| Flag | Type | Description |
|------|------|-------------|
| `--person-id` | str | Person ID (one of person/company required) |
| `--company-id` | str | Company ID (one of person/company required) |
| `--limit` | int (1-1000) | Page size. Omit it to get every row |
| `--offset` | int | Rows to skip, newest first. Works with or without `--limit` |
| `--json` | flag | Output raw JSON |

API: `GET /api/v1/crm/members/{member_type}/{member_id}/lists?limit=&offset=`. Response is a bare list (not paginated envelope). Without `--limit` it holds every list, so no paging is needed. To page, repeat with `--offset` until a page comes back shorter than `--limit`.

#### `ac crm lists add-member <list-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--person-id` | str | Add a person |
| `--company-id` | str | Add a company |
| `--json` | flag | Output raw JSON |

One of `--person-id` or `--company-id` is required. A member already on the
list returns 409.

#### `ac crm lists remove-member <list-id>`
Same flags as `add-member`, plus `--yes` / `-y` to skip the confirmation.

#### `ac crm lists add-members <list-id>`
Bulk-add members with server-side dedup; ids already on the list are
reported as duplicates, not errors.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--member-type` | enum (`person`\|`company`) | yes | Type of members to add |
| `--ids` | str | yes | Comma-separated member IDs |
| `--json` | flag | no | Output raw JSON |

Each id must be a UUID of a live person or company in this org. One unknown id
fails the whole call with 404, and more than 5000 ids fail with 422.

API: `POST /api/v1/crm/lists/{list_id}/members/bulk-add`. Single atomic call.
Always prefer over looping `add-member`.

#### `ac crm lists bulk-remove-members <list-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--member-type` | enum (`person`\|`company`) | yes | Type of members to remove |
| `--ids` | str | yes | Comma-separated member IDs |
| `--yes` | flag | no | Skip confirmation |
| `--json` | flag | no | Output raw JSON |

Single atomic call. Always prefer over looping `remove-member`.

#### `ac crm lists bulk-move-members <list-id>`
Move members from one list to another: adds to the target with server-side
dedup, then removes from the source. Members already on the target are
reported as `duplicate_count` and still removed from the source.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--target-list-id` | str | yes | Destination list ID |
| `--member-type` | enum (`person`\|`company`) | yes | Type of members to move |
| `--ids` | str | yes | Comma-separated member IDs |
| `--yes` | flag | no | Skip confirmation |
| `--json` | flag | no | Output raw JSON |

API: `POST /api/v1/crm/lists/{list_id}/members/bulk-move`. Single call. Always
prefer over composing `add-members` + `bulk-remove-members`.

#### `ac crm lists delete <list-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation |
| `--json` | flag | Output raw JSON |

---

### Import

#### `ac crm import preview`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--file` | path | yes | Path to JSON file to import |
| `--json` | flag | no | Output raw JSON |

Shows a summary of what will be imported (new records, duplicates, errors)
before committing.

#### `ac crm import commit`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--preview-file` | path | yes | JSON file saved from `ac crm import preview --json` |
| `--json` | flag | no | Output raw JSON |

---

### Signals (buying signals)

CRUD on standalone buying-signal records attached to companies/people. Distinct from `ac sequences signals for <recipient-id>` which returns recipient-scoped sales signals from an active sequence.

#### `ac crm signals list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--signal-type` | enum | — | hiring, tech_stack, funding, content, leadership, growth, competitor, compliance, event, news, product, expansion, partnership |
| `--company-id` | str | — | Filter by company |
| `--company-ids` | str | — | Comma-separated company IDs |
| `--person-id` | str | — | Filter by person |
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Offset |
| `--json` | flag | — | Output raw JSON |

#### `ac crm signals get <signal-id>`
| `--json` | flag | Output raw JSON |

#### `ac crm signals create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--signal-type` | enum | yes | See enum above |
| `--description` | str | yes | Signal description |
| `--company-id` | str | one of | Attach to company (exactly one of `--company-id`/`--person-id`) |
| `--person-id` | str | one of | Attach to person |
| `--signal-date` | date | no | YYYY-MM-DD |
| `--source-url` | str | no | Source URL |
| `--snippet` | str | no | Source snippet |
| `--workflow-run-id` | str | no | Originating workflow run |
| `--source-agent` | str | no | `sonar` / `sequences` / `manual` (default `manual`) |
| `--attach-score` | int | no | Relevance score 0-100 |
| `--json` | flag | no | Output raw JSON |

#### `ac crm signals attach <signal-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--company-id` | str | one of | Attach to additional company |
| `--person-id` | str | one of | Attach to additional person |
| `--score` | int | no | Relevance score 0-100 |
| `--json` | flag | no | Output raw JSON |

#### `ac crm signals delete <signal-id>`
| `--yes` | flag | Skip confirmation |
| `--json` | flag | Output raw JSON |

---

### Search & Dashboard

#### `ac crm search <query>`
Searches across companies, contacts, and deals. Returns matching records
from all three domains.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Output raw JSON |

#### `ac crm dashboard`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--period` | int | 30 | Number of days to report on |
| `--json` | flag | off | Output raw JSON |

Shows pipeline metrics: total deals, total value, leads created, messages
sent, and activities completed for the given period.

---

### Engagement Dashboard

#### `ac crm engagement-dashboard`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--period` | int | 30 | Period in days (1-365) |
| `--json` | flag | off | Output raw JSON |

Shows email engagement metrics including emails sent (current and previous period
with change), open rate, click rate, reply rate, bounce rate, email health score
and status, and top clicked links.

---

## Sequences (`ac sequences`)

### Sequences

#### `ac sequences sequences list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--status` | str | None | Filter by sequence status |
| `--json` | flag | off | Raw JSON output |

#### `ac sequences sequences get <sequence-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac sequences sequences create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Sequence name |
| `--description` | str | no | Sequence description |
| `--writing-style-id` | str | no | Writing style to use for AI drafts |
| `--draft-feedback` | str | no | Reviewer feedback that every draft applies. Pass `""` to clear it |
| `--playbook-id` | str | no | Playbook to guide messaging |
| `--crm-list-id` | str | no | CRM list to source recipients from |
| `--skip-non-working-days` / `--no-skip-non-working-days` | flag | no | Roll sends forward off weekends and bank holidays |
| `--auto-enrich` / `--no-auto-enrich` | flag | no | Look up a recipient's missing email, phone or LinkedIn URL before a step that needs it. On by default |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences sequences update <sequence-id>`
Same optional flags as `create`. Only provided fields are updated.

#### `ac sequences sequences delete <sequence-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac sequences sequences launch <sequence-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--workflow-id` | str | yes | Workflow to use for execution |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences sequences pause <sequence-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Pauses a running sequence. No new steps will execute until resumed.

#### `ac sequences sequences resume <sequence-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--workflow-id` | str | yes | Workflow to use for resumed execution |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences sequences duplicate <sequence-id>`
Duplicate a sequence (copies steps + recipients).

#### `ac sequences sequences archive <sequence-id>` / `restore <sequence-id>`
Soft-archive or restore. Archived sequences won't run.

#### `ac sequences sequences impact-preview <sequence-id>`
Preview affected recipients/drafts before deleting steps.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--step-id` | str (repeatable) | yes | Step IDs about to delete |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences sequences bulk-remove-recipients <sequence-id>`
Soft-delete a batch of recipients.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--recipient-id` | str (repeatable) | yes | Recipient IDs to remove |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences sequences classify-step-subtype <instruction>`
Classify a step subtype from instruction text. Returns `{subtype}`.

#### `ac sequences sequences outputs <sequence-id>`
Lists the emails and tasks a sequence made. The output has two tables: Emails (ID, Step, Recipient, Subject) and Tasks (ID, Step). `--json` returns `{emails, tasks}`.

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | flag | off | Raw JSON output |

#### `ac sequences sequences generate-drafts <sequence-id> <step-id>`
Trigger draft generation for a step.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--workflow-id` | str | yes | Workflow under which drafts run |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences sequences for-prospect <prospect-id>`
Lists sequences that include the given prospect (person ID), newest first. Without `--limit` it returns every sequence.

| Flag | Type | Description |
|------|------|-------------|
| `--limit` | int (1-1000) | Page size. Omit it to get every row |
| `--offset` | int | Rows to skip, newest first. Works with or without `--limit` |
| `--json` | flag | Raw JSON output |

---

### Steps

#### `ac sequences steps create <sequence-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--type` | str | yes | Step type (message, delay, task) |
| `--step-order` | int | no | Position in sequence |
| `--message-mode` | str | no | `template` (send the template as written, fill each `{{ }}`) or `instruction` (write from the prompt). Default: `template` when a template is given, else `instruction` |
| `--message-template` | str | no | Email template text |
| `--subject-template` | str | no | Subject of a template step, same `{{ }}` rule. Blank: the AI writes it |
| `--prompt` | str | no | AI prompt for draft generation |
| `--delay-value` | int | no | Delay duration (for delay steps) |
| `--delay-unit` | str | no | Delay unit (days, hours, minutes) |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences steps update <sequence-id> <step-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--message-mode` | str | Switch between `template` and `instruction` |
| `--message-template` | str | Update email template |
| `--subject-template` | str | Update the subject template (`""` clears it) |
| `--prompt` | str | Update AI prompt |
| `--delay-value` | int | Update delay duration |
| `--delay-unit` | str | Update delay unit |
| `--json` | flag | Raw JSON output |

#### `ac sequences steps delete <sequence-id> <step-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac sequences steps reorder <sequence-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--step-ids` | str | yes | Comma-separated step IDs in desired order |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences steps stats <sequence-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Shows execution statistics for each step in the sequence.

---

### Recipients

#### `ac sequences recipients list <sequence-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--status` | str | None | Filter by recipient status |
| `--step-id` | str | None | Filter by current step |
| `--limit` | int (1-1000) | None | Page size. Omit it to get every recipient, however many |
| `--offset` | int | 0 | Recipients to skip, newest first. Works with or without `--limit` |
| `--json` | flag | off | Raw JSON output |

Without `--limit` the response holds every recipient of the sequence. A large sequence gives a large response; use `--limit 200 --offset 0`, then `--offset 200`, and so on, until a page comes back shorter than the limit.

#### `ac sequences recipients add <sequence-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--prospect-ids` / `-p` | str | no | Comma-separated CRM person IDs (mutually exclusive with --crm-list-id and --source). Not Signals ids: use the `--signals-*` options for those |
| `--crm-list-id` | str | no | CRM list ID to source recipients from (mutually exclusive with --prospect-ids and --source) |
| `--source` | str | no | Raw JSON source object (advanced, overrides other options) |
| `--signals-prospect` | str, repeatable | no | A Signals prospect ID (`id` of `ac agentic prospects list`). Adds its top person |
| `--signals-person` | `PROSPECT_ID:PERSON_ID`, repeatable | no | A prospect person (Person ID of `ac agentic prospects people`, `items[].id` in `--json`) |
| `--signals-named` | `PROSPECT_ID:SIGNAL_ID`, repeatable | no | A person a signal names (`items[].signal.id` of `ac agentic prospects signals --json`) |
| `--reenroll` / `--force` | flag | no | Reactivate prospects previously removed/completed/errored in this sequence (ENG-1188). Without it they are reported and skipped. |
| `--yes` / `-y` | flag | no | Skip the confirmation before a Signals save |
| `--json` | flag | no | Raw JSON output |

One of `--prospect-ids`, `--crm-list-id`, `--source` or the `--signals-*` options
is required. Returns `{added, already_active, requires_confirmation}`. Re-adding a
previously-removed/completed/errored prospect lands in `requires_confirmation` and
is only reactivated with `--reenroll` (or by confirming the prompt; `AC_YES=1`
auto-confirms).

The `--signals-*` options take people from the Signals app, which are not CRM
records yet. One call saves them to the CRM, marks each prospect `promoted`
(this cannot be undone), and adds their CRM people, as the web app's Add to
sequence does. Give them alone, with no `--prospect-ids`, `--crm-list-id` or
`--source`; one call takes at most 10 people. The answer adds `signals`, one row
per person with `outcome`: `added`, `already_active`, `requires_confirmation`,
`not_saved` (the CRM save refused the prospect; `reason` says why), `no_person`
(the prospect has no person; nothing is written), `invalid_email` (saved, not
added) or `not_enrolled` (saved, the sequence refused). One refused prospect does
not stop the others. This path never re-adds a previous recipient without
`--reenroll`, even with `AC_YES=1`. A repeat call is safe.

#### `ac sequences recipients history <sequence-id> <recipient-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | flag | off | Raw JSON output |

Returns `{recipient_id, steps, messages, tasks}`. `steps` lists every step of the
sequence with its `status` for this recipient, `skip_reason` for a skipped step, the
template, the AI instructions, and `awaiting_approval_count`: the drafts of the step that wait
for approval across all recipients. A LinkedIn connection request step also has
`connection_status` (`waiting`, `accepted` or `not_accepted`, null when not known) and
`connection_accepted_at`. A request the rep sent by hand reads `accepted` only when the rep's
LinkedIn account is connected and reported the new connection. A `task_created` task step also has
`task_done`: `true` when it has a completed CRM task, `false` when its task is open, cancelled or
deleted, null on every other step. `task_completed_at` is when that task completed. An old step can
be `task_created` while its task is open, so read `task_done` to know if a task step is done.
`messages` is the email thread in date order:
the sent steps and the replies. `tasks` lists the completed task steps that sent no message,
in date order: a CRM task the rep completed (a LinkedIn task, a call, an SMS or a custom task),
with `activity_id`, `activity_type`, `title`, `outcome` and `suggested_message`, or an
automated profile visit, whose task fields are null. Each entry has `step_id` and `completed_at`.

Step `status` values:

| Status | Meaning |
|--------|---------|
| `upcoming` | The step has not started for this recipient |
| `pending` | The step is due and has not run |
| `processing` | The step runs now |
| `waiting_delay` | A delay step is in its delay period |
| `draft_generated` | An email draft waits for approval |
| `draft_approved` | The draft is approved and the send has not finished |
| `sent` | The email is sent |
| `awaiting_task` | A task step waits for its task |
| `task_created` | The rep completed the task of a task step; `task_done` says if the task is still done |
| `completed` | A delay step ended |
| `skipped` | The step was skipped; `skip_reason` holds the reason |
| `failed` | The step failed |

#### `ac sequences recipients remove <sequence-id> <recipient-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

---

### Outbox

#### `ac sequences outbox pending`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--sequence-id` | str | None | Filter by sequence |
| `--step-id` | str | None | Filter by step |
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Raw JSON output |

Lists drafts awaiting approval.

#### `ac sequences outbox sent`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--sequence-id` | str | None | Filter by sequence |
| `--status` | str | None | Filter by delivery status |
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Raw JSON output |

#### `ac sequences outbox step-drafts`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--sequence-id` | str | yes | Sequence ID |
| `--step-id` | str | yes | Step ID |
| `--limit` | int | no | Max results (default: 50) |
| `--offset` | int | no | Skip results (default: 0) |
| `--json` | flag | no | Raw JSON output |

Lists all drafts for a specific step.

#### `ac sequences outbox update-draft <draft-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--subject` | str | New subject line |
| `--body` | str | New email body |
| `--json` | flag | Raw JSON output |

Edits a pending draft and does not send it. The draft is a communication, so the edit goes through the communications route. Give at least one of `--subject` and `--body`.

#### `ac sequences outbox approve <draft-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--subject` | str | Override subject before sending |
| `--body` | str | Override body before sending |
| `--json` | flag | Raw JSON output |

Approves and sends the draft through the communications route, the same approval as `ac crm comms approve`.

#### `ac sequences outbox reject <draft-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--action` | str | yes | What to do next: `regenerate`, `remove_recipient`, `skip_send`, or `manual_edit` |
| `--reason` | str | no | Reason for rejection (used as AI context for regeneration) |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences outbox regenerate <draft-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--instruction` | str | no | Feedback for the new draft |
| `--apply-to-sequence` | flag | no | Also save the feedback on the sequence for every later draft |
| `--apply-to-writing-style` | flag | no | Also rewrite your writing style for this sequence with the feedback, before the drafts regenerate. You must own the style |
| `--scope` | `draft` \| `step` | no | `step` also regenerates every other waiting draft of the same step, and discards any manual edits on those drafts |
| `--json` | flag | no | Raw JSON output |

---

### Inbox

#### `ac sequences inbox list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--status` | str | None | Filter by thread status |
| `--sentiment` | str | None | Filter by sentiment (positive, negative, neutral) |
| `--sequence-id` | str | None | Filter by source sequence |
| `--assigned-to` | str | None | Filter by assigned user ID |
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Raw JSON output |

#### `ac sequences inbox messages <thread-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns all messages in a thread.

#### `ac sequences inbox archive <thread-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac sequences inbox unarchive <thread-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac sequences inbox assign <thread-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--user-id` | str | yes | User ID to assign the thread to |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences inbox snooze <thread-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--until` | str | yes | ISO datetime to snooze until (e.g. 2026-04-01T09:00:00) |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences inbox complete <thread-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Marks the thread as complete.

#### `ac sequences inbox mark-read <thread-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Marks every message of the thread as read by you. Other users keep their own read state.

#### `ac sequences inbox update-status <thread-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--status` | str | yes | New thread status |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences inbox add-tags <thread-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--tags` | str | yes | Comma-separated tags to add |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences inbox remove-tags <thread-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--tags` | str | yes | Comma-separated tags to remove |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences inbox reply <thread-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--body` | str | yes | Reply message body |
| `--json` | flag | no | Raw JSON output |

---

### Battlecards

#### `ac sequences battlecards list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--query` / `-q` | str | None | Search by name or content |
| `--limit` | int | None | Max results |
| `--json` | flag | off | Raw JSON output |

#### `ac sequences battlecards get <battlecard-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac sequences battlecards create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Battlecard name |
| `--description` | str | no | Battlecard description |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences battlecards update <battlecard-id>`
Same optional flags as `create`. Only provided fields are updated.

#### `ac sequences battlecards delete <battlecard-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac sequences battlecards duplicate <battlecard-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Creates a copy of the battlecard.

---

### Playbooks

#### `ac sequences playbooks list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--query` / `-q` | str | None | Search by name or content |
| `--limit` | int | None | Max results |
| `--json` | flag | off | Raw JSON output |

#### `ac sequences playbooks get <playbook-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac sequences playbooks create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Playbook name |
| `--icp-id` | str | no | Target an ideal customer profile; repeat for several profiles |
| `--json` | flag | no | Raw JSON output |

#### `ac sequences playbooks update <playbook-id>`
Same optional flags as `create`. Only provided fields are updated.

#### `ac sequences playbooks delete <playbook-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac sequences playbooks duplicate <playbook-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Creates a copy of the playbook.

---

### Dashboard, Signals & Inbox Count

#### `ac sequences dashboard`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Shows Sequences dashboard statistics (sequences active, emails sent, replies, etc.).

#### `ac sequences signals for <recipient-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns sales signals for a specific recipient.

#### `ac sequences signals recent`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--since-days` | int | 7 | Window in days (clamped server-side to 1-365) |
| `--limit` | int | 20 | Max signals to return (clamped server-side to 1-200) |
| `--json` | flag | | Raw JSON output |

Returns recent sales signals across the organization.

#### `ac sequences inbox-count`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns total inbox thread count.

---


## Inbox (`ac inbox`)

| Command | Flags |
|---|---|
| `ac inbox list` | `--view inbox\|done` · `--owner me\|all\|<user-id>` · `--channel email\|linkedin` (repeat) · `--needs-reply` · `--unread` · `--intent interested\|referral\|out_of_office\|unclear\|not_interested\|opted_out\|none` (repeat) · `--kind message\|connection\|engagement` (repeat) · `--sequence any\|none\|<id>` · `--since <date>` · `--q <text>` · `--limit 1-100` · `--offset` · `--json` |
| `ac inbox messages` | `--view sent\|drafts\|scheduled` (required) · `--owner` · `--channel` · `--limit` · `--offset` · `--json` |
| `ac inbox resolve` | one of `--message-id` · `--comm-id` · `--contact-id` · `--json` |
| `ac inbox show <thread-id>` | `--json` |
| `ac inbox read <thread-id>` / `unread <thread-id>` | `--json` |
| `ac inbox status <thread-id>` | `--status open\|done\|snoozed` · `--until <iso>` (snoozed) · `--json` |
| `ac inbox intent <thread-id>` | `--intent interested\|referral\|out_of_office\|unclear\|not_interested\|opted_out\|none` · `--json` |
| `ac inbox bulk` | `--ids <id>,<id>` · `--action done\|read\|unread` · `--json` |
| `ac inbox reply <thread-id>` | `--channel email\|linkedin` · `--body` · `--subject` · `--cc` · `--bcc` · `--send-at <iso>` (email) · `--json` |
| `ac inbox send` | `--contact-id` · `--channel email\|linkedin` · `--body` · `--subject` (email) · `--cc` · `--bcc` · `--send-at` (email) · `--json` |
| `ac inbox ai-draft <thread-id>` | `--channel email\|linkedin` · `--regenerate` · `--wait` · `--json` |
| `ac inbox ask-to-reply <thread-id>` | `--json` |
| `ac inbox counts` | `--sequence any\|none\|<id>` · `--json` |

## Workflows

### Runs

#### `ac workflows runs create <workflow-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--input` | str | no | JSON string of input parameters. The command refuses a string that is not JSON, and sends no request. |
| `--idempotency-key` | str | no | Idempotency key to prevent duplicate runs. Use 1–255 header-safe ASCII characters. The command refuses an empty flag. |
| `--json` | flag | no | Raw JSON output |

Creates a new workflow run. Returns 202 (accepted) with run ID and status.

#### `ac workflows runs list <workflow-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--include-archived` | flag | off | Include archived runs |
| `--archived-only` | flag | off | Return only archived runs; mutually exclusive with `--include-archived` |
| `--json` | flag | off | Raw JSON output |

#### `ac workflows runs archive <workflow-id> <run-id>...`
| Flag | Type | Description |
|------|------|-------------|
| `--yes`, `-y` | flag | Skip confirmation |
| `--json` | flag | Raw JSON output |

Archives terminal workflow runs. In-flight runs cannot be archived.

#### `ac workflows runs restore <workflow-id> <run-id>...`
| Flag | Type | Description |
|------|------|-------------|
| `--yes`, `-y` | flag | Skip confirmation |
| `--json` | flag | Raw JSON output |

Restores archived workflow runs.

#### `ac workflows runs get <workflow-id> <run-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns run details including status, input, output, and timing.

#### `ac workflows runs logs <workflow-id> <run-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 50 | Max log entries |
| `--offset` | int | 0 | Skip entries |
| `--json` | flag | off | Raw JSON output |

---

### Presets

#### `ac workflows presets list <workflow-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--limit` | int | Page size, 1 to 100 (default: 50) |
| `--offset` | int | Zero-based row offset (default: 0) |
| `--json` | flag | Raw JSON output |

Returns an `items` page with `total`, `limit` and `offset`. Each item carries a
`stats` object with `last_run_at`, `run_count`, `companies_total`,
`signals_total` and `people_total` across all non-archived runs for that preset.

#### `ac workflows presets get <workflow-id> <preset-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac workflows presets create <workflow-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Preset name |
| `--description` | str | no | Preset description |
| `--config` | str | no | JSON string of preset configuration |
| `--json` | flag | no | Raw JSON output |

#### `ac workflows presets update <workflow-id> <preset-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--name` | str | Update preset name |
| `--description` | str | Update description |
| `--config` | str | Update JSON configuration |
| `--json` | flag | Raw JSON output |

#### `ac workflows presets delete <workflow-id> <preset-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

---

### CSV Parse

#### `ac workflows csv-parse <file>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `<file>` | str | yes | Path to CSV file (positional argument) |
| `--json` | flag | no | Raw JSON output |

Parses a CSV file into structured company data via multipart upload. The answer carries `upload_id` (null when the file was not stored, so it cannot start a run), `columns` (each with `header`, `samples` and `use_as`), `counts` (`ready`, `repeats`, `skipped`) and `skipped_rows`; there is no exact name-header rule. File must have .csv extension. A file that lists people (a first and last name, a full name, or an email beside a job title) is refused with a 400; use `csv-parse-people` for it.

#### `ac workflows csv-parse-people <file>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `<file>` | str | yes | Path to a contacts CSV file (positional argument) |
| `--json` | flag | no | Raw JSON output |

Parses a contacts CSV into people rows via multipart upload. Every row comes back with its 1-based `row`, the `full_name` (joined from a first and last name when the file splits it), `email`, `linkedin_url`, `title`, `company_name` and `domain` (the domain column, else the website, else the work email host; a free-mail host is never a company). A file that lists companies is refused with a 400. The answer carries the same `upload_id`, `columns`, `counts` and `skipped_rows` as `csv-parse`.

#### `ac workflows csv-check`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--upload-id` | str | yes | Upload id from `csv-parse` or `csv-parse-people` |
| `--kind` | str | yes | `companies` or `people` |
| `--map` | str, repeatable | no | Column to target, as `Header=target` (split at the last `=`) |
| `--skip` | str, repeatable | no | Header to leave unused. Naming a header in `--map` and `--skip` exits 2 |
| `--json` | flag | no | Raw JSON output |

Counts the ready, repeated and skipped rows a mapping gives, with no model call. Another organization's upload returns 404; an unknown header or target returns 400.

---

### Run Companies

Manage companies discovered by workflow runs.

#### `ac workflows run-companies list <workflow-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--include-in-crm` | flag | off | Include companies already added to CRM |
| `--sort-by` | str | -- | Sort column: `discovered_at` (newest first) or `lead_score` (highest first) |
| `--approved` / `--unapproved` | flag | -- | Actioned filter: `--unapproved` hides rows whose linked CRM company was actioned; `--approved` shows only actioned rows |
| `--min-lead-score` | float | -- | Relevance floor (0-10): hide companies whose merged lead score is below this value; unscored companies stay visible |
| `--json` | flag | off | Raw JSON output |

Lists deduplicated companies discovered across all runs of a workflow.

#### `ac workflows run-companies list-by-run <workflow-id> <run-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Lists companies from a specific run (no deduplication).

#### `ac workflows run-companies add-to-crm <workflow-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--company-ids` | str | yes | Comma-separated workflow company IDs |
| `--json` | flag | no | Raw JSON output |

Adds workflow-discovered companies to CRM.

#### `ac workflows run-companies crm-count <workflow-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns count of companies added to CRM for this workflow.

#### `ac workflows run-companies delete <workflow-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--company-ids` | str | yes | Comma-separated workflow company IDs |
| `--yes` | flag | no | Skip confirmation prompt |
| `--json` | flag | no | Raw JSON output |

---

### Run People

Manage people discovered by workflow runs.

#### `ac workflows run-people list <workflow-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--include-in-crm` | flag | off | Include people already added to CRM |
| `--json` | flag | off | Raw JSON output |

Lists deduplicated people discovered across all runs of a workflow. Text output
summarizes the available title, location, and source facets; JSON includes the
complete workflow-wide `filter_options` object.

#### `ac workflows run-people list-by-run <workflow-id> <run-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Lists people from a specific run (no deduplication).

#### `ac workflows run-people company-match-preview <workflow-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--person-ids` | str | yes | Comma-separated workflow person IDs |
| `--json` | flag | no | Raw JSON output |

Previews company matches for the specified people. Shows match source, type, and people without company info.

#### `ac workflows run-people company-search <workflow-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--query` / `-q` | str | no | Search query (default: empty) |
| `--json` | flag | no | Raw JSON output |

Searches CRM and Sonar (legacy) companies by name.

#### `ac workflows run-people add-to-crm <workflow-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--person-ids` | str | yes | Comma-separated workflow person IDs |
| `--overrides-file` | str | no | Path to JSON file with company overrides |
| `--json` | flag | no | Raw JSON output |

Adds workflow-discovered people to CRM. Optionally provide company overrides for matching.

#### `ac workflows run-people crm-count <workflow-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns count of people added to CRM for this workflow.

#### `ac workflows run-people delete <workflow-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--person-ids` | str | yes | Comma-separated workflow person IDs |
| `--yes` | flag | no | Skip confirmation prompt |
| `--json` | flag | no | Raw JSON output |

---

## Admin

All admin commands require super admin authentication.

### Users

#### `ac admin users list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--query`, `-q` | str | None | Filter by name or email |
| `--sort` | str | None | Sort field |
| `--order` | str | None | Sort order (asc/desc) |
| `--page` | int | 1 | Page number (1 or more) |
| `--page-size` | int | 50 | Results per page (1 or more) |
| `--copilots` | flag | off | List only copilots, superadmins included |
| `--json` | flag | off | Raw JSON output |

#### `ac admin users get <user-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac admin users organizations <user-id>`
Lists every organisation the user belongs to: role, current marker, subscription status and plan. The current organisation comes first.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output (adds onboarding status and suspension time) |

#### `ac admin users create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email` | str | yes | User email |
| `--password` | str | yes | User password |
| `--full-name` | str | no | Full name |
| `--json` | flag | no | Raw JSON output |

#### `ac admin users update <user-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--full-name` | str | no | Update full name |
| `--is-superadmin` | flag | no | Grant super admin privileges |
| `--copilot/--no-copilot` | flag | no | Mark or unmark the user as an AgencyCore copilot. Unmarking is refused while the user holds a seat |
| `--json` | flag | no | Raw JSON output |

#### `ac admin users delete <user-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac admin users auth-search`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email` | str | yes | Email to search in auth provider |
| `--json` | flag | no | Raw JSON output |

#### `ac admin users search`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email` | str | yes | Email to search in application database |
| `--json` | flag | no | Raw JSON output |

#### `ac admin users reset-password <user-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac admin users require-tos-resign <user-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac admin users impersonate <user-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Switches to the specified user's session. All subsequent commands run as that user.

#### `ac admin users exit-impersonation`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns to the original super admin session.

#### `ac admin users generate-link <user-id>`
No flags. Prints the impersonation link.

#### `ac admin users impersonation-status`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--session-id` | str | yes | Impersonation session ID |
| `--json` | flag | no | Raw JSON output |

Inspect state of a specific impersonation session (active, target user, expires-at).

#### `ac admin users impersonation-end`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--session-id` | str | yes | Impersonation session ID |
| `--json` | flag | no | Raw JSON output |

End an active impersonation session by ID. Companion to `exit-impersonation` (which ends the current process's session).

---

### Admin CRM (destructive)

Super admin only. Bypasses soft-delete; unrecoverable. Refuse without explicit instruction.

#### `ac admin crm hard-delete-company <company-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation |
| `--json` | flag | Raw JSON output |

#### `ac admin crm hard-delete-person <person-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation |
| `--json` | flag | Raw JSON output |

---

### Agency Matching (read-only except the paid model calls)

Super admin only. The responses hold CRM data of more than one agency. `scan-website`, `scan-websites` and `collaboration` start paid page fetches or model calls, so ask before you run them.

#### `ac admin matching agencies`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--include-demo` | flag | false | Include demo organisations |
| `--w-market`, `--w-searches`, `--w-geography`, `--w-services`, `--w-size`, `--w-accounts` | float | 0.25 / 0.1 / 0.15 / 0.25 / 0.15 / 0.1 | Factor weights (0 to 1) for the best matches |
| `--json` | flag | | Raw JSON output |

#### `ac admin matching algorithm`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | flag | | Raw JSON output |

Shows the factors, their sources, the default weights, the competitor rule, the client size tiers, the service tags and what the matching leaves out.

#### `ac admin matching collaboration <org-a> <org-b>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | flag | | Raw JSON output |

Paid: the first call for a pair runs one model call. Shows three to five points, written by a model, on how the two agencies could work together: joint pitches, referrals, delivery for each other's clients or overflow work. Each point starts with the way of working. The note is cached for each pair until a profile, scan or tag changes.

#### `ac admin matching profile <org-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | flag | | Raw JSON output |

Shows the Company profile of an agency as its Memory page shows it: the Markdown and its gaps. It does not act as the agency.

#### `ac admin matching pairs`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--include-demo` | flag | false | Include demo organisations |
| `--w-market`, `--w-searches`, `--w-geography`, `--w-services`, `--w-size`, `--w-accounts` | float | 0.25 / 0.1 / 0.15 / 0.25 / 0.15 / 0.1 | Factor weights (0 to 1) |
| `--json` | flag | | Raw JSON output |

#### `ac admin matching agency <org-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--include-demo` | flag | false | Rank demo organisations too |
| `--lens` | str | "complementary" | Sort order: `complementary` or `similar` |
| `--w-market` | float | 0.25 | Weight of market overlap (0 to 1) |
| `--w-geography` | float | 0.15 | Weight of geography overlap (0 to 1) |
| `--w-services` | float | 0.25 | Weight of the service factor (0 to 1) |
| `--w-accounts` | float | 0.1 | Weight of shared CRM accounts (0 to 1) |
| `--w-size` | float | 0.15 | Weight of client size fit (0 to 1) |
| `--w-searches` | float | 0.1 | Weight of same search targets (0 to 1) |
| `--json` | flag | | Raw JSON output |

#### `ac admin matching scan-website <org-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | flag | | Raw JSON output |

Starts a scan of the homepage of one agency (a paid page fetch and model call that runs on the server), then waits for the result. The result is kept for 30 days.

#### `ac admin matching scan-status <org-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | flag | | Raw JSON output |

Shows the status of the last scan (`none`, `pending`, `scanned`, `empty`, `failed`) and what it found.

#### `ac admin matching scan-websites`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--include-demo` | flag | false | Scan demo organisations too |
| `--json` | flag | | Raw JSON output |

Lists the agencies, starts a scan for each one that has a website, then waits for every result.

#### `ac admin matching pair <org-a> <org-b>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--lens` | str | "complementary" | `complementary` or `similar` |
| `--w-market`, `--w-searches`, `--w-geography`, `--w-services`, `--w-size`, `--w-accounts` | float | 0.25 / 0.1 / 0.15 / 0.25 / 0.15 / 0.1 | Factor weights (0 to 1) |
| `--json` | flag | | Raw JSON output |

---

### Organizations

#### `ac admin orgs list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--query` | str | None | Filter by name or slug |
| `--sort` | str | "created_at" | Sort field |
| `--order` | str | "desc" | Sort order (asc/desc) |
| `--limit` | int | 50 | Results per page |
| `--offset` | int | 0 | Row offset |
| `--json` | flag | off | Raw JSON output |

#### `ac admin orgs get <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac admin orgs create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Organization name |
| `--icps-file` | path | no | JSON file with an array of named ICPs (`name`, `description`, `country_codes`, optional UUID `id`) |
| `--json` | flag | no | Raw JSON output |

#### `ac admin orgs update <org-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | no | Update organization name |
| `--logo-url` | str | no | Organization logo URL |
| `--target-customers` | str | no | Legacy single-profile targeting prose. Use `--icps-file` for named ICPs |
| `--target-locations` | str | no | Comma-separated ISO 3166-1 alpha-2 country codes (`GB,IE`). An empty string clears the list |
| `--icps-file` | path | no | JSON file with an array of named ICPs (`name`, `description`, `country_codes`, optional UUID `id`). Use `[]` to clear |
| `--comped/--no-comped` | flag | no | Set or clear the comped flag. A comped organization is never billed, and `activate-billing` refuses it |
| `--prospect-emails-per-day` | int | no | Prospect emails one mailbox sends per UTC day (default 30). `0` stops every prospect email |
| `--clear-prospect-emails-per-day` | flag | no | Return the prospect email cap to the platform default. Not with `--prospect-emails-per-day` |
| `--json` | flag | no | Raw JSON output |

#### `ac admin orgs delete <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac admin orgs members <org-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--page` | int | 1 | Page number |
| `--page-size` | int | 50 | Results per page |
| `--json` | flag | off | Raw JSON output |

#### `ac admin orgs add-member <org-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--user-id` | str | yes | User ID to add |
| `--role` | str | no | Member role (e.g. admin, member) |
| `--json` | flag | no | Raw JSON output |

#### `ac admin orgs create-user <org-id>`
Creates a user and adds them to an active organisation.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email` | str | yes | Email of the new user |
| `--first-name` | str | yes | First name |
| `--last-name` | str | yes | Last name |
| `--role` | str | no | Member role. The API uses `member` |
| `--job-title` | str | no | Job title |
| `--send-email/--no-send-email` | flag | no | Send the welcome email (default: send) |
| `--return-link` | flag | no | Print a set-password link (valid for one hour). No welcome email is sent with this flag |
| `--json` | flag | no | Raw JSON output |

#### `ac admin orgs update-member <org-id> <user-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--role` | str | yes | New role for the member |
| `--json` | flag | no | Raw JSON output |

#### `ac admin orgs remove-member <org-id> <user-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac admin orgs transfer-ownership <org-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--new-owner-id` | str | yes | User ID of the new owner |
| `--yes` | flag | no | Skip confirmation prompt |
| `--json` | flag | no | Raw JSON output |

#### `ac admin orgs suspend <org-id>`
Suspends the organisation: members are blocked from the app except billing, so they can pay their way back in. A non-payment suspension lifts automatically when the subscription returns to active.
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--reason` | str | yes | One of `trial_expired`, `non_payment`, `misconduct` |
| `--yes` | flag | no | Skip confirmation prompt |
| `--json` | flag | no | Raw JSON output |

#### `ac admin orgs unsuspend <org-id>`
Lifts a suspension and restores member access.
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--yes` | flag | no | Skip confirmation prompt |
| `--json` | flag | no | Raw JSON output |

### Copilots

A copilot is a user with the copilot flag. A seat is a membership with the role `copilot`, one per customer organization.

#### `ac admin copilots list`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac admin copilots assign <user-id> <org-id>`
Gives the user a copilot seat in the organization. Answers 400 when the user is not flagged as a copilot or already holds a membership there.
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac admin copilots unassign <user-id> <org-id>`
Removes a copilot seat from the organization. Answers 400 when the membership does not carry the copilot role.
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

---

### Queues

#### `ac admin queues health`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns overall health status of all queues.

#### `ac admin queues stats`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns aggregate statistics across all queues.

#### `ac admin queues queue-stats <queue-name>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns statistics for a specific queue.

#### `ac admin queues metrics`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns performance metrics for all queues.

#### `ac admin queues send-to-sentry`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Sends current queue errors to Sentry for monitoring.

#### `ac admin queues job-performance <job-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns performance metrics for a specific job.

---

### Onboarding

#### `ac admin onboarding create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email` | str | yes | User email |
| `--first-name` | str | yes | First name |
| `--last-name` | str | yes | Last name |
| `--org-name` | str | yes | Organization name |
| `--website-url` | str | no | Organization website URL |
| `--country` | str | no | Country code (e.g. US) |
| `--timezone` | str | no | Timezone (e.g. America/New_York) |
| `--locale` | str | no | Locale (e.g. en) |
| `--currency` | str | no | Currency code (e.g. USD) |
| `--job-title` | str | no | Job title |
| `--bio` | str | no | Short biography |
| `--user-website` | str | no | Personal website URL |
| `--logo-url` | str | no | Organization logo URL |
| `--linkedin` | str | no | LinkedIn profile URL |
| `--contact-number` | str | no | Phone number |
| `--contact-email` | str | no | Alternative contact email |
| `--description` | str | no | Organization description |
| `--products-services` | str | no | Products and services offered |
| `--calendly-url` | str | no | Calendly scheduling URL |
| `--show-calendly/--no-show-calendly` | flag | no | Show Calendly widget |
| `--comped` | flag | no | Mark the organization comped: the setup wizard has no card step and the organization is never billed |
| `--json` | flag | no | Raw JSON output |

#### `ac admin onboarding list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--status` | str | None | Filter by onboarding status (setup/pending/active) |
| `--query` | str | None | Search by name or email |
| `--page` | int | 1 | Page number |
| `--page-size` | int | 25 | Results per page |
| `--json` | flag | off | Raw JSON output |

#### `ac admin onboarding get <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac admin onboarding delete <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac admin onboarding send-link <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--send-email` | flag | Send the onboarding link via email |
| `--json` | flag | Raw JSON output |

#### `ac admin onboarding impersonate <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Switches to the onboarding organization's context for testing.

#### `ac admin onboarding end-impersonation <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns to the original super admin session.

#### `ac admin onboarding activate <org-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--send-password-reset/--no-send-password-reset` | flag | True | Send (or don't send) a password reset email on activation |
| `--json` | flag | off | Raw JSON output |

#### `ac admin onboarding deactivate <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac admin onboarding update-config <org-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--show-calendly/--no-show-calendly` | flag | Show/hide Calendly widget in onboarding |
| `--calendly-url` | str | Calendly scheduling URL |
| `--json` | flag | Raw JSON output |

#### `ac admin onboarding get-settings`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns current onboarding settings.

#### `ac admin onboarding update-settings`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--terms-html` | str | no | HTML content for terms and conditions |
| `--calendly-url` | str | no | Calendly scheduling URL |
| `--calendly-enabled/--no-calendly-enabled` | flag | no | Enable/disable Calendly integration |
| `--copilot-display-label` | str | no | The label a customer sees for a member whose role is copilot (default Copilot) |
| `--copilot-account-limit` | int | no | The number of organizations one copilot is expected to hold, 1 or more (default 10) |
| `--framework-template-file` | path | no | Markdown file with the approval framework template a new organization receives as its first draft |
| `--json` | flag | no | Raw JSON output |

---

### App Usage

#### `ac admin app-usage summary`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format, e.g. 2026-01-01) |
| `--end-date` | str | None | End date (ISO format, e.g. 2026-03-23) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

#### `ac admin app-usage users`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--sort` | str | None | Sort field (e.g. total_actions) |
| `--order` | str | None | Sort order (asc/desc) |
| `--limit` | int | 50 | Results per page |
| `--offset` | int | 0 | Row offset |
| `--search` | str | None | Search by user name or email |
| `--json` | flag | off | Raw JSON output |

#### `ac admin app-usage user <user-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

---

### AI Usage

#### `ac admin ai-usage summary`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format, e.g. 2026-01-01) |
| `--end-date` | str | None | End date (ISO format, e.g. 2026-03-23) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

#### `ac admin ai-usage users`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--sort` | str | None | Sort field (e.g. total_tokens, total_cost) |
| `--order` | str | None | Sort order (asc/desc) |
| `--page` | int | 1 | Page number |
| `--page-size` | int | 50 | Results per page |
| `--search` | str | None | Search by user name or email |
| `--json` | flag | off | Raw JSON output |

#### `ac admin ai-usage user <user-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

#### `ac admin ai-usage by-model`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

#### `ac admin ai-usage by-workflow`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

#### `ac admin ai-usage by-app`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

#### `ac admin ai-usage details`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Offset for pagination |
| `--model-id` | str | None | Filter by AI model ID |
| `--user-id` | str | None | Filter by user ID |
| `--workflow-run-id` | str | None | Filter by workflow run ID |
| `--json` | flag | off | Raw JSON output |

---

### Platform Activity

#### `ac admin platform-activity summary`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

#### `ac admin platform-activity users`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--sort` | str | None | Sort field (e.g. total_events) |
| `--order` | str | None | Sort order (asc/desc) |
| `--limit` | int | 50 | Results per page |
| `--offset` | int | 0 | Row offset |
| `--query` | str | None | Search by user name or email |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

#### `ac admin platform-activity user <user-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (ISO format) |
| `--end-date` | str | None | End date (ISO format) |
| `--org-id` | str | None | Filter by organization |
| `--json` | flag | off | Raw JSON output |

---

### Searches: Sonar (legacy) and Headhunter (legacy)

Cross-org search analytics for super admins. **PII is stripped from every response**: people rows omit `full_name`, `email`, `linkedin_url`, `avatar_url`, `summary`, `experience_history`, and city-level location; only role, country, skills, and quality scores remain. `trigger_data` on runs is recursively sanitized to drop any keys matching name/email/phone/linkedin patterns. The raw `output_data` blob is never returned.

#### `ac admin searches summary`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | 30d ago | Start date (ISO format) |
| `--end-date` | str | today | End date (ISO format) |
| `--source` | str | both | Filter by `sonar`, `headhunter`, or `both` |
| `--org-id` | list[str] | None | Filter by org ID (repeatable for multi-value) |
| `--user-id` | list[str] | None | Filter by user ID (repeatable for multi-value) |
| `--json` | flag | off | Raw JSON output |

Returns total runs, completed/failed counts, success rate, total companies/people discovered, average lead/relevance scores, daily breakdown, and per-source totals with previous-period change percentages.

#### `ac admin searches runs`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | 30d ago | Start date (ISO format) |
| `--end-date` | str | today | End date (ISO format) |
| `--source` | str | both | `sonar`, `headhunter`, or `both` |
| `--org-id` | list[str] | None | Org filter (repeatable) |
| `--user-id` | list[str] | None | User filter (repeatable) |
| `--status` | str | None | `pending`, `running`, `completed`, `failed` |
| `-q`, `--query` | str | None | Substring match against sanitized trigger_data |
| `--limit` | int | 25 | Results per page (max 100) |
| `--offset` | int | 0 | Row offset |
| `--all` | flag | off | Walk every page (limit 100). Implies `--json`. Capped at 50,000 items. |
| `--json` | flag | off | Raw JSON output |

#### `ac admin searches run <run-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output (includes `snapshot_definition`) |

Returns one workflow run with org/user/source context, sanitized trigger_data, status, duration, and discovered company/people counts. Raises `404` (exit 3) if the run does not exist or is not a Sonar (legacy) or Headhunter (legacy) run.

#### `ac admin searches companies`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | 30d ago | Start date (ISO format) |
| `--end-date` | str | today | End date (ISO format) |
| `--source` | str | both | `sonar`, `headhunter`, or `both` |
| `--org-id` | list[str] | None | Org filter (repeatable) |
| `--user-id` | list[str] | None | User filter (repeatable) |
| `-q`, `--query` | str | None | ILIKE match on `name` or `website` |
| `--limit` | int | 25 | Results per page (max 100) |
| `--offset` | int | 0 | Row offset |
| `--all` | flag | off | Walk every page. Capped at 50,000 items. |
| `--json` | flag | off | Raw JSON output |

Returns firmographics, lead score, sales signals, country, and discovery timing. Omits `linkedin_url` and `crm_company_id` (cross-tenant linkage).

#### `ac admin searches people`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | 30d ago | Start date (ISO format) |
| `--end-date` | str | today | End date (ISO format) |
| `--source` | str | headhunter | Sonar (legacy) produces no people, so the default is `headhunter`. Pass `both` to include sonar (returns headhunter rows only). `sonar` returns empty. |
| `--org-id` | list[str] | None | Org filter (repeatable) |
| `--user-id` | list[str] | None | User filter (repeatable) |
| `--limit` | int | 25 | Results per page (max 100) |
| `--offset` | int | 0 | Row offset |
| `--all` | flag | off | Walk every page. Capped at 50,000 items. |
| `--json` | flag | off | Raw JSON output |

De-identified rows: `current_title`, `current_company_text`, `country`, `skills`, `languages`, `relevance_score`, `email_score` (the integer 0–100, not the email address), `email_source` (provider name only). Use this endpoint for cohort and distribution analysis, not per-record review.

---

### Legal Documents

#### `ac admin legal-docs list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--document-type` | str | None | Filter by document type (e.g. terms_of_service, privacy_policy) |
| `--json` | flag | off | Raw JSON output |

#### `ac admin legal-docs get <document-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns all fields including content_html.

#### `ac admin legal-docs create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--document-type` | str | yes | Document type (e.g. terms_of_service, privacy_policy) |
| `--version` | str | yes | Document version (e.g. "1.0") |
| `--title` | str | yes | Document title |
| `--content-html` | str | no | HTML content of the document |
| `--json` | flag | no | Raw JSON output |

#### `ac admin legal-docs update <document-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--title` | str | Update document title |
| `--content-html` | str | Update HTML content |
| `--json` | flag | Raw JSON output |

At least one of `--title` or `--content-html` is required.

#### `ac admin legal-docs delete <document-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac admin legal-docs set-current <document-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Sets this document as the current version for its document type.

---

### Analytics Overview

#### `ac admin analytics-overview`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--start-date` | str | None | Start date (YYYY-MM-DD) |
| `--end-date` | str | None | End date (YYYY-MM-DD) |
| `--org-id` | str | None | Filter by organization ID |
| `--json` | flag | off | Raw JSON output |

Shows unified analytics summary: daily averages (AI requests, app runs, platform events), active user rate, AI cost with change, app usage with change, and platform activity with change.

---

### Cache Stats

#### `ac admin cache-stats`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Shows application cache hit/miss statistics.

---

### Subscriptions

#### `ac admin subscriptions list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--org-id` | str | — | Filter by organization |
| `--status` | str | — | Filter by status |
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Raw JSON output |

#### `ac admin subscriptions get <subscription-id>` / `delete <subscription-id> [--yes]`
Standard get/delete. `get` includes the dunning fields (decline/advice codes, attempt count, next retry, live Stripe amount) and manual reminder tracking.

#### `ac admin subscriptions create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | yes | Organization ID |
| `--plan-id` | str | yes | Plan ID |
| `--billing-period` | str | yes | `monthly` or `annual` |
| `--billing-mode` | str | no | `stripe` (default) or `manual` (no Stripe object, admin-set status) |
| `--started-at` | ISO date | yes | Start date |
| `--status` | str | no | Initial status |
| `--ended-at` | ISO date | no | End date |
| `--trial-ends-at` | ISO date | no | Trial end date |
| `--custom-price-cents` | int | no | Per-org NET price in cents (off-catalogue); Stripe adds VAT |
| `--currency` | str | no | Price currency (default gbp) |
| `--coupon` | str | no | Stripe coupon id |
| `--json` | flag | no | Raw JSON output |

#### `ac admin subscriptions update <subscription-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--plan-id` | str | no | Plan ID |
| `--billing-period` | str | no | `monthly` or `annual` |
| `--billing-mode` | str | no | `stripe` or `manual` (rejected when the sub is Stripe-linked) |
| `--started-at` | ISO date | no | Start date |
| `--ended-at` | ISO date | no | End date |
| `--trial-ends-at` | ISO date | no | Trial end date |
| `--custom-price-cents` | int | no | Per-org NET price in cents (off-catalogue); Stripe adds VAT |
| `--clear-custom-price` | flag | no | Remove the custom price so the plan price applies. Not with `--custom-price-cents` |
| `--currency` | str | no | Price currency |
| `--coupon` | str | no | Stripe coupon id |
| `--json` | flag | no | Raw JSON output |

`status` (webhook-authoritative) and the Stripe ids (system-managed) are not settable here. The Stripe ids are also not settable on `create`.

#### `ac admin subscriptions pause <subscription-id> [--yes]` / `resume <subscription-id> [--yes]`

Pause stops Stripe collection (held invoices voided); resume returns billing to the normal cycle.

#### `ac admin subscriptions switch-comped <subscription-id> [--yes]`

Cancels Stripe billing immediately and comps the org: full access, never billed, excluded from worklists and auto-suspend.

#### `ac admin subscriptions send-reminder <subscription-id> [--yes]`

Emails the account owner the hosted invoice link for an overdue payment and records the send. Requires the subscription to be in `past_due`, `unpaid`, or `incomplete` status and to have a hosted invoice link available; errors otherwise.

#### `ac admin subscriptions activate-billing <subscription-id> [--yes]`
One action grants the org account access AND starts billing off-session (charges the first period now). On success the subscription is `active`; if the charge needs authentication it stays `incomplete` and the customer is emailed the hosted payment link. `--json` returns the updated subscription.

#### `ac admin subscriptions send-card-link <subscription-id> [--email] [--yes]`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email` | flag | no | Email the link to the account owner (asks for confirmation) |
| `--yes` / `-y` | flag | no | Skip the confirmation for `--email` |
| `--json` | flag | no | Return `url`, `expires_at`, `email_sent` and `sent_to` as raw JSON |

Creates a 24 hour link to a Stripe-hosted page where the customer saves a card, for an org that has no card on file. The customer does not sign in. Each call creates a new link. `url` is empty when the email went out. Refuses a `manual` subscription and a comped org (400). Once `subscriptions get` shows Card On File as true, run `activate-billing`. If the email fails, the link is printed for copying.

#### `ac admin subscriptions link <subscription-id> [--yes]`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--stripe-subscription-id` / `--sid` | str | yes | Existing Stripe subscription id to link |
| `--json` | flag | no | Return the updated subscription as raw JSON |

Binds the local subscription to an existing Stripe subscription. Unlike `activate-billing`, linking never creates a Stripe object and never charges: it adopts the live Stripe status and stamps `organization_id` / `subscription_id` into the Stripe subscription's metadata. Safeguards: refuses a `manual` subscription (400), blocks a Stripe sub already linked to another local row or owned by a different customer (409), and is idempotent (re-linking the same pair is a no-op). `--json` returns the updated subscription.

#### `ac admin subscriptions unlink <subscription-id> [--yes]`
Clears the local Stripe link (`stripe_subscription_id`) only; the Stripe subscription itself is left running (unlink is not cancel). Idempotent when already unlinked. `--json` returns the updated subscription.

#### `ac admin subscriptions worklists [--json]`
Revenue-leakage guard: the awaiting-activation queue plus the stuck / needs-attention bucket (`activation_stuck`, `no_plan_assigned`, `unbilled_access`).

---

### Billing

#### `ac admin billing stripe-subscriptions [--limit 50] [--offset 0] [--json]`
Lists live Stripe subscriptions cross-referenced with local rows. Each entry carries `plan_name` (resolved from the catalogue), `interval`, `current_period_start` / `current_period_end` (the next bill date), `cancel_at_period_end`, `created`, and `total_paid` (lifetime charges for that subscription, minor units), plus `linked_local_subscription_id` (or `is_orphan: true` when no local row references it) and a `broken_links` list of local rows whose `stripe_subscription_id` no longer exists in Stripe. The Stripe list is paginated via `--limit` / `--offset`; `total_paid` is per-subscription lifetime but only computed for rows on the returned page, and the `broken_links` set is always complete. Use it to find the orphaned Stripe subscription id to pass to `ac admin subscriptions link`.

#### `ac admin billing refund <charge-id> [--amount-cents N] [--reason duplicate|fraudulent|requested_by_customer] [--yes]`
Refunds a Stripe charge, fully or partially (`--amount-cents`), with an optional Stripe reason. Requires `--yes` (or `AC_YES=1`) to skip the confirmation prompt; the action is admin-audited.

#### `ac admin billing import-stripe-products [--yes] [--json]`
Imports active Stripe products and their recurring prices into the `subscription_plans` catalogue. Idempotent: each active product with a recurring price is matched to a plan by `stripe_product_id` (prices and name updated in place) or created as a new plan with a derived unique slug; products with no recurring price are skipped. Returns `imported` / `updated` / `skipped` counts plus a `messages` list (e.g. a product missing a monthly or annual price defaults it to 0). Requires `--yes` (or `AC_YES=1`) to skip the confirmation prompt. Use when plans were configured in the Stripe dashboard rather than via `subscription-plans create`.

#### `ac admin billing top-up`
Charges a credit top-up to the organization's saved payment method: the credits at GBP 0.01 each, with tax on top. The credits land when Stripe reports the invoice paid and count in the current credit period only. A declined card exits 6 (`top_up_payment_failed`) and voids the invoice; no card on file or an organization whose subscription is not in GBP exits 5.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | yes | Organization ID |
| `--credits` | int | yes | Credits to add, 100 to 1,000,000 |
| `--request-id` | UUID | no | Keys the Stripe calls. A new one per run by default, printed before the charge; pass the same one to retry without a second charge |
| `--yes` | flag | no | Skip the price confirmation |
| `--json` | flag | no | Raw JSON output (`invoice_id`, `status`, `credits`, `amount_pence`, `total_pence`, `currency`) |

#### `ac admin billing credit-usage`
Lists the credit balance of every organization in its current period, most used first.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--attention` | flag | no | Only organizations at 80 percent of their credits or more (`warning` or `exhausted`) |
| `--json` | flag | no | Raw JSON output (`organizations`, each with `allowance`, `top_ups`, `spent`, `balance`, `used_percent`, `state`, `can_top_up`; and `unread_count`, the organizations whose balance did not load) |

---

### Subscription Plans

#### `ac admin subscription-plans list`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac admin subscription-plans get <plan-id>` / `delete <plan-id> [--yes]`
Standard get/delete.

#### `ac admin subscription-plans create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--slug` | str | yes | Plan slug |
| `--name` | str | yes | Plan display name |
| `--monthly-price-cents` | int | yes | Monthly price in cents |
| `--annual-price-cents` | int | yes | Annual price in cents |
| `--description` | str | no | Plan description |
| `--features` | JSON object | no | Typed template: `{"keys":[...],"credits_monthly":N,"limits":{"seats":N,"email_sends_per_day":N}}`. Any other field or key is refused. |
| `--active/--inactive` | flag | no | Active state |
| `--json` | flag | no | Raw JSON output |

#### `ac admin subscription-plans update <plan-id>`
Same flags as `create` (all optional). A given `--features` replaces the stored template whole.

#### `ac admin subscription-plans reprice-subscriptions <plan-id>`
Moves each live Stripe subscription of the plan that pays `--from-price-cents` on `--period`, has no custom price and is not cancelling, to the current plan price. The new price bills from each subscription's next renewal, with no proration. Returns `moved` and `failed`.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--period` | `monthly` \| `annual` | yes | The billing period whose subscriptions move |
| `--from-price-cents` | int ≥ 0 | yes | The old price, net of tax. Only subscriptions at this price move |
| `--yes`, `-y` | flag | no | Skip the confirmation prompt |
| `--json` | flag | no | Raw JSON output |

### Entitlement Grants

#### `ac admin entitlement-grants list`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | yes | Organization ID |
| `--json` | flag | no | Raw JSON output (`grants` plus the resolved `snapshot`, which carries `enforced` and `seats_used`) |

#### `ac admin entitlement-grants create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | yes | Organization ID |
| `--key` | str | yes | Commercial key: `crm`, `companies`, `people`, `signals`, `sequences`, `outreach`, `chat`, `mcp`, `inbox`, `agent_builder`, `network`, `analytics` |
| `--source` | str | yes | `plan_addon`, `trial` or `comp` |
| `--mode` | str | no | `grant` (default) or `revoke` |
| `--expires-at` | ISO 8601 | conditional | Instant with a timezone, later than now. Required when `--source trial` |
| `--json` | flag | no | Raw JSON output |

#### `ac admin entitlement-grants delete <grant-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | yes | Organization ID |
| `--yes` | flag | no | Skip confirmation |
| `--json` | flag | no | Raw JSON output |

### Limit Overrides

Per-organization values of the numeric plan limits (super admin). Only `email_sends_per_day`, the
organization daily email cap, takes an override today.

#### `ac admin limit-overrides list`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | yes | Organization ID |
| `--json` | flag | no | Raw JSON output (`overrides`, `plan_limits`, and the resolved `limits`) |

#### `ac admin limit-overrides set`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | yes | Organization ID |
| `--value` | int | yes | The limit for this organization, 0 or more. 0 refuses every send |
| `--limit` | str | no | `email_sends_per_day` (default) |
| `--json` | flag | no | Raw JSON output |

#### `ac admin limit-overrides clear`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | yes | Organization ID |
| `--limit` | str | no | `email_sends_per_day` (default) |
| `--yes` | flag | no | Skip confirmation |
| `--json` | flag | no | Raw JSON output |

---

### Credit Prices

The platform price book (super admin). A price is never changed in place: `create` adds the next
version of an action key. There is no update and no delete command.

#### `ac admin credit-prices list`
Calls `GET /api/v1/admin/credit-prices`. Prints Action, Unit, Credits, Minimum, Version and Effective from.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--action-key` | str | no | Show one action key, for example `people.search` |
| `--all-versions` | flag | no | Show every version. Without it the list shows the latest version of each key |
| `--json` | flag | no | Raw JSON output |

#### `ac admin credit-prices create`
Calls `POST /api/v1/admin/credit-prices`. Prints `Created {action_key} version {version}: {credits} credits per {unit}`.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--action-key` | str | yes | Action key: two or more dotted lowercase segments, for example `people.search` |
| `--unit` | str | yes | `run`, `row`, `company`, `entity`, `thousand_tokens`, `draft`, `message` or `call` |
| `--credits` | int | yes | Credits per unit. 0 is valid |
| `--minimum-credits` | int | no | The least one charge costs. 0 sets no minimum |
| `--effective-from` | ISO 8601 | no | Instant with a timezone, at least 60 seconds from now. Default: 60 seconds from now |
| `--json` | flag | no | Raw JSON output |

A start in the past or inside 60 seconds is a 422 (exit 2). Two writes for the same key at the
same time give a 409 (exit 5); list the key again and retry.

#### `ac admin credit-prices costs`
Calls `GET /api/v1/admin/credit-prices/costs`. Prints Action, Cost, Units, Credits, Per unit and
Per credit, across every organization, for the window that ends now. The cost is the sum of the
metered model and provider calls of the action, in USD. Per unit and per credit are that cost
divided by the units and the credits charged. A hyphen means no recorded cost in the window.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--days` | int 1 to 365 | no | Days in the window. Default: 30 |
| `--json` | flag | no | Raw JSON output, which adds `usage_rows` and `charges` |

---

## Platform

### Agentic Saved Searches

Four definition keys hold a saved search: `signals.search`, `people.signals`,
`people.search` and `company.search`. An enrich key holds none, because it takes the rows it
works on. Each brief is read through the input contract of its own key,
so a Signals brief and a People brief have different shapes.

#### `ac agentic saved-searches create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--key` | str | yes | `signals.search`, `people.signals`, `people.search` or `company.search` |
| `--name` | str | yes | Saved-search name, 1 to 200 characters after trim |
| `--brief` | JSON object | yes | Full brief, in the input shape the definition publishes. For `signals.search`: `{"query", "filters": {"signal_types", "recency", "countries", "industries", "size"}, "target"}` (types and recency in `agentic-runs.md`) |
| `--watch-list-id` | str | no | CRM list of companies to watch. Sent only when given. |
| `--source-list` | str, repeatable | no | CRM list kept in sync: each Run reads its current members |
| `--source-list-fixed` | str, repeatable | no | CRM list kept as a fixed set: the server keeps the members it has now |
| `--sources` | JSON array | no | The whole source set, for CSV and manual rows. Each item has a `kind`: `crm_list`, `csv` or `manual` |
| `--json` | flag | no | Raw saved-search detail |

Only a `signals.search` saved search can watch a list. A saved search with a
`watch_list_id` watches the company members of one CRM list, up to 25. Each Run
checks every company on the list and does not discover companies outside the list. Its brief
needs a `query`; the list supplies the companies. The API refuses a bad list with exit code 2 and
one of the codes `watch_list_not_supported`, `watch_list_not_found`,
`watch_list_empty` or `watch_list_too_large`. `get` shows the list as `Watch list`.

A saved search also keeps its `sources`: one source for each CRM list, CSV file
or set of rows added by hand. One synced CRM list is the same as
`--watch-list-id`, so the CLI refuses the two together, and `--sources` with a
list flag. Today the API saves no source or one CRM list kept in sync; any other
set returns exit code 2 with `sources_not_supported`. `get` shows each source on
the `Sources` line, for example `CRM list Q4 targets, kept in sync`.

#### `ac agentic saved-searches list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--key` | str, repeatable | required | Definition keys whose saved searches to list together (up to four) |
| `--cursor` | str | None | Opaque next-page cursor |
| `--limit` | int | 50 | Page size, 1 to 100 |
| `--json` | flag | off | Raw page JSON |

A list read returns the selected keys' rows in one ordered page. With
multiple keys, the table shows a Type column in place of the last run
ID; `get` shows the full record. List rows omit `brief`; use `get` to read it.

#### `ac agentic saved-searches get <saved-search-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw saved-search detail, including `brief` |

#### `ac agentic saved-searches patch <saved-search-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--expected-updated-at` | str | yes | Opaque `updated_at` token from the last read |
| `--name` | str | no | Replacement name |
| `--brief` | JSON object | no | Full replacement brief, in the key's input shape; preserve unrelated fields |
| `--watch-list-id` | str | no | Replacement CRM list of companies to watch |
| `--clear-watch-list-id` | flag | no | Stop watching the list. Sends `watch_list_id: null`. |
| `--source-list` | str, repeatable | no | Replacement set: CRM list kept in sync |
| `--source-list-fixed` | str, repeatable | no | Replacement set: CRM list kept as a fixed set |
| `--sources` | JSON array | no | Replacement set, whole |
| `--clear-sources` | flag | no | Remove every source. Sends `sources: []`. |
| `--json` | flag | no | Raw saved-search detail |

Provide at least one of `--name`, `--brief`, a watch list flag or a source
flag. Do not use `--watch-list-id` with `--clear-watch-list-id`, or a watch
list flag with a source flag; the CLI refuses the pair before any request. The
source flags replace the whole set. A stale write token returns exit code 5.

#### `ac agentic saved-searches delete <saved-search-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--yes` / `-y` | flag | no | Skip confirmation. `AC_YES=1` does the same. |
| `--json` | flag | no | Print the deleted id as JSON |

Deleting a saved search does not cancel a Run that already started.

#### `ac agentic saved-searches start <saved-search-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--idempotency-key` | str | yes | Delivery identity. Use 1–255 header-safe ASCII characters. Reuse it only for the same saved search. |
| `--json` | flag | no | Raw Run start result |

Start freezes the saved brief in a normal Run of the key the row names.
It does not create a Trigger or schedule.

A start validates the stored brief against the active server contract. If a
schema update made it incompatible, correct the fields reported by the API.

#### `ac agentic saved-searches diff <saved-search-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--cursor` | str | None | Opaque cursor bound to the published Run |
| `--limit` | int | 50 | Page size, 1 to 100 |
| `--json` | flag | off | Raw diff page JSON |

Diff reads the Smart Feed, which only `signals.search` publishes. A saved search
of another key returns exit code 5. Otherwise it reads the latest
published successful Run; if that Run changes during a page walk it also returns
exit code 5, and you start a new page walk.

### Agentic Prospect Review

#### `ac agentic prospects list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--review-state` | str | None | `new`, `watching`, `dismissed`, or `promoted`. The default reads every one. |
| `--last-seen-run-id` | str | None | Only prospects last written by this Run |
| `--id` | str (repeatable) | None | Only this prospect. Repeat for each one, up to 100. |
| `--people-state` | str | None | `found`, `pending`, or `no_matching_people` |
| `--signal-type` | str | None | Only prospects that hold one signal of this type, including older stored types such as `tech_stack` and `agency_review` |
| `--search` | str | None | Text in the company, person, or employer name or domain, 100 characters at most |
| `--saved-search-id` | str | None | Only prospects this saved search returned |
| `--min-score` | int | None | Lowest `opportunity_score` to keep, 0 to 100. An ungraded prospect drops out. |
| `--max-score` | int | None | Highest `opportunity_score` to keep, 0 to 100. An ungraded prospect drops out. |
| `--sort` | str | `discovered` | `score`, `signal_strength`, or `discovered` |
| `--cursor` | str | None | Opaque next-page cursor |
| `--limit` | int | 50 | Page size, 1 to 100 |
| `--json` | flag | off | Raw page JSON |

`--sort` picks the order. `discovered` reads `first_seen_at`, the date this
organization first saw the company. `score` reads `opportunity_score`.
`signal_strength` reads `latest_signal_score`, which is the score of the most
recently attached signal, not the highest one. Both scores put an ungraded
prospect last, then break a tie on the creation time.

A cursor belongs to one sort, because the three sorts order the same rows
three ways. Keep `--sort` on every page of a walk; the next-page hint repeats
it for you. A cursor another sort wrote is refused with a 400, which is exit
code 1. Read `latest_signal_score` from `--json`; no column prints it.

The filters narrow the read on the server, so every page holds matches
only. `--saved-search-id` keeps the prospects one saved search returned.
`--min-score` and `--max-score` keep an inclusive `opportunity_score` band.
`--signal-type` matches any attached signal, not only the one the row
names. It accepts current `IntelSignalType` names such as `funding_round`,
`acquisition`, `started_meta_ads`, `scaled_meta_ads`, `paid_campaign_launch`,
`hired_growth_role`, `new_marketing_leader`, `layoff`, `job_change`,
`promotion`, `executive_change`, `tenure_milestone`, `rebrand_or_relaunch`,
`product_launch`, `new_tech_stack`, `market_expansion`,
`strategic_partnership`, `thought_leadership`, `speaking_event`,
`marketing_initiative_announcement` and `other`. Older stored types from the
CRM signal vocabulary, including `tech_stack`, plus `agency_review` and
`leadership_change`, also work. Run `signal-types` to see which ones the review
state holds. An unknown name is refused with a 422. `--search` ignores case.
The next-page hint repeats every filter, because a cursor names a position in
one filtered list.

`list` JSON and `get` JSON carry `top_person`: the attached person with the
highest `persona_fit_score`, as a `prospect_people` row with its person
projection, or null when the prospect has no people.
A prospect in `people_state` `pending` that already holds people will also
have a `top_person`.
The human table adds a `Top person` column and `get` adds a `Top person` row.
Read `persona_fit_score` from `--json`; no column prints it.

`list` JSON and `get` JSON also carry `suggested_action`: the next action the
user should take on this prospect, or null when no Run scored the prospect. It
holds `kind`, `args`, `rationale` and `timing`. Each kind maps to a command the
product already runs, and `args` differs by kind:

| `kind` | what it does | `args` |
|---|---|---|
| `create_task` | `ac crm activities create --type task` | `title`, `due_in_days` 0 to 90, optional `person_id` |
| `promote` | `ac agentic prospects promote` | none |
| `watch` | `ac agentic prospects watch` | `until`, the trigger |
| `dismiss` | `ac agentic prospects dismiss` | `reason` |

The human table adds an `Action` column with the kind, and `get` adds a
`Suggested action` row reading the kind and the argument that names the move.
`recommended_action` still holds the same move as one free-text sentence.

`list` JSON and `get` JSON also carry `suggested_action_dismissed_at`: the time
the user closed the suggested action card, or null while the card is open. The
stamp does not clear `suggested_action`, so `act` still performs the move.
`get` adds an `Action dismissed` row, and the row is blank for an open card.

#### `ac agentic prospects act <prospect-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Performs the stored `suggested_action` and returns `{prospect, result}`, where
`result` is `{kind, task_id}`. `task_id` is set for `create_task` and null for
every other kind. `create_task` promotes the prospect first when it holds no
CRM company, because a task hangs on a CRM company; it promotes the person the
action names, or the best matched attached person when it names none. A
prospect that carries no `suggested_action` returns exit code 5, and a missing
prospect returns 3.

#### `ac agentic prospects counts`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Counts the prospects in each review state, exactly. The body carries all four
keys, and a state with no prospect reads 0.

#### `ac agentic prospects signal-types`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--review-state` | str | `new` | The review state to count in |
| `--json` | flag | off | Raw JSON output |

Lists each signal type the prospects of one review state hold, with the number
of prospects that hold it, the largest first. A prospect that holds signals of
two types counts under both. A type that no prospect holds is not listed.

#### `ac agentic prospects get <prospect-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac agentic prospects people <prospect-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--cursor` | str | None | Opaque next-page cursor |
| `--limit` | int | 50 | Page size, 1 to 100 |
| `--json` | flag | off | Raw page JSON |

#### `ac agentic prospects signals <prospect-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--cursor` | str | None | Opaque next-page cursor |
| `--limit` | int | 50 | Page size, 1 to 100 |
| `--json` | flag | off | Raw page JSON |

#### `ac agentic prospects add-person <prospect-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Full name of the person |
| `--linkedin-url` | str | no | LinkedIn profile URL. It must name an `/in/` profile. |
| `--title` | str | no | Current job title |
| `--email` | str | no | Work email address |
| `--named-signal-id` | str | no | The company signal that named the person |
| `--json` | flag | no | Raw prospect person JSON |

Adds one person you name to a company prospect. The answer is one prospect
person row, the same shape as one `people` item. The command sends `--title`
`--email` and `--linkedin-url` only when you give them. With a LinkedIn
profile, the person goes to global Intelligence by that profile. The title
and the email stay on the prospect and never reach global Intelligence. Each
is shown over the profile value, and promotion writes it to the CRM person.
With no profile, the person stays on the prospect: the row holds the name,
title and email, and a second add of the same name answers that row.
`--named-signal-id` must name a signal the prospect holds. The review then
lists the person once, also after a rename.
The prospect `people_state` becomes `found`.
A missing prospect returns exit code 3. A person prospect, a promoted
prospect, or a signal the prospect does not hold returns exit code 5. A
profile URL that is not `/in/`, or an email that is not valid, returns exit
code 2.

#### `ac agentic prospects edit-person <prospect-id> <person-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | no | Full name of the person |
| `--linkedin-url` | str | no | LinkedIn profile URL. It must name an `/in/` profile. |
| `--title` | str | no | Current job title |
| `--clear-title` | flag | no | Remove the typed job title |
| `--email` | str | no | Work email address |
| `--clear-email` | flag | no | Remove the typed email |
| `--expected-updated-at` | str | no | The `updated_at` of the person as you read it, from `people --json` |
| `--json` | flag | no | Raw prospect person JSON |

Corrects one person a company prospect lists. `<person-id>` is the prospect
person ID, the `Person ID` column of `people`. The command sends a PATCH with
only the options you give. A cleared title or email sends `null`, and the
profile value shows again. A new `--linkedin-url` moves the row to the global
person of that profile. The name of a person with a profile comes from the
profile, so `--name` changes it only together with a new `--linkedin-url`.
A promoted prospect takes the edit. When the person is in the CRM, the CRM
person takes the values the review shows, in the same transaction.
`--expected-updated-at` sends the version you read: when another write changed
the person after that read, the edit is refused and nothing is written.
Give at least one option, and never a value beside its clear: either is exit
code 2. A missing prospect or person returns exit code 3. A person prospect,
a profile or a name the prospect already lists, a person another write
changed, and an email or LinkedIn URL another CRM person holds each return
exit code 5.

#### `ac agentic prospects search-persona <prospect-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw persona JSON: `{"persona": {...}}` |

Shows the persona that `find-people` uses when you name no option: the
decision makers (owner, founder, c-suite, vice president and director), plus
the departments the original Signals brief names. It prints one line each for
`Job titles`, `Departments`, `Seniority` and `Countries`. A missing prospect
returns exit code 3, and a person prospect or a promoted prospect returns 5.

#### `ac agentic prospects find-people <prospect-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--title` | string, repeatable | Job title to look for |
| `--department` | string, repeatable | Department to look for |
| `--seniority` | string, repeatable | Seniority to look for, such as `director` |
| `--country` | string, repeatable | ISO country code to look for, such as `GB` |
| `--describe` | string | Free text that describes the people, in place of the four list options |
| `--json` | flag | Raw Run start JSON |

Starts one `people.search` Run for the company of the prospect. With no
option, the Run looks for the persona that `search-persona` shows. Any option
replaces that whole persona, and each list you fill narrows the search. The
API takes up to 20 distinct values in each list. `--describe` sends free text
instead, up to 1,000 characters: the Run plans the four lists from it with
one AI step, then searches. A description that names no title, department,
seniority or country fails the Run. `--describe` with a list option returns
exit code 2. A repeated value or an
unknown country code returns exit code 2. The answer is the Run detail, the
same shape as `ac agentic runs start --key`: `id`, `status`, `outcome` and
more. The command sends no `Idempotency-Key` header. The server owns the key:
one key for each prospect, minute and persona.

While the Run is live, `get` JSON carries `people_search_run_id` and `get`
prints it as `People search Run`. A second start in that time returns exit
code 5. When the Run ends, the platform attaches the people it found and
clears the link. A start in the same minute after the Run ended answers that
Run again, with `outcome` `duplicate`. Read them with `ac agentic prospects people <prospect-id>`.
A search that finds nobody sets `people_state` to `no_matching_people` with
the reason `search_no_match`. A person prospect or a promoted prospect
returns exit code 5, and a missing prospect returns 3.

#### `ac agentic prospects watch <prospect-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac agentic prospects dismiss <prospect-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac agentic prospects restore <prospect-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns one watched or dismissed prospect to `new` and answers the durable
detail. A prospect already at `new` exits 0 and writes nothing. A promoted
prospect returns exit code 5, because promotion wrote CRM rows.

#### `ac agentic prospects bulk-curate <intent> <prospect-id>...`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

`<intent>` is `watch`, `dismiss` or `restore`. It takes 1 to 100 prospect ids
with no repeats. The answer lists each prospect under one outcome: `updated`,
`unchanged`, `promoted` or `not_found`. A promoted, missing or foreign
prospect does not move and does not stop the others, so the command exits 0.

#### `ac agentic prospects dismiss-action <prospect-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Closes the suggested action card and returns the durable prospect detail. It
stamps `suggested_action_dismissed_at` and changes no review state. A repeat
call keeps the first stamp, and a missing prospect returns exit code 3.

#### `ac agentic prospects promote <prospect-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--person` | uuid | no | A prospect person id to promote. Repeat for each person. At most 25, and no repeats. |
| `--signal` | uuid | no | A signal id of this company prospect whose named person joins CRM by name at the company. Repeat for each signal. `--person` and `--signal` together take at most 25. |
| `--list` | uuid | no | A static CRM list. The company joins it, or the person of a person prospect. |
| `--yes` / `-y` | flag | no | Skip the confirmation. `AC_YES=1` does the same. |
| `--json` | flag | no | Raw JSON output |

`watch` and `dismiss` return the durable prospect detail. They are idempotent
and do not accept `--yes` or a review-state body.

`promote` is the one prospect command that writes CRM. Person ids are prospect
person ids from `ac agentic prospects people`, never CRM ids. A signal id
comes from `ac agentic prospects signals`. It names a person the research found
no profile for, so the CRM person holds a name and a title and no email. The
answer lists those people under `named_people`. An empty
selection promotes the company alone, or the subject person of a person
prospect. For a person prospect, `crm_company_id` is the CRM company of the
employer the person is linked to, resolved or created by the promotion and
moved to the Prospect stage when it was at Identified, or
null when no employer resolves to one company. A CRM person that already holds a company link
keeps it. The answer carries `crm_company_id`, one `people` row for each
selection, one `named_people` row for each signal, and `list_id`. A second promotion writes nothing and answers the
same references. A selected person of a company prospect who already holds a
different CRM company link returns `409` and names that person; deselect that
person and retry.

A promotion sets the `lifecycle_stage` of the company and of each promoted
person to `prospect`, with a reason. A row promoted now reads
`Promoted from Signals`. A row promoted before the rename keeps
`Promoted from Sonar`, so match both when you filter on the reason. It moves a
row at the `identified` stage, and a person that holds no stage. A qualified lead or a
customer keeps the stage it holds. Only a person can hold no stage, because a
company always holds one.

#### `ac agentic prospects bulk-promote <prospect-id>...`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--person` | `<prospect-id>:<person-id>` | no | A prospect person to promote with its prospect. Repeat for each person. The prospect must be one of the ids the command names. |
| `--yes` / `-y` | flag | no | Skip the confirmation. `AC_YES=1` does the same. |
| `--json` | flag | no | Raw JSON output |

Promotes 1 to 25 prospects into CRM, one after the other, as `promote` does
for each. A prospect with no `--person` promotes the company alone, or the
subject person of a person prospect. The answer holds one result for each
prospect: `status` is `promoted` with the `promotion` references, or `failed`
with the `error` reason. A failed prospect does not stop the others. To save
Signals people and add them to a sequence in one call, use
`ac sequences recipients add <sequence-id> --signals-prospect <prospect-id>`
instead.

#### `ac agentic prospects delete <prospect-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--yes` / `-y` | flag | no | Skip the confirmation. `AC_YES=1` does the same. |
| `--json` | flag | no | Raw JSON output |

Deletes one prospect with its people, its signals and its saved search links.
It accepts every review state and changes no CRM row. A missing prospect
returns exit code 3. With `--json` the answer is
`{"ok": true, "id": "<prospect-id>", "action": "delete"}`.

The delete keeps no record of the company. A later run that finds the same
company writes a new prospect at `new`. Use `dismiss` to keep a company out of
the review list.

### Outreach Campaigns

#### `ac agentic outreach campaigns list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--status` | `active`, `paused` or `archived` | None | Only the campaigns in this status |
| `--limit` | int | 50 | How many campaigns, 1 to 100 |
| `--offset` | int | 0 | How many campaigns to skip first |
| `--json` | flag | off | Raw `{"items": [...], "total": N, "limit": N, "offset": N, "has_more": bool}` JSON. Each campaign holds `enrollment_counts` and `outcome_counts`. |

The table title names the page and the total, for example `1-50 of 120`. When
more campaigns wait, the last line names the next `--offset`.

`enrollment_counts` is `{active, needs_contact_data, ended, live, cap, awaiting, in_progress}`. `live` is every enrollment that did not end, and `cap` is 200. `awaiting` and `in_progress` split `active`: `awaiting` counts the active enrollments with a draft that waits in the Review queue, and `in_progress` counts the others.

`outcome_counts` is `{to_review, contacted, replied, ended_by_reason, sent, failed, last_activity_at}`.
`to_review` counts the drafts that wait in the Review queue. `contacted` counts the people with one
touch or more, and `replied` the people with one real reply or more. `ended_by_reason` holds one count
per end reason (`goal_met`, `opted_out`, `max_touches`, `stalled`, ...). `sent` is `{email, linkedin}`.
`failed` counts the sends that failed. `last_activity_at` is the newest send or reply, else the last
campaign update. The table shows `To review`; `campaigns get` shows the rest.

#### `ac agentic outreach campaigns get <campaign-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw campaign JSON, with `enrollment_counts`, `outcome_counts` and `remembered_feedback` (newest first) |

#### `ac agentic outreach campaigns forget <campaign-id> <feedback-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--yes` / `-y` | flag | no | Skip the question. `AC_YES=1` does the same. |
| `--json` | flag | no | `{"ok", "id", "action": "forget"}` |

Deletes one remembered reject reason; the feedback id comes from `campaigns get`. The later drafts no longer follow it. Exit code 3 for an unknown id.

#### `ac agentic outreach campaigns activity <campaign-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--kind` | str | no | `send`, `reply` or `decision`. Default: every kind |
| `--channel` | str | no | `email` or `linkedin`. Drops the decisions with no channel |
| `--limit` | int | no | Items per page, 1 to 100 (default 50) |
| `--cursor` | str | no | The next cursor that the previous page printed |
| `--json` | flag | no | Raw `{items: [{kind, at, id, enrollment_id, person: {kind, id, name, email, job_title, company_name}, channel, type, trigger_reason, rationale, subject}], next_cursor}` JSON |

The sends, replies and decisions of one campaign, newest first. A bad `--kind`, `--channel` or `--limit` returns exit code 2. A cursor the API cannot read returns 422 (`invalid_cursor`).

#### `ac agentic outreach campaigns results <campaign-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--days` | int | no | The days of sends to show, 1 to 90 (default 30) |
| `--json` | flag | no | Raw `{from, to, sends_per_day: [{day, email, linkedin}], by_touch: [{touch, sends, replies, reply_rate}], truncated}` JSON |

The sends of each UTC day, and the reply rate of each touch number. `truncated` is true when the campaign holds more rows than one read counts; then the counts hold only the newest.

#### `ac agentic outreach campaigns summary`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw `{active_campaigns, live, cap, sent_7d: {email, linkedin}, contacted_30d, replied_30d, reply_rate_30d, goal_met_30d, goal_met_rate_30d}` JSON |

The organization totals for the summary strip. `cap` is 200 per active campaign. Each rate counts only
the people contacted in the last 30 days, so it stays between 0 and 1. It is not `replied_30d`
divided by `contacted_30d`.

#### `ac agentic outreach campaigns create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Campaign name |
| `--goal` | str | no | What the campaign wants, such as "Book a 20 min intro call", at most 2000 characters. Not blank. Left out, the campaign has no goal. Not with `--strategy`. |
| `--strategy` | str | no | The ID of the live strategy the campaign follows. The campaign goal takes the strategy goal. Left out, the API makes a strategy from `--name` and `--goal`. |
| `--description` | str | no | Who the campaign is for and what you want from it, at most 2000 characters. The planner reads it as context. |
| `--channel` | `email` or `linkedin`, repeatable | no | The channels the campaign can use. Default `email` |
| `--max-touches` | int | no | The most outbound touches per person, 1 to 10. Default 5 |
| `--min-days` | int | no | The fewest days between two touches, 1 to 30. Default 3 |
| `--max-days` | int | no | The most days between two touches, 1 to 30. Default 7 |
| `--json` | flag | no | Raw campaign JSON: `{id, name, description, goal, allowed_channels, max_touches, followup_min_days, followup_max_days, sender_user_id, status, created_by, created_at, updated_at, strategy_id, strategy_name}` |

The campaign starts as `paused`. The caller owns it and is its sender, read
only: `sender_user_id` is always the creator. A description or goal longer
than 2000 characters, a blank goal, a value out of range or `--min-days`
above `--max-days` returns exit code 2 with no call. `--goal` with `--strategy`
returns exit code 2 with no call. A missing strategy returns exit code 2
(`strategy_not_found`), an archived one exit code 5 (`strategy_archived`).

#### `ac agentic outreach campaigns update <campaign-id>`
Takes `--name`, `--goal`, `--strategy`, `--description`, `--channel`,
`--max-touches`, `--min-days`, `--max-days` and `--json`, all optional, with the
checks of `create`. A new `--strategy` sets the campaign goal to the strategy goal. Give at least one. Pass `--description ""` to clear the
description. `--channel` replaces the channel list. One of `--min-days` or
`--max-days` alone past the stored other bound returns exit code 2 (422). An
archived campaign returns exit code 5 (`campaign_archived`). The sender does
not change.

#### `ac agentic outreach strategies list`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--include-archived` | flag | no | Also list the archived strategies |
| `--limit` | int | no | 1 to 100. Default 50 |
| `--offset` | int | no | Default 0 |
| `--json` | flag | no | Raw page: `{items, total, limit, offset, has_more}` |

The strategies are in name order. Each item is the strategy JSON below.

#### `ac agentic outreach strategies get <strategy-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw strategy JSON: `{id, name, goal, offer_id, offer_name, angle, research_tools, example_messages, max_research_cents, version, archived_at, created_by, created_at, updated_at, used_by_campaigns}` |

`used_by_campaigns` counts the active and paused campaigns that follow it. A
missing strategy returns exit code 3.

#### `ac agentic outreach strategies templates`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw list: `{items: [{key, name, goal, angle, research_tools}], total}` |

The ready-made strategies from Corbel, in the order of Browse strategies. The
`key` names one for `create --from-template`.

#### `ac agentic outreach strategies create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes, without `--from-template` | At most 200 characters. Unique among the live strategies, else exit code 5 (`strategy_name_taken`) |
| `--from-template` | str | no | Copy a ready-made strategy, such as `new-funding`. Takes only `--name` and `--offer-id`; any other strategy option returns exit code 2 with no call. A key that is not lower-case words joined by hyphens returns exit code 2, and an unknown key exit code 3 |
| `--goal` | str | no | What counts as success, at most 2000 characters |
| `--offer-id` | str | no | A playbook of the organization (Settings > Offers). Another one returns exit code 2 (`offer_not_found`). Left out: every offer |
| `--angle` | str | no | What Outreach researches, what it opens with, and what to do on no finding. At most 4000 characters |
| `--tool` | repeatable | no | `web.fetch_page`, `web.search`, `web.detect_technologies` or `web.search_company`. None: no research |
| `--example` | repeatable | no | Up to 5 example messages that show the tone, each at most 4000 characters |
| `--max-research-cents` | int | no | The most that the research of one person costs. Left out: the API default |
| `--json` | flag | no | Raw strategy JSON |

The strategy starts at version 1. A copy of a template takes its name, goal,
angle and tools. With no `--name`, a taken template name gets `(2)` to `(9)`.

#### `ac agentic outreach strategies write "<description>"`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--wait` | flag | no | Poll until the strategy is ready (at most 2 minutes) and print it |
| `--regenerate` | flag | no | Write a new strategy for the same text |
| `--json` | flag | no | Raw JSON: `{draft_id}`, or with `--wait` `{draft_id, status, strategy, reason}` |

Outreach writes a strategy from one or two sentences (at most 1000
characters): `{name, goal, offer_id, offer_name, angle, research_tools}`. The
offer is one of the organization, or null. Nothing is saved: save it with
`strategies create`. A failed draft prints its reason (`writer_failed`,
`writer_unreadable`, `writer_empty`) and returns exit code 1; a draft still
`pending` after 2 minutes also returns exit code 1. `--regenerate` starts a new
draft for the same text. A refused start
returns exit code 4 (`strategy_draft_refused`).

#### `ac agentic outreach strategies update <strategy-id>`
Takes the options of `create`, all optional, plus `--no-offer`, `--no-tools`,
`--no-examples` and `--default-cap`, which clear a field. A clear flag with its
value flag returns exit code 2 with no call. `--tool` and `--example` replace
the list. Give at least one option. A change of the goal, the offer, the angle,
the tools or the cap adds 1 to `version`; the name and the examples do not. An
archived strategy returns exit code 5 (`strategy_archived`), and an edit that
crossed another edit exit code 5 (`strategy_changed`).

#### `ac agentic outreach strategies archive <strategy-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--yes` / `-y` | flag | no | Skip the question. `AC_YES=1` does the same. |
| `--json` | flag | no | Raw strategy JSON |

An archived strategy frees its name. A strategy that an active or paused
campaign follows returns exit code 5 (`strategy_in_use`). A repeat succeeds.

#### `ac agentic outreach campaigns activate|pause|resume <campaign-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw campaign JSON |

`activate` and `resume` send the same request: set a `paused` campaign
`active`. `pause` sets an `active` campaign `paused`. Any move of an archived
campaign returns exit code 5 (`invalid_status_change`). A repeat of the current
status succeeds.

#### `ac agentic outreach campaigns archive <campaign-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--yes` / `-y` | flag | no | Skip the question. `AC_YES=1` does the same. |
| `--json` | flag | no | Raw campaign JSON |

Archived is final. Every live enrollment ends as `campaign_archived`, in the
background.

#### `ac agentic outreach campaigns enroll <campaign-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--person-kind` | `crm.person` or `prospect.person` | yes | The kind of the person ID |
| `--person-id` | str | yes | A CRM person ID or a prospect person ID |
| `--json` | flag | no | Raw enrollment JSON |

Exit code 5 with `already_enrolled` (`context.campaign_name` names the other
campaign), `campaign_full` (200 live enrollments), `opted_out` (the email
address is on the do-not-contact list) or `campaign_archived`.
Exit code 3 for a person of another organization. A repeat in the same
campaign answers the same enrollment.

#### `ac agentic outreach campaigns enroll-batch <campaign-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--person` | `kind:id` | one of these two | One person, such as `crm.person:<id>` or `prospect.person:<id>`. Repeat it for each person. |
| `--file` | path | one of these two | One `kind:id` per line. Blank lines and `#` comments are skipped. |
| `--json` | flag | no | Raw JSON: `{"results": [...]}` |

Enrolls 1 to 200 people. The CLI sends them in requests of 50 (the API
limit per request), one after another. It refuses more than 200, an empty
list, and a malformed line with exit code 2 before any call. The table prints
one row per person, in the order given: the person, the outcome and a
detail. The outcome is `added`, `already_enrolled` (the detail names the other
campaign and its status), `campaign_full`, `opted_out` or `not_found`. One
refused person never blocks the others. A person already in this campaign
answers `added` with the same enrollment. An archived campaign returns exit
code 5 (`campaign_archived`); an unknown campaign returns exit code 3. When a
request fails, the run stops: the table shows the people already sent and
marks the rest `not_sent`. Running it again is safe.

#### `ac agentic outreach enrollments list`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--campaign-id` | str | yes | The campaign |
| `--status` | `active`, `needs_contact_data`, `ended`, `awaiting` or `in_progress` | no | Only the enrollments in this status; default all. `awaiting` is an active enrollment with a draft in the Review queue; `in_progress` is an active enrollment without one |
| `--search` | str | no | Only the people whose name holds this text, in any case; at most 100 characters |
| `--limit` | int | no | How many enrollments, 1 to 200; default 100 |
| `--offset` | int | no | How many enrollments to skip first; default 0 |
| `--json` | flag | no | Raw `{"data": [...], "total": N, "limit": N, "offset": N, "has_more": bool}` JSON |

The page lists the people who wait on a review first, then by
`next_check_at`, soonest first and a null last, then the newest enrollment.

Each row is the enrollment plus `person_name`, `email`, `last_decision`
(`{id, type, status, created_at}`, or null before the first decision) and
`awaiting_approval` (true while a proposed action of the enrollment waits in
the Review queue). `type` is `email`, `linkedin_connection`,
`linkedin_message`, `wait`, `stop`, `opt_out` or null. `status` is `saved`,
`invalid`, `error` or `discarded`. The Last action column shows the type and
the status.
`email` is the address the Review card shows: for a prospect, a typed email
wins over the profile email. A Run can choose another address.

Each row also holds:

- `job_title` and `company_name` of the person, or null.
- `last_touch`: `{channel, kind, at}` of the newest sent action, or null. `channel` is `email` or `linkedin`. `kind` is `intro`, `follow_up`, `reply`, `connection` or `message`. A draft that was never sent does not count.
- `reply`: `{state, at}`. `state` is `none`, `replied` or `booked`; `booked` means the enrollment ended with its goal met. `replied` reads the newest reply time of the enrollment, the value the campaign counts read.
- `needs_email_reason`: for a `needs_contact_data` row, `missing`, `bounced`, `invalid` or `unsubscribed`; null when the email is not the gap, and on every other row.

The table adds a Role column (title · company), a Last touch column and a
Reply column, and the Status cell names the needs-email reason, for example
`needs_contact_data (bounced)`.

#### `ac agentic outreach enrollments get <enrollment-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw enrollment JSON: `status`, `ended_reason`, `next_check_at`, `touch_count`, `context_version`, `prospect_id` |

`prospect_id` is the Signals prospect of the person, else of their company,
else null. Only this read carries it; the table shows it as the Prospect row.

#### `ac agentic outreach enrollments timeline <enrollment-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--limit` | int | no | The most rows of each kind, 1 to 100; default 50. The newest rows of each kind are kept. |
| `--json` | flag | no | Raw JSON: `enrollment_id`, `campaign_id`, `campaign_name`, `items: [{kind, at, id, ...}]`. `kind` is `enrolled`, `decision`, `action`, `email`, `linkedin_connection`, `linkedin_message` or `ended`. |

The list is newest first, with the `id` as the tie; at the same time `ended`
comes before `enrolled`. An item with no time is last. `enrolled` and `ended`
carry the enrollment id. Per kind:

- `decision`: `type`, `status`, `trigger_reason`, `rationale`, `objective`,
  `followup_days`, `goal_met`, `failure_reason`.
- `action`: `type`, `status`, `decision_id`, `communication_id`,
  `reject_reason`.
- `email`: `direction`, `subject`, `status`, `text` (the full text),
  `from_name`, `from_email`, `to_emails`.
- `linkedin_connection`: `status` (`sent`, `accepted` or `declined`),
  `note_sent`, `text` (the note that went out, when there was one),
  `action_id` (the action that sent the invite, or null).
- `linkedin_message`: `direction`, `text` (the full text), `action_id` (the
  action that sent an outbound message, or null).
- `ended`: `ended_reason`.

The table shows a short line per item: an inbound email adds its sender address, and
an invite adds its note or `no note`. No CRM activity is in the list. Exit
code 3 for an enrollment of another organization.

#### `ac agentic outreach enrollments research <enrollment-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw JSON: `id`, `enrollment_id`, `strategy_id`, `strategy_version`, `run_id` (null when no Run started), `status` (`ready`, `thin` or `failed`), `hook` (null unless `ready`), `findings: [{key, text, source_url, observed_at, tool}]` (empty unless `ready`), `cost_cents`, `created_at` |

Reads the research the Research agent saved for the enrollment before its
first touch. The detail shows Status, Hook, Strategy version, Cost (cents)
and Researched, then a Research findings table: Date (`observed_at`, or
`undated`), Finding and Source (the URL). A `thin` or `failed` research
prints `No finding`. An enrollment with no research, or of another
organization, returns exit code 3.

#### `ac agentic outreach enrollments evaluate <enrollment-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--request-id` | str | no | Your id for the request. A repeat with the same id starts no second Run. |
| `--json` | flag | no | Raw `{"enrollment": {...}, "event_id": "manual:..."}` JSON |

Re-evaluate, retry, or retry after an added email. Exit code 5 with
`awaiting_approval`, `run_in_progress`, `campaign_not_active`,
`organization_stopped` or `enrollment_ended`.

#### `ac agentic outreach enrollments exit <enrollment-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--yes` / `-y` | flag | no | Skip the question. `AC_YES=1` does the same. |
| `--json` | flag | no | Raw enrollment JSON: `status` is `ended`, `ended_reason` is `user_exit`, `ended_by` is the caller |

An enrollment that ended for another reason returns exit code 5
(`enrollment_ended`).

#### `ac agentic outreach enrollments move <enrollment-id>...`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--campaign` | str | yes | The target campaign |
| `--json` | flag | no | Raw `{"results": [{enrollment_id, outcome, moved_to_enrollment_id}]}` JSON, for one id or several |

Moves 1 to 50 enrollments to another campaign. The CLI refuses a malformed
id and more than 50 ids with exit code 2 before any call. Each old
enrollment ends as `moved`: `ended_by` is the caller and
`moved_to_enrollment_id` names the new enrollment. Its open drafts are not
sent. The person is enrolled in the target with the refusals of `campaigns
enroll`. The table prints one row per enrollment, in the order given: the
enrollment, the outcome and a detail. The outcome is `moved` (the detail
names the new enrollment), `not_found`, `enrollment_ended`, `same_campaign`,
`campaign_archived`, `opted_out`, `campaign_full`, `already_enrolled`,
`run_in_progress` or `enroll_failed` (the old enrollment ended and the
enroll failed: add the person again). One refused enrollment never blocks
the others, and a refused enrollment exits 0. One id and several ids make
the same call. An archived target returns exit code 5 and an unknown target
exit code 3, for the whole request.

#### `ac agentic outreach organization status|stop|resume`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--yes` / `-y` | flag | no | `stop` only: skip the question |
| `--json` | flag | no | Raw `{"stopped": bool, "stopped_at": ...}` JSON |

`stop` and `resume` are organization admin only (exit code 4 for another
member). A repeated `stop` keeps the first stop time.

### Outreach Drafts

`list`, `get`, `approve` and `reject` take the proposed action by action ID.

#### `ac agentic outreach drafts list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--status` | `pending_approval`, `approved`, `sending`, `executed`, `rejected`, `invalidated` or `failed`; repeatable | None (the API reads `pending_approval`) | Only the actions in these statuses. Each value is literal: `approved` does not add `sending` |
| `--campaign-id` | str | None | Only the actions of this campaign |
| `--type` | `email`, `linkedin_connection` or `linkedin_message` | None | Only the actions of this type |
| `--limit` | int | 50 | How many actions, 1 to 100 |
| `--offset` | int | 0 | How many actions to skip first |
| `--since` | ISO 8601 with a time zone | None | Only the actions decided at or after this time |
| `--sort` | `oldest` or `newest_decided` | None (the API reads `oldest`) | `newest_decided` puts the newest decision first, the id as the tie; it needs a `--since` of the last 31 days, else exit code 2 |
| `--json` | flag | off | Raw `{"data": [...], "total": N, "limit": N, "offset": N, "has_more": bool, "due_soon": N or null}` JSON |

Lists the Review queue: the proposed actions (an email, a LinkedIn note or a
LinkedIn message), oldest first by default, or with `--sort newest_decided`
the newest decision first, with the id as the tie. The first column is
the action ID that `get` takes. Columns: Action ID, Person (`person.name`, or
the address when the person has no name), Type, To, Campaign (`campaign.name`),
Touch, Sentiment, Status, Created, Decided, Reason. Decided is `decided_at`:
the latest of the approve, reject and send times, or the failure time of a
failed action. Reason is `reject_reason`, else `failure_reason`. Touch reads `3 of 5`: `touch_number` of
`campaign.max_touches`, or the number alone when the campaign is deleted.
`touch_number` is 1 plus the earlier sends of the enrollment, so a sent action
keeps its number. Sentiment is `replying_to.sentiment`, empty for a non-reply or
an unclassified reply. `to` is the current email address, or the current LinkedIn profile URL
for a LinkedIn action, read fresh. The title reads "Outreach actions
<from>-<to> of <total>"; `total` is the queue count. In table output a last line
prints the next `--offset` while `has_more` is true. With `--json`, the next
offset is `offset` plus the length of `data`. `due_soon` is the count of the
active enrollments of an active campaign whose next check is in the next 24
hours; `--campaign-id` applies to it. The API sends it only for the queue
(no `--status`, or `--status pending_approval` alone) and sends null for any
other status set. When it is not null, the table output ends with "N people
come due in the next 24 hours".

#### `ac agentic outreach drafts get <action-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw item JSON: `id`, `enrollment_id`, `decision_id`, `type`, `status`, `created_at`, `touch_number`, `person` {`kind`, `id`, `name`}, `company_name`, `campaign` {`id`, `name`, `status`, `max_touches`}, `rationale`, `objective`, `to`, `replying_to` {`communication_id`, `text`, `sentiment`} or null, `draft_payload`, `linkedin` {`state` (`none`, `invited`, `connected` or `declined`), `degree` (1 when connected, else null), `invited_at`, `connected_at`} (null for an email), `decided_at`, `decided_by` (a name), `reject_then`, `reject_reason`, `failure_reason` (each null when it does not apply), `facts_used` (a list of {`source`, `label`, `ref_kind`, `ref_id`, `url`}, empty when the decision names no fact; `url` is the source URL of a `research` fact, else null), `research` {`id`, `status` (`ready`, `thin` or `failed`), `hook` (null unless `ready`), `findings` [{`text`, `source_url`, `observed_at`}] (the findings the decision cited)} or null when the decision read no research, `can_switch_channel` (true when the campaign allows both channels and the person has an address on the other one; a switch to LinkedIn can still fail on the sender's LinkedIn connection or the person's LinkedIn status) |

Reads one action by its action ID: the same item as `list`. The detail shows
the decision ID, the person, the company, the campaign and its status, Touch, Sentiment, `to`,
LinkedIn (a LinkedIn action only: the state, `1st` when connected, and the
accept date when connected or the invite date when invited, e.g.
`connected · 1st · 2026-11-11`), Decided, Decided by, Then (`reject_then`), Reason, the `rationale` as Why and
the `objective`. Then it prints the inbound message
the draft answers (Replying to, cut at 500 characters, a reply only) and the
draft: Subject and Body for an email, Note for a LinkedIn note, Body for a
LinkedIn message. Last it prints What Outreach used: one `source · label` line
per fact in `facts_used` (a research fact adds its URL:
`research · 2026-10-02: text · https://...`), and no block when the list is
empty, then `Research: status · hook` when the decision read a research row. A deleted person
keeps the item, with a null name and a null `to`. An action of another
organization returns exit code 3.

#### `ac agentic outreach drafts approve <action-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--subject` | str | no | New email subject |
| `--body` | str | no | New plain text email body |
| `--body-file` | path | no | Read the new email body from a file |
| `--note` | str | no | New LinkedIn connection note |
| `--message` | str | no | New LinkedIn message. Give one of `--body`, `--body-file` and `--message`. |
| `--json` | flag | no | Raw item JSON, the same shape as `get`: `status` is `approved` on success |

With no edit flag the draft is approved as it is, and no payload is sent. An
edit flag reads the action first and sends the draft with the edited fields
over it, so `--subject` alone keeps the body. A flag the action type does not
take returns exit code 2 before the approve: `--subject` fits a new email only,
`--body` and `--body-file` an email, `--note` a LinkedIn note, `--message` a
LinkedIn message. The API checks the edit, reads the address now, and freezes
the text, the address and their hash. Nothing sends until the Execution
workflow picks the action up.

A retry of the same approve returns exit code 0 and the same action. An edit
that fails the draft check returns exit code 2 with the `code`
(`draft_empty`, `draft_too_long`, `draft_placeholder`, `draft_link_in_note`)
and the `field`. Exit code 5 carries `code`: `enrollment_ended`,
`campaign_not_active`, `organization_stopped`, `recipient_missing` (the person
has no email address or LinkedIn URL now), or `action_not_pending` (the action
left the queue, or a retry changed the edit or the address). An impersonated
session returns exit code 4.

#### `ac agentic outreach drafts reject <action-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--then` | `regenerate`, `stop`, `skip` or `switch_channel` | yes | `regenerate`: ask for one new draft now. `stop`: end the enrollment. `skip`: send nothing now; Outreach looks again after the campaign's shortest follow-up wait. `switch_channel`: ask for one new draft on the other channel (email ↔ LinkedIn) |
| `--reason` | str, 1 to 1000 chars | for `regenerate` | What the next draft must change. The next decision reads it. Optional for `stop`, `skip` and `switch_channel`. |
| `--remember` | flag | no | `regenerate` only: the campaign keeps the reason (newest 20), and each later draft of every person in it follows it. Refused with any other `--then`. |
| `--yes` / `-y` | flag | no | Skip the question that `--then stop` asks. `AC_YES=1` does the same. |
| `--json` | flag | no | Raw action JSON, now `rejected` |

Exit code 5 with `code`: `enrollment_ended`, `action_not_pending`, or `channel_unavailable` (`switch_channel` only: the campaign does not allow both channels, the person has no email address or LinkedIn URL for the other one, the email address is suppressed, or a switch to LinkedIn has no LinkedIn action: the sender has no live LinkedIn connection, or the person declined or is suppressed on LinkedIn; the action stays pending). A retry of the same reject returns the same action.

### Outreach Replies

`list` reads the replies to Outreach messages. `done` takes the enrollment ID
of one reply.

#### `ac agentic outreach replies list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--state` | `reply_ready`, `needs_reply`, `replied` or `done`; repeatable | None (the API reads `reply_ready` and `needs_reply`) | Only the replies in these states |
| `--campaign-id` | str | None | Only the replies of this campaign; the counts follow it |
| `--since` | ISO 8601 with a time zone | None | `replied` and `done` only: the replies handled at or after this time |
| `--limit` | int | 50 | How many replies, 1 to 100 |
| `--offset` | int | 0 | How many replies to skip first |
| `--json` | flag | off | Raw `{"data": [...], "total": N, "limit": N, "offset": N, "has_more": bool, "counts": {"reply_ready": N, "needs_reply": N, "drafts": N}, "coming_up": [...]}` JSON |

Lists one row per enrollment whose newest real reply is open, newest reply
first. Columns: Enrollment ID, Person, Campaign, Channel, State, Received,
Reply. `reply_ready`: a draft answers the reply (`pending_action_id`).
`needs_reply`: Outreach chose a wait or a stop (`rationale`, `next_step`
`follow_up` or `stopped`, `next_check_at`), or wrote no answer within ten
minutes. Away messages and opt-outs are not listed. `inbox_thread_id` is the
thread that `ac inbox reply` takes. `counts.drafts` counts the drafts to
approve that answer no listed reply. `coming_up` holds, per campaign, the
people whose next check is in the next 24 hours and the first time.

#### `ac agentic outreach replies done <enrollment-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--reply-message-id` | str | No | The message id you saw; a newer reply then answers exit code 5 (`reply_superseded`) |
| `--json` | flag | No | Raw JSON output |

Marks one `needs_reply` reply done. A reply with a draft answers exit code 5
(`reply_not_open`). A repeat on a done reply succeeds.

### Agentic Conversations

#### `ac agentic conversations list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--cursor` | str | None | Opaque next-page cursor |
| `--limit` | int | 50 | Page size, 1 to 100 |
| `--draft-key` | str | None | List the draft conversations of one definition key (`signals.search`, `people.signals`). Without it the list holds ordinary chats only. |
| `--json` | flag | off | Raw page JSON |

#### `ac agentic conversations create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--title` | str | no | Optional title |
| `--draft-key` | str | no | Open a draft conversation for this definition key. Repeatable. Its turns write a search for a form and start no run. The API takes `signals.search` and `people.signals`. |
| `--json` | flag | no | Raw conversation detail |

#### `ac agentic conversations messages <conversation-id>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--cursor` | str | None | Opaque next-page cursor |
| `--limit` | int | 50 | Page size, 1 to 100 |
| `--json` | flag | off | Raw page JSON |

#### `ac agentic conversations send <conversation-id> <text>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--entity-ref` | str | no | A row the message is about, as `kind:id` (`crm.company:<uuid>`). Repeatable, 10 rows at most. Each one enters the conversation entity scope, so the turn resolves "this company" and a later message needs no ref for the same row. |
| `--idempotency-key` | str | no | Delivery identity. Use 1–255 header-safe ASCII characters. The CLI creates one when the flag is absent, and refuses an empty flag. |
| `--draft` | str | no | The form state of a draft conversation, as JSON with `definition_key` and an object `input`. The reply carries the drafted search in `draft`. The API refuses a draft over 65,536 bytes with 413. |
| `--json` | flag | no | Raw message detail |

The CLI does not read the live conversation stream. After `send`, run
`messages` to inspect stored replies. `send` takes the message text as a
positional argument. There is no `--message` flag and no single-conversation
`get` command.

---

### Organization Analytics

#### `ac analytics overview`

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--period-days` | int | 30 | Reporting window from 1 to 365 days |
| `--json` | flag | off | Raw JSON output |

Shows Signals, Sequences, CRM, and account-activity output for the active organization,
and ranks the launched sequences by their lifetime reply rate.

#### `ac analytics replies`

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--period-days` | int | 30 | Reporting window from 1 to 365 days |
| `--scope` | str | `replies` | `replies`: the prospects behind the Replies tile. `touches`: the prospects touched on `--channel` in the period |
| `--channel` | str | none | `email` or `linkedin`. Needed for `--scope touches` |
| `--category` | str | none | `interested`, `referral`, `out_of_office`, `unclear`, `not_interested`, `opted_out`, or `no_response` (touches scope) |
| `--limit` | int | 500 | Most prospects to list, 1 to 500 |
| `--json` | flag | off | Raw JSON output |

Shows the count per reply category, then the replies. Automatic replies and
bounces show on separate lines and are not counted in Replies.

---

### Launchpad

#### `ac launchpad signal-preferences get`

Shows the active organization's Launchpad signal-feed preferences. Pass `--json`
for raw JSON.

#### `ac launchpad signal-preferences set`

| Flag | Type | Description |
|------|------|-------------|
| `--sort-mode` | str | `hottest` or `recent` |
| `--group` / `--no-group` | bool | Group the feed by saved search |
| `--score-threshold` | int | Prospect score cutoff from 0 to 10, as the launchpad rows show it |
| `--clear-threshold` | flag | Remove the score filter |
| `--score-direction` | str | `above` or `below` |
| `--json` | flag | Raw JSON output |

Only supplied fields change; the command preserves the other current values.

#### `ac launchpad setup get`

Shows the setup checklist of the signed-in user: the five steps (mailbox,
LinkedIn, ideal customer, Signals search, writing style), which are done, and
whether the Launchpad shows the checklist. Pass `--json` for raw JSON.

#### `ac launchpad setup dismiss`

Hides the setup checklist from the user's Launchpad, on every device. Pass
`--json` for raw JSON.

---

### Settings

Settings of the active organization. The copilot approval framework is one
Markdown document per organization with a draft and a published copy. Any
member of the organization saves and publishes it; a guest reads it.

#### `ac settings targeting set`

Replace the active organization's ideal customer profiles. Requires owner, admin,
or copilot membership; general organization settings remain owner/admin-only.

| Flag | Type | Required | Description |
|---|---|---|---|
| `--profiles-file` | path | yes | JSON array of profiles (`id`, `name`, `description`, `country_codes`); preserve existing IDs, omit ID for new profiles, `[]` clears targeting |
| `--json` | flag | no | Return the updated organization as JSON |


#### `ac settings framework get`

Shows the status, who published it and when, and the draft text. Pass `--json`
for the full record, including `published_content_md` and `is_template`.
`is_template` is true when nothing was saved yet and the text is the global
template.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Full JSON record including `published_content_md` and `is_template` |

#### `ac settings framework set`

| Flag | Type | Description |
|------|------|-------------|
| `--content` | str | Markdown text (mutually exclusive with `--content-file`) |
| `--content-file` | path | Markdown file whose contents become the draft |
| `--json` | flag | Raw JSON output |

Saves the draft. The published copy does not change. One of the two content
flags is required.

#### `ac settings framework publish`

| Flag | Type | Description |
|------|------|-------------|
| `--content` | str | Markdown text to publish (mutually exclusive with `--content-file`) |
| `--content-file` | path | Markdown file whose contents are published |
| `--json` | flag | Raw JSON output |

Publishes the given text, or the stored draft when no text is given. Records who
published and when, and writes a platform activity event.

#### `ac settings dossier get`

Prints the company part of Memory, what the apps know about the active
organization, as Markdown. `--user` adds the part about you. The agents read
the company part only. The empty fields go to stderr, each with the Settings
page that fills it. A guest gets exit code 4.

| Flag | Type | Description |
|------|------|-------------|
| `--user` | flag | Add the section about you: profile, email signature, default writing style |
| `--json` | flag | Full JSON record: the sections, `markdown`, `company_markdown`, `user_markdown`, `gaps`, `offers_total`, `documents_total` |

#### `ac settings dossier pdf`

Saves Memory as a PDF file. With no `--output`, the file takes the server name,
for example `memory-northwind-studio-2026-10-06.pdf`, in the current folder. A
guest gets exit code 4 and no file is written.

| Flag | Type | Description |
|------|------|-------------|
| `--output`, `-o` | path | Where to save the PDF; missing folders are created |
| `--user` | flag | Add the section about you: profile, email signature, default writing style |
| `--json` | flag | Print `{"path": ..., "bytes": ...}` |

#### `ac settings memory list`

Lists your memory lines in the active organization, oldest first. A memory line
is one standing instruction that you write for the apps. The email writer reads
the `all` and `email` lines. The chat reads the `all` lines. No user reads the
lines of another user.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | `{"data": [...], "total": N, "max_lines": N}`; each line has `id`, `text`, `applies_to`, `source` (`user` or `learned`), `created_at`, `updated_at` |

#### `ac settings memory add`

Adds a memory line. One user keeps at most `max_lines` lines (50); one more
gets exit code 1 (HTTP 400).

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--text` | str | yes | One line of 1 to 1000 characters |
| `--applies-to` | `all` \| `email` | no | `all` (default): every app reads the line. `email`: only the email writer reads it |
| `--json` | flag | no | Print the new line |

#### `ac settings memory edit <line-id>`

Changes the text or the apps of one of your memory lines. Give at least one of
`--text` and `--applies-to`; with neither, the command exits 2 before any call.
A line that is not yours gets exit code 3.

| Flag | Type | Description |
|------|------|-------------|
| `--text` | str | One line of 1 to 1000 characters |
| `--applies-to` | `all` \| `email` | The apps that read the line |
| `--json` | flag | Print the changed line |

#### `ac settings memory remove <line-id>`

Removes one of your memory lines. A line that is not yours gets exit code 3.

| Flag | Type | Description |
|------|------|-------------|
| `--yes`, `-y` | flag | Skip the confirmation (or set `AC_YES=1`) |
| `--json` | flag | Print `{"ok": true, "id": ..., "action": "remove"}` |

#### `ac settings memory suggestions list`

Lists the proposed memory suggestions: lines that the app learns from your
edits to email drafts. The table shows the ID, the text, and "N emails / M
people". Only `--json` shows the example edits.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | `{"data": [...], "total": N}`; each suggestion has `id`, `text`, `evidence_count`, `recipient_count`, `examples` (`[{"before", "after"}]`), `created_at` |

#### `ac settings memory suggestions refresh`

Reads your recent email edits again and proposes new suggestions. Prints
"Read N emails. M new suggestions."

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Print `{"emails_read": N, "proposed": M}` |

#### `ac settings memory suggestions accept <suggestion-id>`

Accepts a suggestion and adds it as a memory line for the email writer. At the
memory cap, or with bad text, the command gets exit code 1 (HTTP 400). An
unknown suggestion gets exit code 3. A suggestion that is not proposed gets
exit code 5 (HTTP 409).

| Flag | Type | Description |
|------|------|-------------|
| `--text` | str | Save this text instead of the suggested text |
| `--json` | flag | Print the new memory line |

#### `ac settings memory suggestions dismiss <suggestion-id>`

Dismisses a suggestion. A dismissed suggestion does not come back. An unknown
suggestion gets exit code 3. A suggestion that is not proposed gets exit code 5.

| Flag | Type | Description |
|------|------|-------------|
| `--yes`, `-y` | flag | Skip the confirmation (or set `AC_YES=1`) |
| `--json` | flag | Print `{"ok": true, "id": ..., "action": "dismiss"}` |

---

### Files (Images)

#### `ac files images upload <file-path>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--category` / `-c` | str | yes | Storage category: `avatars`, `organization_logos`, `crm_company_logos`, `general_images`, `apps_assets` |
| `--json` | flag | no | Raw JSON output |

Uploads an image file. Allowed formats: .jpg, .jpeg, .png, .gif, .webp, .svg, .avif. Max size: 1 MB.

#### `ac files images delete <key>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

Deletes an image by its R2 object key.

---

### Apps

#### `ac apps list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--org-id` | str | auto | Organization ID (auto-resolved from /whoami) |
| `--include-inactive` | flag | off | Include inactive/uninstalled apps |
| `--limit` | int | 100 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Raw JSON output |

#### `ac apps install <app-slug>`
| Flag | Type | Description |
|------|------|-------------|
| `--org-id` | str | Organization ID (auto-resolved from /whoami) |
| `--json` | flag | Raw JSON output |

#### `ac apps uninstall <app-slug>`
| Flag | Type | Description |
|------|------|-------------|
| `--org-id` | str | Organization ID (auto-resolved from /whoami) |
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac apps usage-event <app-slug>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--org-id` | str | no | Organization ID (auto-resolved) |
| `--event-type` | str | yes | Event type to record |
| `--metadata` | str | no | JSON metadata for the event |
| `--json` | flag | no | Raw JSON output |

#### `ac apps usage <app-slug>`
| Flag | Type | Description |
|------|------|-------------|
| `--org-id` | str | Organization ID (auto-resolved) |
| `--json` | flag | Raw JSON output |

Returns usage summary for the app.

#### `ac apps configs <app-slug>`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--org-id` | str | auto | Organization ID (auto-resolved) |
| `--mask-secrets/--no-mask-secrets` | flag | True | Mask secret values in output |
| `--json` | flag | off | Raw JSON output |

#### `ac apps update-config <app-slug> <config-key>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--value` | str | yes | New value for the config key |
| `--org-id` | str | no | Organization ID (auto-resolved) |
| `--json` | flag | no | Raw JSON output |

#### `ac apps delete-config <app-slug> <config-key>`
| Flag | Type | Description |
|------|------|-------------|
| `--org-id` | str | Organization ID (auto-resolved) |
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

---

### Writing Styles

#### `ac styles list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--include-inactive` | flag | off | Include inactive styles |
| `--json` | flag | off | Raw JSON output |

#### `ac styles get <style-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac styles create`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Style name |
| `--prompt` | str | no | Initial style prompt |
| `--sample-email` | str | no | Sample email to learn from (repeatable) |
| `--default` | flag | no | Make this the organization's default style |
| `--json` | flag | no | Raw JSON output |

#### `ac styles update <style-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--name` | str | Style name |
| `--prompt` | str | Style prompt |
| `--default` / `--no-default` | flag | Set or clear this style as the default |
| `--active` / `--inactive` | flag | Activate or deactivate the style |
| `--json` | flag | Raw JSON output |

Only provided fields are sent; passing none exits 1.

#### `ac styles delete <style-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac styles train <style-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--num-examples` | int | no | Number of example emails to generate, 1 to 10 (default 3) |
| `--json` | flag | no | Raw JSON output |

Starts a training session. The API generates example emails in the style. In `--json`, `session.id` is the session ID and `generated_emails[].id` holds the email IDs. Pass an email ID to `feedback` or `iterate`. `iterate --json` returns the new email as `email`, with its ID in `email.id`.

#### `ac styles feedback <session-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email-id` | str | yes | ID of the generated email to rate. Get it from `styles train --json` or `styles iterate --json` |
| `--rating` | int | yes | Rating for the email, 1 to 5 |
| `--comments` | str | no | What to change in the style |
| `--json` | flag | no | Raw JSON output |

#### `ac styles iterate <session-id>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--email-id` | str | yes | ID of the generated email to rate. Get it from `styles train --json` or `styles iterate --json` |
| `--feedback` | str | yes | What to change in the style |
| `--rating` | int | no | Rating for the email, 1 to 5 (default 3) |
| `--json` | flag | no | Raw JSON output |

#### `ac styles analyze`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--text` | str (repeatable) | yes | Sample email text to analyse. Repeat for more samples |
| `--json` | flag | no | Raw JSON output |

---

### Nylas (Email Integration)

#### `ac nylas oauth-start`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--provider` | str | google | OAuth provider (google, microsoft) |
| `--return-path` | str | None | Path to redirect after OAuth |
| `--json` | flag | off | Raw JSON output |

Starts the OAuth flow and returns the authorization URL.

#### `ac nylas account`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns connected Nylas account details.

#### `ac nylas org-accounts`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Lists all connected accounts in the organization.

#### `ac nylas disconnect`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac nylas send`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--to` | str (repeatable) | yes | Recipient email address. Repeat for more recipients |
| `--subject` | str | yes | Email subject |
| `--body` | str | yes | Email body as plain text |
| `--reply-to-message-id` | str | no | Message ID to reply to |
| `--json` | flag | no | Raw JSON output |

#### `ac nylas send-cap`
Shows today's prospect emails of your mailbox against its daily cap. A send to a prospect past the cap is refused with HTTP 429, code `prospect_send_cap_reached`.

| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--json` | flag | no | Raw JSON output (`limit`, `used`, `resets_at`). A null `limit` means no cap |

#### `ac nylas update-signature`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--signature` | str | yes | Email signature (HTML or plain text) |
| `--json` | flag | no | Raw JSON output |

#### `ac nylas validate-signature`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--signature` | str | yes | Signature to validate |
| `--json` | flag | no | Raw JSON output |

---

### Resources (Knowledge Base)

#### `ac resources list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Skip results |
| `--json` | flag | off | Raw JSON output |

#### `ac resources upload <file-path>`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--name` | str | yes | Source name for the resource |
| `--description` | str | no | Resource description |
| `--tags` | str | no | Comma-separated tags |
| `--json` | flag | no | Raw JSON output |

Uploads a knowledge base resource file. Allowed formats: .pdf, .txt, .md, .docx. Max size: 10 MB.

#### `ac resources delete <resource-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--yes` | flag | Skip confirmation prompt |
| `--json` | flag | Raw JSON output |

#### `ac resources status <resource-id>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns processing status including chunk count and any error messages.

---

### Profiles

#### `ac profiles me`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Returns the current user's profile details (name, email, notification email, job title, bio, superadmin status, organization).

#### `ac profiles update`
| Flag | Type | Description |
|------|------|-------------|
| `--first-name` | str | First name |
| `--last-name` | str | Last name |
| `--bio` | str | Bio |
| `--job-title` | str | Job title |
| `--avatar-url` | str | Avatar URL |
| `--email` | str | Email address |
| `--notification-email` | str | Where notification emails and the daily digest go |
| `--clear-notification-email` | flag | Send notification emails to the account email again |
| `--json` | flag | Raw JSON output |

At least one field is required. `--notification-email` and `--clear-notification-email` cannot be used together.

#### `ac profiles members`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | flag | off | Raw JSON output |

Lists all members of the current organization.

#### `ac profiles set-organization <organization-id>`
Switch the current user's selected organization.

#### `ac profiles set-password`
Mark the current user's password as set (post Supabase magic-link signup). No flags.

#### `ac profiles subscription`
Show the current organization's subscription. Calls `GET /api/v1/subscriptions/me`. When the API sends the entitlement snapshot, it also prints the plan modules, the access mode (`read_only` after the subscription lapses), whether enforcement has started, and the seats used against the plan limit.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac profiles usage`
Show what the current organization used in its billing period, one row per action with calls and tokens. Calls `GET /api/v1/subscriptions/me/usage`. The period is the live billing period, or the UTC calendar month when the organization has none.

After the Period line it prints the credits line when the API sends a `credits` block:
`Credits: 8,500 spent of 10,450, balance 1,950, period ends 2026-11-07`, plus ` (running low)` at
80 percent or ` (used up)` when the balance is 0 or less. The total is spent plus balance (the
allowance, the top-ups and the adjustments). With nothing available it prints
`Credits: N spent, no allowance set`. With no block it prints no credits line. `--json` passes the
block through: `allowance`, `top_ups`, `adjustments`, `spent`, `balance`, `enforced`, `state`
(`no_allowance`, `ok`, `warning`, `exhausted`) and `warning_at`.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

---

### Notifications

In-app notifications and per-type/per-channel preferences.

#### `ac notifications list`
| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--limit` | int | 50 | Max results |
| `--offset` | int | 0 | Offset |
| `--unread-only` | flag | off | Only return unread |
| `--json` | flag | off | Raw JSON output |

#### `ac notifications unread-count`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac notifications read <notification-id>`
Mark a notification read.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac notifications read-all`
Mark all notifications read.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac notifications preferences`
List type/channel preferences.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac notifications set-preference`
| Flag | Type | Required | Description |
|------|------|----------|-------------|
| `--type` | str | yes | Notification type (e.g. `mention`) |
| `--channel` | enum (`in_app`\|`email`) | yes | Channel |
| `--enabled` / `--disabled` | flag | yes | Enable or disable the channel |
| `--json` | flag | no | Raw JSON output |

#### `ac notifications signals-settings`
Show your Signals notification settings: the minimum prospect score and each Signals saved search with whether it notifies you. Calls `GET /api/v1/notifications/signals-settings`.

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

#### `ac notifications set-signals-settings`
Change your Signals notification settings. Calls `PUT /api/v1/notifications/signals-settings`. A flag you leave out keeps its value.

| Flag | Type | Description |
|------|------|-------------|
| `--min-score` | int (0-100) | Lowest prospect score that notifies you. 50 shows as 5/10 |
| `--mute-search` | str (repeatable) | Saved search id to stop notifying on |
| `--unmute-search` | str (repeatable) | Saved search id to notify on again |
| `--json` | flag | Raw JSON output |

At least one flag is required. An id that is not a Signals saved search of the organization exits 1.

---

## Auth & Environment

### Auth

#### `ac login`
| Flag | Type | Description |
|------|------|-------------|
| `--email` | str | User email |
| `--password` | str | User password |
| `--env` | str | Target environment (local, staging, production) |

#### `ac logout`
No flags.

#### `ac whoami`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

---

### Environment

*No authentication required for environment commands.*

#### `ac env list`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Shows all environments (local, staging, production) and login status for each.

#### `ac env show`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Shows active environment details.

#### `ac env use <name>`
| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Raw JSON output |

Switches the active environment. Valid names: `local`, `staging`, `production`.

---

### Health

*No authentication required.*

#### `ac health check`
| Flag | Type | Description |
|------|------|-------------|
| `--api-url` | str | Override the default API URL |
| `--json` | flag | Raw JSON output |

Checks if the API is reachable and returns health status.


### Agentic Startable Definitions

#### `ac agentic definitions startable`

Lists the definitions you can start by key. The list is not paginated. `--all` also shows the reason
a key is not startable; `--json` prints the raw list.

#### `ac agentic definitions startable-show <key>`

Reads one startable definition. A key outside the vocabulary returns 404; one you may not start
returns 403. Use `--json` to read the input and output schemas.

#### `ac agentic definitions startable-estimate <key>`

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--units` | Integer | One of three | Price this many companies. |
| `--input` | JSON object | One of three | Price this run input. |
| `--saved-search-id` | String | One of three | Price a run of this saved search, with the members its list holds now. |
| `--cron` | String | No | Add the runs and credits of 30 days on this schedule. |
| `--timezone` | String | No | The IANA zone of `--cron`. Needs `--cron`. The API reads UTC when it is not set. |
| `--json` | Boolean | No | Print the raw estimate or structured error. |

The command posts to `/api/v1/agentic/definitions/startable/{key}/estimate`.
It names one of `--units`, `--input` or `--saved-search-id`, and refuses any
other set with exit 2 before a request. `credits_per_run` is the most one run
charges; a start checks the same number. `units_covered` is null when the
organisation has no credit limit. A definition without a price per unit answers
`"priced": false`. Start a key with `ac agentic runs start --key <key>`.


### Agentic Runs

#### `ac agentic runs start`

Requires the `agentic-platform` API and CLI until cutover.

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--definition` | String | One of two | The definition ID to run. The definition is an agent or a workflow. Name exactly one of `--definition` and `--key`. |
| `--key` | String | One of two | The key of a startable definition, such as `company.search`. `ac agentic definitions startable` lists them. |
| `--saved-search-id` | String | No | With `--key`: the saved search this start came from. The Run lists under it. |
| `--input` | JSON object | No | Supply the run input, at most 32 KiB. An absent or empty flag sends an empty object. The command refuses a value that is not a JSON object, and sends no request. |
| `--idempotency-key` | String | No | Delivery identity. Use 1–255 header-safe ASCII characters. The CLI creates one when the flag is absent, and refuses an empty flag. |
| `--title` | String | No | Name of the Run, up to 200 characters. |
| `--upload-id` | String | No | With `--key company.enrich` or `people.enrich`: enrich the rows of a CSV upload. Joins the input as `upload`. |
| `--map` | String, repeatable | No | With `--upload-id`: column target as `Header=target`. |
| `--skip` | String, repeatable | No | With `--upload-id`: header to leave unused. |
| `--json` | Boolean | No | Print the raw Run detail or structured error. |

The command posts to `/api/v1/agentic/runs`, with `definition_id` or `key`. Read the definition IDs with
`ac agentic definitions list`. The definition must be published; a draft returns
409. A start names the Run, the definition and the status. A duplicate key names
the Run that key already started and its status, and starts no second execution.
See `agentic-runs.md` for the worked example.


#### `ac agentic runs rename <run-id>`

Stores the name of one Run. It does not rename the saved search the Run came
from.

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--title` | String | One of the two | The new name, up to 200 characters. |
| `--clear` | Boolean | One of the two | Remove the stored name. The derived title comes back. |
| `--json` | Boolean | No | Print the raw Run detail or structured error. |

The command patches `/api/v1/agentic/runs/{run_id}`. Give exactly one of
`--title` and `--clear`; the CLI refuses both, neither, or a name over 200
characters before it calls the API. A Run of another organization returns 404.


#### `ac agentic runs progress <run-id>`

Reads product milestones across a root run and its children.

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--json` | Boolean | No | Print the progress summary or structured error. |

The command reads `/api/v1/agentic/runs/{run_id}/progress`. Child run IDs return 422.
An enrich run of an uploaded CSV shows one step per batch of 100 rows ("Batch k of n") and the per-row status counts.


#### `ac agentic runs export <run-id>`

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--output`, `-o` | String | No | File to write. Default `<run_id>.csv`; `-` prints to stdout. |

Downloads the enriched CSV of an upload run from `/api/v1/agentic/runs/{run_id}/export.csv`: every file row in order, your columns, the added columns, then `Status` (Enriched, Needs review, Not found, Failed, Skipped, Pending). A run with no upload returns 404; a child run returns 422.


#### `ac agentic runs spans <run-id>`

Lists the spans of one run. `--scope tree` includes the root run and its child
runs, even when the named run is a child.

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--since` | ISO 8601 datetime | No | Read spans updated at or after this instant. |
| `--cursor` | String | No | Continue a page; keep the same `--since` value. |
| `--scope` | `run` or `tree` | No | Select this run or the full run tree (default: `run`). |
| `--limit` | Integer | No | Page size from 1 to 100. |
| `--json` | Boolean | No | Print the span page or a structured error. |

#### `ac agentic runs span-detail <owning-run-id> <span-id>`

Reads the stored input and output of one span. Use the `run_id` attached to
that span in a tree response.

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--json` | Boolean | No | Print the raw input and output or a structured error. |

The command reads `/api/v1/agentic/runs/{run_id}/spans/{span_id}`. A span outside
the named run returns 404.


### Agentic People

#### `ac agentic people profile`

Reads the work history and the affiliations of one person from the global
people cache.

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--linkedin-url` | String | Yes | The LinkedIn profile URL of the person. |
| `--json` | Boolean | No | Print the raw profile or a structured error. |

The command reads `/api/v1/agentic/people/profile?linkedin_url=<url>`. Human
output prints the URL, the time of the last deep dive, an Experience table
(Title, Company, Kind, Start, End) and an Affiliations table (Kind, Name, Role,
Current, Source). A cache miss returns 404; a URL that is not a LinkedIn profile
returns 422. See `agentic-runs.md` for the deep dive.


### Agentic Contact

#### `ac agentic contact start`

Starts one lookup run of work emails for up to 100 people.

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--crm-person-id` | UUID, repeatable | One person is required | A CRM person to look up. |
| `--people-json` | JSON list | One person is required | Search-result people. Each has a `ref`. |
| `--people-file` | Path | One person is required | A file with the same JSON list. Not with `--people-json`. |
| `--idempotency-key` | String | No | Delivery identity. A fresh one is minted when not given. |
| `--json` | Boolean | No | Print the raw answer or a structured error. |

The command posts to `/api/v1/people-contact/lookups`. Human output prints the
run ID (or "No run started"), a Started table and a Not lookupable table with a
reason. It exits 0 when some people are not lookupable.

#### `ac agentic contact status`

Reads the lookup status and the email of up to 100 people.

| Flag | Type | Required | Purpose |
|---|---|---|---|
| `--crm-person-id` | UUID, repeatable | One id or ref is required | A CRM person to read. |
| `--ref` | String, repeatable | One id or ref is required | The `ref` of a search-result person. |
| `--json` | Boolean | No | Print the raw answer or a structured error. |

The command reads `/api/v1/people-contact/lookups`. Human output prints a table
of Ref, CRM person, Status, Email and Run.
