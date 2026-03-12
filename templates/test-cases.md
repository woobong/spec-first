# [Feature Name] Test Cases

> **Feature ID**: FUNC-[number]
> **Created**: YYYY-MM-DD
> **Author**: [name]
> **Coverage Target**: 80%

---

## Overview

| Item | Details |
|------|---------|
| Test Target | [feature/module name] |
| Test Scope | Unit / Integration / E2E |
| Prerequisites | [test environment, data, etc.] |

---

## Unit Tests

### TC-U001: [Normal] [test scenario name]

**Target**: `[ClassName].[methodName]()`

#### Given (Preconditions)
- [condition 1]
- [condition 2]

#### When (Action)
```
[action to execute]
```

#### Then (Expected Result)
- [expected result 1]
- [expected result 2]

---

### TC-U002: [Exception] [test scenario name]

**Target**: `[ClassName].[methodName]()`

#### Given
- [precondition]

#### When
```
[action to execute]
```

#### Then
- [expected exception/error]
- [expected error code]
- [side effects check - e.g., no data changed]

---

## Integration Tests

### TC-I001: [API] POST /api/v1/resources - Success

**Type**: API Integration Test

#### Given
- Authenticated user (Bearer Token)
- Valid input data

#### When
```http
POST /api/v1/resources
Authorization: Bearer {valid_token}
Content-Type: application/json

{
  "field": "value"
}
```

#### Then

**Response:**
- Status: `201 Created`

**Body:**
```json
{
  "success": true,
  "data": {
    "id": "generated-id",
    "field": "value"
  }
}
```

**Side Effects:**
- DB: record created in `resources` table
- Event: `ResourceCreated` event published (if applicable)

---

### TC-I002: [API] POST /api/v1/resources - Auth Failure

#### Given
- No auth token or expired token

#### When
```http
POST /api/v1/resources
Content-Type: application/json

{...}
```

#### Then
- Status: `401 Unauthorized`
- Error Code: `AUTH-001`

---

### TC-I003: [API] POST /api/v1/resources - Validation Error

#### Given
- Authenticated user
- Invalid input (e.g., required field missing)

#### When
```http
POST /api/v1/resources
Authorization: Bearer {valid_token}

{
  "field": ""
}
```

#### Then
- Status: `400 Bad Request`
- Error Code: `VAL-001`
- Details: `[{ "field": "field", "message": "field is required" }]`

---

## Boundary Tests

| Field | Min Value | Max Value | Null | Empty | Special Chars |
|-------|-----------|-----------|------|-------|---------------|
| name | TC-B001 (1 char) | TC-B002 (100 chars) | TC-B003 | TC-B004 | TC-B005 |

---

## State Transition Tests (if applicable)

| Current State | Event | Next State | Test ID |
|--------------|-------|------------|---------|
| PENDING | success | COMPLETED | TC-S001 |
| PENDING | failure | FAILED | TC-S002 |
| PENDING | cancel | CANCELLED | TC-S003 |

---

## Test Checklist

### Unit Tests
- [ ] TC-U001: Normal creation
- [ ] TC-U002: Exception handling

### Integration Tests
- [ ] TC-I001: API success
- [ ] TC-I002: Auth failure
- [ ] TC-I003: Validation error

### Boundary Tests
- [ ] TC-B001 ~ TC-B005

### State Transition Tests
- [ ] TC-S001 ~ TC-S003

---

## Test Results Summary

| Type | Total | Pass | Fail | Skip | Coverage |
|------|-------|------|------|------|----------|
| Unit | - | - | - | - | -% |
| Integration | - | - | - | - | -% |
| E2E | - | - | - | - | -% |
| **Total** | - | - | - | - | -% |
