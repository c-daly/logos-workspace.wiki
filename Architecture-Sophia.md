# Sophia Architecture

Sophia is the cognitive core of LOGOS - responsible for planning, reasoning, and orchestration.

**Repository:** [sophia](https://github.com/c-daly/sophia)
**Port:** 47000

---

## Role

Sophia performs non-linguistic cognition:
- Goal decomposition and planning
- Causal reasoning via HCG queries
- World model maintenance (CWM-A, CWM-G, CWM-E)
- Plan execution orchestration
- Memory management and learning

---

## Components

### Orchestrator

Central coordinator that:
- Receives goals from Apollo
- Queries HCG for relevant knowledge
- Invokes planner for action sequences
- Dispatches capabilities to Talos
- Updates world state after execution

### Planner

Generates action sequences:
- Goal-directed search
- Precondition checking
- Plan validation against CWM
- Subplan discovery for unmet prerequisites

### CWM Managers

| Manager | Layer | Purpose |
|---------|-------|---------|
| CWM-A Manager | Abstract | Symbolic reasoning, fact queries |
| CWM-G Manager | Grounded | JEPA predictions, simulation |
| CWM-E Manager | Emotional | Persona, preferences, reflection |

### Executor

Runs validated plans:
- Capability dispatch to Talos
- State monitoring during execution
- Failure detection and recovery

---

## API Endpoints

| Endpoint | Purpose | Status |
|----------|---------|--------|
| `/plan` | Generate plan for goal | **Implemented** |
| `/state` | Get current world state | **Implemented** |
| `/simulate` | Run CWM-G imagination | **Planned** |
| `/execute` | Execute a plan | **Implemented** |

---

## Data Flow

```
Apollo ──► Orchestrator ──► Planner ──► Validator
              │                │            │
              ▼                ▼            ▼
            HCG            CWM-A/G/E    Capabilities
              │                            │
              └────────► Executor ◄────────┘
                            │
                            ▼
                         Talos
```

---

## Dependencies

| Dependency | Purpose |
|------------|---------|
| HCG (Neo4j + Milvus) | Knowledge storage |
| Hermes | Embeddings, NLP assistance |
| Talos | Capability execution |

---

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `SOPHIA_PORT` | 47000 | API port |
| `NEO4J_URI` | bolt://localhost:7687 | HCG connection |
| `MILVUS_HOST` | localhost | Vector store |

---

## Key Files

| File | Purpose |
|------|---------|
| `src/sophia/orchestrator/` | Main orchestrator |
| `src/sophia/planner/` | Planning logic |
| `src/sophia/cwm/` | CWM managers |
| `src/sophia/api/` | FastAPI endpoints |

---

## See Also

- [Architecture](Architecture)
- [CWM Layers](CWM-Layers)
- [Memory and Planning](Memory-and-Planning)
