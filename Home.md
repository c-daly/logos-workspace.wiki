# LOGOS

LOGOS is a cognitive architecture for embodied AI agents. It combines symbolic reasoning (knowledge graphs), learned world models (JEPA), and emotional/social context to enable robots and virtual agents to plan, learn, and adapt.

## Quick Links

- **[Specification](Specification)** - System specification and contracts
- **[Getting Started](Getting-Started)** - Installation and setup
- **[Architecture](Architecture)** - System components and data flow

## Components

| Component | Purpose | Repository |
|-----------|---------|------------|
| **[Sophia](Architecture-Sophia)** | Cognitive core - planning, reasoning, orchestration | [sophia](https://github.com/c-daly/sophia) |
| **[Hermes](Architecture-Hermes)** | Language services - embeddings, NLP, STT/TTS | [hermes](https://github.com/c-daly/hermes) |
| **[Talos](Architecture-Talos)** | Hardware abstraction - sensors, actuators, capabilities | [talos](https://github.com/c-daly/talos) |
| **[Apollo](Architecture-Apollo)** | User interface - CLI, web dashboard | [apollo](https://github.com/c-daly/apollo) |
| **[LOGOS](https://github.com/c-daly/logos)** | Foundry - contracts, ontology, shared tooling | [logos](https://github.com/c-daly/logos) |

## Knowledge Layer

- **[HCG & Ontology](HCG-Ontology)** - Hybrid Cognitive Graph, Neo4j schema, SHACL validation
- **[CWM Layers](CWM-Layers)** - Causal World Model (Abstract, Grounded, Emotional)
- **[CWMState Contract](CWMState-Contract)** - Unified state envelope for all world model emissions

## Cognition

- **[Memory & Planning](Memory-and-Planning)** - Ephemeral vs persistent memory, planning model
- **[Ingestion](Ingestion)** - How data enters the CWM

## Development

- **[Getting Started](Getting-Started)** - Environment setup
- **[Testing Standards](Testing-Standards)** - Test conventions and running tests
- **[Git Workflow](Git-Workflow)** - Branch strategy, commits, PRs

## Reference

- **[Open Questions](Open-Questions)** - Unresolved design decisions
- **[Research](Research)** - Background research and notes
