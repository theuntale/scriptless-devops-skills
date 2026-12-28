---
name: phishing-and-takeover-defense
description: "Recognise phishing and social engineering, set up email authentication (SPF, DKIM, DMARC), harden account recovery, and respond when an account, channel or domain is taken over (session-token theft, hijacked channel, changed DNS). Use when there is a suspicious message, a login alert, or a lost channel. Not for malware analysis or for attacking anyone."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Phishing and takeover defense

Checked: 2026-12. Email authentication per the SPF, DKIM and DMARC standards (SPF RFC 7208, DKIM RFC 6376, DMARC RFC 9989, which obsoletes RFC 7489); mailbox providers publish sender requirements and change them, check the provider's current docs. Recovery steps differ per platform: use that platform's official help.

## Purpose and boundaries
Stop the click, shrink the damage when it happens, recover accounts you own. Defensive only: no phishing simulations against people who did not agree, no credential testing.

Risk labels: R0 read-only, R1 reversible locally, R2 reversible with effort, R3 irreversible or external; R2 needs a plan, a rollback and the human's yes on shared or production systems, R3 the human's yes first, every time. Steps marked R2 or R3 are mutating. DNS and account changes are R2-R3, done by the human.

## Inputs to ask for
The suspicious message (headers, not only body) or the symptom (unknown login, changed settings, lost access); which account or domain; MFA type; who has admin rights.

## Steps
### A. A suspicious message (R0)
1. **Do not click or reply.** Check without opening links: sender domain vs the real one (look-alikes, swapped letters), reply-to mismatch, urgency, request for codes, payments, login or "app permission" consent. Hover or long-press to read the real URL.
2. **Verify out of band:** open the service by typing its address or using your bookmark; phone the person on a known number.
3. **Never share a one-time code or recovery code with anyone**, including "support". Phishing-resistant MFA (security key, passkey) will not authenticate on a fake domain; prefer it for tier 0 accounts.
4. **Report and remove:** use the mail provider's phishing report; delete; tell others who may have got the same message.

### B. Email authentication for your own domain
5. **Read-only first.** Look up current records: `dig +short TXT example.com` (SPF), `dig +short TXT _dmarc.example.com`, and the DKIM selector your sender uses (`selector._domainkey.example.com`). List every service that sends mail as you.
6. **SPF:** one record, only real senders, ends with `~all` and later `-all`; stay under the 10 DNS lookup limit.
7. **DKIM:** enable signing at every sender, 2048-bit keys where supported.
8. **DMARC in stages:** `p=none` with a report address, read reports for a few weeks and fix legitimate senders, then `p=quarantine`, then `p=reject`. DNS edits are R2: record the old values first; the human changes DNS.
9. Domain basics: registrar account with MFA tier-0 treatment, registrar lock on, auto-renew with a valid card, DNSSEC where supported, CAA record optional.

### C. Suspected takeover (account, channel or domain)
10. **Capture evidence first, quickly, before any change** (message headers, login history, forwarding rules, screenshots of the current state); changing passwords or removing rules destroys it. **If malware on the device is possible, leave that device as it is for now and work from a different clean one;** clean it (step 12) only after its evidence is saved. A new password typed on an infected machine is stolen again. Then act on the strongest control you still have. From a clean device: sign in at the real address, change the password, sign out all sessions and revoke connected apps and tokens (session cookies stolen by malware survive a password change unless sessions are ended), review recovery email and phone, MFA devices, forwarding rules, delegates and API keys. Human gate, at the service.
11. **If locked out:** use the platform's official account-recovery or channel-recovery form from a known device and network; collect proof of ownership (original email, purchase records, upload history). Beware "recovery helpers" who contact you first: they are scams.
12. **Clean the device** that was used, after its evidence is saved and before you sign in on it again: update, run a full scan with the OS protection, remove unknown extensions and software; if in doubt, reinstall.
13. **Registrar or DNS hijack:** contact the registrar through its official channel, lock the domain, review DNS records and MX, rotate any secret that email or DNS could reset.
14. **Save the remaining evidence** (step 10 came first), then **contain the damage:** warn followers or customers on a different channel with facts only; remove malicious posts, links, forwarding rules; rotate tokens that the account could reach. Escalate: money sent means bank and police at once; customer or personal data exposed or malware confirmed means follow security-incident-response for evidence and order.
15. **After:** MFA upgrade (keys), recovery review, backups of channel assets, list of who can do what.

## Verify
Old password and old sessions rejected; connected apps list only the known; recovery contacts are yours; DMARC record resolves (`dig` output quoted) and aggregate reports show only known senders; domain lock status "locked".

## Failure modes
Resetting the password but leaving sessions and tokens alive; recovery email still controlled by the attacker; `p=reject` set before all senders are signed (real mail bounces); SPF over the lookup limit; trusting a caller who "is from support"; reusing the compromised password elsewhere.

## Human gate
All sign-ins, password and MFA changes, DNS and registrar edits, public statements and recovery-form submissions are done by the human. The agent never receives passwords, codes or recovery keys, and never signs in for you.

## Ask your AI
"Analyse this suspicious email (headers pasted, no secrets) and tell me what is wrong, in plain words. Then give me a staged DMARC rollout plan for example.com from my current records (pasted), with the exact DNS records as text and a rollback for each stage. Do not run anything."
