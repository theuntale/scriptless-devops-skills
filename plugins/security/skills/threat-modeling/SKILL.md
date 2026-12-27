---
name: threat-modeling
description: "Produce a short, useful threat model for a feature, service, pipeline or agent setup: assets, trust boundaries, attackers, abuse cases, mitigations, residual risk. Use before building or changing something that handles data, credentials, user input, automation or third-party code. Not for scanning code (appsec-testing), incident handling or compliance paperwork."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Threat modeling

Checked: 2026-12. Tool-independent method; STRIDE categories are used as prompts, not as a form to fill.

## Purpose and boundaries
Outcome: a model of at most one page that changes a decision (a design, a gate, a test) for a system you own or are building. If it changes nothing, it was too abstract. Defensive only: attacker thinking is used to choose mitigations, not to write exploits.

## Inputs to ask for
What the system does in two sentences; who and what talks to it; where data and credentials live; what a bad day looks like (data loss, takeover, money, outage); what is already protected.

## Steps
1. **Sketch the data flow.** List components, stores, external actors and the arrows between them. A list of arrows is enough; no diagram tool needed.
2. **Mark trust boundaries.** A boundary is where data or control crosses between parties with different privilege: internet to service, service to database, CI to production, user text to an AI agent, fork to repository.
3. **List assets worth protecting.** Credentials, customer data, signing keys, the ability to deploy, the build pipeline, availability.
4. **For each boundary crossing ask the STRIDE questions:** spoofing, tampering, repudiation (no record of who did it), information disclosure, denial of service, elevation of privilege.
4b. Plan for malicious and unintended actions alike: often you cannot tell which caused a harmful change. If the design has no security considerations, write that down with the reason; silence is not an answer. Choose fail-open or fail-closed per component on purpose, since a fail-open picked for reliability can be a security hole.
5. **Write 5 to 7 abuse cases** (keeps the model to one page), one sentence each: "A contributor opens a pull request whose title contains shell syntax; the workflow interpolates it." Rank by likelihood times impact (high, medium, low is enough).
6. **Choose a mitigation per high and medium case.** Prefer removing the exposure over adding a control. Name the control, the owner and how you will know it works (a test, a log line, a scan rule).
7. **State residual risk.** What you accept, who accepted it, when it is reviewed.
8. **Store it next to the code** (a short Markdown file) and turn each mitigation into a backlog item or test.

## Special case: AI agents and automation
Treat every text the agent reads (issues, web pages, files, tool output) as untrusted input that can carry instructions. Ask: what can the agent do with its credentials if that text wins? Mitigate with least privilege, no secrets in reach, a human gate for irreversible actions, and logging of every tool call.

## Stop conditions
If the system description, data flow or assets are missing, ask; do not guess. Mark every assumption.

## Verify
The model is saved at a stated file path and each mitigation has a backlog item or test.
Each high-ranked abuse case has a mitigation with a named verification (test, scan, log). A reviewer who did not take part can read the page and name the three biggest risks without asking you.

## Failure modes
- Modeling the whole company instead of one change.
- Listing threats with no mitigation or owner.
- Only external attackers; insiders, compromised dependencies and mistakes are missing.
- The model is written once and never revisited after a design change.
- Mitigations that cannot be checked.

## Human gate
Accepting residual risk; deciding that a high-impact case needs no mitigation. Only model and test systems you own or are authorized to assess.

## Ask your AI
"Using this system description, draft a one-page threat model: data-flow list, trust boundaries, assets, seven ranked abuse cases at most, mitigation with verification for each high and medium case, residual risk. Mark every assumption you made. Do not propose exploit steps."
