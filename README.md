# Jaeger on TOS

Jaeger collects distributed traces and lets you inspect the timing and relationships between operations. This package uses the upstream standalone mode and holds traces in memory for development and integration testing.

From the NAS, open `http://127.0.0.1:19245/` for the query interface. Set `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` and `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://127.0.0.1:19246/v1/traces` in clients running on the NAS. Traces expire when the container stops or the memory store reaches capacity.

The package runs the pinned Jaeger 2.23.0 Docker Hub image as UID and GID 10001 on x86-64 and ARM64. Both published ports use NAS loopback. The optional Jaeger AI endpoints are disabled.

[Upstream documentation](https://www.jaegertracing.io/docs/2.23/getting-started/) · [Privacy policy](PRIVACY.md)
