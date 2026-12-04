# Platform Quick Reference

For full flag tables see `commands.md` (Platform section).

## Agentic Saved Searches

```bash
ac agentic saved-searches create --key signals.search --name "UK fintech" --brief '{"query":"UK fintechs that raised a Series A","filters":{"signal_types":["funding_round"],"recency":"3m","countries":["GB"]},"target":10}'
ac agentic saved-searches create --key people.signals --name "New marketing leaders" --brief '{"signal_recency":"1m","brief":{"icp":"New marketing leaders"}}'
ac agentic saved-searches create --key company.search --name "UK mid-market" --brief '{"filters":{"country_codes":["GB"]}}'
ac agentic saved-searches create --key signals.search --name "Watched accounts" --brief '{"query":"Any recent sales signal at the company"}' --watch-list-id <crm-list-id>
ac agentic saved-searches list --key signals.search [--cursor <cursor>] [--limit 50]
ac agentic saved-searches list --key signals.search --key people.signals
ac agentic saved-searches get <saved-search-id>
ac agentic saved-searches patch <saved-search-id> --expected-updated-at <token> [--name "New name"] [--brief '{...}'] [--watch-list-id <crm-list-id> | --clear-watch-list-id | --source-list <crm-list-id>... --source-list-fixed <crm-list-id>... | --sources '[...]' | --clear-sources]
ac agentic saved-searches delete <saved-search-id> [--yes]
ac agentic saved-searches start <saved-search-id> --idempotency-key <key>
ac agentic saved-searches diff <saved-search-id> [--cursor <cursor>] [--limit 50]
ac agentic saved-searches schedule get <saved-search-id>
ac agentic saved-searches schedule set <saved-search-id> --cron "0 9 * * 1" [--timezone Europe/London]
ac agentic saved-searches schedule clear <saved-search-id> [--yes]
ac agentic saved-searches schedule paused
ac agentic saved-searches schedule resume [--yes]
```

The brief must be a JSON object in the selected definition key's input shape.
For `people.search`, the brief is `{"query":"<free text>","filters":{...}}`.
`query` is required. Optional `filters`: `titles`, `locations`,
`companies` and `exclude_companies` (up to 20 names each), `strict_location` (default false)
and `target` (1–100, default 10). `companies` searches each named company and keeps its
current employees; `exclude_companies` drops people who work there now.
There is no `company_scope`, `sources`, `persona` or `persona_description`.
For `people.signals`, save the complete input with a nested `brief.icp` and
optional `signal_recency` (`"1w"`, `"1m"`, `"3m"`, `"6m"`, `"12m"`, or `"24m"`),
`brief.persona`, `brief.persona_description`, and `brief.employer_criteria`.
For a known people list, include `"source":"people_set"` and 1–10 `people`
references. For `signals.search`, save the v3 input: a required `query` and
optional `filters` (`signal_types`, `recency`, `countries`, `industries`,
`size`) and `target` (1 to 25). The 12 signal types, `other` and the recency
values are in `agentic-runs.md`. A saved brief carries no `companies`: the watch list comes from
`--watch-list-id`, which holds up to 25 companies. The saved-search `description` shows the brief's `query`.
A start from a saved search refuses a bad list with exit code 2 and
`{code, message}`: `watch_list_not_found`, `watch_list_empty` or `watch_list_too_large`.
`list` omits the brief. Use `get` when you
need the full brief or the current `updated_at` write token.

`schedule set` starts a Signals saved search on a five-field cron, read in the
IANA zone you give (default `UTC`). Only a `signals.search` saved search takes a
schedule. Any member who can start Signals may set one, and becomes its author.
A search keeps one schedule, so `set` replaces the one it has. `list` shows each
schedule. Deleting a saved search also stops its schedule. `schedule get` also
shows the last scheduled run and when it fired. A run that reads "did not start:
not enough credits" starts again on its next schedule once an owner or admin
adds credits.

A schedule pauses when nobody in the organization signs in to the web app or
acts on a signal for a set period, 30 days by default. The owner, the admins
and each schedule's author get a warning before the pause, 7 days by default.
A paused schedule keeps its cron and zone and does not fire. A search still runs when someone starts it. `schedule get` prints
"Paused since <date>", and `list` adds "(paused)" to the schedule. Nothing
resumes by itself. `schedule paused` lists the paused searches and the date of
the oldest pause. `schedule resume` saves every paused schedule again and makes
you the author of each. It asks first; pass `--yes` or set `AC_YES=1` to skip
the prompt. It prints the searches it resumed and each one it did not, with the
reason; those stay paused. A 402 means the subscription ended, so no schedule
can resume until an owner chooses a plan. Setting one search's schedule again
also clears its pause.

`patch` requires that token and at least one replacement field. A stale token
returns exit code 5. `start` freezes the stored brief and current baseline in a
normal Run. Reuse its key only for the same saved search.
It does not create a schedule. `diff` reads only the latest
published successful Run. Start a new page walk if the published Run changes.
Deleting a saved search does not cancel a Run that already started.

