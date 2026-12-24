[← Observability and Telemetry Guide](../README.md) | [Previous: Logs](02-Logs.md) | [Next: Traces →](04-Traces.md)

# Metrics

A **metric** is a number measured over time. Individual events are combined into totals before they are stored, a step called **aggregation**. That is why metrics are cheap: with the same attributes, a million requests and ten requests take the same space.

The cost of aggregation is lost detail. A metric can tell you that 50 requests failed, but not which ones.

## Types of metric

| Type | Behavior | Example | Everyday comparison |
| --- | --- | --- | --- |
| **Counter** | Only goes up | Requests served | A car's odometer |
| **UpDownCounter** | Goes up and down as things are added and removed | Active connections | People in a building, counted at the door |
| **Gauge** | The current value, read at a moment | CPU temperature | A thermometer |
| **Histogram** | How values are spread out | Request duration | Sorting parcels into size bins |

In C#:

```csharp
using System.Diagnostics.Metrics;

var meter = new Meter("Shop.Checkout");

Counter<long> checkouts = meter.CreateCounter<long>("shop.checkouts", unit: "{checkout}");
Histogram<double> duration = meter.CreateHistogram<double>("shop.checkout.duration", unit: "s");

checkouts.Add(1, new KeyValuePair<string, object?>("shop.payment.method", "card"));
duration.Record(0.842);
```

A raw counter value such as 48,211 says little on its own, and it returns to zero when the process restarts. You nearly always look at its **rate**: how much it grew per second. Metrics tools calculate this and correct for restarts.

## Averages hide problems

Here are 100 requests, of which 2 are very slow:

```csharp
// 100 requests: 98 are fast, 2 are very slow
double[] durationsMs = [.. Enumerable.Repeat(50.0, 98), .. Enumerable.Repeat(4000.0, 2)];
Array.Sort(durationsMs);

// Nearest-rank percentile: the smallest value that covers p% of the data
double Percentile(double p) => durationsMs[(int)Math.Ceiling(p / 100 * durationsMs.Length) - 1];

Console.WriteLine($"average: {durationsMs.Average()} ms");
Console.WriteLine($"p50:     {Percentile(50)} ms");
Console.WriteLine($"p99:     {Percentile(99)} ms");

// average: 129 ms
// p50:     50 ms
// p99:     4000 ms
```

The average, 129 ms, describes nobody: no request took anywhere near that long.

A **percentile** is the value that a given share of the data is at or below. **p50** (the median) is the typical experience: half of requests took 50 ms or less. **p99** shows the slow end: the slowest 1% of requests took 4000 ms or more.

The slow end affects more people than it seems. If a page makes 20 requests and each has a 1% chance of being slow, about 18% of page loads include at least one slow request ($1 - 0.99^{20} \approx 0.18$).

## How histograms work

Storing every duration would be expensive. A **histogram** counts how many values fall into each range, called a **bucket**, and percentiles are estimated from the counts.

```text
0 to 0.05 s      ████████████████████████  98
0.05 to 0.1 s                               0
0.1 to 0.5 s                                0
0.5 to 5 s       ▌                          2
```

This has two consequences:

- **The result is an estimate.** The histogram knows only that 2 values were between 0.5 and 5 seconds. Buckets should be narrow around the values you care about. *Exponential* (also called *native*) histograms choose bucket sizes automatically and avoid this tuning.
- **You can combine histograms, but not percentiles.** Suppose server A has a p99 of 100 ms and server B a p99 of 900 ms. The overall p99 is *not* 500 ms, because the average ignores how many requests each server handled and how they were spread. Add the bucket counts together first, then calculate the percentile.

## What to measure first

You don't need to invent a set of metrics. Three well-known methods cover most systems:

| Method | Measures | Use it for |
| --- | --- | --- |
| **RED** | **R**ate, **E**rrors, **D**uration | Services that handle requests |
| **USE** | **U**tilization, **S**aturation, **E**rrors | Resources: CPU, memory, disks, queues |
| **Four golden signals** | Latency, traffic, errors, saturation | User-facing systems; from Google's SRE book |

**Utilization** is how busy a resource is. **Saturation** is how much extra work is waiting for it. A checkout lane can be 100% utilized with nobody waiting, or 100% utilized with 30 people in line. Only saturation tells the two apart.

Start with RED for every service. OpenTelemetry's standard metric `http.server.request.duration` provides all three from one histogram: its count gives the rate, its status code attribute gives the errors, and its buckets give the duration.

Then add **business metrics**, such as orders per minute. If a bug stops the "Pay" button from working, the server receives no request, so it reports no errors and nothing slow. A falling number of orders reveals it.

## Querying metrics

**PromQL**, the query language of Prometheus, is understood by many metrics tools. These are the three RED queries for a service named `checkout`:

```promql
# Rate: requests per second, by route
sum by (http_route) (rate(http_server_request_duration_seconds_count{job="checkout"}[5m]))

# Errors: the share of requests that failed
sum(rate(http_server_request_duration_seconds_count{job="checkout", http_response_status_code=~"5.."}[5m]))
/
sum(rate(http_server_request_duration_seconds_count{job="checkout"}[5m]))

# Duration: estimated 95th percentile, in seconds
histogram_quantile(0.95,
  sum by (le) (rate(http_server_request_duration_seconds_bucket{job="checkout"}[5m])))
```

Read the last one from the inside out: take the growth rate of each bucket over 5 minutes, add matching buckets from all servers together (`le` means "less than or equal to", the bucket's upper limit), and estimate the percentile from the combined histogram. It adds first and calculates the percentile last, as described above.

> **A single first error can be invisible to `rate`.** `rate` measures growth between two recorded values. If an error series first appears with the value 1, there is no earlier value to compare with, so the result is 0 or empty. For the same reason, the error query above returns *nothing*, not 0, while no 5xx response has ever been recorded. This matters for rare events. Rely on logs or traces for those, or record a 0 at startup for the outcomes you expect.
