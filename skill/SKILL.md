---
name: spec-first
description: Use when delegating new feature development, API additions, or complex business logic to AI. Prevents AI hallucination by using spec documents as behavioral constraints. Use when AI implementation keeps deviating from requirements, or when systematic spec documents are needed before coding.
---

# Spec First

## Overview

**Write specs before code, then use those specs as behavioral constraints for AI.**

If TDD is "tests first", Spec First is "specs first". When you constrain AI with "don't deviate from this spec", hallucination drops dramatically.

## When to Use

```dot
digraph spec_decision {
  "Delegating to AI?" [shape=diamond];
  "Complex feature or API?" [shape=diamond];
  "Existing spec docs?" [shape=diamond];
  "Use Spec First" [shape=box, style=filled];
  "Skip" [shape=box];
  "Existing docs sufficient" [shape=box];

  "Delegating to AI?" -> "Complex feature or API?" [label="yes"];
  "Delegating to AI?" -> "Skip" [label="no"];
  "Complex feature or API?" -> "Existing spec docs?" [label="yes"];
  "Complex feature or API?" -> "Skip" [label="no, trivial change"];
  "Existing spec docs?" -> "Existing docs sufficient" [label="yes"];
  "Existing spec docs?" -> "Use Spec First" [label="no"];
}
```

**Use:**
- Delegating new feature development to AI
- Adding/modifying APIs
- AI implementation keeps deviating from requirements
- Before implementing complex business logic

**Skip:**
- Simple bug fixes with clear root cause
- Trivial changes like adding a single field
- UI text/color fine-tuning
- Prototypes/PoC (rapid validation)
- Simple features in projects where CLAUDE.md already defines architecture well

## 4-Phase Workflow

```
Phase 1: The "What"      → Glossary + FUNC Splitting + Dependency Graph + Functional Specs
Phase 2: The "Contract"   → API Spec (OpenAPI) + ERD (DDL) + Architecture
Phase 3: The "Logic"      → Sequence Diagrams + Test Cases (GWT)
Phase 4: The "TODO"       → Spec Checklist + Implementation Checklist
```

**Scale guide:**

| Scale | Recommended Phases | Example |
|-------|-------------------|---------|
| Small (1-2h) | Phase 2 only | Simple CRUD API |
| Medium (1-2d) | Phase 1 + 2 + 3 | Payment integration, auth system |
| Large (1w+) | All Phases | New domain service |

Suggest the next Phase after each Phase completion.

## Core Pattern: Contract as Constraint

**Key idea:** Use the OpenAPI spec from Phase 2 as AI's "absolute rule".

```markdown
## AI Task Instructions

### Absolute Constraints (must not violate)
1. API Spec: api-spec.yaml ← follow this interface exactly
2. Test Cases: test-cases.md ← all cases must pass
3. ERD: erd.sql ← do not modify table structure

### Reference Documents
- Functional Spec: FUNC-001.md
- Checklist: checklist.md (follow in order)
```

**TDD-style variant:**
```markdown
Write code that passes all these test cases:
- TC-001: Normal order creation
- TC-002: Error on insufficient stock
- TC-003: Prevent duplicate orders
```

## FUNC Splitting Guide (Dependency-Based)

When features are numerous and complex, proper FUNC splitting is critical for AI delegation.

### Principles

1. **One FUNC = one independently delegable unit** — AI should complete it without referencing other FUNCs
2. **No cross-FUNC dependencies for implementation** — if another FUNC's code is needed, declare it as a dependency
3. **Dependencies are explicit** — dependent FUNCs must be completed first

### Splitting Checklist

- Can AI implement this FUNC by reading only its spec? → If NO, split further or add dependency
- Does this FUNC need another FUNC's code? → If YES, add dependency
- Does this FUNC have 5+ API endpoints? → If YES, consider further splitting

### Dependency Graph (Phase 1 Output)

Create a dependency graph as part of Phase 1 deliverables:

```markdown
## Dependency Graph

FUNC-001: User CRUD          (dependencies: none)
FUNC-002: Auth                (dependencies: FUNC-001)
FUNC-003: Product CRUD        (dependencies: none)
FUNC-004: Order Creation      (dependencies: FUNC-001, FUNC-003)
FUNC-005: Payment Integration (dependencies: FUNC-004)

## Implementation Order (Topological Sort)
Round 1 (parallelizable): FUNC-001, FUNC-003
Round 2 (parallelizable): FUNC-002, FUNC-004
Round 3:                   FUNC-005
```

When delegating to AI, provide only the target FUNC spec + specs of its dependencies.

## Spec Changelog (Anti-Desync)

When specs change mid-development, **don't rewrite the original doc**. Append changes to a changelog instead.

### Why
- Rewriting large spec docs wastes tokens and risks introducing errors
- AI reads "original spec + changelog" to determine the currently valid spec
- Changelog entries are small and precise — less hallucination risk

### How

```markdown
# [Feature] Spec Changelog

## CHANGE-002 (YYYY-MM-DD)
- **Target**: [document name]
- **Change**: [what changed]
- **Reason**: [why]
- **Impact**: [affected scope]

## CHANGE-001 (YYYY-MM-DD)
- **Target**: [document name]
- **Change**: [what changed]
- **Reason**: [why]
- **Impact**: [affected scope]
```

### AI Instruction Pattern with Changelog

```markdown
### Absolute Constraints
1. Original spec: api-orders.yaml
2. Changelog: changelog.md ← overrides original when conflicting
3. Test cases: test-cases.md
```

### Rules
- Changelog entries are reverse chronological (newest first)
- Each entry specifies: target document, change, reason, impact
- On conflict: changelog takes precedence over original
- User can merge changelog into original via LLM when ready

## Document Splitting (Anti-Hallucination)

Large documents cause AI to ignore or hallucinate. Split thresholds:

| Document Type | Split Trigger | Filename Pattern |
|--------------|---------------|------------------|
| Functional Spec | 3+ features | `FUNC-{number}-{name}.md` |
| API Spec | 10+ endpoints | `api-{resource}.yaml` |
| Test Cases | 20+ cases | `tc-{feature}.md` |
| ERD | 10+ tables | `erd-{domain}.sql` |

## Output Structure

```
{project}-docs/
├── phase1-requirements/
│   ├── glossary.md
│   ├── dependency-graph.md
│   ├── FUNC-001-{name}.md
│   └── FUNC-002-{name}.md
├── phase2-design/
│   ├── api-{resource}.yaml
│   ├── erd.sql
│   └── architecture.md
├── phase3-validation/
│   ├── seq-{flow}.mermaid
│   └── test-cases.md
├── phase4-checklist/
│   ├── spec-checklist.md
│   └── impl-checklist.md
└── changelog.md
```

## Quick Reference

**Before starting:**
1. Project/feature name
2. Required Phases (all or selected)
3. Tech stack (language, framework, DB)
4. Existing docs/code

**Recommended document order:**
Glossary → FUNC Splitting + Dependency Graph → Functional Specs → API Spec → ERD → Sequence Diagrams → Test Cases → Checklists

**Templates:** Ready-to-use templates in `templates/` directory
- `functional-spec.md` — Functional specification
- `openapi.yaml` — OpenAPI 3.0 API spec
- `test-cases.md` — Given-When-Then test cases
- `spec-checklist.md` — Spec completion checklist
- `impl-checklist.md` — Implementation checklist (AI task tracking)
- `changelog.md` — Spec changelog

**Detailed patterns & examples:** See `reference.md`

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| AI ignores the spec | Split docs smaller + explicitly state "do not deviate from this spec" |
| Terminology inconsistency across docs | Write glossary first, reference consistently |
| Requesting all docs at once | Request Phase by Phase |
| Applying all Phases to every feature | Use the scale guide — simple features need Phase 2 only |
| Spec docs become outdated mid-development | Use changelog instead of rewriting original docs |
| FUNC too large for AI to handle | Apply dependency-based splitting, check if AI can implement independently |