To correct a legacy persona, first use `get --json` and preserve the original brief.
Obtain explicit criteria for ambiguous legacy values. Replace only `brief.persona` in a copy of the full brief.
Send that full copy with `patch --brief` and the current `--expected-updated-at` token.
Keep unrelated brief fields. If the token changes, read the search again before correcting it.
An incompatible search remains readable and permits a name-only edit, but cannot start until corrected.
Read the returned field errors with `--json`. Do not recreate the search or change its ID, watches or schedule.

## Agentic Prospect Review

```bash
ac agentic prospects list [--review-state <state>] [--last-seen-run-id <run>] [--id <prospect> ...] [--people-state <state>] [--signal-type <type>] [--search <text>] [--saved-search-id <id>] [--min-score <0-100>] [--max-score <0-100>] [--sort <order>] [--cursor <cursor>] [--limit 50]
ac agentic prospects act <prospect-id>
ac agentic prospects counts
ac agentic prospects signal-types [--review-state new]
ac agentic prospects get <prospect-id>
ac agentic prospects people <prospect-id> [--cursor <cursor>] [--limit 50]
ac agentic prospects signals <prospect-id> [--cursor <cursor>] [--limit 50]
ac agentic prospects add-person <prospect-id> --name <name> [--linkedin-url <url>] [--title <title>] [--email <email>] [--named-signal-id <signal-id>]
ac agentic prospects edit-person <prospect-id> <person-id> [--name <name>] [--linkedin-url <url>] [--title <title> | --clear-title] [--email <email> | --clear-email] [--expected-updated-at <timestamp>]
ac agentic prospects search-persona <prospect-id>
ac agentic prospects find-people <prospect-id> [--title <title>]... [--department <department>]... [--seniority <level>]... [--country <code>]...
ac agentic prospects find-people <prospect-id> --describe "<the people to find>"
ac agentic prospects watch <prospect-id>
ac agentic prospects dismiss <prospect-id>
ac agentic prospects restore <prospect-id>
ac agentic prospects dismiss-action <prospect-id>
ac agentic prospects promote <prospect-id> [--person <id>]... [--signal <signal-id>]... [--list <list-id>] [--yes]
ac agentic prospects bulk-curate <watch|dismiss|restore> <prospect-id>...
ac agentic prospects bulk-promote <prospect-id>... [--person <prospect-id>:<person-id>]... [--yes]
ac agentic prospects delete <prospect-id> [--yes]
```

Use `--json` when a later command needs an ID or the full nested company,
person, or signal data. `watch` and `dismiss` are repeatable intents. Neither
can change a promoted prospect.

`--sort` takes `score`, `signal_strength` or `discovered`. The default is
`discovered`, the date this organization first saw the company. `score` reads
`opportunity_score` and `signal_strength` reads the score of the most recently
attached signal. Both put an ungraded prospect last. A cursor belongs to one
sort, so keep `--sort` on every page of a walk. A cursor another sort wrote
is refused with a 400, which is exit code 1.

`--people-state`, `--signal-type`, `--search`, `--saved-search-id`,
`--min-score` and `--max-score` filter on the server. A signal type matches
any attached signal, and `signal-types` lists the types one review state
holds, with a count each. This includes current intel types and older stored
types such as `tech_stack` and `agency_review`. Use those names: another name
is refused with a 422. `--min-score` and `--max-score` read `opportunity_score`, 0 to 100, and a
prospect with no score drops out when either bound is set.

`dismiss-action` closes the suggested action card and stamps
`suggested_action_dismissed_at`. It changes no review state, and a repeat call
keeps the first stamp.

`add-person` and `find-people` give a company prospect more people. Neither
works on a person prospect or a promoted prospect: both return exit code 5.
`add-person` attaches one person you name. Only the name is required. The
title and the email stay on the prospect, and each is shown over the value
the LinkedIn profile has. With no profile, the person stays on the prospect.
`--named-signal-id` records the company signal that named the person, so the
review lists them once.

`edit-person` corrects one listed person. `<person-id>` is the prospect
person ID that `people` shows. Only the options you give change.
`--clear-title` and `--clear-email` remove the typed value, and the profile
value shows again. A new `--linkedin-url` moves the person to that profile.
The name of a person with a profile changes only with a new profile. It
works on a promoted prospect, and a person in the CRM changes there too.
Pass `--expected-updated-at` with the `updated_at` that `people --json` showed,
so an edit made after another write changed the person is refused. A
person prospect, a person changed since that read, a profile or a name the
prospect already lists, and an email or LinkedIn URL another CRM person holds
each return exit code 5.
`find-people` starts one `people.search` Run for the company. With no option
it looks for the decision makers that `search-persona` shows. The `--title`,
`--department`, `--seniority` and `--country` options replace that persona.
`--describe` takes free text instead, and the Run plans the lists from it.
Use it when the request names people in words rather than exact fields.
The people attach to the prospect when the Run ends. Read them with
`people`. While the Run is live, `get` shows `people_search_run_id` and a
second `find-people` returns exit code 5.

