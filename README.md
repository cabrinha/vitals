# blood-otel (`otel_metrics`)

Pure-Blood OpenTelemetry **OTLP Metrics v1.x** (`/v1/metrics`) package built on Blood's first-party `otel`, `proto`, and `http` packages.

Reuses `otel.Resource`, `otel.Scope`, `otel.Attribute`, `otel.TraceId`, `otel.SpanId`, `otel.OtlpHttpConfig`, and `otel.Error` directly so metrics interoperate cleanly with `pkg/otel` tracing.

## Features

- **OTLP Metrics v1.x data model** (`src/metric.blood`): `Gauge`, `Sum`, `Histogram`, `NumberDataPoint` (`.int`, `.float`), `HistogramDataPoint`, `Exemplar`, `AggregationTemporality`, `ScopeMetrics`, `ResourceMetrics`, `ExportMetricsRequest`, `MetricsPartialSuccess`, `ExportMetricsResponse`, and `DATA_POINT_FLAG_NO_RECORDED_VALUE`.
- **Single-pass OTLP/Protobuf codec** (`src/proto.blood`): exact precomputed wire sizes with zero temporary sub-buffers; handles `sfixed64` (`as_int`), `fixed64` counts/buckets/timestamps, proto3 `oneof`/`optional` defaults, packed and unpacked repeated `fixed64`/`double`, and `oneof` overwrite clearing.
- **OTLP/HTTP JSON codec** (`src/json.blood`): lowerCamelCase Proto3 JSON mapping including `"NaN"`, `"Infinity"`, `"-Infinity"` special doubles and strict `partialSuccess` response decoding.
- **OTLP/HTTP exporter & env config** (`src/http.blood`): `config_from_env()` (`OTEL_EXPORTER_OTLP_METRICS_*` with fallback to `OTEL_EXPORTER_OTLP_*`), `normalize_metrics_endpoint()`, and `OtlpHttpExporter` with Protobuf/JSON encoding, optional gzip compression, bounded retries with `Retry-After`, and `partialSuccess` decoding.

## Install

Run `blood pkg add` to print the required `Dep` and `Grant` entries for your `package.blood`, then run `blood pkg lock`:

```sh
blood pkg add github:cabrinha/blood-otel@v0.1.0 --name otel_metrics
```

Or add directly to `package.blood` (alongside `otel`):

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

```blood
let resource = otel.resource_from_env()
let scope = otel.Scope.new("my.service", "1.0.0")
let cfg = otel_metrics.config_from_env()?
let exporter = otel_metrics.OtlpHttpExporter.new(move cfg)

let metric = otel_metrics.Metric.sum(
    "http.server.requests",
    [
        otel_metrics.NumberDataPoint.int(
            now_ns,
            1i64,
            [otel.Attribute.str("http.method", "GET")],
        ),
    ],
    .Cumulative,
    true,
    "Total HTTP requests",
    "{request}",
)

let resp = exporter.export_metrics(resource, scope, [move metric])?
```

## Development

```sh
blood check --all-errors
blood lint
blood test
blood test --release
```

## License

MIT
