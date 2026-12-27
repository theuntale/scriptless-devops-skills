---
name: ci-cd-hardening
description: "Review and harden CI/CD pipelines, mainly GitHub Actions: untrusted pull request text and forks, pull_request_target and workflow_run traps, minimal token permissions, pinned actions, self-hosted runner isolation, OIDC instead of stored keys, branch protection, artifact trust. Use when writing, reviewing or auditing workflows, runners or release automation. Not for scanner tuning (appsec-testing) or secret leaks (secret-scanning-and-leaks)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# CI/CD hardening

Checked: 2026-12. Checked against GitHub Actions security documentation; linters such as zizmor (static analysis for GitHub Actions) and OpenSSF Scorecard are advice tools. Other CI systems: same ideas, different syntax. Own pipelines only.

## Purpose and boundaries
Outcome: a pipeline where untrusted input cannot run code with privileges, tokens can do little, and what you ship can be traced. Out of scope: host OS hardening of runner machines beyond isolation rules.

## Steps (read-only audit first)
1. **List triggers per workflow.** Flag `pull_request_target`, `workflow_run`, `issue_comment`, `workflow_dispatch` with inputs. The first three run with more privilege than `pull_request` from a fork; dispatch needs write access to start, but its inputs are an injection vector (step 3).
2. **Untrusted code checkout.** A privileged trigger must not check out or execute pull-request code (build, test, install scripts). If it must, split into two workflows: an unprivileged one that builds and uploads an artifact, and a privileged one that treats that artifact as untrusted data.
3. **Script injection.** Find every `${{ ... }}` expression inside `run:` or script inputs that includes attacker-influenced values (PR title and body, branch name, issue text, commit message, author name). Fix: pass the value through an intermediate environment variable (`env: TITLE: ${{ github.event.pull_request.title }}`) and use the quoted shell variable, or use an action instead of an inline script.
4. **Token permissions.** Default token read-only at repo or org level; each workflow and job declares `permissions:` with only what it needs. Look for `write-all`, missing blocks, and jobs that have write access but only run tests.
5. **Third-party actions.** Pin to a full-length commit SHA (or use the host's workflow dependency lockfile where available, which GitHub currently describes as the strongest option). A tag can be moved. Read the action's source for what it does with your secrets. Keep pins current through a reviewed update process.
6. **Secrets.** Scope to environments with required reviewers for production; never to fork-triggered jobs; never in command-line arguments (visible to other processes on shared runners); avoid structured blobs that hide from log masking.
7. **Runners.** GitHub-hosted runners are fresh per job. Self-hosted runners may persist state and be compromised by untrusted code: do not attach them to public repositories, and avoid running fork pull requests on them. Prefer ephemeral or just-in-time runners, separate runner groups per trust level, no sensitive files or cloud credentials on the machine, network egress limits.
8. **Cloud access.** Use OIDC federation with short-lived tokens and a trust policy bound to repository, branch or environment; remove long-lived cloud keys from secrets.
9. **Branch and release controls.** Branch protection or rulesets on the default branch; CODEOWNERS on `.github/workflows/` and release files; do not let workflows approve pull requests; sign or attest release artifacts if you publish them.
10. **Artifacts and caches.** Downloaded artifacts and caches from untrusted runs are untrusted input; do not execute them in privileged jobs. Verify checksums of downloaded tools; never pipe a download into a shell.
10a. A leaked or abused pipeline secret: save the run logs quickly, then revoke the credential first (see secret-scanning-and-leaks and security-incident-response); never wait for a full investigation while it is live.
10b. Verify what is actually deployed (the artifact and its build proof), not only who pushed it. Sign configuration separately from the automation that pushes it. The rollout brake is an independent implementation, so a bug in the rollout tool cannot disable it. An emergency bypass raises an alarm and is audited.
11. **Run a workflow linter** (for example zizmor) if installed, and OpenSSF Scorecard for a dated overview. Treat output as leads to verify, not verdicts.
12. **Fix (mutating).** One class of issue per change, on a branch, with the diff shown. Do not change protection rules or runner configuration without the owner.

## Verify
Quote: the trigger table; for each fixed injection, the before and after line; the effective permissions of one job from a run log; branch-protection settings screen or API output; a test pull request from a fork (with no secrets) that runs without privileged access.

## Failure modes
- Pinning actions once and never updating them.
- Making a privileged workflow "safe" by adding a label check that attackers can satisfy.
- `permissions` set at top level to write for convenience.
- Self-hosted runner reused between public and private work.
- Disabling a failing security check "temporarily".

## Human gate
Changing branch protection, runner registration or groups, org-level Actions settings, secrets, environments, or OIDC trust policies; anything that lets a workflow approve or merge.

## Ask your AI
"Audit the workflows in .github/workflows against this checklist and output a table: file, trigger, finding, severity, fix. Then produce diffs for the script-injection and permissions findings only. Fork-triggered paths must keep no secrets. Do not run or push anything."
