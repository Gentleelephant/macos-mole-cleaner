---
name: macos-mole-cleaner
description: Analyze, audit, and safely reclaim macOS disk space with Mole CLI. Use when users ask to clean Mac storage, scan large files, optimize system storage, remove installer leftovers, or uninstall apps and related residue (e.g., "帮我清理 Mac 磁盘空间", "用 Mole 扫描大文件", "优化系统存储", "卸载软件").
---

# macos-mole-cleaner

## Overview

Use Mole (`mo`) to inspect disk usage and clean space on macOS with a safety-first workflow.
Default to analysis and dry-run previews before any destructive action.
Default to Chinese output when the user writes in Chinese.

## Workflow

1. Verify prerequisites.
2. Estimate and explain cleanup candidates.
3. Run dry-run previews for destructive commands.
4. Ask for explicit confirmation before deletion.
5. Execute selected cleanup actions.
6. Report reclaimed space and next recommendations.

## Step 1: Verify Prerequisites

Run:

```bash
uname -s
command -v mo
mo --version
```

If `mo` is missing, install with Homebrew:

```bash
brew install mole
```

If the environment blocks privileged/system commands, ask for approval before continuing.

## Step 2: Baseline and Analysis

Collect baseline free space first:

```bash
df -h /
```

Then analyze storage hotspots:

```bash
mo analyze
```

For external drives only:

```bash
mo analyze /Volumes
```

Prefer `mo analyze` first because it supports safer cleanup flows via Finder Trash interactions.

## Step 3: Safe Preview Before Cleanup

For destructive commands, run `--dry-run` before real execution.

```bash
mo clean --dry-run
mo uninstall --dry-run
mo purge --dry-run
mo installer --dry-run
```

When troubleshooting or auditing behavior, add debug logs:

```bash
mo clean --dry-run --debug
```

## Step 4: Confirm Scope with User

Before deletion, summarize:

- Which command will run.
- Which file/app categories are affected.
- Estimated reclaimable space (from preview output).
- Whether rollback is possible.

Require explicit user confirmation for any destructive step.

Before high-risk cleanup (for example `mo clean`, `mo uninstall`, `mo purge`, `mo installer`), strongly recommend a backup or snapshot (for example Time Machine) to reduce rollback risk.

## Step 5: Execute Cleanup Actions

Choose commands based on user intent:

- Deep cleanup: `mo clean`
- App uninstall with leftovers: `mo uninstall`
- Refresh caches/services: `mo optimize`
- Remove build artifacts: `mo purge`
- Remove installer packages: `mo installer`

If user asks to uninstall software, use this order:

1. Run `mo uninstall --dry-run`.
2. Let user confirm selected apps.
3. Run `mo uninstall`.
4. Summarize removed apps and reclaimed space.

## Step 6: Validate Outcome and Report

After execution:

```bash
df -h /
```

Provide:

- Space reclaimed (before vs after).
- Commands executed.
- Any skipped items or safety blocks.
- Next safe optional actions.

## Output Templates (Chinese First)

Use the concise templates in [references/cleanup-output-templates.md](references/cleanup-output-templates.md).

For analysis-only requests, return:

1. 当前磁盘概况
2. 主要占用来源
3. 可清理候选项（按风险分级）
4. 下一步建议命令（默认 dry-run）

For destructive requests, return:

1. 计划执行命令
2. 影响范围
3. 预计释放空间
4. 请用户明确确认（是/否）

For post-cleanup reports, return:

1. 执行摘要
2. 空间变化（前后对比）
3. 实际清理内容
4. 未执行项与原因
5. 后续可选动作

## Guardrails

- Before high-risk cleanup, advise creating a backup/snapshot first (for example Time Machine).
- Never run destructive Mole commands without a dry-run unless the user explicitly asks to skip preview.
- Never use shell-level `rm` as a shortcut when Mole can do the task.
- Prefer narrow-scope actions (specific app uninstall or specific paths) over broad cleanup.
- When uncertain, stop and ask for confirmation.

## Command Reference

Read [references/mole-command-guide.md](references/mole-command-guide.md) for command intents, risk levels, and recommended pairing (`analyze`, `--dry-run`, then execute).
