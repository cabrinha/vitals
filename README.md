[![BloodPkg](https://bloodpkg.org/badge/cabrinha/vitals.svg)](https://bloodpkg.org/pkg/cabrinha/vitals/)

<h1 align="center">
  <img src="assets/lockup.png" width="480" alt="vitals">
</h1>

<p align="center">
  <a href="https://github.com/cabrinha/vitals/actions/workflows/ci.yml"><img src="https://github.com/cabrinha/vitals/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/blood-0.0.23-crimson" alt="Blood 0.0.23">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT">
</p>

Full-spectrum **OpenTelemetry (Traces, Metrics, and Logs)** for the [Blood](https://blood-lang.org) programming language over OTLP/HTTP (Protobuf and JSON).

Blood's built-in `otel` package ships W3C tracing and `/v1/traces` export. **`vitals`** builds directly on top of `otel`, `proto`, and `http` to deliver **OTLP Metrics v1.x (`/v1/metrics`)**, **OTLP Logs v1.x (`/v1/logs`)**, and a unified **`Telemetry`** exporter that ships all three signals with one shared `otel.Resource`, `otel.Scope`, and `OTEL_*` environment configuration.

## Highlights

- **Traces (`/v1/traces`)** — wraps Blood's first-party `otel.OtlpHttpExporter` so spans, metrics, and logs share one resource, scope, and trace context (`otel.TraceId`, `otel.SpanId`, `otel.SpanContext`).
- **Metrics (`/v1/metrics`)** ([`src/metric.blood`](src/metric.blood), [`src/metrics_proto.blood`](src/metrics_proto.blood), [`src/metrics_json.blood`](src/metrics_json.blood)) — `Gauge`, `Sum`, `Histogram`, `NumberDataPoint` (`.int`, `.float`), `HistogramDataPoint`, trace-linked `Exemplar`, `AggregationTemporality`, and `DATA_POINT_FLAG_NO_RECORDED_VALUE`.
- **Logs (`/v1/logs`)** ([`src/log.blood`](src/log.blood), [`src/logs_proto.blood`](src/logs_proto.blood), [`src/logs_json.blood`](src/logs_json.blood)) — `SeverityNumber` (`0..=24` with `.default_text()`), `LogRecord` (`.trace`, `.debug`, `.info`, `.warn`, `.error`, `.fatal`, `.with_span_context(ctx)`), `AnyValue` bodies, structured `event_name`, and `observed_time_unix_nano`.
- **Single-pass OTLP/Protobuf codecs** — precomputes exact submessage wire lengths for forward serialization into one buffer (zero temporary sub-buffers, zero `memmove` fixups). Handles `sfixed64` (`as_int`), `fixed64`/`fixed32`, proto3 `oneof`/`optional` defaults, packed + unpacked repeated fields, and `oneof` overwrite clearing.
- **OTLP/HTTP JSON codecs** — conforms to the OTLP Proto3 JSON mapping: lowerCamelCase keys, lowercase hex `traceId`/`spanId`, quoted 64-bit integer strings, standard base64 `bytesValue`, IEEE-754 `"NaN"`/`"Infinity"`/`"-Infinity"` doubles, and strict `partialSuccess` decoding.
- **Unified OTLP/HTTP transport** ([`src/http.blood`](src/http.blood)) — `Telemetry.from_env(scope)` plus standalone `MetricsExporter` and `LogsExporter` with reusable encode/gzip buffers, bounded retries honoring `Retry-After` on `429`/`502`/`503`/`504`, and zero-network testing via `http.Client.Stub`.

## Install

No `--name` flag needed — `vitals` is a valid Blood package identifier:

```sh
blood pkg add github:cabrinha/vitals@v0.2.5
```

Or add `vitals` directly to your `package.blood` alongside `otel`:

```blood
deps: [
    Dep { name: "otel", source: .Blood, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler] }
    Dep { name: "vitals", source: .Git { url: "https://github.com/cabrinha/vitals.git", tag: "v0.2.5" }, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler] }
]
grants: [
    Grant { via: ["vitals", "http"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    Grant { via: ["vitals", "http", "schedule"], caps: [.Clock] }
    Grant { via: ["vitals", "http", "tls"], caps: [.Fs] }
    Grant { via: ["vitals", "http", "tls.io"], caps: [.Fs, .Net] }
]
```

Then lock and fetch dependencies:

```sh
blood pkg lock
```

## Quick start (all three signals)

Initialize one `vitals.Telemetry` client from standard `OTEL_*` environment variables and ship spans, metrics, and trace-correlated logs:

```blood
let scope: otel.Scope = otel.Scope.new("billing.api", "1.0.0")
let tel: vitals.Telemetry = vitals.Telemetry.from_env(move scope)?
let now_ns: u64 = std.sys.Clock.now()

// 1. Export a trace span -> /v1/traces
let _ = tel.export_spans([span])?

// 2. Export a monotonic Sum counter -> /v1/metrics
// Pass start_time_unix_nano for cumulative counters so backends compute rates accurately.
let requests: vitals.Metric = vitals.Metric.sum(
    "http.server.request.count",
    [
        vitals.NumberDataPoint.int(
            now_ns,
            1i64,
            [
                otel.Attribute.str("http.method", "POST"),
                otel.Attribute.int("http.status_code", 201i64),
            ],
            start_ns,
        ),
    ],
    .Cumulative,
    true,
    "Total HTTP requests handled",
    "{request}",
)
let _ = tel.export_metrics([move requests])?

// 3. Export a trace-correlated log record -> /v1/logs
let record: vitals.LogRecord = vitals.LogRecord.info(
    now_ns,
    "order created",
    [otel.Attribute.str("order.id", "ord-42")],
).with_span_context(span.context)
let _ = tel.export_logs([move record])?
```

### Gauges, histograms, and trace-linked exemplars

```blood
let temp: vitals.Metric = vitals.Metric.gauge(
    "system.cpu.temperature",
    [vitals.NumberDataPoint.float(now_ns, 62.5, [otel.Attribute.str("core", "0")])],
    "CPU package temperature",
    "Cel",
)

let latency: vitals.Metric = vitals.Metric.histogram(
    "http.server.request.duration",
    [
        vitals.HistogramDataPoint {
            attributes: [otel.Attribute.str("http.route", "/orders")],
            start_time_unix_nano: start_ns,
            time_unix_nano: now_ns,
            count: 5u64,
            sum: .Some(1.85),
            bucket_counts: [1u64, 2u64, 1u64, 1u64],
            explicit_bounds: [0.05, 0.25, 1.0],
            exemplars: [
                vitals.Exemplar {
                    time_unix_nano: now_ns,
                    value: .Some(.Float(0.18)),
                    trace_id: span.context.trace_id,
                    span_id: span.context.span_id,
                },
            ],
            min: .Some(0.02),
            max: .Some(1.12),
        },
    ],
    .Cumulative,
    "HTTP request latency",
    "s",
)

let _ = tel.export_metrics([move temp, move latency])?
```

### In-process `Meter` (`counter`, `histogram`, `collect`)

Record observations with lightweight `Copy` instrument handles and collect a `Vec<Metric>` snapshot for export:

```blood
let meter: vitals.Meter = vitals.Meter.new(start_ns)
let reqs: vitals.Counter = meter.counter("http.server.request.count", "Total requests", "{request}")
let latency: vitals.HistogramInstrument = meter.histogram(
    "http.server.request.duration",
    vitals.default_histogram_bounds(),
    "Request duration",
    "s",
)

reqs.inc(mut meter, [otel.Attribute.str("http.request.method", "GET")])
latency.record(mut meter, 0.042, [otel.Attribute.str("http.request.method", "GET")])

let batch: Vec<vitals.Metric> = meter.collect(now_ns)
let _ = tel.export_metrics(batch.view_of())?
```

### Batching and clean shutdown (`MetricBatcher`, `LogBatcher`)

Queue metrics and logs with bounded FIFO queues and flush or shut down all three signals together:

```blood
let cfg: vitals.BatcherConfig = vitals.BatcherConfig.default()
let mb: vitals.MetricBatcher = vitals.MetricBatcher.new(cfg)
let lb: vitals.LogBatcher = vitals.LogBatcher.new(cfg)

let _ = mb.record(move metric)
let _ = lb.record(move record)

// Flush all three signals and mark every batcher shut down
let (span_stats, metric_stats, log_stats) = tel.shutdown_all(mut spans, mut mb, mut lb)?
```

### W3C trace propagation & trace-correlated logs (`http_trace`)

Extract or inject W3C `traceparent` / `tracestate` headers and attach an active `otel.Span` to log records:

```blood
// Inbound request headers -> Option<otel.SpanContext>
let parent_ctx: Option<otel.SpanContext> = vitals.extract_http_trace_context(req.headers)

// Outbound request -> inject W3C traceparent/tracestate
let out_req: http.ClientRequest = vitals.inject_http_trace_request(move out_req, span.context)?

// Correlate a log record with the active span
let entry: vitals.LogRecord = vitals.LogRecord.info(now_ns, "handled request")
    .with_active_span(span)
let _ = tel.export_logs([move entry])?
```

### Direct Protobuf and JSON codecs

Use the codecs directly for collectors, custom transports, or golden tests:

```blood
// Metrics Protobuf & JSON
let m_wire: Vec<u8> = vitals.encode_metrics_proto(resource, scope, metrics.view_of())
let m_req: vitals.ExportMetricsRequest = vitals.decode_export_metrics_request(m_wire.view_of())?
let m_json: str = vitals.encode_metrics_json(resource, scope, metrics.view_of())

// Logs Protobuf & JSON
let l_wire: Vec<u8> = vitals.encode_logs_proto(resource, scope, logs.view_of())
let l_req: vitals.ExportLogsRequest = vitals.decode_export_logs_request(l_wire.view_of())?
let l_json: str = vitals.encode_logs_json(resource, scope, logs.view_of())
```

### Testing without a network

Because Blood tracks capabilities explicitly (`needs { http.Client, std.sys.Clock }`), tests can swap in `http.Client.Stub` and `std.sys.Clock.Fixed` with zero sockets or wall-clock sleeps:

```blood
test "exports metrics and logs with zero network" {
    let stub = http.ClientStubConfig.empty()
        .with_route(http.StubRoute.ok(.Post, .Exact { path: "/v1/metrics" }, 200u16, http.ClientHeaders.new(), []))
        .with_route(http.StubRoute.ok(.Post, .Exact { path: "/v1/logs" }, 200u16, http.ClientHeaders.new(), []))
    provide {
        std.sys.Clock.Fixed,
        http.Client.Stub(move stub),
    } {
        let tel = vitals.Telemetry.new(resource, scope)
        let _ = tel.export_metrics([move metric])?
        let _ = tel.export_logs([move record])?
        assert http.ClientStubCtrl.request_count() == 2u64
    }
}
```

## Environment variables

`vitals.TelemetryConfig.from_env()` (and per-signal `traces_config_from_env`, `metrics_config_from_env`, `logs_config_from_env`) follow the OpenTelemetry OTLP Exporter specification. Signal-specific variables take precedence over generic ones; whitespace-only values count as unset.

| Signal-specific variable (`<SIG>` = `TRACES`, `METRICS`, `LOGS`) | Fallback variable | Default |
| --- | --- | --- |
| `OTEL_EXPORTER_OTLP_<SIG>_ENDPOINT` | `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318/v1/{traces,metrics,logs}` |
| `OTEL_EXPORTER_OTLP_<SIG>_PROTOCOL` | `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` (`http/protobuf` or `http/json`) |
| `OTEL_EXPORTER_OTLP_<SIG>_COMPRESSION` | `OTEL_EXPORTER_OTLP_COMPRESSION` | `none` (`none` or `gzip`) |
| `OTEL_EXPORTER_OTLP_<SIG>_HEADERS` | `OTEL_EXPORTER_OTLP_HEADERS` | `[]` (comma-separated `k=v`, percent-decoded) |
| `OTEL_EXPORTER_OTLP_<SIG>_TIMEOUT` | `OTEL_EXPORTER_OTLP_TIMEOUT` | `10000` (milliseconds) |

Generic `OTEL_EXPORTER_OTLP_ENDPOINT` automatically appends `/v1/traces`, `/v1/metrics`, or `/v1/logs` (preserving query strings); signal-specific endpoints are used verbatim. `Telemetry.from_env(scope)` also populates `resource` from `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES`.

## API summary

| Module | Public symbols |
| --- | --- |
| [`src/metric.blood`](src/metric.blood) | `DATA_POINT_FLAG_NO_RECORDED_VALUE`, `AggregationTemporality`, `NumberValue`, `Exemplar`, `NumberDataPoint` (`.int`, `.float`), `HistogramDataPoint`, `Gauge`, `Sum`, `Histogram`, `MetricData`, `Metric` (`.gauge`, `.sum`, `.histogram`), `ScopeMetrics`, `ResourceMetrics`, `ExportMetricsRequest`, `MetricsPartialSuccess`, `ExportMetricsResponse` |
| [`src/metrics_proto.blood`](src/metrics_proto.blood) | `encode_export_metrics_request{,_into}`, `encode_metrics_proto{,_into}`, `decode_export_metrics_request`, `decode_export_metrics_response` |
| [`src/metrics_json.blood`](src/metrics_json.blood) | `encode_export_metrics_json{,_into}`, `encode_metrics_json{,_into}`, `decode_export_metrics_response_json` |
| [`src/log.blood`](src/log.blood) | `LOG_RECORD_FLAG_SAMPLED`, `SeverityNumber` (`.to_i32`, `.from_i32`, `.default_text`), `LogRecord` (`.new`, `.trace`, `.debug`, `.info`, `.warn`, `.error`, `.fatal`, `.with_span_context`), `ScopeLogs`, `ResourceLogs`, `ExportLogsRequest`, `LogsPartialSuccess`, `ExportLogsResponse` |
| [`src/logs_proto.blood`](src/logs_proto.blood) | `encode_export_logs_request{,_into}`, `encode_logs_proto{,_into}`, `decode_export_logs_request`, `decode_export_logs_response` |
| [`src/logs_json.blood`](src/logs_json.blood) | `encode_export_logs_json{,_into}`, `encode_logs_json{,_into}`, `decode_export_logs_response_json` |
| [`src/http.blood`](src/http.blood) | `DEFAULT_OTLP_{TRACES,METRICS,LOGS}_ENDPOINT`, `normalize_{traces,metrics,logs}_endpoint`, `default_{traces,metrics,logs}_config`, `{traces,metrics,logs}_config_from_env`, `TelemetryConfig`, `MetricsExporter`, `LogsExporter`, `Telemetry` |
| [`src/batch.blood`](src/batch.blood) | `DropPolicy`, `BatcherConfig`, `MetricBatcher`, `LogBatcher` (`record`/`push`, `take_batch_into`, `drain_all`, `shutdown`, `stats`), `flush_metrics`, `flush_logs`, `flush_all`, and `Telemetry.{flush_spans,flush_metrics,flush_logs,flush_all,shutdown_all}` |
| [`src/meter.blood`](src/meter.blood) | `default_histogram_bounds`, `Meter` (`counter`, `up_down_counter`, `gauge`, `histogram`, `collect`), `Counter` (`add`, `inc`), `UpDownCounter` (`add`, `inc`, `dec`), `GaugeInstrument` (`set`), `HistogramInstrument` (`record`) |
| [`src/http_trace.blood`](src/http_trace.blood) | `extract_http_trace_context`, `extract_trace_context_pairs`, `inject_http_trace_headers`, `inject_http_trace_request`, `default_http_duration_bounds_ms`, `HttpClientInstruments`, `record_http_client_metrics`, `LogRecord.with_active_span`, `trace_log_record` |

## Development

```sh
blood pkg fetch
blood check --all-errors
blood lint
blood test
blood test --release
```

## License

[MIT](LICENSE)
