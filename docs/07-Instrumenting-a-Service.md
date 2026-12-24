[← Observability and Telemetry Guide](../README.md) | [Previous: Standards](06-Standards.md) | [Next: Collecting and Storing Telemetry →](08-Collecting-and-Storing.md)

# Instrumenting a Service

This page adds logs, metrics, and traces to a small ASP.NET Core service called `checkout`, which calls a second service called `payments`.

## Automatic first, manual second

- **Automatic instrumentation** comes from libraries or agents that already know how to describe HTTP calls, database queries, and similar work. It covers most of what you need with very little code.
- **Manual instrumentation** is code you write to record what only you know: which order, which payment method, whether the *business* operation succeeded.

Start with automatic instrumentation. Add manual spans and metrics only for important business operations.

> There is also **zero-code** instrumentation, which attaches to a program from outside. Language agents do it inside the runtime. OpenTelemetry eBPF Instrumentation does it with eBPF, a Linux feature that lets small programs observe others safely from inside the operating system kernel. Both are useful for software you can't change, but neither knows your business terms.

## How .NET fits in

.NET already has built-in telemetry APIs, and OpenTelemetry collects from them:

| Signal | .NET API | OpenTelemetry term |
| --- | --- | --- |
| Logs | `ILogger` | Logger |
| Metrics | `Meter` | Meter |
| Traces | `ActivitySource` and `Activity` | Tracer and span |

Your business code therefore uses only standard .NET types. OpenTelemetry appears once, at startup.

## The service

Packages: `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`, `OpenTelemetry.Instrumentation.AspNetCore`, and `OpenTelemetry.Instrumentation.Http`.

### Program.cs

```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;
using OpenTelemetry;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r
        .AddService("checkout", serviceVersion: "1.4.2")
        .AddAttributes([new("deployment.environment.name",
            builder.Environment.EnvironmentName.ToLowerInvariant())]))
    .WithLogging()
    .WithTracing(t => t
        .AddSource(CheckoutTelemetry.Name)      // our own spans
        .AddAspNetCoreInstrumentation()         // one span per incoming request
        .AddHttpClientInstrumentation())        // one span per outgoing request
    .WithMetrics(m => m
        .AddMeter(CheckoutTelemetry.Name)       // our own metrics
        .AddAspNetCoreInstrumentation()         // http.server.request.duration
        .AddHttpClientInstrumentation())        // http.client.request.duration
    .UseOtlpExporter();                         // send all three signals over OTLP

builder.Services.AddSingleton<CheckoutTelemetry>();
builder.Services.AddHttpClient("payments", c =>
{
    c.BaseAddress = new Uri(builder.Configuration["PaymentsUrl"] ?? "http://localhost:5002");
    c.Timeout = TimeSpan.FromSeconds(5);
});

var app = builder.Build();

app.MapPost("/orders/{orderId}/checkout", async (
    string orderId, decimal amount, string method,
    IHttpClientFactory http, CheckoutTelemetry telemetry, ILogger<Program> logger) =>
{
    // Accept known values only: this one becomes a metric attribute
    if (method is not ("card" or "gift_card"))
        return Results.BadRequest("Unknown payment method");

    using var span = telemetry.Source.StartActivity("process checkout");
    span?.SetTag("shop.order.id", orderId);
    span?.SetTag("shop.payment.method", method);

    try
    {
        var response = await http.CreateClient("payments")
            .PostAsync($"/charges?amount={amount}&method={method}", content: null);
        response.EnsureSuccessStatusCode();

        telemetry.RecordCheckout(method, "success");
        logger.LogInformation("Order {OrderId} paid with {PaymentMethod}", orderId, method);
        return Results.Ok();
    }
    catch (Exception ex) when (ex is HttpRequestException or TaskCanceledException)  // failed or timed out
    {
        span?.SetStatus(ActivityStatusCode.Error, "payment failed");
        telemetry.RecordCheckout(method, "payment_failed");
        logger.LogError(ex, "Payment failed for order {OrderId}", orderId);
        return Results.StatusCode(StatusCodes.Status502BadGateway);
    }
});

app.Run();
```

### CheckoutTelemetry.cs

Keeping names in one class prevents spelling differences and makes it easy to see what the service reports.

```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;

public sealed class CheckoutTelemetry
{
    public const string Name = "Shop.Checkout";

    private readonly Counter<long> _checkouts;

    public CheckoutTelemetry(IMeterFactory meterFactory)
    {
        var meter = meterFactory.Create(Name);
        _checkouts = meter.CreateCounter<long>(
            "shop.checkouts", unit: "{checkout}", description: "Checkout attempts by outcome");
    }

    public ActivitySource Source { get; } = new(Name);

    public void RecordCheckout(string method, string outcome) =>
        _checkouts.Add(1,
            new KeyValuePair<string, object?>("shop.payment.method", method),
            new KeyValuePair<string, object?>("shop.checkout.outcome", outcome));
}
```

