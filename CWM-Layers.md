# CWM Layers: Abstract, Grounded, and Emotional World Models

The Causal World Model (CWM) is LOGOS's unified representation of the world, combining symbolic knowledge, learned dynamics, and emotional context. It consists of three interconnected subsystems stored in the Hybrid Cognitive Graph (HCG).

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    Causal World Model (CWM)                     │
├─────────────────────┬─────────────────────┬─────────────────────┤
│      CWM-A          │       CWM-G         │       CWM-E         │
│    (Abstract)       │    (Grounded)       │    (Emotional)      │
├─────────────────────┼─────────────────────┼─────────────────────┤
│ • Symbolic facts    │ • JEPA predictions  │ • Emotion tags      │
│ • Associations      │ • Imagined states   │ • Persona diary     │
│ • Commonsense KB    │ • Perception frames │ • Reflection logs   │
│ • Declarative rules │ • Latent dynamics   │ • Sentiment context │
└─────────────────────┴─────────────────────┴─────────────────────┘
         │                     │                     │
         └──────────────┬──────┴─────────────────────┘
                        │
              ┌─────────▼─────────┐
              │  Sophia Planner   │
              │ (unified queries) │
              └───────────────────┘
```

### Design Principles

1. **Separation of Concerns**: Each subsystem handles a distinct cognitive function
2. **Unified Query Interface**: Sophia queries all three through the HCG
3. **Provenance Tracking**: All CWM nodes track their source and confidence
4. **Promotion Pipeline**: Hypotheses can be promoted to canonical facts
5. **Temporal Awareness**: All nodes are timestamped for state reconstruction

---

## CWM-A: Abstract/Associative World Model

**Status: Implemented** (node types, relationships, and cognitive loop foundation via PR #490), **Partial** (full reasoning engine)

CWM-A stores symbolic knowledge for commonsense reasoning, declarative facts, and abstract associations. It enables Sophia to reason about the world using structured knowledge rather than learned dynamics.

### Purpose and Use Cases

| Use Case | Description | Example |
|----------|-------------|---------|
| **Human Workflow Planning** | Plan sequences involving human concepts | "To mail a letter, I need stamps and a mailbox" |
| **Commonsense Inference** | Apply general world knowledge | "Fragile objects require careful handling" |
| **Goal Decomposition** | Break complex goals into subgoals | "Clean room = vacuum + dust + organize" |
| **Constraint Reasoning** | Identify physical/logical constraints | "Heavy objects require both hands" |

### Node Types

#### Fact

Represents a declarative statement about the world.

**Properties:**

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `fact-` |
| `subject` | string | Yes | Subject of the statement |
| `predicate` | string | Yes | Relationship/property |
| `object` | string | Yes | Object/value |
| `confidence` | decimal | Yes | 0.0-1.0 |
| `status` | enum | Yes | `hypothesis`, `proposed`, `canonical`, `deprecated` |
| `source` | string | No | Where fact came from |
| `source_type` | enum | No | `knowledge_base`, `observation`, `inference`, `human` |
| `valid_from` | datetime | No | Temporal validity start |
| `valid_until` | datetime | No | Temporal validity end |
| `domain` | string | No | Knowledge domain |

**Example:**

```cypher
CREATE (f:Fact {
    uuid: 'fact-mailbox-accepts-letters',
    subject: 'mailbox',
    predicate: 'accepts',
    object: 'stamped_letter',
    confidence: 0.95,
    status: 'canonical',
    source: 'commonsense-kb',
    source_type: 'knowledge_base'
})
```

#### Association

Represents a weighted link between concepts.

**Properties:**

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `assoc-` |
| `source_concept` | string | Yes | Origin concept |
| `target_concept` | string | Yes | Target concept |
| `relationship_type` | string | No | Type of association |
| `strength` | decimal | Yes | 0.0-1.0 |
| `bidirectional` | boolean | No | Is relationship symmetric |
| `context` | string | No | Context where valid |
| `decay_rate` | decimal | No | Strength decay per day |

**Example:**

```cypher
CREATE (a:Association {
    uuid: 'assoc-coffee-morning',
    source_concept: 'coffee',
    target_concept: 'morning',
    relationship_type: 'temporal_co-occurrence',
    strength: 0.85,
    bidirectional: false,
    context: 'daily_routine'
})
```

#### Abstraction

Represents a higher-order concept or generalization.

**Properties:**

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `abs-` |
| `name` | string | Yes | Unique name |
| `description` | string | No | Human description |
| `level` | integer | No | Hierarchy level (0=concrete) |
| `domain` | string | No | Knowledge domain |

#### Rule

Represents a conditional inference rule.

**Properties:**

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `rule-` |
| `name` | string | Yes | Rule name |
| `condition` | string | Yes | Condition expression |
| `consequent` | string | Yes | Consequent expression |
| `rule_type` | enum | Yes | `constraint`, `preference`, `inference`, `default` |
| `priority` | integer | No | Higher = more important |
| `confidence` | decimal | No | Rule reliability |
| `domain` | string | No | Applicable domain |

**Rule Types:**
- `constraint`: Must be satisfied
- `preference`: Should be satisfied if possible
- `inference`: Derives new facts
- `default`: Applied unless overridden

**Example:**

```cypher
CREATE (r:Rule {
    uuid: 'rule-fragile-handling',
    name: 'FragileObjectHandling',
    condition: 'object.property.fragile = true',
    consequent: 'action.parameter.force <= 5.0',
    rule_type: 'constraint',
    priority: 10,
    confidence: 0.99,
    domain: 'manipulation'
})
```

### CWM-A Relationships

#### Fact Relationships

| Relationship | Target | Description |
|--------------|--------|-------------|
| `ABOUT` | Concept/Entity | Fact concerns this node |
| `SUPPORTS` | Process/Plan | Fact supports this action |
| `CONTRADICTS` | Fact | Facts in conflict |
| `SUPERSEDES` | Fact | Newer fact replaces older |
| `DERIVED_FROM` | Fact/PerceptionFrame | Provenance |
| `INFERRED_FROM` | Fact+ | Derived via inference |

#### Association Relationships

| Relationship | Target | Description |
|--------------|--------|-------------|
| `CONNECTS` | Concept (x2) | The two concepts linked |
| `CONTEXT` | Concept | Context for association |
| `LEARNED_FROM` | Process | How association was learned |

#### Abstraction Relationships

| Relationship | Target | Description |
|--------------|--------|-------------|
| `GENERALIZES` | Concept+ | Lower-level concepts |
| `PART_OF` | Abstraction | Hierarchy |
| `APPLIES_TO` | Domain | Where abstraction is valid |

#### Rule Relationships

| Relationship | Target | Description |
|--------------|--------|-------------|
| `APPLIES_TO` | Concept/Entity | Rule scope |
| `TRIGGERS` | Rule | Chained rules |
| `CONFLICTS_WITH` | Rule | Mutually exclusive rules |

### CWM-A Query Patterns

#### Find Facts for Planning

```cypher
MATCH (f:Fact)-[:ABOUT]->(c:Concept {name: $goal_concept})
WHERE f.status = 'canonical' AND f.confidence >= 0.8
RETURN f ORDER BY f.confidence DESC
```

#### Find Related Concepts via Association

```cypher
MATCH (a:Association)
WHERE a.source_concept = $concept OR a.target_concept = $concept
RETURN a ORDER BY a.strength DESC LIMIT 10
```

#### Find Applicable Rules

```cypher
MATCH (r:Rule)-[:APPLIES_TO]->(c:Concept {name: $entity_type})
WHERE r.rule_type IN ['constraint', 'preference']
RETURN r ORDER BY r.priority DESC
```

---

## CWM-G: Grounded World Model

**Status: Implemented** (node types), **Partial** (JEPA integration - V-JEPA2 fine-tuning in progress)

CWM-G stores learned dynamics and predictions from the JEPA (Joint Embedding Predictive Architecture) model. It enables Sophia to imagine future states, assess action feasibility, and ground abstract plans in physical reality.

### Purpose and Use Cases

| Use Case | Description | Example |
|----------|-------------|---------|
| **Action Feasibility** | Assess if an action can succeed | "Can I grasp this object from this angle?" |
| **Outcome Prediction** | Predict action results | "What happens if I push this block?" |
| **Plan Validation** | Verify action sequences | "Will this sequence achieve the goal?" |
| **Visual Imagination** | Predict future scene states | "What will the scene look like after the action?" |

### Node Types

#### PerceptionFrame

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `frame-` |
| `timestamp` | datetime | Yes | Capture time |
| `format` | string | Yes | MIME type (image/jpeg, video/mp4) |
| `width` | integer | No | Frame width in pixels |
| `height` | integer | No | Frame height in pixels |
| `source` | string | No | Camera/sensor ID |
| `embedding_id` | string | No | Milvus vector ID |

#### ImaginedProcess

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `imgproc-` |
| `timestamp` | datetime | Yes | Simulation start time |
| `capability_id` | string | Yes | Capability being simulated |
| `horizon` | integer | Yes | Number of steps predicted |
| `model_version` | string | Yes | JEPA model version |
| `imagined` | boolean | Yes | Must be true |
| `total_confidence` | decimal | No | Overall prediction confidence |

#### ImaginedState

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `imgstate-` |
| `timestamp` | datetime | Yes | Prediction time |
| `step` | integer | Yes | Step number (0 = initial) |
| `confidence` | decimal | Yes | 0.0-1.0 |
| `predicted_position` | JSON | No | x, y, z coordinates |
| `decoded_description` | string | No | Human-readable description |

### CWM-G Relationships

| Relationship | Target | Description |
|--------------|--------|-------------|
| `TRIGGERED_SIMULATION` | ImaginedProcess | Frame initiated this rollout |
| `PREDICTS` | ImaginedState | States predicted by this process |
| `TRIGGERED_BY` | PerceptionFrame | Source perception |
| `PRECEDES` | ImaginedState | Next state in sequence |
| `MATCHES` | State | Actual state compared to |
| `PROMOTED_TO` | Fact | If prediction became fact |

### JEPA Integration

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ PerceptionFrame │───►│   JEPA Model    │───►│ ImaginedProcess │
│   (current)     │    │  (prediction)   │    │ + ImaginedStates│
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌─────────────────┐
                       │  Milvus Vectors │
                       │ (latent states) │
                       └─────────────────┘
```