`restore` undoes `watch` and `dismiss`: it returns the prospect to `new`. A
prospect already at `new` writes nothing, and a promoted prospect is refused.

`delete` removes the prospect with its people and its signals, and asks first
unless `--yes` is set. It keeps no record of the company, so a later run that
finds the company writes a new prospect. Use `dismiss` to keep a company out.

`counts` reads how many prospects each review state holds. Every state carries
a number, and a state with no prospect reads 0.

`get` prints a Company block for a company prospect and a Person block for a
person prospect, which a `people.signals` Run writes. The person is the subject:
a creator or a public figure with no company target. `list` shows the subject
kind in `Subject` and the person's name in `Person`.

`promote` is the one command that writes CRM. For a company prospect it
resolves or creates the CRM company and each selected person, then sets the
prospect to `promoted`. Repeat `--person` for each prospect person id, taken
from `ac agentic prospects people`. For a person prospect, with no `--person`
it promotes the subject person alone, and `--list` adds the person to a person
list. When the person is linked to an employer, the promotion resolves or
creates the CRM company of that employer, links the CRM person to it, and
answers it as `crm_company_id`. A CRM person that already holds a company link
keeps it. An employer the CRM cannot resolve to one company links no company,
and `crm_company_id` is null. `get` and `people` print the linked employer as
`Company`, and fall back to the employer text. The CRM holds a person by an
email or a LinkedIn URL; a person with neither is refused before any write,
and the refusal names the missing identifier. It asks before it writes; pass
`--yes` to skip the question. A second promotion writes nothing and answers the
same references.

A promotion also sets the `lifecycle_stage` of the company and of each promoted
person to `prospect`. It moves a row at the `identified` stage, and a person
that holds no stage. A qualified lead or a customer keeps the stage it holds.
A company always holds a stage, so only a person can hold none.

## Outreach Campaigns

```bash
ac agentic outreach campaigns list [--status active|paused|archived] [--limit 50] [--offset 0]
ac agentic outreach campaigns get <campaign-id>
ac agentic outreach campaigns forget <campaign-id> <feedback-id> [--yes]
ac agentic outreach campaigns activity <campaign-id> [--kind send|reply|decision] [--channel email|linkedin] [--limit 50] [--cursor <next>]
ac agentic outreach campaigns results <campaign-id> [--days 30]
ac agentic outreach campaigns summary
ac agentic outreach campaigns create --name "Q4 intro" [--strategy <strategy-id> | --goal "Book a 20 min intro call"] [--description "Heads of growth at Series A SaaS companies"] [--channel email|linkedin]... [--max-touches 5] [--min-days 3] [--max-days 7]
ac agentic outreach campaigns update <campaign-id> [--name "..."] [--strategy <strategy-id> | --goal "..."] [--description "..."] [--channel email|linkedin]... [--max-touches N] [--min-days N] [--max-days N]
ac agentic outreach strategies list [--include-archived] [--limit 50] [--offset 0]
ac agentic outreach strategies get <strategy-id>
ac agentic outreach strategies create --name "Website teardown" [--goal "..."] [--offer-id <playbook-id>] [--angle "..."] [--tool web.fetch_page]... [--example "..."]... [--max-research-cents 40]
ac agentic outreach strategies templates
ac agentic outreach strategies create --from-template new-funding [--name "..."] [--offer-id <playbook-id>]
ac agentic outreach strategies write "Book intro calls with Shopify founders. Offer a free checkout audit." [--wait] [--regenerate]
ac agentic outreach strategies update <strategy-id> [--name] [--goal] [--offer-id <id> | --no-offer] [--angle] [--tool <id>... | --no-tools] [--example "..."... | --no-examples] [--max-research-cents N | --default-cap]
ac agentic outreach strategies archive <strategy-id> [--yes]
ac agentic outreach campaigns activate|pause|resume <campaign-id>
ac agentic outreach campaigns archive <campaign-id> [--yes]
ac agentic outreach campaigns enroll <campaign-id> --person-kind crm.person|prospect.person --person-id <id>
ac agentic outreach campaigns enroll-batch <campaign-id> [--person crm.person:<id>]... [--file people.txt]
ac agentic outreach enrollments list --campaign-id <campaign-id> [--status active|needs_contact_data|ended|awaiting|in_progress] [--search "jane"] [--limit 100] [--offset 0]
ac agentic outreach enrollments get <enrollment-id>
ac agentic outreach enrollments timeline <enrollment-id> [--limit 50]
ac agentic outreach enrollments research <enrollment-id>
ac agentic outreach enrollments evaluate <enrollment-id> [--request-id <id>]
ac agentic outreach enrollments exit <enrollment-id> [--yes]
ac agentic outreach enrollments move <enrollment-id>... --campaign <campaign-id>
ac agentic outreach organization status|resume
ac agentic outreach organization stop [--yes]
```

