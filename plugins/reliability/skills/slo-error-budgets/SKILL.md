---
name: slo-error-budgets
description: "Define SLIs and SLOs, compute error budgets and burn rates, and write a budget policy for a service or pipeline. Use when asked to set reliability targets, decide ship or freeze, design burn-rate alerts, or measure how reliable something is. Not for handling a live incident (incident-response) or choosing metrics and dashboards in general (observability)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# SLOs and error budgets

Checked: 2026-12. Concepts are tool-independent. Burn-rate windows and multipliers below are the multiwindow starting values from https://sre.google/workbook/alerting-on-slos/ (Table 5-8, 99.9% SLO), read 2026-12; treat them as starting values to tune. Sloth, Pyrra and OpenSLO are optional generators: verify their current syntax in their own docs before use.

## Purpose and boundaries
Turn "it should be reliable" into a number the human can decide with. Out of scope: running an incident, building dashboards, capacity planning.

## Inputs to ask for
What the user of the thing sees (request, job, build, deploy); where success and failure are already recorded; the window (28 or 30 days is a common default); what a miss costs the human (time, money, trust).

## Steps
Stop and ask if there is under about 30 days of history or the SLI cannot be measured from the user's side. Do not invent a target.

1. **Read-only: find existing signals.** Look at what is already recorded (load balancer, client, CI results) and at 30-90 days of history.
2. **Pick 1-3 SLIs** (at most about five types per service), each a ratio of good events to valid events: availability (non-error / all), latency (requests under a threshold / all), freshness or correctness for data jobs, success rate for pipelines. Measure from the user's side, not from inside the process. Latency needs two thresholds so the tail counts (example: 90% under one value, 99% under a larger one). Data correctness is counted in good bytes or by a known-answer probe, not uptime. Count a node down only if a second prober in another place also fails.
3. **Write exclusions down**: health checks, test traffic, cancelled CI runs, out-of-scope users (load or penetration tests); decide on purpose whether planned maintenance counts. Use a window of whole weeks (rolling four weeks is a common default).
4. **Set the SLO below today's real performance**, from history, not from a wish. Show the arithmetic: 99.9% over 30 days allows about 43 minutes of full outage, or 0.1% bad events.
5. **Error budget = 1 - SLO**, in events or minutes. Report budget remaining, not only the SLI.
6. **Burn-rate alerts** instead of raw thresholds. Burn rate = observed bad ratio / (1 - SLO); 1 spends the budget exactly over the window. Budget consumed = burn x long window / SLO window (14.4 x 1h / 720h = 2%). Starting values for a 99.9% SLO over 30 days: page at burn 14.4 (long 1h, short 5m, 2% of budget); page at 6 (6h, 30m, 5%); ticket at 1 (3d, 6h, 10%). Both windows must exceed the threshold. State the values you chose and why. Judge any alert on precision, recall, detection time and reset time: a bare `for:` duration alerts a total outage and a tiny one after the same delay, and a very long window keeps firing after the outage ends. Pair a ratio with a minimum volume (example: error ratio above a limit AND more than a set number of errors per second). Low traffic: one failure can be a huge burn; use synthetic traffic or combine services. Extreme targets are met by design, not by alerting.
7. **Budget policy**, one paragraph the human signs: what happens at 50% and 100% spent (for example pause risky changes except security and P0 fixes, fix reliability first), who may override, one named decision maker for disputes. State its purpose: permission to focus on reliability, not a punishment. A single incident using a large share of the budget (example: over 20%) needs a postmortem with at least one top-priority action. A critical dependency needs a target at least as high as what relies on it, and availabilities multiply. If incidents show no SLI dip, the SLO has a coverage gap: move the SLI closer to the user.
8. **Review quarterly**: repeated misses mean fix the service or loosen the SLO with a reason; never missed means tighten it or spend the effort elsewhere.

## Verify
Recompute the SLI by hand for one past bad day. It must match the dashboard and the incident record. If not, the SLI is wrong. For alerts: replay a known past outage against the rule (or a sample dataset) and confirm it fires.

## Failure modes
- Averaging latency instead of percentiles or threshold ratios.
- Measuring what is easy instead of what users feel; alerting on causes (CPU) instead of budget burn.

## Human gate
The human approves SLO values and the budget policy. Changing alerts that page people needs an explicit yes.

## Ask your AI
"Write the query or rule file for the SLI above in <tool>, with the listed exclusions, a 30-day window and both burn-rate alert pairs. Deliver it as a file I review, with a sample dataset or unit test showing a known outage burns the budget. Idempotent, no secrets in arguments, no apply step. Do not run it."
