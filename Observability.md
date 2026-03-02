# Observability

LOGOS uses OpenTelemetry (OTel) for distributed tracing and metrics across all services. The stack is defined in `infra/docker-compose.otel.yml` in the logos repo.

---

## Architecture

```
[Sophia / Hermes / Apollo] --> OTLP --> [OTel Collector] --> [Jaeger + Prometheus]
                                                                    |
                                                                [Grafana]
```

| Component | Purpose | UI |
|-----------|---------|-----|
| OTel Collector | Receives traces (OTLP gRPC/HTTP), batches, exports | -- |
| Jaeger | Trace storage and visualization | http://localhost:16686 |
| Prometheus | Metrics storage and querying | http://localhost:9090 |
| Grafana | Dashboards (planned) | -- |

---

## Quick Start

**Start the stack:**

```bash
cd logos
./scripts/start-otel-stack.sh
```

**Stop the stack:**

```bash
cd logos
./scripts/stop-otel-stack.sh
```

---

## Service Configuration

Services connect to the OTel Collector using these environment variables:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4319   # Python/backend (gRPC)
VITE_OTEL_EXPORTER_URL=http://localhost:4320/v1/traces  # Browser/webapp (HTTP)
```

The collector uses ports 4319/4320 (not the default 4317/4318) because Jaeger's OTLP receiver occupies 4317 internally.

---

## What Gets Traced

OTel instrumentation is implemented across all repos (logos PR #486). Services emit traces for:
- HTTP requests (FastAPI auto-instrumentation)
- Inter-service calls ([Hermes](Architecture-Hermes) to [Sophia](Architecture-Sophia), etc.)
- Database operations (Neo4j, Milvus)

Prometheus scrapes metrics from:

| Service | Metrics Port |
|---------|-------------|
| Apollo | 8000 |
| Sophia | 8001 |
| Hermes | 8002 |
| OTel Collector | 8889 |

---

## Troubleshooting

**Collector not receiving traces:**
1. Check logs: `docker logs logos-otel-collector`
2. Verify health: `curl http://localhost:13133/`
3. Confirm `OTEL_EXPORTER_OTLP_ENDPOINT` is set correctly in the service

**Jaeger not showing traces:**
1. Check logs: `docker logs logos-jaeger`
2. Verify collector-to-Jaeger connection in collector logs
3. Check the service dropdown in Jaeger UI

**Browser traces not appearing:**
1. Verify CORS in `otel-collector-config.yaml`
2. Check browser console for OTel errors

See `docs/operations/OBSERVABILITY_QUERIES.md` in the logos repo for Jaeger filter patterns and Prometheus query snippets.

---

## Storage

| Environment | Jaeger | Prometheus |
|-------------|--------|------------|
| Development | In-memory (data lost on restart) | Docker volume |
| Production | Cassandra or Elasticsearch | Remote storage (Thanos, Cortex) |

---

## See Also

- [Architecture](Architecture)
- [Getting Started](Getting-Started)
