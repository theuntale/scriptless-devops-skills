# Changelog

## 1.0.0 (2026-12)

First tagged release. Versions of all seven plugins and `CITATION.cff` are 1.0.0.

Rules added to existing skills (no new skills):
- **systematic-debugging**: flaky failures (record every run, find the sequence only failing runs share), bisect sanity check on both ends, probes that hide races, undo a failed attempt before the next, three failed fixes means question the design, fix the right side when a test is red, negative controls.
- **ci-pipeline-design**: gates that fail on a finding (prove it with a known-bad input), `continue-on-error` needs a reason, commit-stage time budget, build once and promote the same artifact, clean workspaces, idempotent runner setup, back-out step and side-effect-free trials.
- **git-trunk-flow**: one fix attempt then revert, urgent fixes use the normal gate, small steps, switches for unfinished work, treating stored formats as interfaces, tracked workarounds.
- **agent-change-safety**: release identity, rollback-first rule, smoke test, rehearsed rollback.
- **postmortem-blameless**: all contributing factors, leading-signal alerts, emergency fixes through the gate, rollback or fix-forward recorded.
- **backup-restore-dr**: name each stateful component and time a full rebuild.
- **agent-and-llm-security**: no secrets through elicitation forms, explicit allow-list of MCP servers and tools.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
