# Spec First - Reference Guide

## Phase 1: Requirements Deep Dive

### Functional Spec Quality Checklist

- **Completeness**: All inputs/outputs defined, normal/exception flows described
- **Clarity**: No ambiguous expressions ("fast" → "under 200ms"), specific numbers provided
- **Testability**: Each requirement is testable, success/failure criteria are clear

### Glossary Tips

| Term | Definition | Correct Usage | Incorrect Usage |
|------|-----------|---------------|-----------------|
| Order | A transaction unit created by a user to purchase products | "Create an order" | "Make an ord" |

Unify variable names based on glossary: `order_id` (O), `ord_id` (X)

### FUNC Splitting Patterns

**Pattern 1: Domain Entity Based**
```
FUNC-001: User CRUD           (deps: none)
FUNC-002: Product CRUD        (deps: none)
FUNC-003: Order Management    (deps: FUNC-001, FUNC-002)
```

**Pattern 2: User Flow Based**
```
FUNC-001: Sign Up             (deps: none)
FUNC-002: Email Verification  (deps: FUNC-001)
FUNC-003: Login + JWT         (deps: FUNC-001)
FUNC-004: Password Reset      (deps: FUNC-001)
```

**Pattern 3: Layered (for complex single feature)**
```
FUNC-001: Payment Entity + Repository  (deps: none)
FUNC-002: Payment Service Logic        (deps: FUNC-001)
FUNC-003: Payment API + Webhook        (deps: FUNC-002)
```

### Dependency Graph Best Practices

1. **Draw the graph before writing any FUNC spec** — it reveals hidden dependencies
2. **Maximize parallelizable rounds** — restructure FUNCs to reduce dependency chains
3. **Keep dependency depth shallow** — if Round 5+ exists, consider merging or restructuring
4. **Each FUNC should have at most 2-3 dependencies** — more suggests it needs splitting

**Anti-pattern:**
```
FUNC-005 → FUNC-004 → FUNC-003 → FUNC-002 → FUNC-001
```
This linear chain prevents any parallelization. Restructure to create independent branches.

---

## Phase 2: Design Patterns

### Standard Response Structure

```yaml
components:
  schemas:
    SuccessResponse:
      type: object
      properties:
        success: { type: boolean, example: true }
        data: { type: object }
        meta: { $ref: '#/components/schemas/Meta' }
    ErrorResponse:
      type: object
      required: [success, error]
      properties:
        success: { type: boolean, example: false }
        error:
          type: object
          required: [code, message]
          properties:
            code: { type: string }
            message: { type: string }
            details: { type: array, items: { type: object } }
    Meta:
      type: object
      properties:
        page: { type: integer }
        size: { type: integer }
        totalCount: { type: integer }
        totalPages: { type: integer }
```

### Error Code System

```
Format: [DOMAIN]-[ERROR_TYPE][NUMBER]

Domains: AUTH, USER, ORD, PAY, PRD
Error Types: V(Validation), N(NotFound), D(Duplicate), A(Authorization), S(System)

Examples: AUTH-V001 (invalid email format), ORD-N001 (order not found), PAY-D001 (duplicate payment)
```

### ERD Required Column Pattern

```sql
CREATE TABLE template (
    id          BIGINT PRIMARY KEY AUTO_INCREMENT,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by  VARCHAR(100),
    updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    updated_by  VARCHAR(100),
    deleted_at  TIMESTAMP NULL,           -- Soft Delete
    is_deleted  BOOLEAN DEFAULT FALSE,
    version     INT DEFAULT 0             -- Optimistic Lock
);
```

---

## Phase 3: Validation Patterns

### Sequence Diagram - Auth + API Call

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant GW as API Gateway
    participant Auth as Auth Service
    participant API as API Server
    participant DB as Database

    C->>+GW: Request + Bearer Token
    GW->>+Auth: Validate Token
    alt Token Invalid
        Auth-->>GW: 401 Unauthorized
        GW-->>C: 401 Unauthorized
    else Token Valid
        Auth-->>-GW: User Info
        GW->>+API: Request + User Context
        API->>+DB: Query
        DB-->>-API: Result
        API-->>-GW: Response
        GW-->>-C: Response
    end
