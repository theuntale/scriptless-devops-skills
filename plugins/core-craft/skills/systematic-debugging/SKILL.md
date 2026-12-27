---
name: systematic-debugging
description: "Find the cause of a bug, failing test, red pipeline or odd behaviour before changing anything: reproduce, narrow, hypothesise, test one thing at a time. Use whenever something fails and the cause is not visible on the line. Not for typos, plain compile errors with an obvious fix, or live incidents (use incident response first)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Systematic debugging

Checked: 2026-12. Tool-independent.

## Rules
- Read-only on the real system until you have a cause. Extra logging, bisecting and experiments go on a scratch copy or separate worktree. A fix without a cause is a guess that may hide the bug.
- Change one thing at a time. Two changes at once and you learn nothing.
- Stop after two failed fixes and go back to step 1: the model of the problem is wrong.

## Steps
1. **Reproduce.** Get the smallest command or input that fails, and run it twice. If it is flaky, note how often. Cannot reproduce: collect logs and the environment details and say so; do not "fix" it blind.
2. **Read the error fully.** The first error in the log, not the last. Quote it. Note the file, line, version and environment.
3. **Compare with normal first.** Many alarms are expected behaviour; know the baseline before chasing an anomaly. In a new system look for common causes first, in an old stable one for rare ones.
3b. **What changed?** Last commits, dependency or tool versions, config, data, time (expiry, daylight saving, quota reset), environment. Compare a good run with the bad one side by side.
4. **List 2-4 hypotheses**, ranked by likelihood and cost to check. For each, write the check that would disprove it.
5. **Run the cheapest checks first.** Add logging or a debugger only where a hypothesis needs it. Record each result in two words: "ruled out", "supported".
6. **Narrow.** Bisect: by commit, by input size, by config line, by component boundary. Halve the search space each time.
7. **Fix the cause.** Write the failing test first when one is possible, see it fail for the right reason, then fix and see it pass.
A change that lines up with the failure is not proof of cause: it may only have exposed an older latent fault.
8. **Check for siblings.** Search for the same pattern elsewhere. Add the guard (test, validation, alert) that would have caught this.

## Verify
The original reproduction passes; the new test fails without the fix; the wider suite still passes. Quote the output.

## Failure modes
Treating a symptom (retry, sleep, raising a timeout); blaming the environment before ruling out your change; debugging the wrong copy (a stale build, a cached image, another branch).

## Human gate
Ask before any hypothesis check that touches production, real data or credentials, and before any fix applied to a shared system.

## Ask your AI
"Do not change any code yet. Reproduce the failure, quote the first error, list what changed since it last worked, and give me three ranked hypotheses with a read-only check for each."
