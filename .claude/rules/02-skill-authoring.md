---
paths:
  - "plugins/**"
---

# Skill Authoring

`plugins/ac-cli/skills/ac-cli/SKILL.md` is the live example of the frontmatter and the body
structure. The `description` carries most of the trigger weight: third person, trigger-rich,
at most 1024 characters. Claude Code joins `description` and `when_to_use` in the skill
listing and cuts the result at 1536 characters, so keep the two together under that.

## Rules

- `SKILL.md` has at most 500 lines. Per-domain detail belongs in `references/`.
- `allowed-tools` lists specific binaries (`Bash(ac *)`). Open `Bash` is forbidden: it bypasses permission prompts for unrelated commands.
- Step 0 always runs `pip install --upgrade agencycore-cli`. Never assume the CLI is present.
- Never expose credentials in examples: use `<company-id>`, `user@example.com`. Ask the user for credentials, then run `ac login` for them.
- References go one level deep from `SKILL.md`. Do not chain SKILL -> A -> B. Reference files may link to each other, but the skill must not need multi-hop traversal.
- The skill body holds orientation, cross-cutting patterns and the 6 core recipes. Flag tables and per-domain command lists live in `references/`.

## references/

`commands.md` holds the exhaustive flag tables: update it when the CLI adds, removes or renames a flag. Each other file is the quick reference for one domain: update it when that domain's CLI surface changes. `workflows-recipes.md` holds the multi-step recipes outside the core 6 in `SKILL.md`. The source of truth for flags is the Typer definitions in `ac-cli/src/ac_cli/commands/`.

## Evals

`evals/evals.json` is the regression suite and `evals/run.py` runs it (`evals/README.md` has the assertion vocabulary). Prefer behavior assertions (commands run, files read) over chat-text matching.

## Checks

Load and trigger tests: `CLAUDE.md` (Testing Changes). After an edit, run `wc -l` on `SKILL.md` and the eval suite.
