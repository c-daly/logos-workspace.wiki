# Getting Started

Quick setup guide for LOGOS.

## Prerequisites

| Requirement | Version | Verify |
|-------------|---------|--------|
| Docker | Latest | `docker --version` |
| Docker Compose | v2+ | `docker compose version` |
| Python | 3.11+ | `python3 --version` |
| Poetry | Latest | `poetry --version` |
| Node.js | 18+ | `node --version` |

## Quick Setup

### 1. Clone Repositories

```bash
mkdir -p ~/projects/LOGOS && cd ~/projects/LOGOS

for repo in logos hermes apollo sophia talos; do
  git clone https://github.com/c-daly/$repo.git
done
```

### 2. Start Infrastructure

```bash
cd ~/projects/LOGOS/logos
docker compose -f infra/docker-compose.hcg.dev.yml up -d
```

**Services:**
- Neo4j: http://localhost:7474 (credentials: `neo4j/neo4jtest`)
- Milvus: localhost:19530

### 3. Install Dependencies

```bash
# Python repos
for repo in logos hermes sophia talos; do
  cd ~/projects/LOGOS/$repo && poetry install
done

# Apollo webapp
cd ~/projects/LOGOS/apollo/webapp && npm install
```

### 4. Verify Installation

```bash
cd ~/projects/LOGOS/sophia
poetry run pytest tests/unit/ -v
```

## Running Services

| Service | Command | Port |
|---------|---------|------|
| Hermes | `poetry run uvicorn hermes.api:app --port 17000` | 17000 |
| Sophia | `poetry run uvicorn sophia.api.app:app --port 47000` | 47000 |
| Apollo | `npm run dev` (from webapp/) | 27000 |

## Port Allocation

Each repo uses unique port prefix for test isolation:

| Repo | Neo4j HTTP | Neo4j Bolt | API |
|------|------------|------------|-----|
| hermes | 17474 | 17687 | 17000 |
| apollo | 27474 | 27687 | 27000 |
| logos | 37474 | 37687 | 37000 |
| sophia | 47474 | 47687 | 47000 |
| talos | 57474 | 57687 | 57000 |

> Dev infrastructure uses default ports (7474, 7687, 19530). Offsets are for test isolation.

## Next Steps

- [Testing Standards](Testing-Standards)
- [Git Workflow](Git-Workflow)
- [Architecture](Architecture)