These commands run the campaigns of Outreach, the agent app at `/app/outreach`.
Envoy is the old name of Outreach, and `ac agentic envoy` still runs as a
hidden old name of the group. They are not the legacy Sequences app
(`ac sequences sequences`).

A campaign follows one strategy: a reusable goal, one offer (a playbook of
Settings > Offers), an angle, the research tools and a research cap per
person. `campaigns create --strategy <id>` picks a live strategy, and the
campaign goal takes the strategy goal; `--goal` with `--strategy` is refused
(exit 2). Without `--strategy`, the API makes a strategy from the campaign
name and `--goal`, with no offer and no tools. `strategies list` prints each
strategy with its live (active or paused) campaigns. A change of the goal,
the offer, the angle, the tools or the cap adds 1 to the strategy version;
the name and the examples do not. `strategies archive` frees the name, and
returns exit code 5 (`strategy_in_use`) while a live campaign follows it.
`strategies templates` prints the ready-made strategies from Corbel (New
funding, Hiring signal, Event follow-up). `strategies create --from-template
<key>` copies one into the organization as a normal strategy at version 1; it
takes only `--name` and `--offer-id`. With no `--name`, a taken template name
gets `(2)` to `(9)`. `strategies write "<description>"` asks Outreach to write
a strategy from one or two sentences and saves nothing; `--wait` prints the
strategy, and you save it with `strategies create`.
The tools are `web.fetch_page`, `web.search`,
`web.detect_technologies` and `web.search_company`; no tool means
no research. An offer of another organization returns exit code 2
(`offer_not_found`), and a taken live name exit code 5 (`strategy_name_taken`).

A new campaign is `paused`, and the caller owns it. A campaign has a name, an
optional goal, an optional description, the allowed channels, the touch and
follow-up limits and a sender. The defaults are email only, 5 touches and a
follow-up gap of 3 to 7 days. `--channel` repeats for both channels, and on
`update` it replaces the list. `--max-touches` is 1 to 10, and `--min-days` and
`--max-days` are 1 to 30 with the minimum at most the maximum; a bad value
returns exit code 2. The sender is always the creator: the creator's mailbox
sends, and no option changes it. For each Run, the planner selects
the next step from the latest context of the person. The goal and the
description are context for the planner, not instructions. A campaign with
no goal shows the planner no goal line. The planner reads the channels and
the limits: it chooses only an action that the campaign channels and the
open addresses of the person allow, it sees the touches left, and its wait
is held between `--min-days` and `--max-days`. `activate` and `resume` both set the campaign `active`; `pause`
sets it `paused`. While a campaign is paused, no new Run starts and no email is
sent. A Run that started before the pause still finishes its decision, and its
send is refused. `archive` is final and asks first. It ends every live
enrollment in the background, so for a few seconds a person can still read as
live.

`enroll` adds one person. In an active campaign it starts the first Run. In
a paused campaign the person waits, and the first Run starts within 5 minutes
of `activate` or `resume`. A person can be live in
one campaign only. Enrolling a person who is live in another campaign returns
exit code 5 (`already_enrolled`), and the message names that campaign. A
campaign holds at most 200 live enrollments (`campaign_full`). A person whose
email address is on the organization do-not-contact list is refused
(`opted_out`), whatever the case or spacing of the address. A prospect
person that is already in the CRM enrolls as the CRM person.

`enroll-batch` adds up to 200 people, in requests of 50, and prints one result
per person, in order: `added`, `already_enrolled` (with the other campaign's name
and status), `campaign_full`, `opted_out` or `not_found`. One refused person
never blocks the others. Name each person as `kind:id` with `--person`, or put
one per line in a `--file`.

Signals people go into a campaign in one call, with no CRM save:
`enroll-batch <campaign-id> --person prospect.person:<person-id>`, where the id
is the Person ID of `ac agentic prospects people`. A person that a signal only
names has no prospect person row, so Outreach cannot take that person.

`campaigns list` and `campaigns get` show the live enrollments against the cap
(`People 140/200`) and the count per status: active, needing an email, and
ended. A draft that waits for review is not a status; `drafts list` shows it,
and the list counts it under `To review`. `campaigns get` adds the outcomes:
contacted, replied, ended per reason, sends per channel, failed sends and the
last activity, and the reject reasons the campaign remembers, newest first,
each with its id. `campaigns forget` deletes one remembered reason, so the
later drafts no longer follow it. `campaigns activity` lists the sends,
replies and decisions of one campaign, newest first, one page at a time. A
send is an executed action, a reply is a `reply_received` decision, and a
decision is any other decision. `--channel` drops the decisions with no
channel, for example `wait`. When more items wait, the command prints the
`--cursor` of the next page. `campaigns results` shows the sends of each UTC
day for the last `--days` days (1 to 90), and the sends, replies and reply
rate of each touch number, of all time. A reply counts for the newest touch
before it. `campaigns summary` shows the organization totals: live people,
sends in the last 7 days, and replies and goals met in the last 30 days, with
their rates.

