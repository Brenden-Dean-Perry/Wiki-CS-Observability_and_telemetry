[← Observability and Telemetry Guide](../README.md) | [Previous: Traces](04-Traces.md) | [Next: Standards →](06-Standards.md)

# Investigating an Incident

The previous pages covered metrics, traces, and logs separately. This page uses them together to find the cause of one outage.

The numbers are real. They come from a staged outage in the two example services from [Instrumenting a Service](07-Instrumenting-a-Service.md): `checkout`, which takes orders, and `payments`, which charges the customer. Checkouts arrived at about 10 per second, and part-way through, something was broken on purpose. The `payments` service was adjusted for this test so that the fault could be switched on. The alert in step 1 is the only invented part. Times are in UTC.

## The method

An investigation is a series of questions, each chosen to rule out as much as possible:

```mermaid
flowchart LR
    A["Alert<br/>Something is wrong"] --> B["Metrics<br/>How bad? Who is affected?"]
    B --> C["Traces<br/>Where does it happen?"]
    C --> D["Logs<br/>Why?"]
    D --> E["Metrics<br/>Did the fix work?"]
```

It is like finding a water leak. You check which floor is wet, then which room, then which pipe. You don't start by opening walls.

## 1. The alert

> **04:15** More than 5% of checkout attempts are failing.

The alert describes what users experience and doesn't guess at a cause. It tells you that this is worth your time, and nothing more.

## 2. Metrics: how bad is it?

