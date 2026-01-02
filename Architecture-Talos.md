# Talos Architecture

Talos is the hardware abstraction layer - manages capabilities, sensors, and actuators.

**Repository:** [talos](https://github.com/c-daly/talos)
**Port:** 58000

---

## Role

Talos abstracts hardware interactions:
- Capability registry (available actions)
- Sensor data collection
- Actuator command dispatch
- Simulation mode for testing

**Key principle:** Same API whether simulated or physical hardware.

---

## Capability Model

Capabilities are actions Sophia can plan with:

```python
{
    "capability_id": "capability-talos-pick",
    "name": "pick",
    "parameters": {
        "target": "entity_id",
        "approach": "top|side|front"
    },
    "preconditions": [
        "gripper_available",
        "target_in_reach"
    ],
    "effects": [
        "target_grasped"
    ]
}
```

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
| `/capabilities` | List available capabilities | **Implemented** |
| `/execute` | Run a capability | **Implemented** |
| `/sensors` | Get sensor readings | **Planned** |
| `/status` | Hardware/simulator status | **Implemented** |

---

## Integration

```
Sophia Executor ──► Talos API ──► Simulator / Driver
                                        │
                                        ▼
                                  World State Update
                                        │
                                        ▼
                                  HCG State Node
```

---

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `TALOS_PORT` | 58000 | API port |
| `TALOS_MODE` | simulation | `simulation` or `physical` |
| `TALOS_SIMULATOR` | deterministic | Simulator type |

---

## Key Files

| File | Purpose |
|------|---------|
| `src/talos/api.py` | FastAPI endpoints |
| `src/talos/capability_registry.py` | Capability management |
| `src/talos/simulators/` | Simulator implementations |
| `src/talos/drivers/` | Hardware drivers (future) |

---

## See Also

- [Architecture](Architecture)
- [Specification](Specification)