`enrollments list` shows one page of a campaign: the people who wait on a
review first, then by the next step (soonest first, a row with no next step
last), then the newest. Each row names the person, the email, the title and
company, the state, the last decision (type and status), the last touch
(channel, kind and time), the reply (`none`, `replied` or `booked`) and,
for `needs_contact_data`, why the email is missing (`missing`, `bounced`,
`invalid` or `unsubscribed`). `--status awaiting` keeps the active people
who wait on a review, and `--status in_progress` the other active people.
`--search` keeps the people whose name holds the text, in any case. The title shows the rows and the total, for example `2-2 of 3`.
When more rows wait, the command prints the `--offset` of the next page.

`enrollments timeline` lists the Outreach items of one enrollment, newest
first: the start, each decision, each proposed action, the thread emails (a
reply shows as an `inbound` email), the LinkedIn invites (with the note that
went out, or `no note`), the LinkedIn messages, and the end. It
holds no CRM activity; read those with `ac crm activities`. To merge it with
the CRM emails, drop a CRM email whose id is the `id` of an `email` item or
the `communication_id` of an `action`.

`enrollments research` reads what the Research agent found for one enrollment
before its first touch: the status (`ready`, `thin` or `failed`), the hook and
each finding with its date (`undated` when it has none) and its source URL.
Only a `ready` research holds a hook and findings. An enrollment with no
research returns exit code 3.

`enrollments evaluate` asks for a Run now. Use it to re-evaluate, to retry an
enrollment in `needs_contact_data`, and after you add an email to the CRM
person, because a CRM edit starts no Run. It returns exit code 5 when the
enrollment has a draft that waits for review (`awaiting_approval`), an approved
email waits to send (`run_in_progress`), the campaign is not active, the
organization stopped, or the enrollment ended. `enrollments exit` ends the
enrollment as `user_exit`,
records the caller in `ended_by`. A draft that waits for review is not sent.

`enrollments move` moves 1 to 50 enrollments to another campaign, in one
request. Each old enrollment ends as `moved`, records the caller in
`ended_by`, and links to the new enrollment in `moved_to_enrollment_id`. Its
drafts that wait for review are not sent. The person is enrolled in the
target with the refusals of an enroll. The table prints one row per
enrollment, in order: `moved` (with the new enrollment), `not_found`,
`enrollment_ended`, `same_campaign`, `campaign_archived`, `opted_out`,
`campaign_full`, `already_enrolled`, `run_in_progress` or `enroll_failed`
(the old enrollment ended and the enroll failed: add the person again). One
refused enrollment never blocks the others.

`organization stop` stops Outreach for every campaign of the organization,
and `resume` clears it. Only an organization admin may run them; another
member gets exit code 4.

## Outreach Drafts

```bash
ac agentic outreach drafts list [--status pending_approval ...] [--campaign-id <campaign-id>] [--type email|linkedin_connection|linkedin_message] [--since <iso-time>] [--sort oldest|newest_decided] [--limit 50] [--offset 0]
ac agentic outreach drafts get <action-id>
ac agentic outreach drafts approve <action-id> [--subject "New subject"] [--body "Text" | --body-file body.txt | --message "Text"] [--note "Text"]
ac agentic outreach drafts reject <action-id> --then regenerate|stop|skip|switch_channel [--reason "Feedback"] [--remember] [--yes]
```

These commands review what an Outreach campaign drafted. They are not
the legacy `ac sequences outbox` drafts.

`list` and `get` read the Review queue: the proposed actions (an email, a
LinkedIn note or a LinkedIn message). `list` reads the `pending_approval`
actions by default, oldest first, and prints the queue `total`. Filter with
`--status`, `--campaign-id` and `--type`. The first column is the action ID
that `get` takes. The queue also ends with how many people come due in the
next 24 hours (`due_soon` in `--json`; null for any other status set).

The handled drafts of the last 7 days, newest decision first, in one read:

```bash
ac agentic outreach drafts list --status approved --status sending --status executed \
  --status rejected --status failed --since <now minus 7 days, ISO 8601 UTC> --sort newest_decided
```

`--status` repeats, and each value is literal. `--since` keeps the actions
decided at or after the time. `--sort newest_decided` needs a `--since` of the
last 31 days. Each row shows Decided and the reject or failure reason. The title shows the rows against the total, and a last line
prints the next `--offset` while more actions wait. Only the table output has
that line: with `--json`, compute the next offset as `offset + length(data)`
while `has_more` is true.

`get <action-id>` prints the person, the company, the campaign and its status,
the address read fresh (`to`: the email address, or the LinkedIn profile URL),
the decision rationale and objective, the inbound message the draft answers
(cut at 500 characters, a reply only), and the draft. It also prints the
decision ID.

