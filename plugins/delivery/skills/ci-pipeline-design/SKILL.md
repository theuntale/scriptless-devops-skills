---
name: ci-pipeline-design
description: "Design or review a CI pipeline: stage order, caching, concurrency and cancel, least-privilege tokens, OIDC instead of stored cloud keys, pinned actions, runner choice, affected-only tests, flaky tests. Use when creating, speeding up, hardening or debugging a CI workflow. Not for deployment strategy (canary, blue-green), not for secret leak response."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# CI pipeline design

Checked: 2026-12. Examples use GitHub Actions syntax (official docs: security hardening, concurrency, OpenID Connect). GitLab CI and Jenkins have the same concepts under other names: check their docs for exact keys.

## Purpose and boundaries
A pipeline that is fast, cheap, safe by default and tells the truth. Out of scope: release strategies, secret rotation after a leak, runner fleet operations.

## Inputs to ask for
CI host and runner kind (hosted or self-hosted), languages and test suites, current duration and cost, what deploys from CI, who can open pull requests (internal only or forks).

## Steps
1. **Read the current pipeline and its last 20 runs.** Note total duration, the slowest job, the failure rate per job, reruns that turned green (flaky signal), and what triggers it (push, pull request, schedule, manual).
2. **Check the trust model.** Fork pull requests must not get secrets or write tokens. Anything that runs untrusted code (a pull request from outside the team) gets no secrets and a read-only token. Self-hosted runners must not run untrusted pull requests: they keep state between jobs.
3. **Set token permissions to the minimum.** Default the workflow token to read-only on contents; raise per job only where needed (for example `contents: write` on the release job). Checked: 2026-12 against GitHub's security hardening guide.
4. **Replace stored cloud keys with OIDC** where the cloud supports it: the job gets a short-lived token, the cloud role trusts only the named repository and environment or branch in the subject claim. The job needs the `id-token: write` permission (Checked: 2026-12 on GitHub's OIDC reference: the subject claim identifies repository and environment or ref; the default claim format can differ for newer repositories, for example with owner and repository IDs, so read the `sub` format your repository actually issues before writing the cloud trust condition). Keep the trust condition narrow: a role that trusts any repository of the organisation is a finding.
5. **Pin third-party actions and images** to a full commit SHA or image digest, with a comment holding the readable version. Take the SHA from the upstream repository, not a fork. Tags are mutable.
6. **Order stages by cost and signal.** Cheap, fast checks first (format, lint, type check, unit tests), then integration, then slow end-to-end. Stop the run at the first red stage. Run independent jobs in parallel only if your runner capacity and cost allow it; on a small self-hosted pool, sequential jobs are often faster overall because they do not queue.
7. **Add concurrency control.** One group per branch or pull request with `cancel-in-progress: true` for checks; never cancel a deployment or release job mid-run.
8. **Cache and run only what changed.** Cache dependencies keyed on the lockfile hash. Skip heavy jobs for docs-only changes with path filters, and run tests for affected packages only, with the full suite on main or nightly. Never let a path filter skip a required check silently: a skipped required check can block or, worse, pass a merge; test this once on a throwaway branch.
9. **Handle flaky tests as defects.** Count reruns. Quarantine only with an owner and a deadline written next to the test; never delete or skip a test to get green, never push an empty commit to retrigger.
9b. Builds must not depend on what is installed on the machine: pin tools and dependencies. Cut a release only at the revision that last passed the full run, fix on the main line and cherry-pick into release branches, and let every binary report its revision and build time.
9c. **Make gates gate.** A scanner or check step must fail the run on a finding: feed it a known-bad input once on a scratch branch and see it fail. A step that only reports is a report. `continue-on-error` needs a one-line reason beside it and a place where its result is read. Keep the commit stage under about 5 minutes (never over 10); an always-red or always-slow gate is a pipeline fault to fix before more work, and a slow suite gets its own scheduled job whose result someone reads.
9d. **Build once, promote.** Build the release artifact once, keep it, and give that same file to every stage; a tag run reuses the artifact of the green main run. Only configuration differs between stages. A change to the pipeline definition must not release by itself.
9e. **Clean workspaces.** Start every job from a clean workspace and add an always-run cleanup step; on a self-hosted runner nothing resets the directory for you. Rebuild a runner in an unknown state from its definition instead of debugging it by hand, and write setup scripts so a rerun after a failure is safe (idempotent). Cache dependencies and build output, never secrets.
10. **Set timeouts and artifacts retention** on every job so a hung job cannot burn a runner for hours.
11. **Mutating: apply the changes** on a branch, one concern per commit (security, speed, structure), and open the pipeline run for that branch.

Stop if the trust model is unclear (who can run what with which secrets) until the human answers.

## Verify
Quote: new median duration against the old, the permission block of each job, the OIDC trust condition, a fork pull request run showing no secret access, a cancelled superseded run, a cache hit line on the second run.

## Failure modes
- Cache key too broad, so stale dependencies pass; or too narrow, so it never hits.
- `cancel-in-progress` on a deploy job leaves a half-applied release.
- Secrets exposed through `pull_request_target` or by checking out untrusted code in a privileged job.
- Matrix and parallel jobs overload a small runner pool and make everything slower.
- A pipeline change with no back-out step written first, or a trial that publishes or deploys for real: make publish and deploy steps stubbable or dry-run on the scratch branch.
- Required checks that never report because a path filter skipped the workflow.

## Human gate
Ask for a yes before: changing required status checks or branch protection, granting a job write or deploy permissions, changing a cloud role trust policy, adding self-hosted runners to a public repository, disabling a check.

## Ask your AI
"Review the CI workflow files in this repository against the checklist in the ci-pipeline-design skill and give me a table of findings with severity and the exact line. Then propose a patch as a diff that only changes permissions, pinning, concurrency, caching and path filters. The patch must not change what deploys or where secrets go. Do not run it or push it."
