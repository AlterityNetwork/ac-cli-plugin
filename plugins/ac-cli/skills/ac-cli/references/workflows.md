# Workflows Quick Reference

All workflow subcommands take `<workflow-id>` as their first positional argument. For full flag tables see `commands.md` (Workflows section).

## Runs

```bash
ac workflows runs create <workflow-id> [--input '{"key":"value"}'] [--idempotency-key <key>]
ac workflows runs list <workflow-id> [--limit 50] [--offset 0] [--include-archived | --archived-only]
ac workflows runs archive <workflow-id> <run-id>... [--yes]
ac workflows runs restore <workflow-id> <run-id>... [--yes]
ac workflows runs get <workflow-id> <run-id>
ac workflows runs logs <workflow-id> <run-id> [--limit 50] [--offset 0]
```

`--include-archived` returns active and archived runs together. `--archived-only`
returns only archived runs. The flags are mutually exclusive.

## Presets

```bash
ac workflows presets list <workflow-id> [--limit 50] [--offset 0]
ac workflows presets get <workflow-id> <preset-id>
ac workflows presets create <workflow-id> --name "Daily Sync" \
  [--description "..."] [--config '{"key":"value"}']
ac workflows presets update <workflow-id> <preset-id> --name "Updated Preset"
ac workflows presets delete <workflow-id> <preset-id> [--yes]
```

A preset holds a saved query. A workflow takes no schedule. To run a Signals
saved search on a schedule, use `ac agentic saved-searches schedule set` (see
`platform.md`).
Preset list rows include whole-history, non-archived run totals for runs,
companies, signals and people plus the latest run timestamp. These totals do
not depend on which run-history page was read.

## CSV Parsing

```bash
ac workflows csv-parse <file.csv>            # a list of companies
ac workflows csv-parse-people <file.csv>     # a list of contacts
```

Each parser refuses a file of the other kind, so a contacts export is never read as a company list.

Each parse answers an `upload_id`, the file `columns` (header, up to 3 samples, and the target each one is used as), row `counts` (ready, repeats, skipped) and the `skipped_rows`. Check a changed column mapping before you start a run. The check calls no model:

```bash
ac workflows csv-check --upload-id <id> --kind companies|people \
  --map "Company=name" --map "Site=website" --skip "Notes"
```

`--map Header=target` is repeatable. `--skip Header` leaves a column unused. Naming one header in both is refused with exit 2. Start the enrich run with the same mapping: see `agentic-runs.md`.

## Discovered Companies (from workflow runs)

```bash
ac workflows run-companies list <workflow-id> [--limit 50] [--offset 0] [--include-in-crm] [--sort-by lead_score] [--min-lead-score 5]
ac workflows run-companies list-by-run <workflow-id> <run-id>
ac workflows run-companies add-to-crm <workflow-id> --company-ids id1,id2
ac workflows run-companies crm-count <workflow-id>
ac workflows run-companies delete <workflow-id> --company-ids id1,id2 [--yes]
```

## Discovered People (from workflow runs)

```bash
ac workflows run-people list <workflow-id> [--limit 50] [--offset 0] [--include-in-crm]
ac workflows run-people list-by-run <workflow-id> <run-id>
ac workflows run-people company-match-preview <workflow-id> --person-ids id1,id2
ac workflows run-people company-search <workflow-id> --query "acme"
ac workflows run-people add-to-crm <workflow-id> --person-ids id1,id2 [--overrides-file overrides.json]
ac workflows run-people crm-count <workflow-id>
ac workflows run-people delete <workflow-id> --person-ids id1,id2 [--yes]
```

The list response includes workflow-wide title, location, and source filter
options. Use `--json` to consume the complete `filter_options` object.
