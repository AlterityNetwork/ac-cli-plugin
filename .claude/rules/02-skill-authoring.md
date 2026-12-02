---
paths:
  - "plugins/**"
---

# Skill Authoring

## SKILL.md Structure

Every skill file has two parts: a YAML frontmatter block and a Markdown body. Both load only when the skill is triggered — the frontmatter `description` is what Claude sees during auto-discovery, so it carries most of the trigger weight.

### Frontmatter (YAML)
```yaml
---
name: ac-cli
description: >
  Short, third-person, trigger-rich. Front-load the use case in the first
  sentence. Include the natural phrases users say (e.g. "ac commands", "CRM",
  "draft an email"). Max 1024 chars when rendered.
when_to_use: >
  Optional refinement of when to fire. Use to disambiguate from overlapping
  skills.
allowed-tools:
  - Bash(ac *)
  - Bash(pip *)
  - Bash(uv *)
  - Bash(pipx *)
  - Bash(jq *)
argument-hint: "[command or question]"
---
```

- `description` drives auto-trigger matching — write in third person, include keywords users naturally say, keep under 1024 chars
- `when_to_use` (optional) refines the trigger; treat it as an extension of the description
- `allowed-tools` lists specific binaries with glob patterns (`Bash(ac *)`, `Bash(pip *)`, `Bash(uv *)`, `Bash(pipx *)`, `Bash(jq *)`). Open `Bash` is forbidden: it bypasses permission prompts for unrelated commands
- `argument-hint` shows in help text

### Body (Markdown)

The body is Claude's runtime guide. Target structure:

1. **Step 0 — Install** — Always run `pip install --upgrade agencycore-cli` first; never assume the CLI is present
2. **Step 1 — Authenticate** — `ac whoami`; if not logged in, ask the user for credentials and run `ac login` for them
3. **Output Modes** — `--json` semantics
4. **Domain Map** — pointer table to `references/<domain>.md`
5. **Important Patterns** — tags, dates, pagination, cron, JSON input, upload constraints (cross-cutting only)
6. **Dry-Run / Preview Patterns** — every irreversible mutation paired with its preview command
7. **Exit Codes** — semantic table (0 success, 1 generic, 2 validation, 3 not found, 4 auth, 5 conflict, 6 plan refusal)
8. **JSON-First Scripting** — canonical `ac … --json | jq …` recipes
9. **Common Workflows** — 6 highest-signal multi-step recipes (others go in `references/workflows-recipes.md`)
10. **Agent-Friendly Features** — JSON errors, `AC_YES=1`, exit codes
11. **Troubleshooting** — error → fix table

## Size Budget

- **`SKILL.md` ≤ 500 lines.** Per-domain detail belongs in `references/`.
- **References ≤ 1 level deep from `SKILL.md`.** Do NOT chain references (SKILL → A → B). Reference files may link to each other for cross-reference, but the skill must not require multi-hop traversal.
- One reference file per domain. The exhaustive flag table stays in `references/commands.md`.

## Rules for Editing SKILL.md

- **Install first, always**: Step 0 must run `pip install --upgrade agencycore-cli`
- **Never expose credentials in examples**: use `<company-id>`, `user@example.com`
- **Ask the user for creds, then run `ac login` for them**: do not tell the user to run login themselves
- **Keep commands tested** against the current `ac` version
- **Push detail to references**: the skill body is for orientation, patterns, and the 6 most common cross-domain recipes; flag tables and per-domain command lists live in `references/`

## references/

`ls references/` lists the files. `commands.md` holds the exhaustive flag tables, so update it when the CLI adds, removes or renames a flag. Each other file is the quick reference for one domain (crm, sequences, workflows, admin, platform, inbox, agentic-runs, auth-env); update it when that domain's CLI surface changes. `workflows-recipes.md` holds the multi-step recipes outside the core 6 in `SKILL.md`. The source of truth for flags is the Typer definitions in `ac-cli/src/ac_cli/commands/`.

## Evals

`evals/evals.json` is the regression suite. `evals/run.py` is the runner — spawns `claude -p --plugin-dir <local>` per scenario, captures Bash/Read/Skill tool calls, grades against assertions. `evals/test_run.py` holds the offline unit tests for the runner. `evals/README.md` documents the assertion vocabulary (`command_matches`, `command_sequence`, `reads_file`, `auth_check_first`).

```bash
python evals/run.py --runs 2 --workers 8 --model haiku
```

Prefer behavior assertions (commands actually executed, files actually read) over chat-text matching.

## Checks

Load and trigger tests: `CLAUDE.md` (Testing Changes). After an edit, run `wc -l plugins/ac-cli/skills/ac-cli/SKILL.md` (at most 500) and the eval suite.
