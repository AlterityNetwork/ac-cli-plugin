# AgencyCore CLI Plugin

Claude Code marketplace plugin with one unified skill (`ac-cli`) that drives the AgencyCore CLI (`ac`). JSON metadata and Markdown only: no application code, no build step.

## Critical Rules

1. `SKILL.md` is the product. Claude reads it at runtime, so keep it accurate and tested against the latest CLI.
2. `plugin.json` and `marketplace.json` carry the same `ac-cli` version (see Versioning).
3. Push straight to `main`: this repo has no `staging`. Use `ALLOW_MAIN_PUSH=1 git push` to pass the inherited pre-push hook.
4. API↔CLI parity: when `ac-cli` changes a user-facing `ac …` command, mirror it here. The steps are in the parent `api-cli-parity.md` (step 2). Re-derive flag tables from the Typer definitions in `ac-cli/src/ac_cli/commands/`.

## Layout

- `.claude-plugin/marketplace.json`: registry (namespace `agencycore-plugins`).
- `plugins/ac-cli/.claude-plugin/plugin.json`: plugin manifest.
- `plugins/ac-cli/skills/ac-cli/`: `SKILL.md`, `references/`, `evals/`.
- `scripts/bump-version.sh`: the pre-commit version bump.

All operations delegate to the `agencycore-cli` package, which the skill installs from PyPI at runtime.

## Versioning

The pre-commit hook (`scripts/bump-version.sh`, installed by the parent `install-submodule-hooks.sh`) bumps the patch version in both files and stages them. For a minor or major bump, set `X.Y.0` in both files first. The hook then lands `X.Y.1`.

## Installation (users)

```bash
/plugin marketplace add AlterityNetwork/ac-cli-plugin
/plugin install ac-cli@agencycore-plugins
```

## Testing Changes

An installed plugin reads the cached copy in `~/.claude/plugins/cache/agencycore-plugins/ac-cli/<version>/`, not this working tree. An edit here has no effect on a marketplace install until you publish: `ALLOW_MAIN_PUSH=1 git push origin main`, then `/plugin update ac-cli@agencycore-plugins` in the session.

Test before you publish:

```bash
python plugins/ac-cli/skills/ac-cli/evals/run.py --runs 2 --model haiku   # claude -p with --plugin-dir on this tree
claude --plugin-dir ./                                                    # interactive
```

Trigger pitfalls:

- With `ac-cli/` source in cwd or on `--add-dir`, Claude may grep the source instead of loading the skill. Test from a clean cwd.
- `--plugin-dir` only makes the plugin discoverable. `enabledPlugins` in the parent `.claude/settings.json` enables it.
- A generic phrase without "ac" or "AgencyCore" ("schedule a workflow", "upload a PDF") needs an explicit object-noun match in the skill description.

## Rules

- `.claude/rules/01-plugin-structure.md`: manifests, marketplace, naming (loads on touch).
- `.claude/rules/02-skill-authoring.md`: `SKILL.md`, references, evals (loads on touch).
