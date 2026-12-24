[← Observability and Telemetry Guide](../README.md) | [Previous: Collecting and Storing Telemetry](08-Collecting-and-Storing.md) | [Next: Best Practices →](10-Best-Practices.md)

# SLOs and Alerting

Collected data helps only if someone looks at the right time. Alerting decides when that is, and it is easy to do badly: too few alerts and customers find the problem first, too many and people stop reading them.

## Alert on symptoms, not causes

A **symptom** is something users feel, such as failed checkouts. A **cause** is something that *might* lead to one, such as high CPU.

| Alert | Good reason to wake someone? |
| --- | --- |
| CPU is above 90% | No. The service may be busy and perfectly healthy |
| One of six servers restarted | No. The other five are handling the traffic |
| 5% of checkouts are failing | **Yes.** Users are affected now |
| The disk will be full in 4 hours | **Yes.** An outage is very likely unless someone acts |

Causes belong on dashboards, where they help *after* a symptom has raised the alarm. The last row is an exception: it is a cause, but it predicts a specific outage while there is still time to prevent it.

## SLI, SLO, and SLA

| Term | Meaning | Example |
| --- | --- | --- |
| **SLI**, service level indicator | What you measure | Share of checkout requests that succeed |
| **SLO**, service level objective | The target you set yourself | 99.9% over 30 days |
| **SLA**, service level agreement | A contract with consequences | 99.5%, or the customer gets a refund |

An SLI is normally good events divided by all events:

$$
\text{SLI} = \frac{\text{good requests}}{\text{all requests}}
$$

Set the SLO stricter than the SLA, so that you have time to react before breaking a contract.

## Error budgets

A 99.9% target means that 0.1% of requests *may* fail. That 0.1% is the **error budget**.

| SLO | Budget | Equivalent full outage in 30 days |
| --- | --- | --- |
| 99% | 1% | 7.2 hours |
| 99.9% | 0.1% | 43.2 minutes |
| 99.95% | 0.05% | 21.6 minutes |
| 99.99% | 0.01% | 4.3 minutes |

The budget turns an argument into a number. While some is left, release features. When it is spent, work on reliability first.

100% is the wrong target. Each extra nine costs far more than the last, and beyond some point users can't notice the difference, because their own Wi-Fi fails more often than your service does.

## Burn rate

**Burn rate** is how fast you are spending the budget compared with an even pace:

$$
\text{burn rate} = \frac{\text{current error rate}}{\text{error budget}}
$$

At a burn rate of 1, the budget lasts exactly the 30 days. For a 99.9% SLO with 5% of requests failing, the burn rate is $0.05 / 0.001 = 50$, so the budget would be gone in $30 / 50 = 0.6$ days, or about 14 hours.

It works like a monthly phone data plan. Using 1 GB in a day isn't good or bad by itself. What matters is whether, at this pace, you run out before the month ends.

Google's *Site Reliability Workbook* suggests these starting values for a 99.9% SLO:

| Action | Long window | Short window | Burn rate | Budget used when it fires |
| --- | --- | --- | --- | --- |
| Page someone | 1 hour | 5 minutes | 14.4 | 2% |
| Page someone | 6 hours | 30 minutes | 6 | 5% |
| Open a ticket | 3 days | 6 hours | 1 | 10% |

The alert fires only when *both* windows are over the limit. The long window shows that the problem is significant and not a brief spike. The short window shows that it is still happening, so the alert clears soon after a fix.

## A complete alert rule

This is the first row of that table, as Prometheus rules:

```yaml
groups:
  - name: checkout-slo
    rules:
      # Share of requests that failed, over each window the alerts need
      - record: job:slo_errors:ratio_rate5m
        expr: |
          sum by (job) (rate(http_server_request_duration_seconds_count{job="checkout", http_response_status_code=~"5.."}[5m]))
          / sum by (job) (rate(http_server_request_duration_seconds_count{job="checkout"}[5m]))
      - record: job:slo_errors:ratio_rate1h
        expr: |
          sum by (job) (rate(http_server_request_duration_seconds_count{job="checkout", http_response_status_code=~"5.."}[1h]))
          / sum by (job) (rate(http_server_request_duration_seconds_count{job="checkout"}[1h]))

      # 99.9% SLO: the budget is 0.001, and 14.4x burn spends 2% of it in 1 hour
      - alert: CheckoutErrorBudgetFastBurn
        expr: |
          job:slo_errors:ratio_rate1h{job="checkout"} > (14.4 * 0.001)
          and
          job:slo_errors:ratio_rate5m{job="checkout"} > (14.4 * 0.001)
        labels:
          severity: page
        annotations:
          summary: "Checkout is failing fast enough to use 2% of its monthly error budget in an hour"
          runbook_url: "https://wiki.example.com/runbooks/checkout-errors"
```

It counts only server errors (5xx) as failures. If slow responses also hurt your users, add a second SLO for latency.

Tested with simulated traffic, it behaves as follows:

| Situation | Burn rate | Result |
| --- | --- | --- |
| 5% of requests failing | 50 | Fires |
| The same, 10 minutes after recovery | 0 in the short window | Clears |
| 1% of requests failing | 10 | Doesn't fire; the 6-hour rule exists to catch this |

> **Burn-rate alerts misfire on low traffic.** With 10 requests an hour, a single failure is a 10% error rate, or a burn rate of 100 against a 99.9% SLO, and someone gets paged. For quiet services, combine several related ones, add synthetic requests, or use a longer window or a lower target.

## A useful alert

Each alert that can wake someone should answer three questions:

1. **What is wrong, in terms of user impact?** "5% of checkout attempts are failing," not "HighErrorRate on prod-7".
2. **Where do I look?** Link to the dashboard.
3. **What do I do?** Link to a **runbook**: a short page with checks to make, common causes, and how to undo the last release.

If the only possible response is to look at it and go back to sleep, it should not page anyone.

## Alert fatigue

**Alert fatigue** is what happens when people get so many alerts that they stop taking them seriously. The dangerous alert then looks like the other 50.

- Review every page after each on-call shift. Was it real, urgent, and actionable? If not, change or delete it.
- Group related alerts, so that one database failure sends one message, not 40.
- Test alert rules like code. For Prometheus, `promtool test rules` runs rules against made-up data; the behavior table for the rule above was checked that way.

## Sources

- [Site Reliability Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
