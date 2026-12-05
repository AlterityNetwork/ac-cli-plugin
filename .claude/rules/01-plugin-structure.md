---
paths:
  - ".claude-plugin/**"
  - "plugins/*/.claude-plugin/**"
  - "scripts/**"
---

# Plugin Structure

## Marketplace Registration

Two levels. `.claude-plugin/marketplace.json` groups plugins under the namespace `agencycore-plugins`. `plugins/<name>/.claude-plugin/plugin.json` holds one plugin's metadata. Consumers install `<plugin-name>@<namespace>`, for example `ac-cli@agencycore-plugins`.

The marketplace also lists `agencycore-design`. That plugin lives in `ac-design-system` and has its own version. Do not edit or bump it here.

A new plugin needs its `plugin.json` path added to `scripts/bump-version.sh`, or the pre-commit hook does not bump it.

## Naming

All names are kebab-case: the namespace, plugin directories, skill directories and the `name` in `plugin.json` (`agencycore-cli`). Cowork validation requires it.
