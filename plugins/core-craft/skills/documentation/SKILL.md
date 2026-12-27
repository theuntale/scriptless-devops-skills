---
name: documentation
description: "Write short, correct docs that a stranger can follow: README, runbook, onboarding note, how-to, decision note. Use when code, infrastructure or a process changed and the docs must follow, or when asked to write docs. Not for API reference generated from code or for marketing text."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Documentation

Checked: 2026-12. Tool-independent.

## Pick the type first
| Type | Reader asks | Shape |
|---|---|---|
| README | What is this, should I care, how do I start? | Purpose, who it is for, 60-second start, links |
| How-to | How do I do X? | Prerequisites, numbered steps, expected result, common mistakes |
| Runbook | It is broken, what do I do now? | Symptom, severity, read-only checks, mitigation (with approval marks), rollback, proof of recovery, escalation |
| Reference | What exactly does X accept? | Tables, exact names, defaults |
| Explanation | Why is it built this way? | Context, decision, alternatives rejected |

One document, one type. Mixing them is how docs rot.

## Steps
1. **Find the reader and their moment.** A person at 3 a.m. with a pager needs a runbook with copyable steps; a new teammate needs a README.
2. **Verify every claim against the system.** Run read-only commands, open the files, follow your own steps on a clean copy. Test mutating commands in a sandbox or with approval; mark any you could not test `unverified`. A doc not tested by following it is a draft.
3. **Write the first screen last, but make it the best:** what it is, the one command or link that matters.
4. **Short sentences, exact names.** Real file names, real flags, real menu labels. Mark mutating commands and say what they change. Put the expected output after a command when it is not obvious.
5. **One home per fact.** Link instead of copying. Delete what the code or tool already says.
6. **Date what decays.** Tool versions and URLs get `Checked: YYYY-MM`.
7. **Update in the same change as the code.** A pull request that changes behaviour and not its doc is incomplete.

## Verify
A fresh session or colleague follows the doc with nothing else and reports where they got stuck. Fix those places. Links resolve; names match the code (search for old names after a rename).

## Failure modes
Wall of text before the first command; screenshots of text; "simply" and "just"; documenting intentions instead of behaviour; secrets or personal paths pasted from a terminal.

## Human gate
Ask before publishing docs outside the team. Never put credentials or customer data in a doc; internal addresses only where the audience already has access.

## Ask your AI
"Write a runbook for <service>. Symptom first, then read-only checks, then mitigation steps marked as needing my approval, then rollback, then the signal that proves recovery. Use only commands you verified exist; mark anything you could not verify."
