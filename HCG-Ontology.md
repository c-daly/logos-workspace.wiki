# HCG & Ontology

The Hybrid Cognitive Graph (HCG) combines Neo4j (graph) and Milvus (vectors) for knowledge representation.

---

## Components

| Component | Purpose | Status |
|-----------|---------|--------|
| **Neo4j** | Graph database - entities, relationships, structure | **Implemented** |
| **Milvus** | Vector store - semantic similarity search | **Implemented** |
| **SHACL** | Schema validation | **Implemented** |

---

## Core Node Types

| Type | UUID Format | Description |
|------|-------------|-------------|
| Entity | `entity_<uuid>` | Concrete objects/agents |
| Concept | `concept_<uuid>` | Abstract categories |
| State | `state_<uuid>` | Temporal snapshots |
| Process | `process_<uuid>` | Causal transformations |
| Capability | `capability_<uuid>` | Available actions |

---

## Entity Schema

```cypher
(:Entity {
  entity_id: 'entity_abc123',
  name: 'RedBlock',
  type: 'Block',
  created_at: datetime(),
  updated_at: datetime(),
  embedding_id: 'milvus_xyz',
  embedding_model: 'sentence-transformers/all-MiniLM-L6-v2',
  last_sync: datetime()
})
```

---

## Key Relationships

### Structural

```cypher
(:Entity)-[:IS_A]->(:Concept)
(:Entity)-[:PART_OF]->(:Entity)
(:Concept)-[:IS_A]->(:Concept)  // hierarchy
```

### Temporal

```cypher
(:Entity)-[:HAS_STATE]->(:State)
(:State)-[:PRECEDES]->(:State)
```

### Causal

```cypher
(:Process)-[:CAUSES]->(:State)
(:Process)-[:PRECEDES]->(:Process)
(:Process)-[:USES_TOOL]->(:Entity)
```

### Planning

```cypher
(:Process)-[:HAS_PRECONDITION]->(:State)
(:Process)-[:HAS_EFFECT]->(:State)
(:Capability)-[:ENABLES]->(:Process)
```

---

## Vector Integration

Nodes participating in semantic search store:

| Property | Description |
|----------|-------------|
| `embedding_id` | Milvus vector ID |
| `embedding_model` | Model used for embedding |
| `last_sync` | Last sync timestamp |

### Sync Flow

```
Neo4j Node ──► Hermes /embed_text ──► Milvus Vector
     │                                     │
     └──── embedding_id, last_sync ────────┘
```

---

## SHACL Validation

### Shapes

| Shape | Validates |
|-------|-----------|
| `EntityShape` | Required properties, ID format |
| `StateShape` | Temporal constraints, entity linkage |
| `ProcessShape` | Parameter validation, I/O typing |
| `ConceptShape` | Hierarchy constraints |

### Validation Methods

- **pySHACL** - Default, Python-based (fast)
- **Neo4j n10s** - In-database (opt-in for heavy tests)

---

## Query Patterns

### Find Entity by Type

```cypher
MATCH (e:Entity)-[:IS_A]->(c:Concept {name: $type})
RETURN e
```

### Get State History

```cypher
MATCH (e:Entity {entity_id: $id})-[:HAS_STATE]->(s:State)
RETURN s
ORDER BY s.timestamp DESC
```

### Find Causal Chain

```cypher
MATCH path = (p:Process)-[:CAUSES*]->(s:State)
WHERE p.process_id = $process_id
RETURN path
```

### Semantic Search

```cypher
// After Milvus returns similar embedding_ids
MATCH (n)
WHERE n.embedding_id IN $embedding_ids
RETURN n
```

---

## Files

| File | Location | Purpose |
|------|----------|---------|
| `core_ontology.cypher` | `logos/ontology/` | Node/relationship definitions |
| `shacl_shapes.ttl` | `logos/ontology/` | Validation shapes |
| `logos_hcg` | `logos/src/logos_hcg/` | Python HCG client |

---

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Neo4j graph operations | **Implemented** | Read + write operations (PR #489) |
| Milvus vector store | **Implemented** | Integration with collection.load() fix (PR #493) |
| SHACL validation | **Implemented** | pySHACL and n10s support |
| Seeder module | **Implemented** | HCG seeder for bootstrapping graph data (PR #489) |
| Type classification | **Implemented** | TypeCentroid collection for dynamic typing (PR #494) |
| Edge reification | **Implemented** | Reified relationship support (PR #490) |
| Relation extraction | **Implemented** | With smoke tests (PR #491) |
| Ontology hierarchy restructure | **In Progress** | PR #510, open |

---

## Open Questions

1. **Sharding** - How to scale HCG for large graphs?
2. **Re-embedding** - When to re-embed? How to handle model updates?
3. **Multi-tenancy** - How to isolate users/agents?

---

## See Also

- [CWM Layers](CWM-Layers)
- [Ingestion](Ingestion)
- [Specification](Specification)
