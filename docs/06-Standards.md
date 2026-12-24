[← Observability and Telemetry Guide](../README.md) | [Previous: Investigating an Incident](05-Investigating-an-Incident.md) | [Next: Instrumenting a Service →](07-Instrumenting-a-Service.md)

# Standards

Standards let you instrument code once and choose, or later change, the tool that stores the data. These are the main ones:

| Standard | What it defines |
| --- | --- |
| **OpenTelemetry** | APIs, SDKs, and tools for producing telemetry |
| **OTLP** | How telemetry is sent over the network |
| **Semantic conventions** | What attributes and metrics are called |
| **W3C Trace Context** | How the trace ID crosses services |
| **Prometheus / OpenMetrics** | How metrics are exposed for collection |

## OpenTelemetry

**OpenTelemetry** (often **OTel**) is an open-source, vendor-neutral project for creating and sending telemetry. It is hosted by the Cloud Native Computing Foundation (CNCF), where it became a graduated project, the highest maturity level, in May 2026. It is the default choice for new work.

It has four main parts:

- **API**: what code calls to create telemetry. It does nothing by itself, so libraries can depend on it safely.
- **SDK** (software development kit): the implementation that processes and exports the data. The *application* chooses and configures it.
- **Instrumentation libraries**: ready-made telemetry for common frameworks.
- **Collector**: a separate service that receives, processes, and forwards telemetry.

> **OpenTelemetry is not a backend.** It has no storage, dashboards, or alerts. You still need somewhere to send the data.

### Maturity

Signals mature at different speeds. As of December 2026:

| Part | Specification status | What to do |
| --- | --- | --- |
| Traces | Stable | Use |
| Metrics | API and protocol stable; some SDK features still changing | Use |
| Logs | Stable | Use, normally through your existing logging library |
| Baggage | Stable | Use with care; see below |
| Profiles | In development (public alpha since March 2026) | Evaluate, but don't depend on it |

Each language implements the specification separately, so check the [status page](https://opentelemetry.io/status/) for yours.

One change affects code you write today. OpenTelemetry is **deprecating the API for span events**, such as `RecordException` and `AddEvent`. New events and exceptions should be written as logs, which are linked to the current span automatically. Existing span events remain valid. In .NET, this means `logger.LogError(ex, …)`.

## OTLP

The **OpenTelemetry Protocol (OTLP)** carries telemetry between applications, collectors, and backends. It works over gRPC, a fast binary protocol (port **4317** by default) or HTTP (port **4318**). Most commercial and open-source backends accept it directly, so "does it support OTLP?" is a good first question about any tool.

## Semantic conventions

If one team records `status`, another `http_code`, and a third `responseStatus`, no dashboard works for all of them. **Semantic conventions** are the agreed names, types, and units:

| Instead of | Use | Notes |
| --- | --- | --- |
| `method`, `verb` | `http.request.method` | `POST` |
| `status`, `code` | `http.response.status_code` | A number |
| `path`, `url` | `http.route` | The template, `/orders/{orderId}`, never the actual path |
| `db`, `database_type` | `db.system.name` | `postgresql`, `microsoft.sql_server` |
| `app`, `service` | `service.name` | Set it on everything; most tools group by it |
| `version` | `service.version` | Lets you compare before and after a release |
| `env` | `deployment.environment.name` | `production` |

The HTTP conventions and the core database conventions are stable. Others, including messaging and generative AI, are still changing, so expect to rename attributes if you build on them now.

For your own attributes, follow the same style: lowercase, separated by dots, and starting with a name you own, such as `shop.payment.method`. This prevents clashes with names added to the standard later.

## W3C Trace Context

**W3C Trace Context** defines the `traceparent` header described in [Traces](04-Traces.md#crossing-service-boundaries), plus an optional `tracestate` header for vendor data. It is a W3C Recommendation, and it is what lets a trace pass through services written in different languages and monitored by different vendors.

**Baggage** is a related header that carries *your own* key and value pairs to every downstream service, such as `tenant.id=42`. Two cautions. First, it is readable by every service that receives it, and automatic instrumentation can send it to third parties too, so never put anything sensitive in it. Second, it is not added to spans or logs automatically; your code has to copy it.

## Prometheus and OpenMetrics

**Prometheus** is a very widely used open-source metrics system. Its text format, later formalized as **OpenMetrics**, looks like this:

```text
# TYPE shop_checkouts_total counter
shop_checkouts_total{shop_payment_method="card"} 20
```

Three differences from OpenTelemetry are worth knowing:

- **Pull or push.** Prometheus normally **pulls** (or *scrapes*): it calls each application's `/metrics` address every few seconds. OpenTelemetry normally **pushes** data out over OTLP. Pulling makes it easy to notice that a target is down. Pushing suits short-lived jobs that may finish before anyone calls them.
- **Resource attributes.** When Prometheus receives OTLP, `service.name` becomes the `job` label. By default, other resource attributes, such as `service.version`, are *not* added to each metric. They go to a separate metric called `target_info`. To compare versions on a graph, join with it or configure Prometheus to promote the attributes you need.
- **Names.** By default, Prometheus changes dots to underscores and adds units and suffixes. `http.server.request.duration` in seconds becomes `http_server_request_duration_seconds`.

They work together: Prometheus can receive OTLP, and the OpenTelemetry Collector can scrape Prometheus endpoints.

## Sources

- [OpenTelemetry specification status](https://opentelemetry.io/docs/specs/status/)
- [OpenTelemetry's CNCF graduation](https://www.cncf.io/announcements/2026/05/21/cloud-native-computing-foundation-announces-opentelemetrys-graduation-solidifying-status-as-the-de-facto-observability-standard/)
- [Deprecating Span Events API](https://opentelemetry.io/blog/2026/deprecating-span-events/)
- [Semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [Using Prometheus as an OpenTelemetry backend](https://prometheus.io/docs/guides/opentelemetry/)
- [OpenTelemetry and Prometheus compatibility](https://opentelemetry.io/docs/specs/otel/compatibility/prometheus_and_openmetrics/)
