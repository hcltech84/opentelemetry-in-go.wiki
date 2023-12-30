# Glossary
<https://uptrace.dev/opentelemetry/#glossary>

# OpenTelemetry Glossary

1. OpenTelemetry API
2. OpenTelemetry SDK (e.g OpenTelemetry Go SDK)
3. OpenTelemetry Instrumentations
4. OpenTelemetry Collector
5. OTLP
6. OpenTelemetry Jaeger

## 1. OpenTelemetry API

**OpenTelemetry API** is a programming interface that you can use to instrument code to collect telemetry data such as traces, metrics, and logs.

## 2. OpenTelemetry SDK

**OpenTelemetry SDK** is the implementation of OpenTelemetry API.

For example, [Go implementation of OpenTelemetry](<https://github.com/open-telemetry/opentelemetry-go>) (also called "OpenTelemetry Go SDK", or "OpenTelemetry Go API", or "OpenTelemetry API for Go").

To use OpenTelemetry Go SDK, follow this [Quickstart](https://uptrace.dev/opentelemetry/go-tracing.html#installation)

You can install OpenTelemetry Go SDK with:

```bash
go get go.opentelemetry.io/otel
```

## 3. OpenTelemetry Instrumentations

**OpenTelemetry Instrumentations** are plugins for frameworks and libraries(modules, or packages).

For example:

- `otelhttp` is a plugin for `net/http` module, you can import this plugin to your Go code by `import "go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc"`
- `otelgrpc` is a plugin for `grpc` module, you can import this plugin to your Go code by `import "go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"`
- `otelgin` is a plugin for `gin` framework, you can import this plugin to your Go code by `import "go.opentelemetry.io/contrib/instrumentation/github.com/gin-gonic/gin/otelgin"`
- `otelmux` is a plugin for `gorilla/mux` package, you can import this plugin to your Go code by `import "go.opentelemetry.io/contrib/instrumentation/github.com/gorilla/mux/otelmux"`

## 4. OpenTelemetry Collector

**OpenTelemetry Collector**("Collector") is a proxy between your application and a backend(e.g. uptrace, jaeger).

Collector receives telemetry data, transforms it, and then **exports data to backends** that can store it permanently.

Collector can also act as an agent that pulls data from monitored systems, for example OpenTelemetry Redis, or filesystem metrics.

## 5. OTLP

**OTLP** is an OpenTelemetry protocol used by SDK and Collector to export data to backends or other Collectors.

As a transport, OTLP can use gRPC (OTLP/gRPC) or HTTP (OTLP/HTTP)

## 6. OpenTelemetry Jaeger

**OpenTelemetry Jaeger**("Jaeger") is a project within OpenTelemetry ecosystem that is often used as the default backend.
