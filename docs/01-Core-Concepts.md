[← Observability and Telemetry Guide](../README.md) | [Next: Logs →](02-Logs.md)

# Core Concepts

## Monitoring and observability

**Monitoring** watches for problems you predicted: disk space is low, the error rate is above 1%. You choose the question in advance and build a dashboard or alert for it.

**Observability** lets you ask questions you did *not* predict: "Why are checkouts slow only for customers paying by gift card on version 1.4.2?" You can answer that without deploying new code, as long as the details were recorded.

Monitoring tells you *that* something is wrong. Observability helps you find out *why*. They are not rivals: you need both, and they normally use the same data.

## The signals

A **signal** is one kind of telemetry. Three are used almost everywhere:

| Signal | What it is | Best question | Weak at |
| --- | --- | --- | --- |
| **Metric** | A number measured over time | *How many? How fast? Is it getting worse?* | Explaining a single request |
| **Trace** | The path of one request, with timings | *Where did the time go? Which service failed?* | Exact totals, because traces are often sampled |
| **Log** | A record of one event | *What exactly happened here?* | Long-term trends, because every event has to be stored and counted |

An investigation often moves through them in that order: a metric shows that something changed, a trace shows where, and a log shows why. [Investigating an Incident](05-Investigating-an-Incident.md) shows a full example.

> **You may see these called the "three pillars."** The name is common but slightly misleading, because pillars stand apart. The value comes from *connecting* the signals, for example by jumping from a slow trace straight to its logs.

**Profiles** are a newer fourth signal. They show which functions use CPU and memory: a trace says "this step took 2 seconds", and a profile says "it spent them in this method".

Two other *sources* of telemetry are worth adding later. They aren't new signals, because they produce metrics, traces, and logs too:

| Source | What it adds |
| --- | --- |
| **Real user monitoring (RUM)** | What users experience in the browser or mobile app, including network delay that the server never sees |
| **Synthetic checks** | Scripted requests sent on a schedule, which find outages even when no real users are active |

## The path telemetry takes

```mermaid
flowchart LR
    A["Instrumentation<br/>(in your code and libraries)"] --> B["SDK<br/>(batches, samples)"]
    B --> C["Collector<br/>(filters, enriches, routes)"]
    C --> D["Backend<br/>(stores, indexes)"]
    D --> E["Dashboards"]
    D --> F["Alerts"]
    D --> G["Ad hoc queries"]
```

- **Instrumentation** is the code that produces telemetry. It can be **automatic**, provided by a library or agent, or **manual**, written by you.
- The **SDK** (software development kit) is a library that runs inside your process. It buffers telemetry, and a part called an **exporter** sends it in the background, so that a request doesn't wait for it.
- A **collector** is a separate process that receives, cleans, and forwards telemetry. See [Collecting and Storing Telemetry](08-Collecting-and-Storing.md).
- The **backend** is the database and user interface where you query the result.

## Attributes

An **attribute** is a key and value attached to telemetry, such as `http.request.method = "POST"`. Other tools call it a *label*, *tag*, *dimension*, or *field*. Attributes are what let you slice data: errors *by route*, latency *by region*.

Attributes that describe the *source* of the telemetry, rather than one event, are called the **resource**. Typical ones are the service name, its version, and its environment.

## Context: what ties signals together

**Context** is the information that travels with a request so that everything it produces can be linked. The most important part is the **trace ID**: a random identifier created when the request first enters the system and passed along to each service.

If each log line and span carries the trace ID, one search returns the entire story of one request. Without it, you are left matching timestamps across services and guessing.

## Cardinality

**Cardinality** is the number of different values that an attribute, or a combination of attributes, can have. It is a common cause of surprise observability bills.

| Attribute | Possible values | Cardinality |
| --- | --- | --- |
| HTTP method | `GET`, `POST`, … | Low |
| Route template | `/orders/{orderId}` | Low |
| Actual URL path | `/orders/1001`, `/orders/1002`, … | Unbounded |
| User ID | One per user | High |

It matters because a metrics database stores one **time series** (a stream of numbers over time) for each distinct combination of values, and the combinations *multiply*:

| Attributes on one histogram metric | Possible combinations | Time series, at up to 17 per combination |
| --- | --- | --- |
| 4 payment methods × 20 routes × 5 status codes | 400 | 6,800 |
| The same, × 100,000 user IDs | 40,000,000 | 680,000,000 |

These are upper limits, because only combinations that really occur are stored. Even so, one innocent-looking attribute can turn a small metric into an unaffordable one.

Why 17? A **histogram** is a metric that counts values in ranges. With OpenTelemetry's standard HTTP ranges, a classic Prometheus histogram stores 15 range counts, a sum, and a total. [Metrics](03-Metrics.md#how-histograms-work) explains this fully.

> **High-cardinality data isn't bad. It belongs in a different place.** Traces and logs store each event separately, so a user ID there adds one value to one record rather than a new time series. Put `user.id` on a span, not on a metric. Use an internal ID that identifies nobody outside your system; see [Protect private data](10-Best-Practices.md#protect-private-data).

A useful rule: **if a value could be different for every request, keep it off metrics.** That includes text supplied by the user, unless you check it against a fixed list first.