`approve <action-id>` approves one proposed action. To approve the draft as it
is, give no edit flag. To edit and approve in one step, give the field: an
email takes `--subject` and `--body` (or `--body-file`), a LinkedIn note takes
`--note`, a LinkedIn message takes `--message`. A reply email takes no
`--subject`. Another flag returns exit code 2 and approves nothing. A field you
leave out keeps its draft text. The approve freezes the text, the address read now, and their
hash; a retry of the same approve is safe and returns the same action.

`approve` returns exit code 2 when the edit fails the draft check (`code` and
`field` in the output: `draft_empty`, `draft_too_long`, `draft_placeholder`,
`draft_link_in_note`). It returns exit code 5 with a `code` when the
enrollment ended (`enrollment_ended`), the campaign is not active
(`campaign_not_active`), the organization stopped Outreach
(`organization_stopped`), the person has no address now
(`recipient_missing`), or the action is no longer pending
(`action_not_pending`). Read the action again with `get` before you retry.

`reject <action-id>` rejects one proposed action. `--then regenerate` asks
for one new draft at once, and needs `--reason` (1 to 1000 characters): the
next draft reads it. Add `--remember` to keep the reason for the whole
campaign: each later draft of every person in it follows the reason. The
campaign keeps the newest 20. `--remember` is refused with any other `--then`.
`--then skip` says "not now": Outreach sends nothing and looks again after the
campaign's shortest follow-up wait. The person stays enrolled and the touch is
not counted. `--then switch_channel` asks for one new draft on the other
channel (an email becomes a LinkedIn draft, a LinkedIn draft becomes an email).
It needs a campaign that allows both channels and a person with an address on
the other one: `get` shows `can_switch_channel`. A switch to email also needs an
address that is not suppressed. A switch to LinkedIn also needs a sender with a
live LinkedIn connection and a person who did not decline and is not suppressed
on LinkedIn. `can_switch_channel` does not check these. `--then stop` ends the
person's enrollment and asks first; pass `--yes` to skip the question. With
stop, skip and switch_channel, `--reason` is optional. A retry of the same
reject is safe and returns the same action. `reject` returns exit code 5 with a
`code` when the enrollment ended (`enrollment_ended`), the action is no longer
pending (`action_not_pending`), or the switch is not possible
(`channel_unavailable`), and exit code 2 for a bad `--reason`. A paused
campaign or a stopped organization does not block a reject.

Do not approve an Outreach email with `ac agentic approvals`; that inbox
refuses it with exit code 5.

## Outreach Replies

```bash
ac agentic outreach replies list [--state reply_ready|needs_reply|replied|done ...] [--campaign-id <campaign-id>] [--since <iso-time>] [--limit 50] [--offset 0]
ac agentic outreach replies done <enrollment-id> [--reply-message-id <message-id>]
```

`replies list` reads one row per person who replied, newest reply first. The
id is the enrollment ID. `reply_ready` means Outreach wrote a draft that
answers the reply: review it with `drafts get <pending_action_id>`.
`needs_reply` means Outreach wrote no answer: reply by hand with
`ac inbox reply <inbox_thread_id> --channel <channel> --body "..."`, or close
it with `replies done`. The
default is the two open states. `--state replied` and `--state done` read the
replies a person dealt with, and `--since` keeps those handled at or after
the time. The table output ends with the counts of the Review tab (replies
ready, replies that need a reply, and drafts to approve that answer no reply)
and the people of each campaign who come due in the next 24 hours.

A reply sent by hand from the Inbox holds Outreach for that person: it writes
no draft and no follow-up until the person replies again.

## Organization Analytics

```bash
ac analytics overview [--period-days 30] [--json]
```

Shows cross-product output for the active organization. The reporting window
must be between 1 and 365 days.

```bash
ac analytics replies [--period-days 30] [--json]
ac analytics replies --category out_of_office
ac analytics replies --scope touches --channel email --category interested
```

Shows the replies of the period by category, then each reply with its person,
company, channel, category, excerpt and time. With no `--channel`, the total
equals the Replies tile of `ac analytics overview`.

- The categories are `interested`, `referral`, `out_of_office`, `unclear`,
  `not_interested` and `opted_out`. `--category` lists one of them.
- `--scope touches` lists the prospects touched on `--channel` in the period,
  by their reply. It matches one bar of the Outputs by channel chart, and it
  needs `--channel`. In this scope `--category no_response` is also valid.
- Automatic replies and bounces show on their own lines. They are not counted
  in Replies.

## Settings

The copilot approval framework and Memory of the active organization.

```bash
ac settings framework get
ac settings framework get --json
ac settings framework set --content-file ./framework.md
ac settings framework publish
ac settings framework publish --content-file ./framework.md
```

`set` saves the draft and leaves the published copy. `publish` without content
publishes the stored draft. Run `ac whoami` first: the commands act on the
selected organization.

