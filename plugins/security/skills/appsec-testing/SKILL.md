---
name: appsec-testing
description: "Choose and run application security testing on code you own: SAST, dependency scanning (SCA), DAST and fuzzing; what each finds, where it runs in CI, how to triage false positives and rate severity. Use when adding or interpreting Semgrep, CodeQL, OSV-Scanner, Trivy, OWASP ZAP or fuzzing results. Not for secret detection (secret-scanning-and-leaks), workflow security (ci-cd-hardening) or attacking systems you do not own."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Application security testing

Checked: 2026-12. Tools: Semgrep (`semgrep ci`), OSV-Scanner (`osv-scanner scan source -r <dir>`, `scan image`), Trivy (`trivy fs --scanners vuln,misconfig`, `trivy image`), CodeQL (GitHub code scanning), OWASP ZAP (passive baseline versus active scan: the packaged baseline script `zap-baseline.py -t <url>` in the stable container image spiders briefly and runs passive rules only, see https://www.zaproxy.org/docs/docker/baseline-scan/; the automation framework runs a YAML plan via `zap.sh -cmd -autorun plan.yaml`, plan contents `unverified` here, see its docs; active scans only against targets you own). Run only against code and deployments you own or are authorized to test.

## Purpose and boundaries
Outcome: a small set of tests that find real problems early, with triage that keeps developers trusting the output. Out of scope: manual penetration testing, exploit writing, testing third-party services.

## What each kind finds
| Kind | Looks at | Finds | Misses |
|---|---|---|---|
| SAST | source code | injection patterns, unsafe APIs, hard-coded values | logic flaws, runtime config |
| SCA | lockfiles, images | known-vulnerable dependencies | unknown flaws, whether you call the code |
| DAST | running app (staging) | missing headers, exposed endpoints, some injection | code paths not reached |
| Fuzzing | parsers, inputs | crashes, memory and parsing bugs | auth and business logic |
| IaC / config scan | Terraform, Dockerfiles, manifests | open ports, root user, public buckets | runtime drift |

## Steps
1. **Read-only inventory and data check.** Languages, lockfiles, Dockerfiles, IaC, whether a staging copy exists, current scanner output if any. Before the first run: dependency scanners send package names and versions to a vulnerability database unless an offline mode is used (OSV-Scanner has `--offline`, which needs a local database downloaded earlier), and Semgrep may talk to its registry or platform, so read its data-handling docs first; tell the owner if code is private.
2. **Choose offline mode before the first run** for private code where the tool offers it.
3. **Start with SCA and SAST.** They need no running system. Run once on the main branch and save the output as the baseline.
4. **Triage every finding with the same four questions:** is the code reachable? is the input attacker-controlled? is there a fix or version bump? what is the impact if exploited? Write one line per decision: fix, accept with reason and expiry, or false positive with reason.
5. **Rate severity for your system**, not only the tool's score: a critical in a dev-only dependency is lower than a medium on a public login route.
6. **Add DAST against staging only**, with a baseline (passive) scan first; an active scan changes data and sends many requests, so it needs the owner's yes and a non-production target.
7. **Fuzz only parsers and decoders you own**, with a time limit and a seed corpus; keep crashing inputs as regression tests. Fuzzing never finishes, so run it continuously, not as a per-commit gate. Integration test data is seeded and non-sensitive, never a copy of production.
8. **Put it in CI** (mutating, after approval): PR runs SCA and SAST (CodeQL analyses the whole project, and may need a plan that supports it for private repos: check GitHub documentation); nightly runs the full set. New rules start as advise. Pin tool versions.
9. **Tune.** Suppress with an inline, commented reason and an owner; never delete a rule globally because one match was noisy.

## Verify
Quote the scanner command, version and finding counts before and after; for a fix, the re-scan showing the finding gone; for a suppression, the written reason.

## Failure modes
- Treating scanner severity as final.
- SAST rules pulled from a remote registry changing silently; pin or vendor the rule set.
- Fix-automation commands (for example guided remediation) run on untrusted projects, which can execute package-manager scripts.
- DAST run against production or a third party.
- Findings in test or vendor folders drowning real ones; scope the scan.

## Human gate
Active DAST, fuzzing that stresses shared infrastructure, upgrading a dependency across a major version, any scan of a system you do not own (do not).

## Ask your AI
"Write a CI job that runs <scanner> on pull requests: pinned version, read-only token, scoped to source folders, output as SARIF or plain text, baseline file support, fails only on new high or critical findings. Also write the triage template (reachable, controlled input, fix, impact, decision, expiry). Do not run it."
