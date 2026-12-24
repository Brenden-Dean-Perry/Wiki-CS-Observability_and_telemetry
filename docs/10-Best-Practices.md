[← Observability and Telemetry Guide](../README.md) | [Previous: SLOs and Alerting](09-SLOs-and-Alerting.md) | [Next: Pros, Cons, and Choices →](11-Pros-Cons-and-Choices.md)

# Best Practices

## The essentials

1. **Start from questions, not data.** Write down what you would ask in an incident, then collect what answers it. "Collect everything, decide later" produces a large bill and slow searches.
2. **Use OpenTelemetry for new code.** It keeps the choice of backend open.
3. **Automatic instrumentation first**, then manual spans for important business operations.
4. **Use structured logs**, with message templates and named fields.
5. **Put the trace ID on everything.** Being able to move between signals is worth more than extra data in any one of them.
6. **Follow the semantic conventions**, and agree on names for your own attributes early. Renaming later breaks dashboards and alerts.
7. **Set `service.name`, `service.version`, and `deployment.environment.name` on every service.** "Did this start with the last release?" is often the first question in an incident.
8. **Keep high-cardinality values off metrics**, and put them on spans and logs instead.
9. **Alert on what users feel**, and give each alert a runbook.
10. **Treat telemetry as part of the feature.** It is reviewed, tested, and kept in version control, including dashboards and alert rules.

## Telemetry must not break the application

Observability code runs in your most important code paths. If the backend is down, customers should not notice.

- Send data in the background with a limited buffer. When the buffer is full, drop telemetry rather than block requests or use up memory. OpenTelemetry SDKs do this by default when configured with batching.
- Flush on shutdown, or you lose the last few seconds, which are often the ones that explain a crash.
- Measure the overhead under realistic load. It is usually small, but very frequent spans, such as one for each loop iteration, are not free.

## Protect private data

Telemetry is copied to many places, is readable by many people, and often goes to another company. It also tends to have weaker access rules than the main database. A password written to a log has to be treated as leaked.

**Never record:** passwords, access tokens, API keys, session cookies, full card numbers, or health data.

**Take care with:** names, email addresses, IP addresses, and free-text fields. In many places these are legally personal data, which brings limits on how long you may keep them and a duty to delete them on request.

Protect data in layers, because each layer will miss something:

1. **Don't record it.** The only complete protection. Log the customer's internal ID, not their email address.
2. **Record allowed fields only.** Choose what to include rather than what to exclude, so that a new sensitive field is left out by default. Never log a whole request or object.
3. **Redact in the collector**, as in the [example configuration](08-Collecting-and-Storing.md#a-working-configuration). Treat this as a safety net, because it removes only the attributes you name.
4. **Limit access and retention**, and encrypt data in transit.

Two places are easy to forget. **URLs** can contain tokens or email addresses in the query string. **Exception messages** can include the value that caused the failure.

> Replacing an email address with its hash doesn't make it anonymous. Anyone can hash a list of known addresses and compare. If you need a stable stand-in, use a random internal ID.

## Dashboards that get used

- Give each service one overview with rate, errors, and duration at the top.
- Mark deployments on the graphs. Many incidents begin with a change.
- Arrange from general to detailed: user impact, then services, then resources.
- Show units, and draw the target as a line. "0.8" means nothing without them.
- Delete dashboards nobody opens.

## Common mistakes

| Mistake | Why it hurts | Instead |
| --- | --- | --- |
| Logging everything "just in case" | High cost, and useful lines are buried | Log meaningful events; use traces for flow |
| User IDs or raw URLs on metrics | The number of time series explodes | Use route templates; put IDs on spans |
| Watching averages | Slow requests are hidden | Use percentiles |
| Averaging percentiles between servers | The result is wrong | Combine histograms, then calculate |
| Swallowing exceptions without a record | Failures become invisible | Handle and log once |
| Marking expected results as errors | Real errors are ignored | Reserve errors for failures worth investigating |
| Alerting on every resource metric | Alert fatigue | Alert on symptoms |
| Buying a tool and expecting observability | Tools can only show what the code reports | Invest in instrumentation and habits |

## Rollout checklist

You don't have to do everything at once. Each step is useful even if you stop there.

**Step 1: See**
- [ ] Structured logs from all services in one searchable place
- [ ] `service.name`, version, and environment set everywhere
- [ ] Rate, errors, and duration for each service

**Step 2: Connect**
- [ ] Automatic tracing in every service on one important user journey
- [ ] Trace IDs in logs
- [ ] Context passed through message queues and background jobs
- [ ] Agreed naming rules for custom attributes

**Step 3: Act**
- [ ] One or two SLOs for what users care about most
- [ ] Alerts based on them, each with a runbook
- [ ] Old cause-based alerts removed

**Step 4: Sustain**
- [ ] Rules for sensitive data, with redaction in the collector
- [ ] Sampling, retention limits, and visible cost for each team
- [ ] Telemetry covered in code review, and checked after each incident

After an incident, always ask: **what would have helped us find this faster?** Adding that one thing each time improves your telemetry where it has already been shown to matter.
