# Open Questions

This page aggregates unresolved design decisions across the LOGOS system. Each question links to the relevant documentation page for context.

## Memory & Planning

See [Memory and Planning](Memory-and-Planning) for context.

- **Salience scoring mechanism**: How exactly is salience calculated? What triggers promotion from ephemeral to persistent memory?
- **Session boundaries**: What defines a "session"? Start/end conditions, persistence scope. *(Still open -- tracked in sophia [#101](https://github.com/c-daly/sophia/issues/101))*
- **Abstraction granularity**: How does Sophia decide "this strategy is generalizable"? What level of abstraction for tags? *(Partially addressed -- ontology hierarchy restructure in progress, see logos [PR #510](https://github.com/c-daly/logos/pull/510))*
- **Tag vocabulary**: Are tags predefined or emergent? How to prevent tag proliferation?

## CWM & State

See [CWM Layers](CWM-Layers) and [CWMState Contract](CWMState-Contract) for context.

- **CWMState + ephemeral memory**: Should ephemeral state use the CWMState envelope, or is it only for persistent notifications?
- **PersonaEntry schema**: Is the `trigger` field optional or required? Relationship between `entry_type` and `trigger`?
- **Reflection triggers**: Which events should trigger reflection? Current list: error, user_request, correction, session_boundary, milestone.

## Planning

See [Memory and Planning](Memory-and-Planning) for context.

- **Prereq format**: How are prerequisites expressed? Cypher patterns? Predicate logic? Domain-specific DSL?
- **Subplan discovery**: How does Sophia find subplans to satisfy unmet prerequisites?
- **Plan failure handling**: What happens when a plan fails? Retry? Alternative? Escalate?

## Type System

See [Memory and Planning](Memory-and-Planning) for context.

- **Type creation criteria**: When does Sophia decide to create a new type vs. use an existing one? *(Partially resolved -- TypeCentroid implemented in logos [PR #494](https://github.com/c-daly/logos/pull/494))*
- **Field inference**: Are fields inferred from instances, defined upfront, or both?
- **Type versioning**: What happens when a type's schema needs to change?

## Services

See [Specification](Specification) for context.

- **Graph Assist API**: Should Hermes have direct graph query capabilities? Scope and security implications.
- **Level 2 validation**: What constitutes probabilistic validation? When is it needed vs. SHACL?
- **Curiosity budget**: Concrete mechanism? Recharge rate? Resource limits?

## Infrastructure

- **Multi-tenancy**: How to isolate different users/agents in shared deployment?
- **Graph scaling**: Sharding strategy for large knowledge graphs?
- **Embedding lifecycle**: When to re-embed? How to handle model updates?

---

*Last updated: 2026-03-02*

To add an open question, add it to the relevant documentation page's "Open Questions" section, then update this summary page.
