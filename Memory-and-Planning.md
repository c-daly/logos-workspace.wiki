# Memory and Planning

Sophia's memory architecture and planning model.

**Status: Partial** - Persistent memory layer (HCG) implemented with cognitive loop foundation (PR #490). Ephemeral memory and planning model still planned.

---

## Two-Layer Architecture

### Layer 1: HCG Nodes (Persistent Storage)

Graph nodes in Neo4j representing persistent knowledge:

| Node Type | UUID Prefix | Purpose |
|-----------|-------------|---------|
| Entity | `entity-*` | Concrete objects |
| Concept | `concept-*` | Abstract categories |
| State | `state-*` | Temporal snapshots |
| Process | `process-*` | Actions/transformations |
| Fact | `fact-*` | Declarative statements |
| Rule | `rule-*` | Inference rules |

### Layer 2: CWMState Envelope (Transport)

CWMState is a notification envelope for state changes, not a storage format:

```python
{
    "state_id": "cwm_<model>_<uuid>",
    "model_type": "CWM_A | CWM_G | CWM_E",
    "source": "<subsystem>",
    "timestamp": "<ISO-8601>",
    "confidence": 0.0-1.0,
    "status": "observed | imagined | reflected",
    "links": {...},
    "tags": [],
    "data": {}  # model-specific payload
}
```

---

## Memory Tiers

### Ephemeral Memory (Working Memory)

- In-memory graph structure
- Contains current perceptions + relevant HCG knowledge
- Planning operates here
- Most observations stay here and evaporate

### Persistent Memory (HCG)

- Backed by Neo4j (graph) + Milvus (vectors)
- Significant knowledge that persists across sessions
- Plan templates, learned rules, facts, preferences

### Key Insight

The planner sees a unified working graph. It doesn't distinguish between perceived facts and retrieved knowledge.

```
Perception (current) ─────────►┐
                               │
HCG query (relevant facts) ───►├──► Unified Graph ──► Planner
                               │
Imagined states ──────────────►┘
```

---

## Promotion Criteria

Not all observations deserve permanent storage.

### Promote to HCG When:

| Criterion | Example |
|-----------|---------|
| Used in a plan | Observation informed a planning decision |
| Contradicts existing | "This object is heavier than expected" |
| Novel | First encounter with a new object type |
| User referenced | Human called attention to it |
| Successful strategy | Approach that worked well |

### Stay Ephemeral When:

| Criterion | Example |
|-----------|---------|
| Background context | Unchanged environmental details |
| Redundant | Already known facts |
| Not relevant | No connection to goals |

---

## Planning Model

### Plans with Prerequisites

Plans have explicit prerequisites that must be satisfied:

```python
{
    "plan": "manipulate_large_object",
    "prereqs": [
        {"condition": "distance_to_object < 0.5m"},
        {"condition": "gripper_available"},
        {"condition": "clear_approach_path"}
    ],
    "steps": ["grip", "lift", "move"]
}
```

### Recursive Goal Satisfaction

When a prerequisite isn't met, the planner finds subplans:

```
Goal: manipulate large object
  └── prereq: within 0.5m → NOT satisfied
        └── find plan → navigation plan
              └── prereq: path exists → satisfied
                    └── execute navigation
                          └── now within 0.5m
                                └── continue manipulation
```

### Late Binding

Abstract plans defer implementation details to subplans:

| Level | Specifies |
|-------|-----------|
| Stored plan | *What* (manipulate large object) |
| Subplans | *How* (approach from left, use wide grip) |
| Execution | *When* (based on current context) |

---

## Abstraction via Tagging

### Tag Successful Plans

When a plan succeeds, tag with abstract features (not specific instances):

**Too specific (doesn't transfer):**
```
["object:chair", "approach:left", "grip:wide"]
```

**Better (transfers):**
```
["activity:manipulation", "object_size:large", "object_material:rigid"]
```

### Query by Tag Similarity

```cypher
MATCH (p:Plan)
WHERE p.outcome = 'success'
  AND 'activity:manipulation' IN p.tags
  AND 'object_size:large' IN p.tags
RETURN p
ORDER BY tag_overlap DESC
```

---

## Type System

### Dynamic Types

Sophia creates new types as needed:

- Types stored as nodes with full flattened JSON schema
- Inheritance via `parent_ref` edge (schema merged at creation)
- The graph is the index - no redundant child lists

### Type Creation Flow

1. Sophia encounters something that doesn't fit existing types
2. Identifies distinguishing properties
3. Asks Hermes to name the type and fields
4. Creates type node with full schema
5. Creates instance nodes of that type

---

## Open Questions

### Salience Scoring

How exactly is salience calculated? Multiple criteria exist, but how weighted?

### Session Boundaries

What defines a "session"? Time-based, goal-based, or user-interaction-based?

### Generalization Heuristics

How does Sophia decide "this strategy is generalizable"? How many repetitions confirm a pattern?

### Tag Vocabulary

Are tags predefined or emergent? Who curates the vocabulary?

---

## See Also

- [CWM Layers](CWM-Layers)
- [CWMState Contract](CWMState-Contract)
- [HCG & Ontology](HCG-Ontology)