<details>
<summary>The <code>payments</code> service, if you want to run both</summary>

```csharp
using OpenTelemetry;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("payments", serviceVersion: "2.0.1"))
    .WithLogging()
    .WithTracing(t => t.AddAspNetCoreInstrumentation())
    .WithMetrics(m => m.AddAspNetCoreInstrumentation())
    .UseOtlpExporter();
var app = builder.Build();

app.MapPost("/charges", async (decimal amount, string method, ILogger<Program> logger) =>
{
    await Task.Delay(40);                       // stand-in for real work
    if (method == "gift_card")                  // simulate an outage at one provider
    {
        logger.LogError("Payment provider {Provider} did not respond", "GiftCo");
        return Results.StatusCode(StatusCodes.Status503ServiceUnavailable);
    }
    return Results.Ok();
});
app.Run();
```

Run it on port 5002, for example with `dotnet run --urls http://localhost:5002`.

</details>

### Points to notice

- **`AddSource` and `AddMeter` are required.** Spans and metrics from names that aren't registered are silently dropped. If custom telemetry doesn't show up, check this first.
- **The order ID is on the span and the log, but not on the metric.** It is different for every request, so it would create a new time series each time. See [Cardinality](01-Core-Concepts.md#cardinality).
- **The payment method is checked before use.** It comes from the caller and becomes a metric attribute. Without the check, anyone could send random values and create endless time series.
- **Timeouts are caught as well as failed responses.** `HttpClient` reports a timeout as `TaskCanceledException`, not `HttpRequestException`. Catching only the second would leave timeouts out of the metric, and slow dependencies are a very common failure.
- **The error is recorded in all three signals**, each for its own purpose: the span status marks where it failed, the metric counts it, and the log keeps the exception.
- **No trace ID is handled by hand.** The logging and HTTP libraries attach it automatically.
- **Nothing names a backend.** Data goes to `http://localhost:4317` unless the standard `OTEL_EXPORTER_OTLP_ENDPOINT` environment variable says otherwise, so each environment can send it somewhere different without a code change.

## What it produces

A request with `method=gift_card` makes `payments` return 503, and `checkout` return 502. These are the actual results, shortened.

**The trace**, showing where it failed:

```text
Trace c3ac5f19bddaca4aa2e1c6fa64afd4a9

checkout   POST /orders/{orderId}/checkout   59 ms  error
checkout   └─ process checkout               58 ms  error  "payment failed"
checkout      └─ POST                        48 ms  error
payments         └─ POST /charges            43 ms  error
```

Only `process checkout` was written by hand. The other three spans are automatic.

**The logs**, showing why. They come from two services but share one trace ID:

```text
payments   Error    Payment provider {Provider} did not respond
                    Provider = GiftCo
                    Trace ID = c3ac5f19bddaca4aa2e1c6fa64afd4a9

checkout   Error    Payment failed for order {OrderId}
                    OrderId           = A-1001
                    exception.type    = HttpRequestException
                    exception.message = Response status code does not indicate success: 503 (Service Unavailable).
                    Trace ID          = c3ac5f19bddaca4aa2e1c6fa64afd4a9
```

The braces are not a mistake. By default, OpenTelemetry for .NET exports the message template and the values separately, which keeps grouping easy. Many tools fill in the values when they display the log. To export the finished text as well, set `IncludeFormattedMessage` to `true` in the logging options.

**The metrics**, showing how often, as stored in Prometheus after 20 successful card payments and this one. The attributes already show that only gift cards are affected:

```text
shop_checkouts_total{shop_payment_method="card", shop_checkout_outcome="success"}              20
shop_checkouts_total{shop_payment_method="gift_card", shop_checkout_outcome="payment_failed"}  1
```

## Seeing it locally

You don't need a full platform to look at telemetry while developing. Two light options:

- **Aspire dashboard**: one container that receives OTLP and displays logs, metrics, and traces in the browser. It keeps data in memory, so it is for development only.

  ```bash
  docker run --rm -p 18888:18888 -p 4317:18889 mcr.microsoft.com/dotnet/aspire-dashboard:latest
  ```

  Then open `http://localhost:18888`, using the sign-in link printed in the container's output.

- **OpenTelemetry Collector with the `debug` exporter**: prints everything it receives to the console. The [next page](08-Collecting-and-Storing.md) includes a working configuration.

## Testing telemetry

Telemetry breaks quietly: when it stops, nothing fails until you need it. Include it in your normal checks:

- When reviewing a change, ask: *if this fails in production, how will we know, and how will we find out why?*
- Look at the trace for a new feature before merging it.
- For metrics that drive alerts, write an automated test that the metric is emitted with the right name and attributes. Renaming a metric can silently disable an alert.
