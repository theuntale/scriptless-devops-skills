---
name: observability
description: "Decide what to measure, log and trace so a system can be understood from outside: golden signals, RED and USE, metric naming, label cardinality, structured logs, trace propagation, useful dashboards. Use when instrumenting a service, building or reviewing a dashboard, or when you cannot tell why something is slow or failing. Not for setting targets and burn-rate alerts (slo-error-budgets) or for running an incident (incident-response)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Observability

Checked: 2026-12. Cardinality numbers are from https://prometheus.io/docs/practices/instrumentation/ (read 2026-12). OpenTelemetry signals (traces, metrics, logs, plus baggage; events and profiles still in development): https://opentelemetry.io/docs/concepts/signals/ (read 2026-12). Metric naming (base units, unit suffix, `_total` for counters): https://prometheus.io/docs/practices/naming/ (read 2026-12). Alerting-rule facts (the `for` clause, `keep_firing_for`, the synthetic `ALERTS` series): https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/ (read 2026-12). Default `--query.max-samples` is 50000000: https://prometheus.io/docs/prometheus/latest/command-line/prometheus/ (read 2026-12). Prometheus, Grafana, Loki, Tempo and OpenTelemetry are examples; the method is tool-independent. Verify config syntax in each tool's docs.

## Purpose and boundaries
Make questions answerable: is it broken, for whom, since when, where. Out of scope: targets and alert policy (slo-error-budgets), the incident process itself.

## Inputs to ask for
What the service does, who calls it, what stack and backend are in use, how many instances, existing dashboards and alerts, retention and cost limits.

## Steps
Stop and ask if the estimated series count or log volume exceeds the budget the human gave.

1. **Read-only: inventory.** List what is already collected and which questions someone asked in the last incident that nobody could answer.
2. **Start from questions.** For a request-serving service use RED: rate, errors, duration. For resources (disk, queue, pool) use USE: utilization, saturation, errors. The four golden signals are latency, traffic, errors, saturation. Track the latency of failed requests apart from successes (a fast error hides failures). Use a black-box prober from the user side plus white-box metrics.
3. **Metrics.** Few, well named, with a unit suffix (`_seconds`, `_bytes`, `_total` for counters). Latency as a histogram with buckets roughly 3x apart, not an average. Use counters, not gauges, so rates survive missed samples. Keep label cardinality low: the Prometheus guidance is to keep most metrics label-free, keep labeled ones under about 10 values, and look for another design above about 100. Never use user ids, request ids, URLs with ids, or error text as label values.
4. **Logs.** Structured (JSON or key=value), one event per line, with timestamp, level, service, version, and a request or trace id. No secrets or personal data. One log level policy: errors need action, info is sparse.
5. **Traces.** Propagate a trace context across every hop, including queues and jobs. Sample by rule (keep errors and slow requests), not blindly.
6. **Correlate.** A dashboard panel must lead to the logs and traces of the same time window and service.
7. **Dashboards.** One top row per service: traffic, errors, latency, saturation. Each panel states what "bad" looks like. Delete panels nobody used in an incident.
8. **Alert rules.** Add a `for` duration so a blip does not page (rules without `for` fire on the first evaluation); `keep_firing_for` stops flapping resolves. A rule on a metric that disappears stays silent, so alert on absence too (`absent()` or an equivalent) for the signals you depend on. Use label selectors: every matched series also creates an `ALERTS` series, and a rule touching too many series is slow and can hit the query sample limit. Watch rule evaluation duration.
9. **Monitoring itself.** Data older than a few minutes hurts response. Monitoring config lives in version control with review. Export version and config version so a rollout can be matched to an alert. Test in three tiers: exported values, rule results, alert routing. The router inhibits child alerts while a parent fires and deduplicates. Never send the only alert by mail from the failing service's own code; keep a tested out-of-band path. After an incident name the metric that would have shortened diagnosis.
10. **Cost.** Check series count, log volume per day and retention before enabling anything new. Drop or aggregate what no question needs.

## Verify
Pick a past incident and ask the three questions: what broke, since when, which users. Pass: all three are answered from the data in under 10 minutes, and series count and daily log volume grew by no more than the figure agreed with the human (default 10%).

## Failure modes
- High-cardinality labels that bring the metrics backend down.
- Dashboards that show causes but not user impact.
- Secrets in logs; traces that stop at the first async boundary.

## Human gate
Changes to production collectors, agents or retention, anything that raises billing, and anything that starts shipping data to a third party.

## Ask your AI
"Draft the instrumentation plan for <service>: the RED metrics with names, units and allowed label values, the log fields, and where trace context must be propagated. Produce config as files I review, no secrets inline, with a note on estimated series count. Do not run it."
