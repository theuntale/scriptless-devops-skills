---
name: verification-before-completion
description: "Before saying work is done, fixed, passing or deployed, run the check that proves it and quote the evidence. Use right before any \"done\" message, commit, pull request or handoff. Not for exploratory questions or work that has no check to run."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Verification before completion

Checked: 2026-12. Tool-independent.

A claim of success is a statement about the world. The only support for it is output you saw in this session, after the last change.

## Steps
1. **Name the claim.** One sentence: "the pipeline passes", "the service answers on /health", "the migration is applied".
2. **Pick the check that would fail if the claim were false.** Prefer the real signal (the pipeline run, the endpoint, the query) over a proxy (the file exists, the command exited 0).
3. **Run it after your last edit.** A result from before the edit does not count. If nothing changed since a passing run and you can say so, reuse it and say so.
4. **Read the output, not the exit code.** Look for skipped tests, zero tests collected, warnings treated as success, a different environment than the one the claim is about.
5. **Report with evidence.** Result first, then the command and the relevant tail of its output (a few lines, no secrets). Then say what you did not verify: other environments, other platforms, large inputs, permissions, long-running behaviour.

## Verify the verifier
A check that cannot fail proves nothing. For a new test or alert, break the thing on purpose (on a scratch copy) once and confirm the check goes red.

## Failure modes
- "Should work": a prediction presented as a result.
- Verifying the neighbour: tests of the code you did not change, or a dev environment when the claim is about production.
- Partial runs: only the fast subset ran. Say which part ran.
- Pending is not green: a pipeline still running is not a pass. Say it is pending and when you will look again, or end the session with a note.

## Human gate
Break-on-purpose tests run on a scratch copy only. Ask first before any check that writes to a shared system (a production smoke test that creates data).

## If the check fails or cannot run
Report "not done", quote the failure, and do not claim success. Say what is needed to run the check.

## Ask your AI
"Before you tell me this is done, list the claim, the check that would prove it, run it, and show me the last 10 lines of output. Then list what you could not check."
