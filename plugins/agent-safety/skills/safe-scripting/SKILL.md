---
name: safe-scripting
description: "Write or review an automation script (Bash, PowerShell, Python) so it is safe to run: idempotent, dry-run first, no secrets in arguments, clear logs, rollback. Use whenever an AI writes a script that touches files, services, cloud or CI, and before the human runs it. Not for application code or long-running services."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Safe scripting

Checked: 2026-12. Shell linters and analyzers (ShellCheck for Bash, PSScriptAnalyzer for PowerShell, ruff or bandit for Python) are advice tools: run them if installed, say so if not.

## Writing rules
1. **One job, small.** If it needs more than ~100 lines or branching state, it is a program: design it, test it.
2. **Strict mode.** Bash: `set -euo pipefail`. PowerShell: `Set-StrictMode -Version Latest` and `$ErrorActionPreference = 'Stop'`. Python: raise, never swallow exceptions.
3. **Dry-run by default** for anything that mutates; a flag opts into the real run. The dry run prints exactly what would change.
4. **Idempotent.** Running twice gives the same state. Check before create, upsert instead of insert, atomic write (temp file then rename).
5. **Quote and escape.** Arguments are lists, not concatenated strings. Never build a command line from untrusted text. Paths with spaces and non-ASCII must work; on Windows PowerShell 5.1 save script files as UTF-8 with BOM or keep them ASCII-only, and test with such a path.
6. **No secrets in arguments or logs.** Read from environment or a secret manager; arguments show up in process lists and shell history.
7. **Bounded blast radius.** Explicit target (account, host, directory), refuse empty variables (an empty path variable plus a recursive delete is the classic disaster), prefer move-to-archive over delete. An empty filter or list must never mean "all". Destructive automation has rate limits and sanity checks; an unused disk is not proof a machine is empty; a checker reports a mismatch and does not repair it itself; automation with admin power stops and hands over on any unsafe condition.
11. **Scheduled and long jobs.** Prefer skipping a run to risking a double run. Put the scheduled time in the job name so a restart launches only what is missing. A hung long job is not killed without checkpoints. Adding workers does not rescue a late job. Export progress while running. Output is committed under a unique name.
8. **Log and exit codes.** One line per action with timestamp; nonzero exit on any failure; summary at the end.
9. **Downloads pinned** by version and checksum/commit; never pipe a download into a shell.
10. **Rollback note** at the top: how to undo, or "cannot be undone: needs human approval".

## Review checklist (for the agent's own script, before presenting it)
Dry-run exists and was run? Every mutating line gated by it? Empty-variable guard on every delete/move? Target explicit? Secret-free? Second run harmless? Failure leaves a clear message and no half state? Linter output clean or explained?

## Verify
The agent runs the dry run on a scratch copy and shows its output. The human approves, or runs, the real run; then the log tail is shown. State what was not tested (other OS, large inputs, permissions).

## Human gate
Running against production, shared drives or real credentials; any recursive delete; any script that changes access or billing.

## Ask your AI
"Write a script for <task>. Requirements: dry-run default with an `apply` switch, idempotent, explicit target, refuses empty/unset inputs, no secrets in args or logs, logs each action, nonzero exit on failure, rollback note. Then review it against the checklist above and list the three riskiest lines. Run only the dry run on a scratch copy."
