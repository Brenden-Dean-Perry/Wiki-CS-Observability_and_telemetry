[← Observability and Telemetry Guide](../README.md) | [Previous: Instrumenting a Service](07-Instrumenting-a-Service.md) | [Next: SLOs and Alerting →](09-SLOs-and-Alerting.md)

# Collecting and Storing Telemetry

## Why use a collector

An application can send telemetry straight to a backend, and for a small system that is fine. Larger systems place a **collector** in between: a separate process that receives telemetry, processes it, and passes it on. The common choice is the **OpenTelemetry Collector**.

Think of it as an office mailroom. Everyone hands over their mail in one place, and the mailroom sorts it, removes what shouldn't leave the building, and knows the delivery addresses.

| Without a collector | With a collector |
| --- | --- |
| Every application holds backend credentials | Only the collector does |
| Changing backend means changing every application | Change one configuration |
| Each application retries when the backend is down | The collector queues and retries |
| Filtering rules are repeated in each application | Rules live in one place |
| Tail sampling isn't practical | Tail sampling is possible |

The price is one more thing to run, scale, and monitor.

## Where to run it

```mermaid
flowchart LR
    subgraph H1["Host 1"]
        A1["checkout"] --> G1["Agent"]
    end
    subgraph H2["Host 2"]
        A2["payments"] --> G2["Agent"]
    end
    G1 --> GW["Gateway<br/>(sampling, redaction, routing)"]
    G2 --> GW
    GW --> M[("Metrics")]
    GW --> T[("Traces")]
    GW --> L[("Logs")]
```

- An **agent** runs on each host, close to the applications. It accepts data quickly and adds details about the host.
- A **gateway** is a central group of collectors that does the heavier work.

Many teams start with only one of the two.

## A working configuration

A collector configuration lists components, then connects them into **pipelines**, one for each signal. A component that isn't in a pipeline does nothing.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: localhost:4317
      http:
        endpoint: localhost:4318

processors:
  memory_limiter:                 # refuse data before running out of memory
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128
  attributes/redact:              # last line of defense for sensitive fields
    actions:
      - key: user.email
        action: delete
  tail_sampling:                  # wait for spans, then keep or drop the whole trace
    decision_wait: 10s
    policies:
      - name: keep-errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: keep-slow
        type: latency
        latency: { threshold_ms: 1000 }
      - name: keep-10-percent-of-the-rest
        type: probabilistic
        probabilistic: { sampling_percentage: 10 }

exporters:
  debug:                          # prints to the console; replace with a real backend
    verbosity: detailed
  otlp_http/metrics:
    endpoint: http://localhost:9090/api/v1/otlp   # Prometheus
    sending_queue:
      batch: {}                   # group data before sending

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, tail_sampling, attributes/redact]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [otlp_http/metrics]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, attributes/redact]
      exporters: [debug]
```

This needs the *contrib* distribution of the Collector, because the core one doesn't include `tail_sampling` or `attributes`. The `localhost` addresses accept data only from the same machine; in a container or on a gateway, listen on an address that other machines can reach, and protect it with TLS and authentication. For the metrics exporter to work, Prometheus must be started with `--web.enable-otlp-receiver`.

What each choice does:

- **`memory_limiter` comes first**, so the collector pushes back on senders instead of crashing when traffic jumps.
- **`tail_sampling`** waits 10 seconds after a trace's first span, then keeps the trace if *any* of these policies matches: it contains an error, it took longer than a second, or it falls in a random 10%. Spans that arrive after the decision may be judged separately, so set the wait longer than your slowest normal request. With several gateway collectors, all spans of a trace must reach the same one, which requires routing by trace ID in front of them.
- **`attributes/redact`** deletes one named attribute. It does *not* search inside log messages, URLs, or exception text.
- **`sending_queue` with `batch`** groups data before sending. Many existing examples use a separate `batch` processor instead. OpenTelemetry deprecated that processor in November 2026, because data waiting in it could be lost and errors couldn't be passed back to the sender.

## Storage

Each signal has a different shape, so backends usually store them differently:

| Signal | Stored as | Main cost | Typical retention |
| --- | --- | --- | --- |
| Metrics | Time series | Number of distinct series | Months to years |
| Traces | Spans, looked up by trace ID or attributes | Number of spans | Days to a few weeks |
| Logs | Text and fields, indexed or in columns | Bytes stored | Weeks |

Retention varies a lot between teams and may be set by law or contract. Keep detailed data for a short time and summaries for a long time: you rarely need one request from last year, but you may need last year's trend.

### Kinds of backend

| Kind | Examples | Suits |
| --- | --- | --- |
| Self-hosted open source | Prometheus, Grafana with Loki and Tempo, Jaeger, SigNoz | Teams with operations skills, or data that must stay in-house |
| Commercial platform | Datadog, Dynatrace, Honeycomb, New Relic, Splunk | Teams that prefer to pay rather than operate it |
| Cloud provider's own | Azure Monitor, Amazon CloudWatch, Google Cloud Observability | Systems that live mostly in one cloud |

[Pros, Cons, and Choices](11-Pros-Cons-and-Choices.md) compares these approaches. If you use OpenTelemetry, the choice is easier to reverse.

## Controlling cost

Telemetry volume grows with traffic, and it can become one of the larger infrastructure costs. A sensible order to work in:

1. **Find the few biggest sources.** Volume is normally concentrated: a handful of log messages or metrics often makes up most of it.
2. **Remove high-cardinality attributes from metrics.**
3. **Turn down noisy logs.** Drop debug logs in production, along with successful health checks.
4. **Sample traces**, keeping errors and slow requests.
5. **Shorten retention** for detailed data, and move older data to cheaper storage.
6. **Show each team its own cost.** People fix what they can see.

Ask of any telemetry: *has anyone used this in the last three months, or would we need it in an incident?* If neither, stop collecting it.

## Watch the watcher

If the telemetry system fails, every dashboard looks calm. Silence looks the same as health.

- Collect the collector's own metrics, especially refused, dropped, and failed data.
- Alert when expected data *stops arriving*, not only when values are bad.
- Keep one simple check outside the main system, such as an external service that requests your site every minute.

## Sources

- [Collector configuration](https://opentelemetry.io/docs/collector/configuration/)
- [Tail sampling processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor)
- [Deprecating the Collector batch processor](https://opentelemetry.io/blog/2026/collector-batching-migration/)
