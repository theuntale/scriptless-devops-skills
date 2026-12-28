---
name: postmortem-blameless
description: "Write a blameless postmortem after an incident or failed task: timeline, impact, contributing causes, what worked, and one durable fix per lesson with an owner and date. Use when an incident is resolved, a release went bad, or a failure repeats. Not for handling the live incident (incident-response) or for choosing targets (slo-error-budgets)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Blameless postmortem

Checked: 2026-12. Tool-independent.

## Purpose and boundaries
Turn one incident into fixes that stop it recurring. The unit of blame is the system: missing guard, unclear runbook, unsafe default. Out of scope: performance reviews, assigning fault to a person.

## Inputs to ask for
The incident timeline and evidence (logs, chat, deploy history), who was involved, impact (who, how long, how bad), and the follow-up tracker to use.

## Steps
Stop and tell the human if there are no records to build a timeline from, or if a breach is suspected; do not draft causes from memory.

1. **Read-only: collect facts.** Rebuild the timeline from records, not memory: detection, first action, mitigation, recovery, with times and the source of each line. Mark gaps as unknown.
2. **Impact.** Users or jobs affected, duration, data lost or not, cost, SLO budget spent if there is an SLO.
3. **What went well and what was lucky.** Both are findings. Luck means a missing safeguard.
4. **Causes, plural.** Ask "why" until you reach a system condition you can change; stop at a decision or process, not at a person. Separate trigger (what started it) from contributing conditions (why it was possible and why it lasted). Look for latent defects (a change that sat dormant until load or hardware crossed a threshold), tests that did not resemble production (hardware, traffic mix), a rollback made impossible by later changes, and a missing up-to-date map of what runs where.
4a. List every contributing factor (design, detection, remediation) and do not argue that one "did not matter"; still name the one prevention cause that stops the whole class.
4b. Count the trigger and root-cause class from one fixed template so trends show (example figures from one organisation are examples, not defaults). Near misses get the same review. Check recurrence against earlier incidents: do actions close too slowly, does feature work beat reliability fixes.
5. **Detection and response gaps.** How long until someone knew; was it an alert or a person; was there a runbook; did it work.
6. **Fixes.** For each lesson, one durable fix: a test, a guard, an alert, a changed default, a runbook line. Prefer fixes that remove a class of failure over reminders ("be careful"). Name the alert that would have warned earlier, a leading signal such as disk, queue length or certificate age, and add it as a fix; now and then review the last 30 days of incidents for signals still missing. Each has an owner, a date, a tracker entry, a priority, a measurable end state and a type (prevent, detect, mitigate, repair, investigate); split short-term from long-term. Every user-affecting outage gets at least one top-priority action. Ask which temporary mitigations or bypassed procedures must now be reverted. Publish within about a week. Limit to the few that matter and say what you will not do. An emergency fix goes through the same gate as any change, never by hand on production; record whether you rolled back or fixed forward, and why.
7. **Compromise?** If the cause may be an attack, the review follows `security-incident-response`; the sections above still apply after evidence is secured.
8. **Publish** to the people who run the system, in plain language, with the timeline first.
9. **Follow up.** Check at the date: done, dropped with a reason, or still open. A postmortem with no closed fixes is unfinished.

## Verify
Every cause links to evidence; every fix has an owner, date and tracker entry; no sentence names a person as the cause; a stranger can understand what happened from the document alone.

## Failure modes
- Stopping at "human error"; fixes that are only "add documentation".
- Timeline written from memory days later.
- Never checking the follow-ups.

## Human gate
The human approves the fix list and priorities, and approves before the document goes beyond the team (customers, public).

## Ask your AI
"Using the attached timeline and logs, draft a blameless postmortem with: impact, timeline with sources, trigger and contributing conditions, what worked, what was lucky, and at most five fixes each with owner and date placeholders. Flag every claim you cannot support with evidence. Do not create tickets."
