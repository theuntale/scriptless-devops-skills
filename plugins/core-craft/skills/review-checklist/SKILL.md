---
name: review-checklist
description: "Review a change, pull request or whole repository in a fixed order with severity labels and a short report. Use before merging a risky change, when asked for a code or infrastructure review, or for a repo audit. Not for security-specific audits (use the security skills) or for style nitpicks a linter already covers."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Review checklist

Checked: 2026-12. Tool-independent. Works on a diff, a pull request or a repository.

## Order
0. **Gather.** Get the diff against the base branch (or the repository tree for an audit), read the stated intent and the pipeline result. Edit nothing. For a whole repository, apply 2-7 per area (entry points, data, deploy, CI) and sample, say what you sampled.
On an S1, report it at once, then finish the review or list the steps not reviewed.
1. **Intent.** What problem does it solve? Does the change do that and only that? Unrelated edits are a finding.
2. **Correctness.** Walk the changed paths with one normal input, one empty, one hostile. Off-by-one, null, time zones, concurrency, retries, partial failure.
3. **Tests.** Does a test fail without the change? Do tests assert behaviour, not implementation? Deleted or skipped tests need a reason. Break the new code on purpose (flip a condition to true or false): if no new test fails, the tests are too weak.
4. **Blast radius.** What else reads this: callers, other repos, configs, dashboards, data on disk or in a database? Is the change reversible? Migration ordering? Backward compatibility of formats and APIs?
5. **Operations.** Logging without secrets, timeouts, resource limits, rollout and rollback plan, alerts that would catch failure, cost impact.
6. **Security basics.** New inputs validated, no secrets in code or logs, least privilege, new dependencies pinned and justified, CI permissions not widened.
7. **Readability and docs.** Names, comments that explain why, docs updated in the same change.

## Severity
- **S1 blocker:** data loss, security hole, broken main path, irreversible without notice.
- **S2 should fix:** wrong in an edge case, missing test for risky code, unclear rollback.
- **S3 consider:** simplification, naming, small risk.
- **S4 note:** praise or context, no action.

## Report format
Start with the verdict (merge, merge after fixes, do not merge) and the count per severity. Then each finding: `S2 path:line` problem, why it matters, suggested fix. Then what you did not review. No style findings that a formatter or linter would catch; say "run the linter" once.

## Verify
Every finding quotes a line or output. You ran the tests or say you did not. Findings are about the change, not the author.

## Human gate
The reviewer reports; the human decides. Never merge, approve or push on the reviewer's own authority.

## Ask your AI
"Review this diff in the order of the checklist. Report S1-S3 findings with path:line, then list what you did not check. Do not edit files."
