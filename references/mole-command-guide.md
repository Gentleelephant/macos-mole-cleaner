# Mole Command Guide

## Safety Order

Use this order by default:

1. `mo analyze`
2. `mo <command> --dry-run`
3. Confirm with user
4. `mo <command>`

## Core Commands

- `mo`:
  Open interactive menu.
- `mo analyze [path]`:
  Analyze disk usage and inspect large files/directories.
- `mo clean`:
  Deep cleanup for caches, logs, temp files, and similar junk.
- `mo uninstall`:
  Uninstall apps and remove related leftovers.
- `mo optimize`:
  Rebuild/refresh cache and system services.
- `mo purge`:
  Remove project build artifacts.
- `mo installer`:
  Find and remove installer files.
- `mo status`:
  Show live system health metrics.

## Recommended Flags

- `--dry-run`:
  Preview planned operations without deleting.
- `--debug`:
  Show detailed logs, useful for audit/troubleshooting.
- `--whitelist` (clean/optimize):
  Manage protected rules and exclusions.
- `--paths` (purge):
  Configure target project scan directories.

## Risk Notes

- Low risk: `mo analyze`, `mo status`
- Medium risk: `mo optimize` (system tuning behavior)
- High risk: `mo clean`, `mo uninstall`, `mo purge`, `mo installer`, `mo remove`

Always run high-risk commands with `--dry-run` first unless user explicitly requests otherwise.

## Operational Logs

Mole file operations are typically logged at:

```text
~/Library/Logs/mole/operations.log
```

Use logs to explain what was changed after cleanup runs.

## Source

Primary source: [tw93/Mole](https://github.com/tw93/Mole)
