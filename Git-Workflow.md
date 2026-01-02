# Git Workflow

Git conventions for LOGOS.

## Branch Strategy

**Rule:** Never work directly on `main`. All changes require feature branch + PR.

### Branch Naming

```
{kind}/{repo}{issue-number}-{short-kebab}
```

Examples:
```
feature/logos420-testing-standards
fix/sophia88-cwm-state-sync
docs/hermes15-api-documentation
```

### Branch Kinds

| Kind | Use For |
|------|---------|
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `docs/` | Documentation only |
| `chore/` | Dependencies, CI, tooling |
| `refactor/` | Code restructuring |

## Commit Conventions

### Format

```
{type}: {short description}

{optional body}

{optional footer with issue refs}
```

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `refactor` | Code restructuring |
| `test` | Test changes |
| `chore` | Dependencies, CI |

### Example

```
feat: add retry logic to HCG client

Implements exponential backoff for Neo4j connection failures.

Closes #420
```

## Pull Requests

### Title Format

```
[{repo}] {Short imperative description}
```

### PR Body

```markdown
## Summary
Brief description.

Closes #420

## Changes
- Added `docs/TESTING_STANDARDS.md`
- Updated cross-references

## Testing
- `./scripts/run_tests.sh unit` - pass
- `poetry run ruff check .` - pass
```

### Checklist

- [ ] Branch up to date with `main`
- [ ] All tests pass
- [ ] Linting passes (`ruff check .`)
- [ ] Issue linked (`Closes #N`)

## Cross-Repository Changes

LOGOS repos share contracts. Multi-repo changes need coordination.

### Workflow

1. Create tracking issue in logos
2. Create branches in each repo (consistent naming)
3. Merge logos first (contracts are upstream)
4. Link downstream PRs (`Part of c-daly/logos#420`)
5. Close tracking issue after all merge

### Repo Dependencies

```
logos (contracts) --> sophia, hermes, talos, apollo
```

## Quick Reference

```bash
# Start work
git checkout main && git pull
git checkout -b feature/logos420-my-feature

# Work and commit
git add . && git commit -m "feat: add my feature"

# Push and create PR
git push -u origin feature/logos420-my-feature
```

### Before Pushing

```bash
./scripts/run_tests.sh unit
poetry run ruff check .
poetry run mypy src/
```

## Versioning

Semantic versioning: `MAJOR.MINOR.PATCH`

- MAJOR - Breaking changes
- MINOR - New features (backward compatible)
- PATCH - Bug fixes
