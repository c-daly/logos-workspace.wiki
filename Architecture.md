# Architecture

LOGOS consists of five tightly-coupled components that communicate via REST APIs and share a common knowledge store.

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              Apollo                                      │
│                    (CLI / Web Dashboard)                                │
└────────────────────────────────┬────────────────────────────────────────┘
                                 ↕
┌────────────────────────────────┴────────────────────────────────────────┐
│                              Hermes                                      │
│                  (Language: STT/TTS, NLP, Embeddings)                   │
└────────────────────────────────┬────────────────────────────────────────┘
                                 ↕
┌────────────────────────────────┴────────────────────────────────────────┐
│                              Sophia                                      │
│              (Cognitive Core: Planning, Reasoning)                       │
└───────────────────────────────────────────────────┬─────────────────────┘
                                                    ↕
                                        ┌───────────┴───────────┐
                                        │        Talos          │
                                        │  (Hardware Abstraction)│
                                        └───────────────────────┘
                                                    ↕
┌───────────────────────────────────────────────────┴─────────────────────┐
│                         HCG (Neo4j + Milvus)                             │
│                    Hybrid Cognitive Graph                                │
└─────────────────────────────────────────────────────────────────────────┘
```

All communication between components is bidirectional via REST APIs.

## Components

| Component | Role | Port |
|-----------|------|------|
| **[Sophia](Architecture-Sophia)** | Cognitive core - orchestration, planning, world model | 47000 |
| **[Hermes](Architecture-Hermes)** | Language - embeddings, NLP, STT/TTS | 17000 |
| **[Talos](Architecture-Talos)** | Hardware - sensors, actuators, capabilities | 57000 |
| **[Apollo](Architecture-Apollo)** | UI - CLI, web dashboard | 27000 |
| **[LOGOS](Architecture-Logos)** | Foundry - contracts, ontology, infrastructure, shared tooling | — |

## Data Flow

1. **User input** → Apollo sends to Hermes for language processing
2. **Routing** → Hermes forwards processed request to Sophia
3. **Planning** → Sophia queries HCG for knowledge, generates plan
4. **Execution** → Sophia sends commands to Talos (or simulates)
5. **Perception** → Talos/Hermes send observations back to Sophia
6. **Storage** → Sophia updates HCG with new knowledge

## Deployment Modes

| Mode | Description | Components |
|------|-------------|------------|
| **Graph-only** | Knowledge manipulation, no perception | Sophia + HCG |
| **Perception** | Language/vision, no hardware | Sophia + Hermes + HCG |
| **Simulated** | Full stack with simulated hardware | All (Talos simulated) |
| **Physical** | Real robot integration | All (Talos with drivers) |

## Port Allocation

Each repo has a unique offset to avoid conflicts:

| Repo | Offset | Neo4j HTTP | Neo4j Bolt | API |
|------|--------|------------|------------|-----|
| hermes | +10000 | 17474 | 17687 | 17000 |
| apollo | +20000 | 27474 | 27687 | 27000 |
| logos | +30000 | 37474 | 37687 | 37000 |
| sophia | +40000 | 47474 | 47687 | 47000 |
| talos | +50000 | 57474 | 57687 | 57000 |

Shared infrastructure (no offset): Neo4j 7474/7687, Milvus 19530

See [Testing Standards](Testing-Standards) for full port allocation table.

## Contract-First Development

All inter-service communication is defined by OpenAPI contracts in the `logos` repo:
- `contracts/sophia.openapi.yaml`
- `contracts/hermes.openapi.yaml`

SDKs are generated from these contracts. See the [Specification](Specification) for API details.
