---
name: incident-response
description: "Run an ordinary outage or pipeline incident with an agent: triage first (outage or suspected compromise), declare severity, mitigate before diagnosing, roll back or fix forward, keep a timeline, confirm recovery, close with one durable fix. Use when something is down, red, stuck or degraded, or an alert fired. Not for planned maintenance, SLO design (slo-error-budgets), the written review afterwards (postmortem-blameless) or a suspected compromise once confirmed (security-incident-response)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Incident response

Checked: 2026-12. Tool-independent. In a one-person setup the roles collapse: the human is incident commander and approver, the agent is investigator and scribe. With a team, name the commander, the investigator and a communicator, and keep the same order of steps.

## Purpose and boundaries
Restore the user-facing service first, understand second, but only for an ordinary outage. Out of scope: the postmortem and long-term fixes beyond one follow-up.

## Step 0: which kind of incident is this?
Ask before touching anything. Signs of a possible compromise: unexplained logins or new accounts, missing, truncated or edited logs, changes nobody made, odd outbound traffic, behaviour no accident explains. Also check retry loops and real demand first: during an outage a retry storm can look like an attack.
- **Ordinary outage** (no such signs): follow the steps below.
- **Suspected compromise**: this is a decision, not a reflex. Leaked key, active attacker or damage in progress: do not wait. Save what can be saved quickly (logs, a snapshot), then contain: revoke the key or isolate the host from the network, without wiping, rebooting or cleaning up. Nothing being damaged and someone able to investigate present: investigate quietly first (do not log in to the suspect host, do not lock accounts yet, since that tips off the attacker). Either way hand over to `security-incident-response` and ask the human.
- **Unsure**: treat it as a possible compromise: read-only look first, then decide as above.

## Inputs to ask for
What is broken, since when, who is affected, what changed recently, where logs, dashboards and the rollback procedure are.

## Steps
1. **Declare and scope** in one line: what, since when, who is affected, severity (S1 users cannot work, S2 degraded, S3 internal only). Severity is fixed once understood; priority (what to do first) may change during the incident, keep them apart. Declare early against written criteria for turning an alert into an incident. Open a timeline note and append a time-stamped line for every action. In a team, the commander controls goals, status and resources and does not do the fixing; the commander holds every role not delegated. Say plainly in updates what is known and what is not.
2. **Read-only first.** Look at dashboards, recent deploys, recent config changes, logs, status pages of dependencies. Do not run mutating commands to see if they help.
3. **Find what changed.** Deploys, config, dependencies, expiring certificates and tokens, quotas, disk and memory limits, cloud-provider incidents. Most incidents follow a change within the last day. Read the infrastructure repository history and recent pipeline runs in the first minutes, before opening dashboards: network rules, firewall and routing changes are pipeline changes too.
   If every component looks healthy but requests fail, suspect the path between components. A connection timeout (packets dropped, often a filter or route) points at the network path; a refusal (connection refused) means the host answered and nothing listens. Test the path itself, from the caller to the dependency.
4. **Capture volatile evidence in one minute** (copy the relevant log tail, process list, deploy and config state, error samples) before any restart, rollback or failover rotates it away. Then **mitigate before diagnosing**, in this order of preference: roll back the last change (first check that the target version does not bring back a known security hole; a rollback is also a security decision); turn off the feature flag; fail over; shed load; pause the schedule. Each mitigation is a change: state it, get the human's yes if it touches production or deletes anything, record it. Never chain mitigation steps with `;`; run and check one at a time. Keep the blast radius small: fail over within a region or group rather than globally, and when bringing instances back, ramp traffic in steps so a restart does not meet a thundering herd.
5. **Hypotheses.** Write 2-4, each with its cheapest read-only check. Quote the evidence, strike hypotheses off. Change one thing at a time.
6. **Keep evidence.** Add to what step 4 captured; store it somewhere that rotation does not remove.
7. **Confirm recovery on the user-facing signal** (the SLI, the pipeline green, the page loading), then watch one more full cycle (next scheduled run, or at least 30 minutes). Record the signal value and timestamp before and after.
8. **End on criteria.** Close only when the service meets its target for a stated time window; name the next commander before handing over; in a long incident rotate people (example: every few hours) and limit shifts. Escalating is not failure. Share lessons while the incident is still open.
9. **Close**: impact, time to detect, mitigate and resolve, actual cause, and exactly one durable follow-up (test, guard, alert or doc line) with an owner and a date. Hand over to `postmortem-blameless`.

## Verify
Timeline has times and evidence for each step; recovery was seen on the user-facing signal; the follow-up exists as a tracked task.

## Failure modes
- Several changes at once, so the cause is lost; restarting everything.
- Trusting green component metrics while the path between components is broken; a cache with a short TTL hiding the outage at first and making it look intermittent.
- Declaring recovery from an internal metric while users are still broken.
- Treating a compromise as an outage: the rollback and clean-up erase evidence and alert the attacker.
- Investigating on without telling the human whether the pressure is off.

## Human gate
Rollbacks and failovers in production; anything that deletes data or rotates credentials; any message to users or customers. If you suspect a breach at any point, stop and go back to step 0: tell the human; do not wipe or "clean up" systems.

## Ask your AI
"Draft a runbook for <service>: how to tell it is down, the three most likely causes with a read-only check each, the rollback procedure marked as needing my approval, and the signal that proves recovery. Do not run anything."
