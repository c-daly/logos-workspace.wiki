# Testing Standards

Testing conventions for LOGOS.

## Core Principles

1. **Consistency** - Same tooling (pytest, poetry) across repos
2. **Reliability** - Fix flaky tests, don't skip them
3. **Completeness** - Integration tests with real infrastructure
4. **Isolation** - Tests are independent and order-agnostic

## Test Categories

### Unit Tests

| Aspect | Requirement |
|--------|-------------|
| Location | `tests/unit/` |
| Dependencies | Mocked |
| Speed | < 100ms per test |

### Integration Tests

| Aspect | Requirement |
|--------|-------------|
| Location | `tests/integration/` |
| Dependencies | Real instances via Docker Compose |
| Markers | `@pytest.mark.integration` |

### End-to-End Tests

| Aspect | Requirement |
|--------|-------------|
| Location | `tests/e2e/` |
| Dependencies | Full service stack |
| Markers | `@pytest.mark.e2e` |
| Trigger | `RUN_E2E=1` |

## Running Tests

### Quick Commands

```bash
./scripts/run_tests.sh unit         # Unit tests only
./scripts/run_tests.sh integration  # Integration tests
./scripts/run_tests.sh e2e          # End-to-end tests
./scripts/run_tests.sh up           # Start infrastructure
./scripts/run_tests.sh down         # Stop infrastructure
```

### Manual Commands

```bash
poetry run pytest tests/unit/
poetry run pytest --cov=src --cov-report=html
poetry run pytest tests/unit/test_client.py::test_connection -v
```

## Fixtures

```python
@pytest.fixture
def neo4j_client():
    client = Neo4jClient(uri="bolt://localhost:37687")
    yield client
    client.close()

@pytest.fixture
def clean_database(neo4j_client):
    yield
    neo4j_client.run("MATCH (n) WHERE n.name STARTS WITH 'test_' DELETE n")
```

## Best Practices

### Naming

```python
# Pattern: test_{action}_{scenario}_{expected_result}
def test_create_node_with_valid_data_succeeds(): ...
def test_create_node_with_missing_field_raises_validation_error(): ...
```

### Eventual Consistency

```python
# Good - retry with backoff
for _ in range(10):
    if check_condition():
        break
    time.sleep(0.5)
else:
    pytest.fail("Condition not met")

# Bad - arbitrary sleep
time.sleep(5)  # Flaky
```

## Troubleshooting

### Port Conflicts

```bash
lsof -i :37687
./scripts/run_tests.sh down
```

### Neo4j Won't Start

```bash
docker logs logos-test-neo4j
./scripts/run_tests.sh clean && ./scripts/run_tests.sh up
```

## Tooling

| Tool | Purpose |
|------|---------|
| pytest | Test runner |
| pytest-cov | Coverage |
| pytest-asyncio | Async tests |
| ruff | Linting |
| mypy | Type checking |
