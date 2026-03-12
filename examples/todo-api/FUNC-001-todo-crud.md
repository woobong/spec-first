# Todo CRUD Functional Specification

> **Document Version**: 1.0.0
> **Created**: 2026-03-12
> **Feature ID**: FUNC-001
> **Status**: Approved

---

## 1. Overview

| Item | Details |
|------|---------|
| Feature Name | Todo CRUD |
| Feature ID | FUNC-001 |
| Domain | Task Management |
| Priority | High |
| Dependencies | none |

### Purpose
Users can create, read, update, and delete todo items to manage their daily tasks.

### Scope
**Included:** Create, list, get, update, delete todo items
**Excluded:** User authentication, sharing, categories, attachments

---

## 2. Input

### 2.1 Create Todo - Required Fields
| Field | Type | Constraints | Description | Example |
|-------|------|-------------|-------------|---------|
| title | string | 1-200 chars, not blank | Todo title | "Buy groceries" |

### 2.2 Create Todo - Optional Fields
| Field | Type | Default | Description | Example |
|-------|------|---------|-------------|---------|
| description | string | null | Detailed description | "Milk, eggs, bread" |
| dueDate | date | null | Due date (ISO 8601) | "2026-03-15" |
| priority | string | MEDIUM | LOW, MEDIUM, HIGH | "HIGH" |

### 2.3 Validation Rules
| Field | Rule | Error Code | Error Message |
|-------|------|------------|---------------|
| title | Not blank, max 200 chars | TODO-V001 | "Title is required and must be under 200 characters" |
| priority | Must be LOW, MEDIUM, or HIGH | TODO-V002 | "Priority must be LOW, MEDIUM, or HIGH" |
| dueDate | Must be today or future | TODO-V003 | "Due date must be today or in the future" |

---

## 3. Processing Logic

### 3.1 Happy Path - Create Todo

```
1. Validate input fields
   └─ Check title not blank, priority valid, dueDate not in past

2. Create todo record
   └─ Set status = PENDING, createdAt = now

3. Return created todo with generated ID
```

### 3.2 Business Rules

| Rule ID | Description | On Violation |
|---------|-------------|--------------|
| BR-001 | Title must be unique per user (case-insensitive) | Error TODO-D001 |
| BR-002 | Completed todos cannot be updated (except to reopen) | Error TODO-A001 |
| BR-003 | Maximum 100 active (non-completed) todos per user | Error TODO-A002 |

### 3.3 State Transitions

```
PENDING ─(complete)─> COMPLETED
PENDING ─(delete)───> (deleted)
COMPLETED ─(reopen)─> PENDING
COMPLETED ─(delete)─> (deleted)
```

---

## 4. Exception Flows

| Scenario | Condition | Handling | Error Code |
|----------|-----------|----------|------------|
| Duplicate title | Same title exists | Return 409 | TODO-D001 |
| Todo not found | Invalid ID | Return 404 | TODO-N001 |
| Update completed todo | Status is COMPLETED | Return 400 | TODO-A001 |
| Active todo limit | 100+ active todos | Return 400 | TODO-A002 |

### Error Code Definitions

| Error Code | HTTP Status | Message |
|------------|-------------|---------|
| TODO-V001 | 400 | Title is required and must be under 200 characters |
| TODO-V002 | 400 | Priority must be LOW, MEDIUM, or HIGH |
| TODO-V003 | 400 | Due date must be today or in the future |
| TODO-D001 | 409 | A todo with this title already exists |
| TODO-N001 | 404 | Todo not found |
| TODO-A001 | 400 | Completed todos cannot be updated |
| TODO-A002 | 400 | Maximum active todo limit reached (100) |

---

## 5. Output

### Success Response (Create)
```json
{
  "success": true,
  "data": {
    "id": "todo-abc123",
    "title": "Buy groceries",
    "description": "Milk, eggs, bread",
    "status": "PENDING",
    "priority": "HIGH",
    "dueDate": "2026-03-15",
    "createdAt": "2026-03-12T10:00:00Z",
    "updatedAt": "2026-03-12T10:00:00Z"
  }
}
```

### Success Response (List)
```json
{
  "success": true,
  "data": {
    "items": [...],
    "meta": {
      "page": 1,
      "size": 20,
      "totalCount": 45,
      "totalPages": 3
    }
  }
}
```

---

## 6. Non-Functional Requirements

| Item | Requirement |
|------|-------------|
| Response Time | under 200ms |
| Throughput | 100 TPS |

---

## 7. Related Documents

| Type | Name |
|------|------|
| API Spec | api-todos.yaml |
| ERD | erd.sql |
| Test Cases | test-cases.md |
| Dependency Graph | dependency-graph.md |
