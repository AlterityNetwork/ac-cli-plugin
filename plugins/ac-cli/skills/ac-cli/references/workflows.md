# Workflows Quick Reference

`ac workflows` parses CSV files for an enrich run. For full flag tables see `commands.md` (Workflows section).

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
