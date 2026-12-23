# AGENTS.md — `vitals`

Pure-Blood OpenTelemetry library (Traces, Metrics, and Logs) over OTLP/HTTP (Protobuf & JSON), built on Blood `0.0.19` and first-party `otel`, `proto`, and `http`.

## Repository Layout

- `package.blood` / `package.lock` — manifest (`name: "vitals"`, `toolchain: "0.0.19"`, deps: `http`, `otel`, `proto`).
- `src/wire_common.blood` — shared Protobuf/JSON helpers for `otel.Resource`, `otel.Scope`, `otel.Attribute`/`AttrValue`, floats, base64, and `partialSuccess`.
- `src/metric.blood`, `src/metrics_proto.blood`, `src/metrics_json.blood` — OTLP Metrics v1.x data model and codecs.
- `src/log.blood`, `src/logs_proto.blood`, `src/logs_json.blood` — OTLP Logs v1.x data model and codecs.
- `src/http.blood` — `OTEL_*` env loaders, `TelemetryConfig`, `MetricsExporter`, `LogsExporter`, and unified 3-signal `Telemetry` client.
- `src/batch.blood` — bounded FIFO `MetricBatcher` and `LogBatcher` with `DropPolicy`, `otel.BatchStats`, and `Telemetry.flush_*`.
- `src/meter.blood` — in-process `Meter`, `Counter`, `UpDownCounter`, `GaugeInstrument`, `HistogramInstrument`.
- `src/http_trace.blood` — W3C `traceparent`/`tracestate` extract/inject, HTTP client metric helpers, and trace-correlated `LogRecord` builders.
- `src/*_tests.blood` — zero-network unit tests over `http.Client.Stub` and `std.sys.Clock.Fixed`.

## Verification Commands

Run before finishing any change:

```sh
blood check --all-errors
blood lint 2>&1 | grep -E '^(src/|vitals\.)'   # must produce no output
blood test
blood test --release
```

## Blood `0.0.19` Conventions

- Keep dependencies lean (`http`, `otel`, `proto` only). Do not duplicate core types that already exist in `pkg/otel` (`Resource`, `Scope`, `Attribute`, `TraceId`, `SpanId`, `SpanContext`, `OtlpHttpConfig`, `Error`).
- Keep `src/` lint-clean (`0` warnings, `0` advice). Avoid `unsafe` and unnecessary `.copy()`.
- Never read real network sockets or sleep on wall-clock time in tests; use `http.Client.Stub`, `std.sys.Clock.Fixed`, and an in-memory `std.sys.Env` layer.
- Pattern bindings cannot be marked `mut`; use `std.mem.replace` when taking ownership out of `mut Option<T>`.
- Wire-format helpers must preserve proto3 `oneof`/`optional` presence for explicit zero values (`0`, `0.0`, `""`).

## OpenTelemetry & OTLP Best Practices

- **Wire fidelity:** Match `opentelemetry/proto/{metrics,logs}/v1/*.proto` field numbers and wire types exactly (`sfixed64` for `as_int`, `fixed64` for timestamps/counts/bucket counts, `fixed32` for `LogRecord.flags`). Encode `NaN`, `+Infinity`, and `-Infinity` as quoted strings in OTLP/JSON.
- **Retry semantics:** Only retry transient transport/timeout errors and OTLP-retryable HTTP statuses (`429`, `502`, `503`, `504`), honoring `Retry-After` capped at `max_backoff_ms`. Any `2xx` response (including `partialSuccess` with rejected items) is terminal and must **never** be retried.
- **Partial success:** Decode `partialSuccess` strictly in both Protobuf and JSON (accepting quoted int64 strings or JSON integers; reject wrong JSON types).
- **Semantic conventions & units:** Use lowercase dot-separated metric names (`http.server.request.duration`, `http.client.request.count`) and UCUM units (`s`, `ms`, `By`, `{request}`, `1`). Keep attribute cardinality bounded (never put raw IDs, URLs with query strings, or user emails in metric attributes).
- **Temporality:** Default `Sum` and `Histogram` to `Cumulative` unless explicitly emitting deltas. Monotonic `Counter` instruments must ignore negative increments; use `UpDownCounter` for bidirectional values.
- **Trace-log correlation:** Prefer `LogRecord.with_span_context(ctx)` / `trace_log_record` so collectors can pivot directly between logs and traces. Always validate inbound W3C `traceparent` / `tracestate` headers cleanly and treat missing/invalid headers as no-op (never crash request handling).
- **Env configuration:** Signal-specific variables (`OTEL_EXPORTER_OTLP_{TRACES,METRICS,LOGS}_*`) always override generic `OTEL_EXPORTER_OTLP_*`. Treat whitespace-only values as unset; append `/v1/{traces,metrics,logs}` only to generic base endpoints (preserving query strings).
- **Privacy & security:** Never log or expose secret header values (e.g., `Authorization`, `x-api-key`). `otel.OtlpHttpConfig`'s `Show` impl redacts header values — preserve that guarantee.
