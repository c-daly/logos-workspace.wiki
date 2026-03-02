# Talos Architecture

Talos is the hardware abstraction layer - sensors, actuators, and physical world simulation.

**Repository:** [talos](https://github.com/c-daly/talos)
**Port:** 57000

---

## Role

Talos abstracts physical hardware interactions:
- Sensor data collection (cameras, LIDAR, etc.)
- Actuator command dispatch (motors, grippers, etc.)
- Simulation mode for testing without hardware

**Key principle:** Same API whether simulated or physical hardware.

Note: Sophia's capability system is broader than Talos - it includes hardware actions (via Talos), but also non-hardware capabilities like code execution, web search, and LLM queries.

---

## Deployment Modes

| Mode | Description | Status |
|------|-------------|--------|
| **Simulation** | Deterministic simulators, no hardware | **Implemented** |
| **Physical** | Real robot/sensor drivers | **Aspirational** |
| **Hybrid** | Mix of simulated and physical | **Aspirational** |

---

## Simulators

Built-in deterministic simulators:

| Simulator | Purpose |
|-----------|---------|
| `pick_place` | Object manipulation |
| `navigate` | Robot movement |
| `sense` | Sensor readings |

Simulators are:
- Deterministic (same input → same output)
- Fast (no physics engine overhead)
- Configurable (success rates, delays)

---

## API Endpoints

| Endpoint | Purpose | Status |
|----------|---------|--------|
| `/execute` | Execute hardware action | **Implemented** |
| `/sensors` | Get sensor readings | **Planned** |
| `/status` | Hardware/simulator status | **Implemented** |

---

## Integration

Talos is a simple execution layer - it receives commands and returns results. All planning logic, capability reasoning, and world model updates happen in Sophia.

```
Sophia ──► Talos API ──► Simulator / Driver
   │                           │
   │                           ▼
   │                     Execute Action
   │                           │
   └──────────────────────────►│
         Results / Sensor Data
```

---

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `TALOS_PORT` | 57000 | API port |
| `TALOS_MODE` | simulation | `simulation` or `physical` |
| `TALOS_SIMULATOR` | deterministic | Simulator type |

---

## Key Files

| File | Purpose |
|------|---------|
| `src/talos/api.py` | FastAPI endpoints |
| `src/talos/simulators/` | Simulator implementations |
| `src/talos/drivers/` | Hardware drivers (future) |

---

## See Also

- [Architecture](Architecture)
- [Specification](Specification)
