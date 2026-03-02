# Ingestion

How data enters the Causal World Model.

---

## Overview

Ingestion transforms external data (perceptions, user input, knowledge bases) into HCG nodes with proper validation and embedding.

```
External Data ──► Hermes (embedding) ──► Sophia (validation) ──► HCG
```

---

## Ingestion Sources

| Source | Entry Point | Processing |
|--------|-------------|------------|
| Perception | Talos/camera | Frame → entities → states |
| User input | Apollo | Parse → intent → entities |
| Knowledge base | Bulk import | Validate → embed → insert |
| Inference | Sophia | Derive → validate → store |

---

## Perception Ingestion

### Flow

```
Camera Frame ──► Object Detection ──► Entity Creation ──► State Update
      │                 │                   │
      ▼                 ▼                   ▼
  PerceptionFrame   Entity nodes      HAS_STATE edges
```

### Example: Chair Detection

1. **Frame captured** → Create `PerceptionFrame` node
2. **Detection** → Identify "chair" at position (1.0, 2.0, 0.0)
3. **Entity check** → Does `entity-chair-*` exist at that location?
4. **Create/update** → New Entity or update existing State
5. **Embed** → Send to Hermes, store embedding_id
6. **Validate** → Run SHACL shapes

---

## Text Ingestion

### Flow

```
User Text ──► Hermes NLP ──► Entity Extraction ──► Relationship Inference
                                    │
                                    ▼
                            Cypher Operations
```

### Processing Steps

1. **Tokenize** → `/simple_nlp` for tokens/POS/NER
2. **Extract entities** → Named entities, noun phrases
3. **Embed** → `/embed_text` for semantic vectors
4. **Match** → Find similar existing entities in Milvus
5. **Decide** → Create new or link to existing
6. **Infer relationships** → Based on syntax and semantics

---

## Bulk Import

### CSV/JSON Import

```python
from logos_hcg import HCGClient

client = HCGClient()
for record in records:
    # Validate against schema
    validated = client.validate(record)

    # Embed text fields
    embedded = client.embed(validated)

    # Insert with relationships
    client.create_entity(embedded)
```

### Constraints

- All IDs must follow `<type>_<uuid>` format
- Required fields enforced by SHACL
- Relationships validated against ontology

---

## Validation Pipeline

### Level 1: Schema (SHACL)

```
Input ──► SHACL Shapes ──► Pass/Fail
                │
                ▼
         Violation Report
```

### Level 2: Semantic (Planned)

```
Input ──► Consistency Check ──► Confidence Score
                │
                ▼
         Warning/Accept/Reject
```

---

## Embedding Pipeline

### Text Embedding

```
Text ──► Hermes /embed_text ──► Vector (384d)
                │
                ▼
         Milvus Insert
                │
                ▼
         Neo4j: embedding_id, embedding_model
```

### Frame Embedding (Planned)

```
Image ──► JEPA Encoder ──► Latent Vector
                │
                ▼
         Milvus Insert
```

---

## Deduplication

### Entity Matching

1. Embed incoming entity
2. Search Milvus for similar vectors (threshold: 0.85)
3. If match found, consider merge vs. new entity
4. Apply confidence scoring

### Conflict Resolution

| Scenario | Resolution |
|----------|------------|
| Same entity, different state | Update state, keep entity |
| Similar entities, different sources | Human review or confidence-based merge |
| Contradicting facts | Mark as conflicting, escalate |

---

## Status Values

| Status | Meaning |
|--------|---------|
| `hypothesis` | Low confidence, needs validation |
| `proposed` | Validated, not yet canonical |
| `canonical` | Stable, used in planning |
| `deprecated` | Superseded or invalid |

---

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| SHACL validation (Level 1) | **Implemented** | Schema validation via pySHACL |
| Semantic validation (Level 2) | **Planned** | Consistency checks not yet built |
| Text embedding pipeline | **Implemented** | Via Hermes `/embed_text` |
| Milvus integration | **Implemented** | With collection.load() fix (PR #493) |
| Relation extraction | **Implemented** | With smoke tests (PR #491) |
| HCG write operations | **Implemented** | Seeder module (PR #489) |
| Frame embedding (JEPA) | **Planned** | Awaiting JEPA integration |
| Deduplication | **Planned** | Design complete |

---

## Open Questions

1. **Batch vs. streaming** - When to use each?
2. **Confidence thresholds** - What triggers human review?
3. **Rollback** - How to undo ingestion?

---

## See Also

- [HCG & Ontology](HCG-Ontology)
- [CWM Layers](CWM-Layers)
- [Memory and Planning](Memory-and-Planning)
