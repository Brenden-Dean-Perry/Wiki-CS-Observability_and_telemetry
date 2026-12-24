[← Observability and Telemetry Guide](../README.md) | [Previous: Metrics](03-Metrics.md) | [Next: Investigating an Incident →](05-Investigating-an-Incident.md)

# Traces

A **trace** records the journey of one request through a system. It is made of **spans**. A span is one timed piece of work, such as handling an HTTP request or running a query.

This is a real trace from the example in [Instrumenting a Service](07-Instrumenting-a-Service.md), where a gift card provider was down:

```text
Trace c3ac5f19bddaca4aa2e1c6fa64afd4a9

checkout   POST /orders/{orderId}/checkout   ████████████████████████████  59 ms  error
checkout   └─ process checkout                ███████████████████████████  58 ms  error
checkout      └─ POST                         ███████████████████████      48 ms  error
payments         └─ POST /charges               ████████████████████       43 ms  error
```

Each bar shows how long a span took; an indented span was started by the one above it. You can narrow down the problem without opening the code: of 59 ms, 43 ms were spent in the `payments` service, and the error started there and moved upward. The logs then say why.

## What a span contains

| Field | Meaning |
| --- | --- |
| Name | A low-cardinality description, such as `POST /charges` |
| Trace ID | Shared by every span in the trace |
| Span ID | Unique to this span |
| Parent span ID | The span that caused this one; empty for the first, or **root**, span |
| Start and end time | Give the duration |
| Kind | The role: `server`, `client`, `producer`, `consumer`, or `internal` |
| Attributes | Details, such as `http.response.status_code = 503` |
| Status | Unset, OK, or error |

The parent IDs turn a flat list of spans into a tree.

## Creating spans in C#

.NET has tracing built in, but it predates OpenTelemetry's vocabulary. A span is called an **`Activity`**, and the object that creates spans is an **`ActivitySource`**.

```csharp
using System.Diagnostics;

var source = new ActivitySource("Shop.Checkout");

// A listener stands in for a real exporter: it prints each span when it ends
using var listener = new ActivityListener
{
    ShouldListenTo = s => s.Name == "Shop.Checkout",
    Sample = (ref ActivityCreationOptions<ActivityContext> _) => ActivitySamplingResult.AllDataAndRecorded,
    ActivityStopped = a => Console.WriteLine(
        $"{a.DisplayName,-16} trace={a.TraceId} span={a.SpanId} parent={a.ParentSpanId}")
};
ActivitySource.AddActivityListener(listener);

using (var checkout = source.StartActivity("process checkout"))
{
    using (var stock = source.StartActivity("reserve stock"))
    {
        stock?.SetTag("shop.item.count", 3);
    }

    using (var payment = source.StartActivity("charge card"))
    {
        payment?.SetStatus(ActivityStatusCode.Error, "provider unavailable");
    }
}

// reserve stock    trace=801275a4f8301d77c80302e14ba29e87 span=ceafc3f5d786c488 parent=0cdb302e43056da7
// charge card      trace=801275a4f8301d77c80302e14ba29e87 span=96436aa3784b9528 parent=0cdb302e43056da7
// process checkout trace=801275a4f8301d77c80302e14ba29e87 span=0cdb302e43056da7 parent=0000000000000000
```

Things to notice:

- All three share a trace ID, and both inner spans name `process checkout` as their parent. No IDs were passed by hand: .NET tracks the current activity, even across `await`.
- The parent is printed last because a span is reported when it *ends*.
- `StartActivity` returns `null` when nothing is listening or the span is not sampled. That is why the code uses `?.`.

## Crossing service boundaries

Within a process, the runtime tracks the current span. Between processes, the context has to travel with the message. This is **context propagation**, and for HTTP it is a header called `traceparent`:

```text
traceparent: 00-c3ac5f19bddaca4aa2e1c6fa64afd4a9-868a0afc0f6a40f0-01
             │  │                                │                └─ flags: 01 = sampled
             │  │                                └─ parent span ID (16 hex digits)
             │  └─ trace ID (32 hex digits)
             └─ version
```

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as checkout
    participant P as payments
    B->>C: POST /orders/A-1001/checkout
    Note over C: No traceparent, so create trace c3ac…
    C->>P: POST /charges<br/>traceparent: 00-c3ac…-868a…-01
    Note over P: Continue trace c3ac…<br/>with parent 868a…
    P-->>C: 503
    C-->>B: 502
```

Instrumented HTTP libraries do this for you. **When a trace stops halfway, suspect a lost header first.** Check message queues, where the context must be placed in the message's own headers, along with proxies that remove unknown headers and background work started outside the request.

## Sampling

A busy system can produce more traces than it is worth paying to keep. **Sampling** means keeping only some of them. The decision is made for the *whole trace*, because half a trace is misleading.

| | Head sampling | Tail sampling |
| --- | --- | --- |
| When it decides | When the trace starts | After waiting a set time for the spans to arrive |
| How | Usually at random, such as "keep 10%" | By result, such as "keep all errors and slow requests" |
| Advantages | Simple and cheap; unneeded spans are never sent | Keeps the interesting traces |
| Disadvantages | Can miss the one failure you need | Must hold spans in memory until it decides, and every span of a trace must reach the same collector |

It is the difference between choosing which phone calls to record *before* they begin and choosing which recordings to keep *after* listening to them.

Head sampling explains the last field of `traceparent`. The first service decides, and the `01` (sampled) or `00` (not sampled) flag tells the others to do the same.

You may not need sampling at all. [OpenTelemetry's guidance](https://opentelemetry.io/docs/concepts/sampling/) suggests considering it from around 1,000 traces per second, and advises against it when volume is low or rules forbid discarding data.

> **Don't count from sampled traces.** If you keep 10% of successes and all errors, the error rate in your stored traces is far higher than the real one. Take totals and rates from metrics.
