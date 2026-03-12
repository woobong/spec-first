# [Feature Name] Functional Specification

> **Document Version**: 1.0.0
> **Created**: YYYY-MM-DD
> **Author**: [name]
> **Status**: Draft | Review | Approved

---

## 1. Overview

### 1.1 Feature Info
| Item | Details |
|------|---------|
| Feature Name | [feature name] |
| Feature ID | FUNC-[number] |
| Domain | [payment, user, order, etc.] |
| Priority | High / Medium / Low |
| Dependencies | [FUNC-xxx, FUNC-yyy or none] |

### 1.2 Purpose
[1-2 sentences describing the problem this feature solves and its business value]

### 1.3 Scope
**Included:**
- [included feature 1]
- [included feature 2]

**Excluded:**
- [excluded feature 1]
- [excluded feature 2]

---

## 2. Input

### 2.1 Required Fields
| Field | Type | Constraints | Description | Example |
|-------|------|-------------|-------------|---------|
| | | | | |

### 2.2 Optional Fields
| Field | Type | Default | Description | Example |
|-------|------|---------|-------------|---------|
| | | | | |

### 2.3 Validation Rules
| Field | Rule | Error Code | Error Message |
|-------|------|------------|---------------|
| | | | |

---

## 3. Processing Logic

### 3.1 Happy Path

```
1. [Precondition check]
   └─ [details]

2. [Execute business logic]
   └─ [details]

3. [Save/return result]
   └─ [details]
```

### 3.2 Business Rules

| Rule ID | Description | On Violation |
|---------|-------------|--------------|
| BR-001 | [rule description] | [error / ignore / log] |
| BR-002 | [rule description] | [error / ignore / log] |

### 3.3 State Transitions (if applicable)

```
[Initial State] ─(event)─> [Next State]
```

---

## 4. Exception Flows (Edge Cases)

### 4.1 Exception List

| Scenario | Condition | Handling | Error Code |
|----------|-----------|----------|------------|
| [scenario 1] | [condition] | [handling] | ERR-001 |
| [scenario 2] | [condition] | [handling] | ERR-002 |

### 4.2 Error Code Definitions

| Error Code | HTTP Status | Message | User Action |
|------------|-------------|---------|-------------|
| ERR-001 | 400 | [message] | [action] |
| ERR-002 | 404 | [message] | [action] |

---

## 5. Output

### 5.1 Success Response

```json
{
  "success": true,
  "data": {
    // response data structure
  }
}
```

### 5.2 Error Response

```json
{
  "success": false,
  "error": {
    "code": "ERR-001",
    "message": "Error message",
    "details": []
  }
}
```

### 5.3 Response Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| | | | |

---

## 6. Non-Functional Requirements

### 6.1 Performance
| Item | Requirement |
|------|-------------|
| Response Time | under [X]ms |
| Throughput | [X] TPS |
| Timeout | [X] seconds |

### 6.2 Security
| Item | Requirement |
|------|-------------|
| Authentication | [auth method] |
| Authorization | [required role] |
| Data Encryption | [encryption target] |

---

## 7. Dependencies

### 7.1 External Systems
| System | Purpose | Integration | On Failure |
|--------|---------|-------------|------------|
| | | | |

### 7.2 Internal Services
| Service | Purpose | Call Method |
|---------|---------|-------------|
| | | |

---

## 8. Related Documents

| Type | Name | Link |
|------|------|------|
| API Spec | | |
| ERD | | |
| Sequence Diagram | | |
| Test Cases | | |

---

## 9. Change History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | YYYY-MM-DD | [name] | Initial creation |
