---
name: secret-scanning-and-leaks
description: "Detect secrets before they are committed, scan history and CI, and handle a leaked credential in the right order: revoke and rotate first, then review use, then clean history. Use when setting up Gitleaks or TruffleHog, when a key, token or password was pushed or pasted anywhere, or when auditing a repo for leaks. Not for secret storage design, workflow permissions (ci-cd-hardening) or general incident response."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Secret scanning and leaks

Checked: 2026-12. Gitleaks (`gitleaks git`, `gitleaks dir`, `--redact`, `--baseline-path`, `--report-path`, pre-commit hook), TruffleHog (`trufflehog git|github|filesystem`, `--results=verified`, `--fail`), GitHub secret scanning and push protection (availability depends on plan; verify in current GitHub documentation). Own repositories only.

## Purpose and boundaries
Outcome A: new secrets never reach the remote. Outcome B: when one does, the credential is dead before anyone cleans history. Out of scope: designing a secrets manager, scanning repositories you do not own.

## Part A: prevent and detect
1. **Read-only check of what exists.** Is there a pre-commit config, a CI secret scan, push protection on the host? Is there an ignore file or allowlist, and does it hide whole directories?
2. **Scan the working tree and full history once**, redacting output: `gitleaks git --redact` (older releases name these commands differently; check `gitleaks --help`) and `gitleaks dir --redact <path>`. Redaction keeps real values out of logs and chat.
3. **Triage.** Real credential, test fixture, or example. Verified findings (TruffleHog `--results=verified` checks if the credential still works) get priority, but unverified is not harmless: the provider may be unsupported.
4. **Save a baseline** of accepted old findings (`gitleaks git --redact --report-path <file>`, then `--baseline-path <file>`) so CI blocks only new ones. Review the report file before you commit it: it must hold no secret values. The CI scan that uses this baseline must pass `--redact` with the same setting: without it the redacted entries do not match and every old finding is reported as new (before v8.25.0 the redacted values themselves are compared, so the setting must be identical).
5. **Add layers (mutating, after approval):** pre-commit hook for speed (it can be skipped locally, so it is not the control); CI scan of the pull request diff as the control; host push protection if available. Pin tool versions.
6. **Reduce the need:** short-lived credentials (OIDC from CI), secret manager references, `.env` files in the ignore list with a committed example file holding fake values.

## Part B: a secret leaked
Order matters. Do not start with history rewriting.
1. **Contain.** Identify the credential type and owner without printing it again. Stop pasting it anywhere.
2. **Revoke or rotate now** at the issuer. Default: revoke first (a secret that reached a public repo is compromised). Only when revoking would cause an outage you cannot absorb, create the replacement first with the owner's yes, switch consumers, then revoke at once; the old one never stays valid. Same order as `security-incident-response` (cloud console, API provider, database). Deleting the commit does not help: clones, forks, caches and CI logs may already hold it. Rotation is the fix; the rest is cleanup.
3. **Review use.** Check the provider's audit log for use of that credential since the commit time: unknown IPs, new resources, unusual regions, billing spikes. Record findings. If misuse is possible, treat as an incident.
4. **Replace** the credential in every legitimate consumer; confirm services work with the new one.
5. **Clean history only if needed** (public repo, or policy). Rewriting history is destructive and affects every clone: get the owner's yes, back up first, coordinate collaborators, and know that forks and cached views may remain. Use the host's documented procedure for removing sensitive data, or a history-rewriting tool such as git-filter-repo (GitHub's documented procedure uses git-filter-repo 2.47 or later, in a fresh clone, then checks the local result before any push; follow its current page), then force-push only with explicit approval. Pull request refs stay read-only, so forks and cached views may keep the data: this is why revocation comes first.
6. **Prevent recurrence.** Add the detection rule that would have caught it; write one line in the postmortem notes.

## Verify
- The old credential is rejected by the issuer (test the revoked one with a harmless read call, not by echoing it).
- New scan of history shows no finding, or only baselined ones.
- A deliberately fake test pattern is caught by the hook and by CI.
- Audit log review is written down with its time window.

## Failure modes
- Cleaning history while the key is still valid.
- Rotating the key but leaving it in CI logs, artifacts or chat.
- Allowlisting a whole folder, hiding real secrets.
- Scanning only the latest commit.
- Printing the secret in the report.

## Human gate
Revoking or rotating a production credential; rewriting or force-pushing history; deleting a repository or its forks; notifying customers or the provider.

## Ask your AI
"Write the pre-commit and CI configuration for <tool> that scans the pull-request diff, redacts output, supports a baseline file, pins the tool version, and has no secrets in arguments. Also write a leak-response checklist for <provider> with the exact console areas to check. Do not run it, and never print a found secret."