Compare now with a time when everything was fine. These are the [RED metrics](03-Metrics.md#what-to-measure-first) for `checkout`, each measured over one minute:

| | Before (04:13) | Now (04:16) |
| --- | --- | --- |
| Rate | 9.9 per second | 9.9 per second |
| Errors | None | **7.1%** |
| Duration, p50 | 0.04 s | 0.04 s |
| Duration, p95 | 0.05 s | **1.45 s** |
| Duration, p99 | 0.05 s | **2.29 s** |

This says more than "it's broken":

- **The rate hasn't changed**, so a flood of traffic isn't the cause.
- **p50 hasn't changed, but p95 and p99 have.** Most checkouts are perfectly normal, and a small group is very slow. If the whole service were overloaded, p50 would normally rise too.
- **Errors and slowness appeared together**, which suggests that the failing requests are waiting for something.

The question is now: *what do the failing requests have in common?*

## 3. Metrics: who is affected?

Split the failures by an attribute. The `shop.checkouts` counter records the payment method and the outcome, so this query gives the share of failures for each method:

```promql
sum by (shop_payment_method) (rate(shop_checkouts_total{shop_checkout_outcome="payment_failed"}[1m]))
/
sum by (shop_payment_method) (rate(shop_checkouts_total[1m]))
```

```text
{shop_payment_method="gift_card"}  1
```

A result of 1 means 100%. **Every gift card payment is failing.** Card payments don't appear because none have failed.

This was the most valuable step, and it worked only because someone had recorded the payment method *before* the incident. Without that attribute, all you would know is "7% of checkouts fail".

## 4. Was it a release?

Recent changes cause many incidents, so check early. Both services still report the versions they had before the problem: `checkout` 1.4.2 and `payments` 2.0.1. **No new version was deployed, so rolling back wouldn't help.**

A quick check that rules something out is progress. Write it down, so that nobody repeats it.

## 5. Traces: where does it happen?

Search for traces from the last few minutes with an error and `shop.payment.method = "gift_card"`, and open one. Put it next to a successful card payment from the same second:

```text
Failed: gift card, order A-3495                                    Duration   Status
checkout   POST /orders/{orderId}/checkout                          2049 ms   502
checkout   └─ process checkout                                      2049 ms
checkout      └─ POST                                               2049 ms   503
payments         └─ POST /charges                                   2048 ms   503

Successful: card, order A-3493
checkout   POST /orders/{orderId}/checkout                            41 ms   200
checkout   └─ process checkout                                        41 ms
checkout      └─ POST                                                 41 ms   200
payments         └─ POST /charges                                     41 ms   200
```

Read the failed trace from the bottom up. `payments` took 2048 of the 2049 ms and returned the first error. `checkout` was only waiting, then passed the failure on. **The problem is in `payments`, or in something it depends on.**

Notice also that the time is almost exactly 2 seconds. Failures caused by overload tend to vary. A round, repeated number suggests a **timeout**: something waits for a fixed time and gives up.

> The histogram estimated p99 as 2.29 s, but these requests really took about 2.05 s. That is the bucket estimate from [Metrics](03-Metrics.md#how-histograms-work) at work: the standard buckets have limits at 1 and 2.5 seconds, and the true value lies somewhere between.

## 6. Logs: why does it happen?

Search the logs for the trace ID of the failed request, `6b4e636f38b1f7e9f813cc1f28e9a30a`. Out of everything both services logged, these are the two errors:

```text
04:15:06.405  payments   Error  Payment provider {Provider} did not respond
                                Provider = GiftCo

04:15:06.407  checkout   Error  Payment failed for order {OrderId}
                                OrderId = A-3495
```

**The gift card provider, GiftCo, isn't answering.** The order of the lines matters: the `payments` error came first, and the `checkout` error is a result of it.

One request isn't proof, so check that it represents the rest. In this outage, all 112 failed traces were gift card payments, and all 112 provider errors named GiftCo.

## 7. Mitigate, then verify

**Mitigation** means stopping the harm, even if the cause isn't fixed. You can't repair another company's service, but you can stop offering gift cards at checkout. This was done at 04:16.

Go back to the metrics that showed the problem:

| | During (04:16) | After (04:18) |
| --- | --- | --- |
| Errors | 7.1% | 0% |
| p95 | 1.45 s | 0.05 s |
| Gift card payments that succeed | 0 per second | **0 per second** |

The last row is easy to miss. The error rate is zero because nobody can *try* to pay by gift card, not because gift cards work again. Customers are no longer seeing failures, but **the incident is mitigated, not resolved.** It ends when GiftCo recovers, the option is back, and gift card payments succeed.

## What each signal contributed

| Step | Question | Answer | Ruled out |
| --- | --- | --- | --- |
| RED metrics | How bad? | 7.1% fail; most requests are normal | Traffic spike, general overload |
| Metric split by attribute | Who? | Only gift cards | Card payments |
| Version | A release? | No | Rolling back |
| Trace | Where? | Inside `payments`, for 2 seconds | `checkout` |
| Logs | Why? | GiftCo doesn't respond | A bug in `payments` as the trigger |

No single signal was enough. The metrics couldn't name GiftCo, and an error log on its own doesn't tell you that 93% of checkouts were fine.

## What to improve afterward

The best time to improve telemetry is right after an incident, when the gaps are obvious:

- **Add a span around the provider call.** The trace showed that `payments` was slow, but not that it was waiting for GiftCo. That took a log search. With a span for the call, the trace would have shown it directly.
- **Add a provider attribute to a payment metric.** There are only a few providers, so its cardinality is low, and a dashboard could then show which one is failing.
- **Fail faster.** After repeated failures, a **circuit breaker** stops calling a broken dependency for a while, so that customers get an immediate answer instead of waiting 2 seconds.
- **Write a runbook**: "If one payment method fails, check its provider's status page, then hide that method." The next person can go from alert to mitigation in minutes.

## When it isn't this tidy

This incident had one cause and good telemetry. Real ones are often messier:

- **If no attribute separates good requests from bad**, compare several failed traces with several successful ones and look for any difference, such as server, region, customer type, or data size.
- **If the trace stops early**, context was probably lost between services. See [Crossing service boundaries](04-Traces.md#crossing-service-boundaries).
- **If two things changed together**, that doesn't prove one caused the other. Look for a mechanism, or undo one change and see what happens.
- **If users are being harmed now**, mitigate first. Roll back or turn the feature off, and look for the full explanation afterward.
