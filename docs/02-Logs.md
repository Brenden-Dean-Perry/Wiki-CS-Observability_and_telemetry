[← Observability and Telemetry Guide](../README.md) | [Previous: Core Concepts](01-Core-Concepts.md) | [Next: Metrics →](03-Metrics.md)

# Logs

A **log** is a timestamped record of one event. It is the oldest and most familiar signal, and the one that carries the most detail.

## Structured logging

**Unstructured** logs are sentences. **Structured** logs keep each value as a separate named field. They can look identical on screen, but only the second can be searched reliably.

```csharp
string orderId = "A-1001";
int durationMs = 842;

// Wrong: the values are baked into the text
logger.LogInformation($"Order {orderId} paid in {durationMs} ms");

// Right: the values are kept as separate fields
logger.LogInformation("Order {OrderId} paid in {DurationMs} ms", orderId, durationMs);
```

The only visible difference is a `$`, but here is what is stored:

```jsonc
// Wrong
{
  "Message": "Order A-1001 paid in 842 ms",
  "State": {
    "{OriginalFormat}": "Order A-1001 paid in 842 ms"
  }
}

// Right
{
  "Message": "Order A-1001 paid in 842 ms",
  "State": {
    "OrderId": "A-1001",
    "DurationMs": 842,
    "{OriginalFormat}": "Order {OrderId} paid in {DurationMs} ms"
  }
}
```

The second version gives you two things the first can't:

1. **Filtering on values.** `DurationMs > 500` works because `842` is stored as a number.
2. **Grouping by kind of event.** `{OriginalFormat}` is the same for every order, so you can count how often this event happens. In the first version, each order produces a different string.

The string containing `{OrderId}` is a **message template**. It is not string interpolation: the logging library receives the template and the values separately.

## Severity levels

The **severity** says how important an event is. OpenTelemetry defines a numeric scale so that levels from different languages can be compared.

| .NET level | OpenTelemetry severity | Use it for | Example |
| --- | --- | --- | --- |
| `Trace` | TRACE (1–4) | Very fine detail, off by default | Each step of a parser |
| `Debug` | DEBUG (5–8) | Detail for diagnosing, usually off in production | Cache miss for key X |
| `Information` | INFO (9–12) | Normal, meaningful events | Order paid |
| `Warning` | WARN (13–16) | Unexpected, but handled | Payment succeeded on the second try |
| `Error` | ERROR (17–20) | An operation failed | Checkout failed |
| `Critical` | FATAL (21–24) | The application or a major part of it can't continue | Out of disk space |

A practical test for `Error`: **would someone want to investigate this?** A customer typing the wrong password is normal behavior, not an application error. If routine events are logged as errors, people learn to ignore the error log.

## What to log

**Record:**

- Business events that matter, such as an order being paid or an account being closed
- Failures, with the exception and the identifiers needed to find the affected record
- Startup, shutdown, and configuration changes
- Decisions that would otherwise be invisible, such as "used fallback price list"

**Don't record:**

- Passwords, tokens, card numbers, or full request bodies (see [Best Practices](10-Best-Practices.md#protect-private-data))
- "Entering method" and "leaving method" messages, because a trace already shows this with timings
- One line per item in a large loop; log a summary with a count instead

## Log an exception once

A common mistake is to log and rethrow at every layer:

```csharp
catch (Exception ex)
{
    logger.LogError(ex, "Could not save order {OrderId}", orderId);
    throw;      // the caller logs it too, and so does its caller
}
```

One failure then appears as three errors, which triples the volume and makes error counts wrong. Either handle the exception and log it, or let it pass through and let the outermost layer log it.

## Where logs should go

In containers and cloud platforms, an application usually writes logs to standard output or sends them through an SDK. It doesn't manage log files itself. The platform or a collector moves them to storage. This way the application needs no knowledge of disks, rotation, or the backend, and logs aren't lost when a short-lived machine disappears.

## Audit logs are different

An **audit log** records who did what, for legal or security reasons. Don't mix it with diagnostic logs. Diagnostic logs may be sampled, delayed, or deleted after two weeks. Audit records must be complete, protected from changes, and often kept for years.
