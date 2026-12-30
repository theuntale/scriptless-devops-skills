# Changelog

## Unreleased

- README opening names the tools and topics the skills cover.
- README links the related repositories `trunkline-harness` and `trunkline-harness-inspector`.
- `git-trunk-flow`: the same obstacle met twice is fixed at its cause, not worked around again.

## 1.0.1 (2026-12)

Fixes after a review of 1.0.0. Versions of all seven plugins and `CITATION.cff` are 1.0.1. No new skills.

- Each plugin folder now carries `LICENSE` and `NOTICE.md`, so an installed copy keeps them.
- One rule for force-push and history rewrite, and one for pushing to main (`git-trunk-flow`, `agent-change-safety`, `CLAUDE.snippet.md`).
- `git-trunk-flow`: the pre-push check looks at the commits to be pushed, not the already committed tree.
- Incidents: compromised snapshots are kept as evidence; the snippet separates an outage from a compromise; phishing response saves evidence before cleaning a device.
- `iac-terraform`: applying to a shared environment needs a yes per plan; `import` is marked as mutating.
- Smaller fixes: EndpointSlices, the non-root image check, redacted baseline scan, key login before disabling SSH passwords, offline mode before the first scan, step order in `safe-scripting`, short glossary in `docs/USING.md`, article install advice.

## 1.0.0 (2026-12)

First tagged release. Versions of all seven plugins and `CITATION.cff` are 1.0.0.

Practice areas covered in more depth:
- **systematic-debugging**: flaky failures (record every run, find the sequence only failing runs share), bisect sanity check on both ends, probes that hide races, undo a failed attempt before the next, three failed fixes means question the design, fix the right side when a test is red, negative controls.
- **ci-pipeline-design**: gates that fail on a finding (prove it with a known-bad input), `continue-on-error` needs a reason, commit-stage time budget, build once and promote the same artifact, clean workspaces, idempotent runner setup, back-out step and side-effect-free trials.
- **git-trunk-flow**: one fix attempt then revert, urgent fixes use the normal gate, small steps, switches for unfinished work, treating stored formats as interfaces, tracked workarounds.
- **agent-change-safety**: release identity, rollback-first rule, smoke test, rehearsed rollback.
- **postmortem-blameless**: all contributing factors, leading-signal alerts, emergency fixes through the gate, rollback or fix-forward recorded.
- **backup-restore-dr**: name each stateful component and time a full rebuild.
- **agent-and-llm-security**: no secrets through elicitation forms, explicit allow-list of MCP servers and tools.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
