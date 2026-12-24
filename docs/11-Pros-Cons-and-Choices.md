[← Observability and Telemetry Guide](../README.md) | [Previous: Best Practices](10-Best-Practices.md)

# Pros, Cons, and Choices

## Is it worth it?

| Pros | Cons |
| --- | --- |
| Problems are found faster, and sometimes before users report them | Storage and tools cost money, and the cost grows with traffic |
| Failures that cross services can be explained | Instrumentation takes development time and upkeep |
| Releases are safer, because their effect is visible right away | There is a learning curve: PromQL, sampling, percentiles, and SLOs |
| Performance work is based on measurements, not guesses | It adds some CPU, memory, and network use |
| Teams share facts during an incident | It creates a new place where private data can leak |
| New team members can see how the system really behaves | Too much data or too many alerts can make things *worse* |

The benefit grows with the number of services, the number of teams, and the cost of downtime. For a single small application with few users, structured logs, an uptime check, and basic request metrics may be enough. Distributed tracing pays off once a request regularly crosses process boundaries.

## Pros and cons of each signal

| Signal | Pros | Cons |
| --- | --- | --- |
| **Logs** | Detailed; familiar; easy to start with | Costly at volume; hard to use without structure; poor for trends |
| **Metrics** | Cheap; fast to query; ideal for alerts and long-term trends | No detail about single requests; sensitive to cardinality |
| **Traces** | Show cause and timing across services | Need context passed everywhere; often sampled; more setup |

If you can add only one at a time: metrics and structured logs first, then traces.

## The main decisions

### OpenTelemetry or a vendor's agent?

| | OpenTelemetry | Vendor agent |
| --- | --- | --- |
| Pros | Works with many backends; an open standard; shared by all languages | Quick to set up; closely integrated; one support contact |
| Cons | More pieces to assemble; maturity differs by language | Harder to leave; vendor-specific code can spread through your system |

**Default:** OpenTelemetry for code *you write*. Many vendors accept OTLP, so you can still use their platform.

### Self-hosted or commercial backend?

| | Self-hosted | Commercial |
| --- | --- | --- |
| Pros | No license fee for open source; full control over data | No servers to run; polished features; quick start |
| Cons | You operate, scale, and secure it, and it must keep working while everything else is failing | Cost can rise sharply; data leaves your systems |

"Free" software still costs the time of the people who run it. Include that when you compare.

### Automatic or manual instrumentation?

| | Automatic | Manual |
| --- | --- | --- |
| Pros | Broad coverage with little code; follows the conventions | Records business meaning |
| Cons | Knows nothing about your domain; can be noisy | Takes effort; can be forgotten or inconsistent |

**Default:** both. Automatic for the technical layers, manual for a few important operations.

### Sample or keep everything?

| Approach | Pros | Cons |
| --- | --- | --- |
| Keep everything | Nothing is missing; simple | Expensive at scale |
| Head sampling | Cheap and simple | May drop the trace you need |
| Tail sampling | Keeps errors and slow requests | More infrastructure and memory |

**Default:** keep everything until volume or cost becomes a real problem. Then use tail sampling if you can run it, and head sampling if you can't.

### Direct export or a collector?

**Default:** direct export for one or two services. Add a collector when you have several services, need to redact or sample, or send data to more than one place.

## A sensible starting point

For a team beginning today:

1. OpenTelemetry SDK with automatic instrumentation in each service
2. Structured logs through the logging library you already use
3. One collector
4. One backend that accepts OTLP and shows all three signals together
5. One SLO on your most important user journey

Run that for a month before adding more. What you were missing during that month tells you what to add next.
