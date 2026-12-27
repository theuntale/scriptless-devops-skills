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
- Stop after two failed fixes and go back to step 1: the model of the problem is wrong. Undo a failed attempt before the next one (`git restore` the files of that attempt; never `git reset --hard`, and never touch someone else's edits). Three failed fixes in a row: question the design with the human before a fourth.
- Take flags, parameters and defaults of a tool from `--help`, the docs or the source, not from memory.

## Steps
1. **Reproduce.** Get the smallest command or input that fails, as one command with an exit code, and run it twice. If it is flaky, run it N times and record the pass rate and the full log of every run, passing and failing; look for an event sequence that appears only in failing runs. A retry or a longer timeout is not a fix, and a stand-in built from your guess about the mechanism fails for new reasons: amplify the real trigger instead. Cannot reproduce: collect logs and the environment details and say so; do not "fix" it blind.
2. **Read the error fully.** The first error in the log, not the last. Quote it. Note the file, line, version and environment.
3. **Compare with normal first.** Many alarms are expected behaviour; know the baseline before chasing an anomaly. In a new system look for common causes first, in an old stable one for rare ones.
3b. **What changed?** Last commits, dependency or tool versions, config, data, time (expiry, daylight saving, quota reset), environment. Compare a good run with the bad one side by side.
4. **List 2-4 hypotheses**, ranked by likelihood and cost to check. For each, write the check that would disprove it.
5. **Run the cheapest checks first.** Add logging or a debugger only where a hypothesis needs it. Record each result in two words: "ruled out", "supported".
6. **Narrow.** Bisect: by commit (`git bisect run <cmd>`), by input size, by config line, by component boundary. Halve the search space each time. First run the check on both ends: the good end must pass and the bad end fail, or the search runs the wrong way. Where several components talk, log what enters and leaves each boundary once and see where the value first goes wrong.
6b. **Hidden inputs and probes.** A "random" failure usually has a hidden input: clock, seed, hash or iteration order, thread timing, environment; confirm which file, interpreter or binary really runs. A probe (log line, debugger, sleep) can hide a race: if the failure vanished after you added one, call the fix unproven. Remove every probe before you finish and check the diff for leftovers.
7. **Fix the cause.** Write the failing test first when one is possible, see it fail for the right reason, then fix and see it pass.
A change that lines up with the failure is not proof of cause: it may only have exposed an older latent fault.
7b. A fix "works" only when you can name the check that failed before and passes now. Before trusting a negative (empty grep, green script, no error in the log), make the same probe catch a known-bad case once. When you brief another agent or person, give symptoms and conditions, not your theory.
8. **Check for siblings.** Search for the same pattern elsewhere. Add the guard (test, validation, alert) that would have caught this.

## Verify
The original reproduction passes; the new test fails without the fix; the wider suite still passes. Quote the output.

## Failure modes
Treating a symptom (retry, sleep, raising a timeout); turning a red test green by editing the test when the system was wrong (ask which of the two is wrong); several changes at once; guessing for more than 10 to 15 minutes without a written log of hypothesis, experiment and result; blaming the environment before ruling out your change; debugging the wrong copy (a stale build, a cached image, another branch).

## Human gate
Ask before any hypothesis check that touches production, real data or credentials, and before any fix applied to a shared system.

## Ask your AI
"Do not change any code yet. Reproduce the failure, quote the first error, list what changed since it last worked, and give me three ranked hypotheses with a read-only check for each."
