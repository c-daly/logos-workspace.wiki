# Apollo Architecture

Apollo is the user interface layer - CLI, web dashboard, and command processing.

**Repository:** [apollo](https://github.com/c-daly/apollo)
**Port:** 28000

---

## Role

Apollo provides user interaction surfaces:
- CLI for development/testing
- Web dashboard for visualization
- Voice interface (via Hermes STT/TTS)
- Goal submission (via Hermes)

**Key principle:** Apollo is a thin client - intelligence lives in Sophia.

---

## Surfaces

### CLI

**Status: Implemented**

```bash
apollo goal "pick up the red block"
apollo plan show <plan_id>
apollo state entities
apollo diagnostics
```

### Web Dashboard

**Status: Planned**

Components:
- Chat panel (goal input, responses)
- Graph viewer (HCG visualization)
- Plan viewer (execution timeline)
- Diagnostics (logs, telemetry)
- Persona diary

Stack: Vite + React + TypeScript + Tailwind

---

## API Endpoints

| Endpoint | Purpose | Status |
|----------|---------|--------|
| `/goal` | Submit goal (via Hermes) | **Implemented** |
| `/status` | Get system status | **Implemented** |
| `/chat` | Conversational interface | **Planned** |

---

## Data Flow

```
User Input ──► Apollo ──► Hermes ──► Sophia
                │           │           │
                ▼           ▼           ▼
            Display     STT/NLP     HCG Update
                │                       │
                └───────────────────────┘
                            ▼
                   Response to User
```

---

## SDK Usage

Apollo uses generated SDKs to communicate with Hermes:

```python
from logos_hermes_sdk import HermesClient

client = HermesClient(base_url="http://localhost:18000")
result = client.process_goal(goal="pick up the red block")
```

---

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `APOLLO_PORT` | 28000 | API port |
| `SOPHIA_URL` | http://localhost:48000 | Sophia endpoint |
| `HERMES_URL` | http://localhost:18000 | Hermes endpoint |

---

## Web Dashboard Structure (Planned)

```
webapp/
├── src/
│   ├── components/
│   │   ├── ChatPanel.tsx
│   │   ├── GraphViewer.tsx
│   │   ├── PlanViewer.tsx
│   │   └── DiagnosticsPanel.tsx
│   ├── hooks/
│   ├── services/
│   └── App.tsx
├── package.json
└── vite.config.ts
```

---

## Key Files

| File | Purpose |
|------|---------|
| `src/apollo/cli.py` | CLI implementation |
| `src/apollo/api.py` | FastAPI endpoints |
| `webapp/` | React dashboard |

---

## See Also

- [Architecture](Architecture)
- [Getting Started](Getting-Started)
