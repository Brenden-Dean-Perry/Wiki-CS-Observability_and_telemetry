# Observability and Telemetry Guide

How software teams make running systems explain themselves: the data they collect, the standards they follow, and the practices that make the data useful.

## What it is

A doctor doesn't start by opening you up to see what is wrong. They take your temperature, listen to your heart, and ask questions, then work out what is happening *inside* from what they can measure *outside*.

Running software is the same. You usually can't pause a production server and step through it with a debugger. You can only work with what it sends out.

- **Telemetry** is the data a system sends out about itself, such as logs, metrics, and traces. It is the measurements.
- **Observability** is how well you can work out what is happening inside the system from that data. It is a property of the system, like reliability or security, not a product you install.

You can have a lot of telemetry and little observability. A million log lines that don't say which request they belong to are plenty of data and very few answers.

## What problem it solves

A customer reports: "Checkout failed a few minutes ago."

**Without good telemetry**, you have this, among thousands of similar lines from two services:

```text
ERROR Payment failed
```

You don't know which customer, which order, how many others were affected, or what caused it.

**With good telemetry**, each question has an answer:

| Question | Answer | Comes from |
| --- | --- | --- |
| Is it widespread? | 7% of checkouts have failed since 04:13, all of them paid by gift card | Metrics |
| Where does it break? | Inside the call to the `payments` service | Traces |
| Why did it fail? | `Payment provider GiftCo did not respond` | Logs |

[Investigating an Incident](docs/05-Investigating-an-Incident.md) follows this exact case step by step.

## Why it was created

When an application was one program on one server, a log file and a CPU graph were often enough. Then teams split applications into many services on many short-lived machines. One click could now touch ten programs, and no single log file held the whole story.

Two things followed. **Distributed tracing** was developed to follow one request across many services. Later, **OpenTelemetry** was created so that every language and vendor could produce and exchange this data in the same way, instead of each tool needing its own agent and format.

## A first example

This C# line is the smallest useful piece of telemetry:

```csharp
logger.LogInformation("Order {OrderId} paid in {DurationMs} ms", orderId, durationMs);
```

It looks like ordinary text output, but it records three things:

| Part | What it gives you |
| --- | --- |
| `LogInformation` | A **severity**, so that routine events can be separated from errors |
| `"Order {OrderId} paid in {DurationMs} ms"` | A constant **template**, so that all events of this kind can be grouped |
| `orderId`, `durationMs` | Named **fields**, so that you can search for `OrderId = "A-1001"` or `DurationMs > 500` |

Telemetry is designed to be *queried*, not just read. The rest of this guide builds on that idea.

## Pages

Read 1 to 5 in order for the foundations. After that, go to whichever page you need.

| Page | What it covers |
| --- | --- |
| [1. Core Concepts](docs/01-Core-Concepts.md) | Monitoring and observability, the signals, context, cardinality, and the path data takes |
| [2. Logs](docs/02-Logs.md) | Structured logging, severity levels, and what to record |
| [3. Metrics](docs/03-Metrics.md) | Counters, gauges, histograms, percentiles, and which metrics to start with |
| [4. Traces](docs/04-Traces.md) | Spans, how context crosses services, and sampling |
| [5. Investigating an Incident](docs/05-Investigating-an-Incident.md) | One outage followed from alert to cause, with real queries and results |
| [6. Standards](docs/06-Standards.md) | OpenTelemetry, OTLP, semantic conventions, W3C Trace Context, and Prometheus |
| [7. Instrumenting a Service](docs/07-Instrumenting-a-Service.md) | A complete C# example with all three signals, and its real output |
| [8. Collecting and Storing Telemetry](docs/08-Collecting-and-Storing.md) | The Collector, tail sampling, storage, and controlling cost |
| [9. SLOs and Alerting](docs/09-SLOs-and-Alerting.md) | Reliability targets (service level objectives), error budgets, and alerts worth waking up for |
| [10. Best Practices](docs/10-Best-Practices.md) | What to do, what to avoid, how to protect private data, and a rollout checklist |
| [11. Pros, Cons, and Choices](docs/11-Pros-Cons-and-Choices.md) | What observability costs, and the main decisions a team has to make |
