# LOGOS Architecture

LOGOS is the foundry repo - contracts, infrastructure, shared tooling, and deployment orchestration.

**Repository:** [logos](https://github.com/c-daly/logos)

---

## Role

LOGOS provides the foundation for all other repos:
- API contracts (OpenAPI specs)
- Ontology definitions (Cypher, SHACL)
- Infrastructure orchestration (Docker Compose)
- Shared libraries (`logos_config`, `logos_hcg`, `logos_test_utils`)
- CI/CD workflows and templates
- SDK generation (Python, TypeScript)

**Key principle:** LOGOS is the single source of truth for contracts and infrastructure.

---

## Components

### Contracts

| File | Purpose |
|------|---------|
| `contracts/sophia.openapi.yaml` | Sophia API contract |
| `contracts/hermes.openapi.yaml` | Hermes API contract |

Changes here trigger SDK regeneration across all repos.

### Ontology

| Directory | Purpose |
|-----------|---------|
| `ontology/core/` | Core HCG schema (Cypher) |
| `ontology/shacl/` | SHACL validation shapes |
| `ontology/domains/` | Domain-specific extensions |

### Infrastructure

| File | Purpose |
|------|---------|
| `infra/docker-compose.hcg.dev.yml` | Dev stack (Neo4j + Milvus) |
| `infra/docker-compose.full.yml` | Full stack (all services) |
| `infra/docker-compose.otel.yml` | Observability (Tempo, Grafana) |

### Shared Libraries

| Package | Purpose |
|---------|---------|
| `logos_config` | Port allocation, environment config |
| `logos_hcg` | HCG client library (Neo4j + Milvus) |
| `logos_test_utils` | Shared test fixtures and utilities |
| `logos_observability` | Tracing and metrics helpers |

### SDKs

| Directory | Purpose |
|-----------|---------|
| `sdk/python/` | Generated Python clients |
| `sdk-web/` | Generated TypeScript clients |

Regenerate with: `./scripts/generate-sdks.sh`

---

## Infrastructure Orchestration

LOGOS assembles and distributes Docker configurations for deployment:

```
logos/infra/
├── docker-compose.hcg.dev.yml    # Neo4j + Milvus (dev)
├── docker-compose.full.yml       # All services
├── docker-compose.otel.yml       # Observability stack
├── Dockerfile.foundry            # Base image for services
└── scripts/
    ├── generate-sdks.sh          # SDK regeneration
    └── stack-up.sh               # Start full stack
```

### Dev Stack

```bash
# Start Neo4j + Milvus
docker compose -f infra/docker-compose.hcg.dev.yml up -d

# Neo4j Browser: http://localhost:7474 (neo4j/neo4jtest)
# Milvus: localhost:19530
```

### Full Stack

```bash
# Start all services
docker compose -f infra/docker-compose.full.yml up -d
```

---

## Shared Workflows

LOGOS provides reusable CI/CD workflows:

| Workflow | Purpose |
|----------|---------|
| `validate-artifacts.yml` | Contract and ontology validation |
| `generate-sdks.yml` | SDK generation on contract change |
| `publish-sdk.yml` | Publish SDKs to package registries |

Other repos reference these via `workflow_call`.

---

## Shared Tests

| Directory | Purpose |
|-----------|---------|
| `tests/unit/` | Unit tests for shared libraries |
| `tests/integration/` | Cross-service integration tests |
| `tests/e2e/` | End-to-end workflow tests |

The `logos_test_utils` package provides:
- Fixture factories for HCG nodes
- Test stack management
- Port allocation helpers

---

## Configuration

LOGOS defines the port allocation scheme used by all repos:

| Repo | Offset | Neo4j HTTP | Neo4j Bolt | API |
|------|--------|------------|------------|-----|
| hermes | +10000 | 17474 | 17687 | 17000 |
| apollo | +20000 | 27474 | 27687 | 27000 |
| logos | +30000 | 37474 | 37687 | 37000 |
| sophia | +40000 | 47474 | 47687 | 47000 |
| talos | +50000 | 57474 | 57687 | 57000 |

Shared infrastructure (no offset): Neo4j 7474/7687, Milvus 19530

Access via `logos_config`:

```python
from logos_config import get_port, ServiceName

sophia_port = get_port(ServiceName.SOPHIA)  # 47000
```

---

## Key Files

| File | Purpose |
|------|---------|
| `contracts/` | OpenAPI specifications |
| `ontology/` | HCG schema and SHACL shapes |
| `infra/` | Docker Compose files |
| `sdk/` | Generated client libraries |
| `logos_config/` | Shared configuration |
| `logos_hcg/` | HCG client library |
| `scripts/` | Build and deployment scripts |

---

## See Also

- [Architecture](Architecture)
- [HCG & Ontology](HCG-Ontology)
- [Getting Started](Getting-Started)