Memory is what the apps know about the organization and about you. The company
part holds the Company profile, the services, the ideal customer profiles, the
offers, and the title and summary of each active document. The personal part
holds your profile, email signature and default writing style.

```bash
ac settings dossier get                  # Markdown to stdout, empty fields to stderr
ac settings dossier get --user           # add your profile, signature and writing style
ac settings dossier get --json           # the full record, with gaps and totals
ac settings dossier get > ./dossier.md
ac settings dossier pdf --user -o ./memory.pdf   # Memory as a PDF file
```

Memory lines are your own standing instructions for the apps, for example
"Sign off as Marc". Each line belongs to you in the active organization. No
other user reads or changes it. The email writer reads the `all` and `email`
lines. The chat reads the `all` lines. One user keeps at most 50 lines; a
51st `add` gets exit code 1 (HTTP 400).

```bash
ac settings memory list                                       # table, oldest first
ac settings memory list --json                                # {data, total, max_lines}
ac settings memory add --text "Sign off as Marc"              # --applies-to defaults to all
ac settings memory add --text "Use UK spelling" --applies-to email
ac settings memory edit <line-id> --text "Sign off as Marc C" # --text, --applies-to or both
ac settings memory remove <line-id> --yes
```

Memory suggestions are lines that the app learns from your edits to email
drafts. A suggestion shows how many emails and how many people the edit came
from. Accept one to add it as an `email` memory line; the 50-line cap applies,
so an accept at the cap gets exit code 1 (HTTP 400). A dismissed suggestion
does not come back. A suggestion that is no longer proposed gets exit code 5
(HTTP 409).

```bash
ac settings memory suggestions list                       # id, text, "N emails / M people"
ac settings memory suggestions list --json                # {data, total}; each has examples [{before, after}]
ac settings memory suggestions refresh                    # "Read N emails. M new suggestions."
ac settings memory suggestions accept <id>                # keep the suggested text
ac settings memory suggestions accept <id> --text "Sign off as Marc"
ac settings memory suggestions dismiss <id> --yes
```

## Launchpad

```bash
ac launchpad signal-preferences get
ac launchpad signal-preferences set --sort-mode recent --score-threshold 5 --score-direction above
ac launchpad signal-preferences set --group
ac launchpad signal-preferences set --clear-threshold
```

The threshold reads the 0-10 prospect score the launchpad rows show.
`set` preserves unspecified preferences; use `--clear-threshold` to remove
the score filter.

```bash
ac launchpad setup get
ac launchpad setup dismiss
```

`setup get` lists the five setup steps of the signed-in user (mailbox,
LinkedIn, ideal customer, Signals search, writing style) and which are done.
The Launchpad shows the checklist until every step is done or the user
dismisses it. `setup dismiss` hides it for good, on every device.

## Files (Images)

```bash
ac files images upload <file-path> --category avatars
ac files images delete <r2-object-key> [--yes]
```

Categories: `avatars`, `organization_logos`, `crm_company_logos`, `general_images`, `apps_assets`
Formats: .jpg, .jpeg, .png, .gif, .webp, .svg, .avif (max 1 MB)

## Apps

```bash
ac apps list [--org-id <id>] [--include-inactive] [--limit 100]
ac apps install <app-slug> [--org-id <id>]
ac apps uninstall <app-slug> [--org-id <id>] [--yes]
ac apps usage <app-slug> [--org-id <id>]
ac apps usage-event <app-slug> --event-type "page_view" [--metadata '{"page":"dashboard"}']
ac apps configs <app-slug> [--org-id <id>] [--no-mask-secrets]
ac apps update-config <app-slug> <config-key> --value "new-value" [--org-id <id>]
ac apps delete-config <app-slug> <config-key> [--org-id <id>] [--yes]
```

`--org-id` auto-resolves from your login session — only specify it when operating on a different org.

## Writing Styles

```bash
ac styles list [--include-inactive]
ac styles get <style-id>
ac styles create --name "Professional" [--prompt "..."] [--sample-email "..."] [--default]
ac styles update <style-id> [--name "Updated"] [--prompt "..."] [--default|--no-default] [--active|--inactive]
ac styles delete <style-id> [--yes]
ac styles train <style-id> [--num-examples 3]        # the API writes 1 to 10 example emails
ac styles feedback <session-id> --email-id <email-id> --rating 4 [--comments "Good but too formal"]
ac styles iterate <session-id> --email-id <email-id> --feedback "Make it more casual" [--rating 3]
ac styles analyze --text "First sample email..." [--text "Second sample email..."]
```

## Nylas (Email Integration)

```bash
ac nylas oauth-start [--provider google] [--return-path "/settings"]
ac nylas account
ac nylas org-accounts
ac nylas disconnect [--yes]
ac nylas send --to "jane@example.com" [--to "ada@example.com"] --subject "Hello" --body "Hi Jane..." \
  [--reply-to-message-id <id>]   # --body is plain text
ac nylas send-cap            # today's prospect emails against the daily cap
ac nylas update-signature --signature "<p>Best regards</p>"
ac nylas validate-signature --signature "<p>Best regards</p>"
```

