# LOGOS Specification

Unified specification for LOGOS, a cognitive architecture for embodied AI agents.

**Status Legend:**
- **Implemented** - Working in code, tested
- **Planned** - Design complete, near-term implementation
- **Aspirational** - Future work, design incomplete
- **Open Question** - Unresolved design decision

---

## System Overview

LOGOS combines symbolic reasoning (knowledge graphs), learned world models (JEPA), and emotional/social context to enable agents to plan, learn, and adapt.

### Components

| Component | Purpose | Status |
|-----------|---------|--------|
| **[Sophia](Architecture-Sophia)** | Cognitive core - planning, reasoning, orchestration | **Implemented** (core), **Planned** (CWM-G/E) |
| **[Hermes](Architecture-Hermes)** | Language services - embeddings, NLP, STT/TTS | **Implemented** |
| **[Talos](Architecture-Talos)** | Hardware abstraction - sensors, actuators | **Implemented** (simulation) |
| **[Apollo](Architecture-Apollo)** | User interface - CLI, web dashboard | **Implemented** |
| **[Logos](Architecture-Logos)** | Foundry - contracts, ontology, shared tooling | **Implemented** |

### Data Flow

```
User ↔ Apollo ↔ Hermes ↔ Sophia ↔ HCG (Neo4j + Milvus)
          (STT/TTS/NLP)    ↕
                       Talos (Simulators / Hardware)
```

---

## Hybrid Cognitive Graph (HCG)

### Core Components

| Component | Purpose | Status |
|-----------|---------|--------|
| **Neo4j** | Graph database for entities, concepts, states, processes | **Implemented** |
| **Milvus** | Vector store for semantic retrieval | **Implemented** |
| **SHACL** | Deterministic schema validation | **Implemented** |

### Node Types

| Type | Description | UUID Prefix |
|------|-------------|-------------|
| Entity | Concrete objects/agents | `entity_*` |
| Concept | Abstract categories | `concept_*` |
| State | Temporal snapshots | `state_*` |
| Process | Causal transformations | `process_*` |

### Key Relationships

```cypher
(:Entity)-[:IS_A]->(:Concept)
(:Entity)-[:HAS_STATE]->(:State)
(:Process)-[:CAUSES]->(:State)
(:Process)-[:PRECEDES]->(:Process)
```

---

## Causal World Model (CWM) Layers

See [CWM Layers](CWM-Layers) for detailed documentation.

### CWM-A: Abstract Layer

Symbolic knowledge for commonsense reasoning.

| Feature | Status |
|---------|--------|
| Facts, Associations, Rules | **Implemented** |
| Concept hierarchy | **Implemented** |
| Constraint reasoning | **Implemented** |

### CWM-G: Grounded Layer

Learned dynamics from JEPA model.

| Feature | Status |
|---------|--------|
| PerceptionFrame storage | **Implemented** (node types) |
| JEPA simulation rollouts | **Planned** |
| Imagined state predictions | **Planned** |

### CWM-E: Emotional Layer

Persona reflection and preferences.

| Feature | Status |
|---------|--------|
| EmotionState tagging | **Implemented** (node types) |
| PersonaEntry diary | **Implemented** (persona seeding via PR #495) |
| Preference learning | **Planned** |

---

## Services

### Sophia API

| Endpoint | Purpose | Status |
|----------|---------|--------|
| `/plan` | Goal-directed planning | **Planned** |
| `/state` | Current world state | **Planned** |
| `/simulate` | CWM-G imagination | **Planned** |

### Hermes API

| Endpoint | Purpose | Status |
|----------|---------|--------|
| `/embed_text` | Text embedding | **Implemented** |
| `/simple_nlp` | NLP preprocessing | **Implemented** |
| `/stt` | Speech-to-text | **Implemented** |
| `/tts` | Text-to-speech | **Implemented** |

---

## Validation

### Level 1: SHACL (Deterministic)

| Shape | Purpose | Status |
|-------|---------|--------|
| EntityShape | Property validation, ID format | **Implemented** |
| StateShape | Temporal constraints | **Implemented** |
| ProcessShape | Parameter validation | **Implemented** |

### Level 2: Probabilistic

Learned validation for semantic drift detection.

**Status: Planned**

---

## Memory Architecture

See [Memory and Planning](Memory-and-Planning) for details.

### Tiers

| Tier | Storage | Lifetime | Status |
|------|---------|----------|--------|
| Ephemeral | In-memory | Session | **Planned** |
| Persistent | HCG | Indefinite | **Implemented** |

### Promotion Criteria

- Used in successful plan
- Contradicts existing knowledge
- Novel concept
- User referenced

---

## Deployment Modes

| Mode | Components | Status |
|------|------------|--------|
| Graph-only | Sophia + HCG | **Implemented** |
| Perception | + Hermes | **Planned** |
| Simulated | + Talos (sim) | **Implemented** |
| Physical | + Talos (hw) | **Aspirational** |

---

## Port Allocation

| Repo | Offset | API | Neo4j HTTP (test) | Neo4j Bolt (test) |
|------|--------|-----|--------------------|--------------------|
| hermes | +10000 | 17000 | 17474 | 17687 |
| apollo | +20000 | 27000 | 27474 | 27687 |
| logos | +30000 | 37000 | 37474 | 37687 |
| sophia | +40000 | 47000 | 47474 | 47687 |
| talos | +50000 | 57000 | 57474 | 57687 |

Infrastructure (shared): Neo4j 7474/7687, Milvus 19530

---

## Open Questions

See [Open Questions](Open-Questions) for full list.

Key unresolved decisions:
- Salience scoring mechanism
- Session boundary definition
- Tag vocabulary (predefined vs emergent)
- Probabilistic validation thresholds

---

*Last updated: 2026-03-02*