```

### Sequence Diagram - Saga Pattern (Distributed Transaction)

```mermaid
sequenceDiagram
    autonumber
    participant OS as Order Service
    participant PS as Payment Service
    participant IS as Inventory Service

    OS->>OS: Create Order (PENDING)
    OS->>+PS: Process Payment
    alt Payment Success
        PS-->>-OS: Completed
        OS->>+IS: Reserve Inventory
        alt Available
            IS-->>-OS: Reserved
            OS->>OS: Order CONFIRMED
        else Unavailable
            IS-->>OS: Out of Stock
            OS->>PS: Refund
            OS->>OS: Order CANCELLED
        end
    else Payment Failed
        PS-->>OS: Failed
        OS->>OS: Order FAILED
    end
```

### Mermaid Cheat Sheet

| Syntax | Purpose |
|--------|---------|
| `A->>B: msg` | Synchronous request |
| `A-->>B: msg` | Asynchronous response |
| `alt/else/end` | Conditional branch |
| `opt/end` | Optional execution |
| `loop/end` | Loop |
| `Note over A,B: text` | Annotation |

---

## AI Instruction Patterns

### Pattern 1: Constraint-Based (Recommended)

```markdown
## AI Task Instructions

### Absolute Constraints (must not violate)
1. Follow api-orders.yaml endpoints and request/response structure exactly
2. Do not modify erd-orders.sql table structure
3. All test cases in tc-orders.md must pass

### Pre-submission Checklist
- [ ] API spec compliance verified
- [ ] All tests passing
```

### Pattern 2: Incremental Implementation

```markdown
### Step 1: Data Layer
- Reference: erd-orders.sql → Entity, Repository
- Tests after completion: TC-U001 ~ TC-U005

### Step 2: Service Layer
- Reference: FUNC-001.md → Service, UseCase
- Tests after completion: TC-U006 ~ TC-U010

### Step 3: API Layer
- Reference: api-orders.yaml → Controller, DTO
- Tests after completion: TC-I001 ~ TC-I010

Notify me after each step is complete.
```

### Pattern 3: With Changelog

```markdown
### Absolute Constraints
1. Original spec: api-orders.yaml
2. Changelog: changelog.md ← overrides original when conflicting
3. Test cases: test-cases.md

### Rules
- Read the original spec first
- Then read the changelog for any modifications
- If a changelog entry conflicts with the original, follow the changelog
- Implement based on the combined understanding
```

---

## Changelog Patterns

### When to Use Changelog vs Rewrite

| Situation | Action |
|-----------|--------|
| Minor field addition | Changelog entry |
| Business rule value change | Changelog entry |
| New endpoint to existing API | Changelog entry |
| Fundamental architecture change | Rewrite original + reset changelog |
| 5+ changelog entries on same document | Consider merging into original |

### Changelog Entry Examples

**Adding a field:**
```markdown
## CHANGE-001 (2025-03-12)
- **Target**: api-orders.yaml, FUNC-001-order-crud.md
- **Change**: Add optional `couponId` field to POST /orders request body
- **Reason**: Discount promotion feature
- **Impact**: Backward compatible, no breaking changes
```

**Changing business rule:**
```markdown
## CHANGE-002 (2025-03-15)
- **Target**: FUNC-001-order-crud.md (Business Rule BR-003)
- **Change**: Minimum order amount changed from $100 to $50
- **Reason**: Business policy update
- **Impact**: Update validation logic, update TC-U004 expected values
```

---

## Integration Example: Payment System

**Document structure:**
```
payment-docs/
├── phase1-requirements/
│   ├── glossary.md
│   ├── dependency-graph.md
│   ├── FUNC-001-payment-card.md
│   └── FUNC-002-refund.md
├── phase2-design/
│   ├── api-payments.yaml
│   ├── erd-payments.sql
│   └── architecture.md
├── phase3-validation/
│   ├── seq-payment-card.mermaid
│   ├── seq-refund.mermaid
│   └── test-cases.md
├── phase4-checklist/
│   ├── spec-checklist.md
│   └── impl-checklist.md
└── changelog.md
```

**AI instruction order:**
1. `glossary.md` → Understand terminology
2. `dependency-graph.md` → Understand FUNC relationships and implementation order
3. `FUNC-001.md` → Understand feature requirements
4. `api-payments.yaml` → API implementation (constraint)
5. `erd-payments.sql` → DB implementation (constraint)
6. `test-cases.md` → Test-driven implementation
7. `changelog.md` → Apply any spec modifications
8. `impl-checklist.md` → Step-by-step execution with checkpoints