## Agentic Conversations

```bash
ac agentic conversations list [--cursor <cursor>] [--limit 50] \
  [--draft-key <definition-key>]
ac agentic conversations create [--title "Project Discussion"] \
  [--draft-key <definition-key>]...
ac agentic conversations messages <conversation-id> [--cursor <cursor>] [--limit 50]
ac agentic conversations send <conversation-id> "What's on my plate today?" \
  [--entity-ref <kind>:<id>] [--idempotency-key <key>] [--draft '<json>']
```

The CLI sends one message and returns immediately. Read the answer with
`ac agentic conversations messages`; the browser owns the live event stream.
`send` takes the message text as a positional argument. There is no `--message`
flag and no single-conversation `get` command.

`--entity-ref` names a row the message is about, as `kind:id`. Repeat it for
each row. Each one enters the conversation entity scope before the turn runs,
so the turn resolves "this company" and a definition input can carry the id.
The scope survives the turn, so a later message needs no ref for the same row.

```bash
ac agentic conversations send <conversation-id> "Enrich this company." \
  --entity-ref crm.company:2f57d848-34df-4593-b144-c8815027db87
```

Name one row when you mean one row. Two rows of one kind make "this company"
ambiguous, and the platform asks which one instead of guessing.

### Draft conversations

A draft conversation writes a search for a form and starts no run. The Signals
search page opens one for `signals.search` and `people.signals`, the only two
keys a draft takes. `list` without `--draft-key` reads ordinary
chats only, so a draft conversation never appears in the chat list.

```bash
ac agentic conversations create --title Signals \
  --draft-key signals.search --draft-key people.signals
ac agentic conversations send <conversation-id> "UK fintechs that raised a Series B" \
  --draft '{"definition_key": "signals.search", "input": {"query": "UK fintechs that raised a Series B"}}'
ac agentic conversations messages <conversation-id> --json
```

`--draft` is the form state at send time, and it may be incomplete. The reply
carries the drafted search in `draft`: a `definition_key` and the product
`input`. Start it with `ac agentic runs start --key`. The draft keeps the
companies and people the form already lists, and the chat never adds a row.

## Resources (Knowledge Base)

```bash
ac resources list [--limit 50] [--offset 0]
ac resources upload <file-path> --name "Source Name" [--description "..."] [--tags "tag1,tag2"]
ac resources delete <resource-id> [--yes]
ac resources status <resource-id>
```

Formats: .pdf, .txt, .md, .docx (max 10 MB). `--name` is required.

## Notifications

```bash
ac notifications list [--unread-only] [--limit 50] [--offset 0]
ac notifications unread-count
ac notifications read <notification-id>
ac notifications read-all
ac notifications preferences                       # List type/channel preferences
ac notifications set-preference --type mention --channel email --enabled
ac notifications set-preference --type mention --channel in_app --disabled
ac notifications signals-settings                  # Minimum score and Signals saved searches
ac notifications set-signals-settings --min-score 70
ac notifications set-signals-settings --mute-search <saved-search-id> --unmute-search <saved-search-id>
```

Channel enum: `in_app`, `email`.

Signals notifications go to every member for every Signals saved search the member did not mute. They name the prospects with a new signal at or above the member's minimum score (0 to 100, default 50, shown as 5/10).

## Profiles

```bash
ac profiles me                                    # View your profile
ac profiles update [--first-name "Jane"] [--last-name "Smith"] [--bio "..."] \
  [--job-title "Developer"] [--avatar-url "..."] [--email "jane@example.com"] \
  [--notification-email "alerts@example.com" | --clear-notification-email]
ac profiles members                               # List org members
ac profiles set-organization <org-id>             # Switch active org (per-user)
ac profiles set-password                          # Mark password as set (post-magic-link)
ac profiles subscription                          # View current org subscription
ac profiles usage                                 # Period usage per action (calls, tokens) and the credit balance
```

> **"Send my notification emails somewhere else" → `ac profiles update --notification-email <address>`.** Every member can set it. It changes where notification emails and the daily digest go, not the login email.

> **"Switch active organization" → `ac profiles set-organization <org-id>`**, NOT `ac env use` (env is local/staging/production) and NOT `ac admin orgs` (which manages org records, not user's active org).


### Targeting settings

Owners, admins and assigned copilots can replace the active organization's ICPs:

```bash
ac settings targeting set --profiles-file ./icps.json --json
```

The file is a JSON array of profiles with `id`, `name`, `description` and
`country_codes` (ISO-2 codes). Keep existing IDs when editing profiles so offers
retain their selections. Omit `id` only for a new profile. An empty array clears
all profiles. This command does not grant access to general organization settings.
