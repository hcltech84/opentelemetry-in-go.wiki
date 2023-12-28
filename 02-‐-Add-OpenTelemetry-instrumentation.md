```bash
go get "go.opentelemetry.io/otel" \
  "go.opentelemetry.io/otel/exporters/stdout/stdoutmetric" \
  "go.opentelemetry.io/otel/exporters/stdout/stdouttrace" \
  "go.opentelemetry.io/otel/propagation" \
  "go.opentelemetry.io/otel/sdk/metric" \
  "go.opentelemetry.io/otel/sdk/resource" \
  "go.opentelemetry.io/otel/sdk/trace" \
  "go.opentelemetry.io/otel/semconv/v1.21.0" \
  "go.opentelemetry.io/contrib/instrumentation/github.com/gorilla/mux/otelmux"
```

Since we're instrumenting the `gorilla/mux` package, we'll need to install the instrumentation library `go.opentelemetry.io/contrib/instrumentation/github.com/gorilla/mux/otelmux`

## What is OpenTelemetry Propagator