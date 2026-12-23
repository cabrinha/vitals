# blood-otel (`otel_metrics`)

[![CI](https://github.com/cabrinha/blood-otel/actions/workflows/ci.yml/badge.svg)](https://github.com/cabrinha/blood-otel/actions/workflows/ci.yml)
![Blood 0.0.19](https://img.shields.io/badge/blood-0.0.19-crimson)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

Pure-Blood **OpenTelemetry OTLP Metrics v1.x** (`/v1/metrics`) library built on Blood's first-party `otel`, `proto`, and `http` packages.

Blood's standard `otel` package ships W3C tracing and OTLP trace export (`/v1/traces`), while leaving OTLP metrics unimplemented. `blood-otel` (`otel_metrics`) fills that gap without duplicating any core types — it reuses `otel.Resource`, `otel.Scope`, `otel.Attribute`, `otel.TraceId`, `otel.SpanId`, `otel.OtlpHttpConfig`, `otel.OtlpProtocol`, `otel.Compression`, and `otel.Error` directly so metrics and traces share one resource and context model.

## Highlights

- **OTLP Metrics v1.x data model** ([`src/metric.blood`](src/metric.blood)): `Gauge`, `Sum`, `Histogram`, `NumberDataPoint` (`.int`, `.float`), `HistogramDataPoint`, `Exemplar`, `AggregationTemporality`, `ScopeMetrics`, `ResourceMetrics`, `ExportMetricsRequest`, `MetricsPartialSuccess`, `ExportMetricsResponse`, and `DATA_POINT_FLAG_NO_RECORDED_VALUE`.
- **Single-pass OTLP/Protobuf codec** ([`src/proto.blood`](src/proto.blood)): precomputes exact submessage wire lengths for forward serialization into a single buffer (zero temporary sub-buffers, zero `memmove` fixups). Handles `sfixed64` (`as_int`), `fixed64` timestamps/counts/buckets, proto3 `oneof`/`optional` default preservation (`0`, `0.0`, empty `Gauge`), packed and unpacked repeated `fixed64`/`double`, and `oneof` overwrite clearing.
- **OTLP/HTTP JSON codec** ([`src/json.blood`](src/json.blood)): conforms to the OTLP Proto3 JSON mapping — lowerCamelCase keys, lowercase hex `traceId`/`spanId`, quoted 64-bit integer strings, standard base64 `bytesValue`, IEEE-754 `"NaN"`/`"Infinity"`/`"-Infinity"` double encoding, and strict `partialSuccess` response decoding.
- **OTLP/HTTP exporter & env config** ([`src/http.blood`](src/http.blood)): `config_from_env()` with full OpenTelemetry signal-override precedence, reusable encode and gzip buffers, bounded exponential-backoff retries honoring `Retry-After` on `429`/`502`/`503`/`504`, and zero-network testing over `http.Client.Stub`.

## Install

Run `blood pkg add` to print the required `Dep` and `Grant` entries for your `package.blood` (`--name otel_metrics` is required because Blood package names cannot contain hyphens):

```sh
blood pkg add github:cabrinha/blood-otel@v0.1.0 --name otel_metrics
```

Or add `otel_metrics` directly to your `package.blood` alongside `otel`:

```blood
deps: [
    Dep { name: "otel", source: .Blood, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler] }
    Dep { name: "otel_metrics", source: .Git { url: "https://github.com/cabrinha/blood-otel.git", tag: "v0.1.0" }, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler] }
]
grants: [
    Grant { via: ["otel_metrics", "http"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    Grant { via: ["otel_metrics", "http", "schedule"], caps: [.Clock] }
    Grant { via: ["otel_metrics", "http", "tls"], caps: [.Fs] }
    Grant { via: ["otel_metrics", "http", "tls.io"], caps: [.Fs, .Net] }
]
```

Then lock and fetch dependencies:

```sh
blood pkg lock
```

## Quick start

Exporting a monotonic counter (`Sum`) over OTLP/HTTP using standard `OTEL_*` environment variables:

```blood
let resource: otel.Resource = otel.resource_from_env()
let scope: otel.Scope = otel.Scope.new("billing.http", "1.0.0")
let cfg: otel.OtlpHttpConfig = otel_metrics.config_from_env()?
let exporter: otel_metrics.OtlpHttpExporter = otel_metrics.OtlpHttpExporter.new(move cfg)

let now_ns: u64 = std.sys.Clock.now()
let requests: otel_metrics.Metric = otel_metrics.Metric.sum(
    "http.server.request.count",
    [
        otel_metrics.NumberDataPoint.int(
            now_ns,
            1i64,
            [
                otel.Attribute.str("http.method", "POST"),
                otel.Attribute.int("http.status_code", 201i64),
            ],
        ),
    ],
    .Cumulative,
    true,
    "Total HTTP requests handled",
    "{request}",
)

let resp: otel_metrics.ExportMetricsResponse = exporter.export_metrics(resource, scope, [move requests])?
if resp.partial_success is .Some(ps) {
    // Collector accepted the batch with rejected points or a warning message.
    let _ = ps.rejected_data_points
}
```

### Gauges, histograms, and trace-linked exemplars

```blood
let temp: otel_metrics.Metric = otel_metrics.Metric.gauge(
    "system.cpu.temperature",
    [otel_metrics.NumberDataPoint.float(now_ns, 62.5, [otel.Attribute.str("core", "0")])],
    "CPU package temperature",
    "Cel",
)

let latency: otel_metrics.Metric = otel_metrics.Metric.histogram(
    "http.server.request.duration",
    [
        otel_metrics.HistogramDataPoint {
            attributes: [otel.Attribute.str("http.route", "/orders")],
            start_time_unix_nano: start_ns,
            time_unix_nano: now_ns,
            count: 5u64,
            sum: .Some(1.85),
            bucket_counts: [1u64, 2u64, 1u64, 1u64],
            explicit_bounds: [0.05, 0.25, 1.0],
            exemplars: [
                otel_metrics.Exemplar {
                    time_unix_nano: now_ns,
                    value: .Some(.Float(0.18)),
                    trace_id: span_ctx.trace_id,
                    span_id: span_ctx.span_id,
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

let _ = exporter.export_metrics(resource, scope, [move temp, move latency])?
```

### Direct Protobuf and JSON encoding

Use the codecs directly when writing collectors, custom transports, or golden tests:

```blood
// OTLP/Protobuf round-trip
let wire: Vec<u8> = otel_metrics.encode_metrics_proto(resource, scope, metrics.view_of())
let decoded: otel_metrics.ExportMetricsRequest = otel_metrics.decode_export_metrics_request(wire.view_of())?

// OTLP/HTTP JSON
let json_payload: str = otel_metrics.encode_metrics_json(resource, scope, metrics.view_of())
```

### Testing without a network

Because Blood tracks capabilities explicitly (`needs { http.Client, std.sys.Clock }`), tests can swap in `http.Client.Stub` and `std.sys.Clock.Fixed` with zero sockets or wall-clock sleeps:

```blood
test "exports gzip protobuf metrics" {
    provide {
        std.sys.Clock.Fixed,
        http.Client.Stub(http.ClientStubConfig.empty()),
    } {
        http.ClientStubCtrl.on_bytes(.Post, .Exact("/v1/metrics"), 200u16, [])
        let exp = otel_metrics.OtlpHttpExporter.new(otel.OtlpHttpConfig {
            endpoint: "http://collector.local:4318/v1/metrics",
            protocol: .Protobuf,
            compression: .Gzip,
        })
        let resp = exp.export_metrics(resource, scope, [move metric])?
        assert resp.partial_success is .None
        assert http.ClientStubCtrl.request_count() == 1u64
    }
}
```

## Environment variables

`otel_metrics.config_from_env()` follows the OpenTelemetry OTLP Exporter specification. Signal-specific variables take precedence over generic ones; whitespace-only values are treated as unset.

| Metric-specific variable | Fallback variable | Default | Notes |
| --- | --- | --- | --- |
| `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` | `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318/v1/metrics` | Generic base URL gets `/v1/metrics` appended (preserving query strings); metric-specific URL is used verbatim. |
| `OTEL_EXPORTER_OTLP_METRICS_PROTOCOL` | `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` | Accepts `http/protobuf` or `http/json` (case-insensitive). |
| `OTEL_EXPORTER_OTLP_METRICS_COMPRESSION` | `OTEL_EXPORTER_OTLP_COMPRESSION` | `none` | Accepts `none` or `gzip` (case-insensitive). |
| `OTEL_EXPORTER_OTLP_METRICS_HEADERS` | `OTEL_EXPORTER_OTLP_HEADERS` | `[]` | Comma-separated `k=v` pairs with percent-decoding via `otel.parse_otlp_headers_env`. |
| `OTEL_EXPORTER_OTLP_METRICS_TIMEOUT` | `OTEL_EXPORTER_OTLP_TIMEOUT` | `10000` | Timeout in milliseconds (`u64`). |

## API summary

| Module | Public symbols |
| --- | --- |
| [`src/metric.blood`](src/metric.blood) | `DATA_POINT_FLAG_NO_RECORDED_VALUE`, `AggregationTemporality` (`.to_i32`, `.from_i32`), `NumberValue`, `Exemplar`, `NumberDataPoint` (`.int`, `.float`), `HistogramDataPoint`, `Gauge`, `Sum`, `Histogram`, `MetricData`, `Metric` (`.gauge`, `.sum`, `.histogram`), `ScopeMetrics`, `ResourceMetrics`, `ExportMetricsRequest`, `MetricsPartialSuccess`, `ExportMetricsResponse` |
| [`src/proto.blood`](src/proto.blood) | `encode_export_metrics_request{,_into}`, `encode_metrics_proto{,_into}`, `decode_export_metrics_request`, `decode_export_metrics_response` |
| [`src/json.blood`](src/json.blood) | `encode_export_metrics_json{,_into}`, `encode_metrics_json{,_into}`, `decode_export_metrics_response_json` |
| [`src/http.blood`](src/http.blood) | `DEFAULT_OTLP_METRICS_ENDPOINT`, `default_config`, `normalize_metrics_endpoint`, `config_from_env`, `OtlpHttpExporter` (`.new`, `.export_request`, `.export_metrics`) |

## Wire-format notes

- **Protobuf field numbers & types:** Matches `opentelemetry/proto/metrics/v1/metrics.proto` and `metrics_service.proto` v1.x (`sfixed64` for `as_int`, `fixed64` for timestamps, counts, and bucket counts; packed repeated `fixed64`/`double` on encode; packed and unpacked accepted on decode).
- **Proto3 presence:** Explicit `0` / `0.0` `oneof` and `optional` values (`as_double`, `as_int`, `HistogramDataPoint.{sum,min,max}`) are preserved on the wire; unsupported `Metric.data` variants (`ExponentialHistogram` / `Summary`, fields 10 & 11) clear prior `oneof` state per proto3 merge semantics.
- **Retries:** Retries transient HTTP client transport/timeout errors and OTLP retryable HTTP statuses (`429`, `502`, `503`, `504`), honoring integer `Retry-After` headers capped at `max_backoff_ms`. Any `2xx` response (including `partialSuccess`) is terminal and never retried.
- **Compatibility:** Targets Blood `0.0.19` (`toolchain: "0.0.19"`).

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
