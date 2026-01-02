# Issue and PR Templates

Templates for creating issues and pull requests in LOGOS repositories.

All templates are defined in `logos/.github/`.

---

## Issue Templates

### By Component

| Template | Use For | Title Prefix | Workstream |
|----------|---------|--------------|------------|
| `sophia-task.yml` | Cognitive core (Orchestrator, CWM, Planner) | `[Sophia]` | Workstream B |
| `hermes-task.yml` | Language services (STT, TTS, NLP, embeddings) | `[Hermes]` | Workstream C |
| `talos-task.yml` | Hardware abstraction (sensors, actuators, simulators) | `[Talos]` | Workstream B |
| `apollo-task.yml` | UI/client (CLI, web dashboard) | `[Apollo]` | Workstream C |
| `logos-task.yml` | Meta-repo (contracts, ontology, SDKs, shared tooling) | `[LOGOS]` | Workstream A |

### By Type

| Template | Use For | Title Prefix |
|----------|---------|--------------|
| `research-task.yml` | Research/investigation | `[Research]` |
| `documentation-task.yml` | Docs updates | `[Docs]` |

### Required Fields

All issue templates require:

| Field | Description |
|-------|-------------|
| Priority | `priority:high`, `priority:medium`, `priority:low` |
| Task Description | Detailed description of what needs to be done |

### Optional Fields

| Field | Description |
|-------|-------------|
| Workstream | Associated workstream (A, B, C) |
| Dependencies | Tasks or components this depends on |
| Acceptance Criteria | What defines completion |

---

## Pull Request Template

Location: `logos/.github/PULL_REQUEST_TEMPLATE.md`

### Title Format

```
[area] Short summary (#<issue>)
```

### Required Sections

```markdown
## Summary
Brief description of the change and why it is needed.

## Related Issue
Closes #<issue-number>

## Changes
- Files / modules changed

## How to run / test locally
Include exact commands (copyable)

## Checklist (required)
- [ ] Linked the related issue
- [ ] Tests added or updated
- [ ] Linting/formatting run
- [ ] Type checks passed
- [ ] Documentation updated
- [ ] CI is passing
```

---

## Labels

### Component Labels

| Label | Color | Description |
|-------|-------|-------------|
| `component:sophia` | Green | Cognitive core |
| `component:hermes` | Blue | Language utility |
| `component:talos` | Yellow | Hardware abstraction |
| `component:apollo` | Red | UI/client |
| `component:logos` | Gray | Meta-repo |
| `component:infrastructure` | Purple | HCG, ontology, CI/CD |

### Priority Labels

| Label | Color | Use When |
|-------|-------|----------|
| `priority:high` | Red | Critical for current phase |
| `priority:medium` | Orange | Important but not blocking |
| `priority:low` | Yellow | Nice to have |

### Type Labels

| Label | Description |
|-------|-------------|
| `type:feature` | New feature or capability |
| `type:bug` | Bug fix |
| `type:research` | Research/investigation |
| `type:documentation` | Documentation |
| `type:refactor` | Code refactoring |
| `type:testing` | Test creation/improvement |

### Domain Labels

| Label | Description |
|-------|-------------|
| `domain:hcg` | Hybrid Cognitive Graph |
| `domain:planner` | Planning/execution logic |
| `domain:diagnostics` | Observability, metrics |

### Surface Labels

| Label | Description |
|-------|-------------|
| `surface:cli` | CLI experience |
| `surface:browser` | Browser UI |
| `surface:llm` | LLM integration |

### Status Labels

| Label | Description |
|-------|-------------|
| `status:blocked` | Blocked by dependencies |
| `status:in-progress` | Currently being worked on |
| `status:review` | Ready for review |
| `status:on-hold` | Temporarily paused |

---

## Creating an Issue

1. Go to repository → Issues → New Issue
2. Select appropriate template
3. Fill in required fields
4. Add relevant labels
5. Assign to yourself if working on it

## Creating a PR

1. Create feature branch (see [Git Workflow](Git-Workflow))
2. Push changes
3. Create PR using template
4. Fill in all sections
5. Complete checklist
6. Request review

---

## Files

| File | Purpose |
|------|---------|
| `ISSUE_TEMPLATE/*.yml` | Issue form templates |
| `PULL_REQUEST_TEMPLATE.md` | PR template |
| `labels.yml` | Label definitions |

---

## See Also

- [Git Workflow](Git-Workflow)
- [Testing Standards](Testing-Standards)
