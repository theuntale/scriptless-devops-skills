---
name: devsecops-pipeline
description: "Place security checks in a delivery pipeline and decide which ones block a merge, which only advise, and who owns each finding; also a read-only security audit procedure for a repository you own. Use when adding or reviewing scanning in CI, when asked 'what should block the build', or for a first security pass on a repo. Not for the detail of one scanner (appsec-testing, secret-scanning-and-leaks), workflow hardening (ci-cd-hardening) or threat analysis (threat-modeling)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# DevSecOps pipeline

Checked: 2026-12. Tool-independent; named tools are examples (Semgrep, OSV-Scanner, Gitleaks, Trivy, CodeQL).

## Purpose and boundaries
Outcome: every change passes the cheapest useful checks early, expensive ones later, and each check has a stated action: **block**, **advise** or **report**. Out of scope: running scanners against systems you do not own, and tuning one scanner in depth.

## Inputs to ask for
Languages and package managers; where code is hosted and which CI runs it; deploy targets; who triages findings; the current merge and release path; what already runs.

## Steps
1. **Inventory (read-only).** List workflows, pre-commit config, branch protection and existing scanners. Write one line each: what it checks, when it runs, whether it blocks. Do not add anything yet.
2. **Place checks by cost and speed.** Typical order:
   - editor and pre-commit: secret detection, formatters (seconds);
   - pull request: secret scan of the diff, dependency scan against known-vulnerability data, SAST on changed code, workflow lint (minutes);
   - main or nightly: full-history secret scan, container and IaC scan, DAST against a staging copy (longer);
   - release: SBOM and provenance if you publish artifacts.
3. **Assign an action to each check.** Default policy:
   - **block**: a verified or high-confidence secret; a critical known-vulnerable dependency with a fix available (add "reachable" only if your tool can tell); a workflow with an injection or excess-permission finding;
   - **advise** (comment, no fail): medium findings, style-level SAST rules, new rules in their first two weeks;
   - **report** (dashboard or ticket): backlog debt, low severity, findings without a fix.
   A block rule needs an escape hatch with an owner and an expiry date (documented exception), never a silent skip flag.
4. **Baseline before blocking.** Run the check on the current tree, record existing findings as a baseline, and block only on new ones. Turning on a blocking scan against hundreds of old findings gets it disabled within a week.
5. **Decide ownership and SLA.** Each finding class has an owner and a time limit (for example: critical fix or documented exception in 7 days). Without an owner the check is decoration.
6. **Wire it in (mutating, after the plan is approved).** Add checks one per change, on a branch, using pinned versions of tools and actions (see ci-cd-hardening). Never grant a scan job more token permissions than it needs.
7. **Measure.** After a month: time added to the pipeline, false-positive rate per rule, findings fixed vs ignored. Remove or retune any rule that is ignored more than it is fixed.

## Repository security audit (read-only procedure, own repos)
1. Secrets: scan working tree and history (secret-scanning-and-leaks). 2. Dependencies: lockfiles present, scanner run, unmaintained packages noted. 3. Workflows: ci-cd-hardening checklist. 4. Access: who can push, merge, release; branch protection; token scopes. 5. Code: SAST on the main branch, manual look at trust boundaries (input parsing, auth, file and process execution). 6. Report: finding, evidence (file and line), severity, fix, owner. Mark false positives with the reason.

## Verify
Quote: the list of checks with their action and the pipeline run showing each one executing; one deliberately failing case per blocking rule on a scratch branch (for example a fake, obviously invalid secret-looking string) that goes red; then delete the scratch branch and confirm the string is not left in remote history.

## Failure modes
- Blocking on day one without baseline: the check is bypassed.
- One severity scale taken from the tool and never calibrated to your system.
- Scanners run only on main, so developers see findings after merge.
- Scan jobs given write tokens or production secrets.
- Findings pile up with no owner.

## Stop conditions
No named owner for findings: do not enable blocking. No baseline: advise only. Inputs missing: ask, do not guess.

## Human gate
Turning any check into a blocking rule; changing branch protection; granting or widening tokens; accepting a risk exception. Scanning only assets you own, with authorization.

## Ask your AI
"Review my CI configuration and propose a security-check plan: for each check say stage, tool, action (block, advise, report), runtime added, and the baseline command. Then write the workflow changes as a diff for one check only, with pinned tool versions, read-only token permissions, and no secrets in arguments. Do not run it."
