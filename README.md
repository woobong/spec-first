# Spec First

**Write specs before code. Use specs as AI behavioral constraints.**

If TDD is "tests first", Spec First is "specs first". Constrain your AI with "don't deviate from this spec" and hallucination drops dramatically.

## The Problem

When you ask AI to build features, it:
- **Hallucinate** API structures that don't match your design
- **Deviate** from requirements as implementation gets complex
- **Forget** constraints when documents are too large
- **Lose sync** when specs change mid-development

## The Solution

Spec First provides a **4-Phase workflow** that turns your requirements into structured documents, then uses those documents as **hard constraints** for AI implementation.

```
Phase 1: The "What"      → Glossary + FUNC Splitting + Dependency Graph + Specs
Phase 2: The "Contract"   → API Spec (OpenAPI) + ERD (DDL) + Architecture
Phase 3: The "Logic"      → Sequence Diagrams + Test Cases (GWT)
Phase 4: The "TODO"       → Checklists (Spec + Implementation)
```

### Core Pattern: Contract as Constraint

```markdown
## AI Task Instructions

### Absolute Constraints (must not violate)
1. API Spec: api-spec.yaml ← follow this interface exactly
2. Test Cases: test-cases.md ← all cases must pass
3. ERD: erd.sql ← do not modify table structure

### Reference Documents
- Functional Spec: FUNC-001.md
- Checklist: impl-checklist.md (follow in order, check each item)
```

## Key Features

### Dependency-Based FUNC Splitting
Split features into independently delegable units with explicit dependency graphs. Enables parallel AI work and prevents cross-feature hallucination.

```
FUNC-001: User CRUD          (deps: none)       ┐
FUNC-003: Product CRUD       (deps: none)       ┤ Round 1 (parallel)
FUNC-002: Auth               (deps: FUNC-001)   ┐
FUNC-004: Order Creation     (deps: 001, 003)   ┤ Round 2 (parallel)
FUNC-005: Payment            (deps: FUNC-004)   ┘ Round 3
```

### Spec Changelog (Anti-Desync)
When specs change mid-development, don't rewrite — append to a changelog. AI reads "original + changelog" to determine the current valid spec.

```markdown
## CHANGE-001 (2026-03-12)
- **Target**: api-orders.yaml
- **Change**: Add optional `couponId` field to POST /orders
- **Reason**: Discount promotion feature
- **Impact**: Backward compatible
```

### Document Splitting (Anti-Hallucination)
Large documents cause AI to ignore or hallucinate. Split thresholds:

| Document | Split When |
|----------|-----------|
| Functional Spec | 3+ features |
| API Spec | 10+ endpoints |
| Test Cases | 20+ cases |
| ERD | 10+ tables |

### Scale Guide
Not every feature needs all 4 phases:

| Scale | Phases | Example |
|-------|--------|---------|
| Small (1-2h) | Phase 2 only | Simple CRUD API |
| Medium (1-2d) | Phase 1 + 2 + 3 | Payment, auth system |
| Large (1w+) | All Phases | New domain service |

## Installation

### Via Marketplace (Recommended)

Add the marketplace and install the plugin:

```shell
# Add marketplace
/plugin marketplace add woobong/spec-first

# Install plugin
/plugin install spec-first@spec-first-marketplace
```

### Via Direct Plugin Install

```shell
# Install directly from GitHub
/plugin install-from-github woobong/spec-first
```

### Manual Install

```bash
# Clone and copy to skills directory
git clone https://github.com/woobong/spec-first.git
cp -r spec-first/skills/spec-first ~/.claude/skills/spec-first
cp -r spec-first/templates ~/.claude/skills/spec-first/templates
```

Then use in Claude Code:
```
/spec-first
```

### Without Claude Code

The templates work with any AI coding tool (Cursor, Copilot, etc.):

1. Copy `templates/` to your project
2. Follow the 4-Phase workflow in `skills/spec-first/SKILL.md`
3. Use the completed specs as constraints in your AI prompts

## Templates

| Template | Purpose |
|----------|---------|
| `functional-spec.md` | Feature specification with inputs/outputs/rules |
| `openapi.yaml` | OpenAPI 3.0 API specification |
| `test-cases.md` | Given-When-Then test cases |
| `spec-checklist.md` | Track spec document completion |
| `impl-checklist.md` | AI implementation tracking with checkpoints |
| `changelog.md` | Track spec changes without rewriting |

## Example

See [`examples/todo-api/`](examples/todo-api/) for a complete spec set:

```
examples/todo-api/
├── FUNC-001-todo-crud.md    # Functional spec
├── api-todos.yaml           # OpenAPI spec
├── erd.sql                  # Database schema
├── test-cases.md            # Test cases (GWT)
├── dependency-graph.md      # FUNC dependencies
└── checklist.md             # Spec completion checklist
```

## Project Structure

```
spec-first/
├── .claude-plugin/          # Plugin & marketplace config
│   ├── plugin.json          # Plugin manifest
│   └── marketplace.json     # Marketplace catalog
├── skills/spec-first/       # Claude Code skill
│   ├── SKILL.md             # Main skill document
│   └── reference.md         # Detailed patterns & examples
├── templates/               # Ready-to-use templates
├── examples/                # Complete example (Todo API)
└── docs/                    # Additional documentation
```

## Contributing

Contributions are welcome! Please open an issue or submit a PR.

## License

[MIT](LICENSE)

---

[한국어 README](README.ko.md)
