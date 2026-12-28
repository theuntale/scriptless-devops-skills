---
name: security-incident-response
description: "Run the first hours of a suspected security incident on your own systems: leaked token, compromised dependency, CI runner or account. Order of containment, evidence, revoke and rotate, blast radius, notices. Use when a secret was exposed, an account or runner looks compromised, or a dependency turned out malicious. Not for outages without a security cause (incident-response) or for attacking anything."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Security incident response

Checked: 2026-12. Lifecycle follows NIST SP 800-61 Rev. 3 (April 2025), which maps response to the CSF 2.0 functions. Provider steps (revoke, audit log) differ per product: confirm in that product's official docs.

## Purpose and boundaries
Limit damage, keep evidence, restore trust, tell the right people. Own assets, with authorization. No hack-back, no probing of the suspected attacker's systems. Escalate to a professional or the authorities when: personal data or customers are affected, cloud admin or root keys were exposed, ransomware or data destruction is seen, or scope is still unknown after a few hours of work.

Risk labels: R0 read-only, R1 reversible locally, R2 reversible with effort, R3 irreversible or external; R2 needs a plan, a rollback and the human's yes on shared or production systems, R3 the human's yes first, every time. Steps marked R2 or R3 are mutating.

## Evidence first, then contain: choose by what is happening
Quiet investigation fits only when nothing is being damaged and someone able to investigate is there: finish understanding before correcting, and do not eject the attacker early, because they watch your moves. If a credential has leaked, the attacker is active or damage is in progress, waiting costs more: save what can be saved quickly (logs, a disk or VM snapshot), then contain by revoking the credential or isolating the host from the network, without wiping or rebooting it. The human decides, knowing it is a race. In the quiet case:
- Do not log in to the suspect machine (it exposes your credentials); use forensic access prepared in advance. Do not add code, deprecate systems or delete files.
- Do not lock accounts or change passwords of affected users before the investigation allows it.
- Missing, truncated or corrupted logs, or behaviour no accident explains, may mean tampering.
- If mail or chat may be in scope, move response talk to separate, clean systems and say what is confidential. Write attacker domains defanged (`example[dot]com`) so previews do not fetch them.
- Keep the responder group small, need-to-know. Keep investigators apart from the people doing recovery, with uninterrupted time.
- Do not redirect an attacker into a sandbox to watch them unless legal and the owner agreed.
- Choose containment by weighing quick recovery against observing the attacker; each choice has costs. Triage by asset criticality, impact on function and data, stage of activity and recoverability, not arrival order. Rate severity by your own defences and exposure, not by the malware's name.

## Inputs to ask for
What was seen and when; which asset (token, host, account, package, runner); who can act (owner of the account, admin); where logs live; whether customers' or other people's data may be involved.

## Steps
1. **Declare and open a log.** One incident owner, one shared timeline (UTC, append-only: time, observation, action, who). Every later step is written there. R0.
2. **Read-only triage.** What is exposed, since when, with what rights. Check the provider's audit log (the product's official docs name where),  recent logins, token last-used, CI run history, package lockfile diffs. Do not clean up yet. R0.
3. **Preserve evidence before it rotates away.** Export audit logs and CI logs to a protected place; note hashes of lockfiles and artifacts; snapshot a compromised VM or runner disk rather than wiping it. Copies are read-only for everyone but the owner. R1.
4. **Map the blast radius.** List everything the exposed credential or host could reach: repos, registries, cloud accounts, deploy keys, other secrets stored on the same host, accounts sharing the password. Rank by damage. Output: a table, asset | access | evidence of use | order.
5. **Contain, smallest effective step first** (human gate, R2-R3; tag each as emergency workaround, temporary or permanent, and mark it in comments and commits as removable debt): isolate the host from the network (do not power off if memory evidence matters); disable the suspect account or session; pause the pipeline or runner; block the package version. Say what breaks.
6. **Revoke, then rotate, in this order:** (a) revoke the exposed credential so it stops working, working through accounts in an order written down in advance (administrator accounts first, then known compromised accounts, then accounts that reach sensitive resources); (b) check the audit log for use between exposure and revocation; (c) issue a new credential through the normal path, stored in the secret manager, never in chat or a ticket; (d) rotate everything that lived on the same host or was reachable; (e) invalidate sessions and refresh tokens. Rotating before revoking leaves the old one valid. A secret found in git history stays compromised: revoke first, rewriting history comes later and never replaces revoking. R3: human yes first.
7. **Eradicate and rebuild.** Rebuild a compromised host or runner from a clean image; do not "clean" it. Update the base image first, or the rebuild brings the flaw back. Never build or restore from a compromised snapshot: keep it read-only as evidence, and delete it only after the incident is closed and the human says yes. Restore data only from a backup taken before the intrusion began (find the start in logs and metrics). After fixing, check the whole class of bug, not only the one exploit. Rogue agent: kill switch and credential revocation first, then quarantine for forensics. Pin or remove the malicious dependency, rebuild artifacts from a clean tree, re-publish only after the human approves.
8. **Notify.** Draft for the human to send: affected users or owners, the package registry or platform security contact, and, where personal data is involved, the legal or regulatory duty (varies by country: check local law, this is not legal advice). Facts only, no speculation, no blame.
9. **Review.** Within days (ask which temporary mitigations must now be refactored or reverted; split actions into short-term and long-term, each with an owner): blameless review (timeline, cause, what detected it, what slowed it), follow-up tasks with owners, one control that would have prevented or shortened it.

## Verify
Old credential rejected (a call with it fails, quoted); audit log shows no use after revocation; new credential works; host rebuilt from known image; timeline complete; follow-ups ticketed.

## Failure modes
Rotating or "cleaning" before understanding scope; keeping logs only on the suspect host; wiping the host and losing evidence; rotating one secret while a copy sits in CI variables, old clones or a password manager; announcing publicly before facts are known; leaving the incident open with no owner; secrets pasted into the incident channel.

## Human gate
Containment, revocation, rotation, rebuild, deletion, and every external notice need an explicit yes. The agent drafts and proposes; the human sends.

## Ask your AI
"Help me run a security incident for <asset> on systems I own. Read-only first: list what to check and the audit logs to export. Then produce the blast-radius table, the ordered revoke-and-rotate plan with rollback notes, and a draft notice. Write the timeline as you go. Do not run any mutating command and do not print any secret."
