---
name: endpoint-and-account-security
description: "Baseline security for a solo operator's laptop, phone and accounts: updates, disk encryption, MFA and passkeys, password manager, backups of keys and recovery codes, browser and extension hygiene, token storage on dev machines. Use when setting up a new machine, auditing your own setup, or after any suspicion. Not for servers (os-hardening) or a live account takeover (phishing-and-takeover-defense)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Endpoint and account security

Checked: 2026-12. Tool-independent; menu names vary by OS version. Phishing-resistant MFA means FIDO2 security keys or passkeys (see CISA fact sheet "Implementing Phishing-Resistant MFA").

## Purpose and boundaries
One person, several accounts that matter (code host, cloud, email, video or social channels, domain registrar, bank). Goal: one stolen password, one lost laptop or one phishing click does not become a takeover. Own devices and accounts only.

Risk labels: R0 read-only, R1 reversible locally, R2 reversible with effort, R3 irreversible or external; R2 needs a plan, a rollback and the human's yes on shared or production systems, R3 the human's yes first, every time. Steps marked R2 or R3 are mutating. Account and device changes below are R2-R3 and done by the human.

## Inputs to ask for
Devices and OS versions; list of accounts ranked by damage if lost; current MFA per account; where recovery codes and backups live; who else has access.

## Steps
1. **Rank accounts (R0).** Email and the password manager are tier 0: whoever controls your email can reset everything. Then code host, cloud, registrar, payment, channels. Write the list: account | MFA type | recovery method | recovery email.
2. **Updates on.** OS, browser, password manager and phone on automatic updates; supported OS versions only; reboot when asked.
3. **Disk encryption on** for laptop and phone (BitLocker, FileVault, LUKS, or the device's built-in); screen lock with a short timeout; recovery key stored apart from the device.
4. **Password manager** with a long unique master passphrase; unique random password per account; stop reusing or browser-saving passwords for tier 0 accounts.
5. **Strongest MFA available, tier 0 first:** security keys or passkeys > app-based one-time codes > SMS (last resort; SIM swap risk). Register **two** keys. Remove SMS fallback where the service lets you.
6. **Recovery paths are part of the attack surface.** Recovery email is itself tier 0 with MFA; remove old phone numbers and addresses; print or store recovery codes offline in two places (a sealed paper copy; an encrypted file on a separate device). Never in the same manager as the only copy of the master secret.
7. **Backups of what cannot be re-created:** SSH and signing keys, 2FA seeds or codes, manager emergency kit, project data. 3-2-1: three copies, two media, one offsite; encrypted; **restore-tested** once.
8. **Browser hygiene.** Separate browser profile for admin and money accounts; fewest extensions (each can read pages), from known publishers, reviewed after ownership changes; do not sign in to admin accounts on borrowed machines; check "signed-in devices" and "connected apps" lists quarterly and remove unknowns.
9. **Dev machine secrets.** No tokens in shell history, dotfiles in git, screenshots or chat; use the OS credential store or a secret manager; fine-grained, expiring tokens; SSH keys with passphrase or hardware-backed; git commit signing optional but useful. Run a secret scan on your own repos (see secret-scanning-and-leaks).
10. **Separation.** Day-to-day account without admin rights; untrusted downloads opened in a VM or throwaway profile; no work accounts on a shared family computer.
11. **Review calendar:** quarterly check of step 1 list, devices, connected apps, backup restore; immediately after a lost device. **A phishing click or any sign of takeover: stop and go to phishing-and-takeover-defense.**

## Verify
For each tier-0 account: MFA type shown in its security page (record the setting text, not the secret), two keys or equivalent registered, recovery email and codes confirmed; a restore from backup actually opened a file; encryption status shows on; no unknown sessions or apps.

## Failure modes
Recovery email without MFA; single security key lost with no spare; 2FA codes only on the phone that dies; backups never tested; password manager unlocked and left open; "temporary" broad token never revoked.

## Human gate
Changing MFA, recovery, passwords or email on any account is done by the human at the service itself. The agent never asks for passwords, codes or recovery keys, and never reads them.

## Ask your AI
"Make me a personal security checklist from this account list (names only, no passwords or codes): per account the strongest MFA available, recovery gaps, and a quarterly review calendar. Then a one-page recovery plan for a lost laptop and a lost phone. Text only; ask me nothing secret."