### Confidence Decay

```
confidence(step) = base_confidence * 0.95^step
```

### CWM-G Query Patterns

```cypher
// Find recent simulations for entity
MATCH (ip:ImaginedProcess)-[:PREDICTS]->(is:ImaginedState)
WHERE ip.timestamp > datetime() - duration('PT1H')
RETURN ip, collect(is) as states ORDER BY ip.timestamp DESC

// Trace prediction to perception
MATCH (pf:PerceptionFrame)-[:TRIGGERED_SIMULATION]->(ip:ImaginedProcess)
      -[:PREDICTS]->(is:ImaginedState)
WHERE ip.uuid = $process_uuid
RETURN pf, ip, collect(is) as trajectory
```

---

## CWM-E: Emotional/Experiential World Model

**Status: Implemented** (node types, persona entry seeding as state nodes via PR #495), **Planned** (Emotion Engine detection pipeline)

CWM-E stores emotional context, persona reflection, and learned preferences. It enables Sophia to maintain a consistent persona, learn from experience, and incorporate emotional valence into planning and communication.

### Purpose and Use Cases

| Use Case | Description | Example |
|----------|-------------|---------|
| **Persona-Aware Responses** | Maintain consistent behavior style | "I prefer careful handling of fragile items" |
| **Emotional State Tracking** | Monitor cognitive-emotional state | "I'm curious about this novel object" |
| **Experience Learning** | Learn from past interactions | "Last time this approach worked well" |
| **Preference Formation** | Develop task/behavior preferences | "I find this task sequence efficient" |

### Node Types

#### EmotionState

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `emotion-` |
| `timestamp` | datetime | Yes | When emotion occurred |
| `emotion_type` | string | Yes | Type (curious, confident, etc.) |
| `intensity` | decimal | Yes | 0.0-1.0 strength |
| `valence` | decimal | No | -1.0 (negative) to 1.0 (positive) |
| `arousal` | decimal | No | 0.0 (calm) to 1.0 (excited) |
| `context` | string | No | Situation description |
| `source` | string | No | What triggered emotion |

#### PersonaEntry

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `persona-` |
| `timestamp` | datetime | Yes | Entry creation time |
| `summary` | string | Yes | Activity summary |
| `sentiment` | string | No | Overall sentiment |
| `activity_type` | string | No | Category of activity |
| `success_count` | integer | No | Successful actions |
| `failure_count` | integer | No | Failed actions |
| `reflection` | string | No | Self-reflection text |

#### Preference

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `uuid` | string | Yes | Unique ID, prefix `pref-` |
| `context` | string | Yes | Where preference applies |
| `preference` | string | Yes | The preferred option/approach |
| `strength` | decimal | Yes | 0.0-1.0 preference strength |
| `formation_type` | enum | No | `experience`, `instruction`, `default` |
| `evidence_count` | integer | No | Supporting experiences |

### Emotion Types

| Category | Types | Valence | Arousal |
|----------|-------|---------|---------|
| Cognitive | `curious`, `confused`, `focused`, `distracted` | varies | medium-high |
| Confidence | `confident`, `uncertain`, `cautious` | positive/neutral | medium |
| Social | `helpful`, `patient`, `collaborative` | positive | medium |
| Task | `satisfied`, `frustrated`, `determined` | varies | varies |
| Novel | `surprised`, `intrigued`, `skeptical` | neutral | high |

### CWM-E Relationships

| Relationship | Target | Description |
|--------------|--------|-------------|
| `TAGGED_ON` | Entity/Process | What the emotion is about |
| `TRIGGERED_BY` | Event/State | What caused the emotion |
| `RELATES_TO` | Process | Activity being reflected on |
| `FORMS` | Preference | Preferences derived from entry |
| `INFLUENCED_BY` | EmotionState+ | Emotions that shaped preference |
| `FOLLOWS` | PersonaEntry | Sequential diary entries |

### CWM-E Pipelines

```
Emotion Detection:
Process/Event ──► Emotion Engine ──► EmotionState (tagged)

Diary Generation:
Activity Log ──► LLM Summarizer ──► PersonaEntry ──► Preference
```

### CWM-E Query Patterns

```cypher
// Get current emotional state
MATCH (es:EmotionState)
WHERE es.timestamp > datetime() - duration('PT5M')
RETURN es ORDER BY es.timestamp DESC LIMIT 5

// Find preferences for context
MATCH (pref:Preference)
WHERE pref.context STARTS WITH $context_prefix AND pref.strength >= 0.5
RETURN pref ORDER BY pref.strength DESC
```

---

## Cross-Layer Relationships

The three CWM layers interact through cross-layer relationships:

| Relationship | From | To | Description |
|--------------|------|-----|-------------|
| `SUPPORTS` | Fact | Process | Fact supports plan step |
| `CONTRADICTS` | Fact | Fact | Facts in conflict |
| `TRIGGERED_BY` | ImaginedProcess | PerceptionFrame | Perception triggered simulation |
| `PREDICTS` | ImaginedProcess | ImaginedState | Process predicts state |
| `REFLECTS_ON` | PersonaEntry | Process | Diary entry about process |
| `TAGGED_ON` | EmotionState | Entity/Process | Emotion associated with node |
| `INFLUENCED_BY` | Preference | EmotionState | Preference shaped by emotion |

### Provenance Relationships

| Relationship | From | To | Description |
|--------------|------|-----|-------------|
| `DERIVED_FROM` | Fact | PerceptionFrame | Fact learned from perception |
| `INFERRED_FROM` | Fact | Fact | Fact inferred from other facts |
| `PROMOTED_FROM` | Fact | ImaginedState | Hypothesis promoted to fact |
| `GENERATED_BY` | EmotionState | PersonaEntry | Emotion from reflection |

---

## Lifecycle and Promotion

### Hypothesis to Canonical Knowledge

```
┌──────────────┐     validation     ┌──────────────┐     approval     ┌──────────────┐
│  Hypothesis  │ ─────────────────► │   Proposed   │ ────────────────► │  Canonical   │
│ (confidence  │                    │ (validated,  │                   │   (stable,   │
│   < 0.5)     │                    │  reviewed)   │                   │  integrated) │
└──────────────┘                    └──────────────┘                   └──────────────┘
       ▲                                   │                                  │
       └───────────────────────────────────┴──────────────────────────────────┘
                                     rejection/decay
```

**Status Values:**
- `hypothesis`: Low-confidence, needs validation
- `proposed`: Validated, awaiting integration
- `canonical`: Stable knowledge, used in planning
- `deprecated`: Superseded or invalidated

**Promotion Criteria:**
1. Confidence threshold (e.g., > 0.8)
2. Consistency check against existing facts
3. Source reliability assessment
4. Optional human review for critical facts

### Decay and Garbage Collection

- Hypotheses with confidence < 0.1 are pruned after 24h
- Deprecated facts are archived after 30 days
- Imagined states older than 7 days are summarized and pruned

---

## Node Types Quick Reference

| Node Type | CWM | UUID Prefix | Required Fields |
|-----------|-----|-------------|-----------------|
| `Fact` | A | `fact-` | uuid, subject, predicate, object, confidence |
| `Association` | A | `assoc-` | uuid, source_concept, target_concept, strength |
| `Abstraction` | A | `abs-` | uuid, name, description |
| `Rule` | A | `rule-` | uuid, condition, consequent |
| `PerceptionFrame` | G | `frame-` | uuid, timestamp, format |
| `ImaginedProcess` | G | `imgproc-` | uuid, timestamp, capability_id, horizon |
| `ImaginedState` | G | `imgstate-` | uuid, timestamp, step, confidence |
| `EmotionState` | E | `emotion-` | uuid, timestamp, emotion_type, intensity |
| `PersonaEntry` | E | `persona-` | uuid, timestamp, summary |
| `Preference` | E | `pref-` | uuid, context, preference, strength |

---

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| CWM-A Node Types | Implemented | Fact, Association, Abstraction, Rule |
| CWM-A Relationships | Implemented | Core relationships defined, edge reification (PR #490) |
| CWM-G Node Types | Implemented | PerceptionFrame, ImaginedProcess, ImaginedState |
| CWM-G JEPA Integration | Partial | V-JEPA2 fine-tuning in progress |
| CWM-E Node Types | Implemented | EmotionState, PersonaEntry, Preference |
| CWM-E Persona Seeding | Implemented | Persona entries seeded as state nodes (PR #495) |
| CWM-E Emotion Engine | Planned | Detection pipeline not yet built |
| Cognitive Loop Foundation | Implemented | Core loop established (PR #490) |
| Cross-CWM Queries | Implemented | Unified query interface available |
| Promotion Pipeline | Partial | Manual promotion only |
| Decay/GC | Planned | Not yet automated |

---

## Open Questions

1. **Confidence Calibration**: How should confidence scores be calibrated across different CWM layers? A prediction confidence from JEPA may not be directly comparable to a commonsense fact confidence.

2. **Emotion Granularity**: Should emotions be discrete types or continuous dimensions (valence/arousal only)? Current design supports both but this creates ambiguity.

3. **Preference Conflicts**: When multiple preferences apply and conflict, what resolution strategy should be used? Priority-based? Recency-based? Context-specific?

4. **Cross-Layer Consistency**: How should contradictions between CWM-A facts and CWM-G predictions be resolved? What happens when commonsense says one thing but physics simulation predicts another?

5. **Memory Limits**: What are the practical limits for HCG storage? How many ImaginedStates can be retained before performance degrades?

6. **Real-time Updates**: How should CWM-E emotional states be updated during long-running processes? Should there be a streaming update mechanism?

7. **Privacy/Persona Boundaries**: What information from CWM-E should be shareable vs. kept internal to Sophia's "private" cognition?

---

## See Also

- [CWMState Contract](CWMState-Contract) - Unified envelope format for API responses
- [Memory and Planning](Memory-and-Planning)
- [HCG & Ontology](HCG-Ontology)
- [Ingestion](Ingestion) - How data enters the CWM
