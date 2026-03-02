# Cognitive Loop

The cognitive loop is the end-to-end perception-reasoning-action cycle that connects [Hermes](Architecture-Hermes) (language processing) with [Sophia](Architecture-Sophia) (cognition) through the [HCG & Ontology](HCG-Ontology) knowledge graph.

---

## Flow

```
User sends message
    |
    v
Hermes (POST /llm, port 17000)
    |
    +-- Extract last user message text
    +-- ProposalBuilder.build(text)
    |     +-- spaCy NER: extract named entities
    |     +-- Generate 384-dim embeddings (all-MiniLM-L6-v2)
    |     +-- RelationExtractor: verb-mediated relations between entities
    |     +-- Build proposed_edges (source, target, relation, embedding)
    |
    +-- POST /ingest/hermes_proposal --> Sophia (port 47000)
    |     |
    |     v
    |   ProposalProcessor.process()
    |     +-- Search Milvus for relevant context (top 10)
    |     +-- Dedup: skip entities with L2 < 0.5 match
    |     +-- MERGE new nodes into Neo4j + store embeddings in Milvus
    |     +-- Resolve edge names to UUIDs, create reified edges
    |     +-- Return relevant_context
    |
    +-- Build context system message from relevant_context
    +-- Insert system message before last user turn
    +-- Call LLM with enriched message list
    +-- Return response to user
```

---

## Key Design Decisions

- **Hermes knows nothing about the graph.** All graph semantics live in [Sophia](Architecture-Sophia). Hermes only understands language (NER, embeddings, relations). Clean separation of concerns.
- **Graceful degradation.** If Sophia, Milvus, or spaCy is unavailable, the `/llm` endpoint still works -- the cognitive loop is optional from the caller's perspective.
- **Reified edges.** Relationships are stored as nodes in the [HCG](HCG-Ontology), enabling rich provenance tracking (who created the edge, when, confidence, source service).
- **Idempotent writes.** Both `add_node` and `add_edge` use `MERGE`, so replaying proposals does not create duplicates.

---

## Components by Repo

### Hermes

| Component | Purpose |
|-----------|---------|
| `ProposalBuilder` | spaCy NER, embedding generation, relation extraction |
| `_get_sophia_context()` | HTTP POST to Sophia with graceful fallback |
| `_build_context_message()` | Formats Sophia's context into a system message |
| `EmbeddingProvider` | Pluggable embedding generation (default: all-MiniLM-L6-v2) |
| `RelationExtractor` | Dependency-parse verb-mediated relations |

### Sophia

| Component | Purpose |
|-----------|---------|
| `POST /ingest/hermes_proposal` | Accepts proposals, dispatches to ProposalProcessor |
| `ProposalProcessor` | Dedup via Milvus similarity, Neo4j node/edge creation, context retrieval |
| Feedback worker | Enqueues feedback to Redis, retries with exponential backoff |

### Logos Foundry

| Component | Purpose |
|-----------|---------|
| HCG data models | Goal, Plan, PlanStep, Capability, Fact, Association, Rule, Provenance |
| HCGMilvusSync | 5 collections (Entity, Concept, State, Process, Edge), L2 metric |
| SHACL validation | Validates uuid, name, type, ancestors on all nodes |

---

## Known Limitations

- **No embedding caching in Hermes.** Repeated mentions of the same entity generate fresh embeddings each time. Sophia deduplicates on storage, but the redundant computation adds latency.
- **Feedback endpoint is a stub.** The infrastructure exists (Redis queue, worker, retry logic) but the Hermes `/feedback` endpoint logs the payload and discards it. No learning or state update occurs.
- **Basic relationship extraction.** Verb-mediated relations via spaCy dependency parsing cover simple SVO patterns but miss complex or implicit relationships.

---

## Implementation Status

| Milestone | Status | Reference |
|-----------|--------|-----------|
| Cognitive loop foundation (entity extraction, proposal flow, context enrichment) | **Implemented** | logos PR #490 |
| Relation extraction and edge processing | **Implemented** | logos PR #491, hermes PR #84 |
| Proposal processing with batch optimization | **Implemented** | sophia PR #131 |
| Feedback processing (learning from outcomes) | **Pending** | -- |
| Planning integration (HCGPlanner in loop) | **Pending** | -- |
| Multi-turn session memory | **Pending** | -- |

---

## See Also

- [Architecture - Sophia](Architecture-Sophia)
- [Architecture - Hermes](Architecture-Hermes)
- [HCG & Ontology](HCG-Ontology)
- [Memory & Planning](Memory-and-Planning)
