# [Feature Name] Implementation Checklist

> **Feature ID**: FUNC-[number]
> **Created**: YYYY-MM-DD
> **Assignee**: [name]
> **Estimated Time**: [X hours/days]

---

## AI Task Instructions

```
Follow this checklist in order.
Check (✅) each item when completed.
At the end of each Phase, review for any unchecked items.
DO NOT proceed to the next Phase if any item is incomplete.
```

---

## Overview

| Item | Details |
|------|---------|
| Feature | [feature name] |
| Start Date | YYYY-MM-DD |
| Target Date | YYYY-MM-DD |
| Actual Date | |
| Progress | 0% |

---

## Phase 1: Environment Setup

### 1.1 Project Setup
- [ ] Verify project structure
- [ ] Create branch (`feature/[feature-name]`)
- [ ] Verify local environment

### 1.2 Dependencies
- [ ] Add required packages
- [ ] Verify build succeeds
- [ ] Check version compatibility

### 1.3 External Connections (if applicable)
- [ ] Database connection verified
- [ ] External API setup
- [ ] Message queue setup

**Phase 1 Gate**: [ ] Environment ready, build passes

---

## Phase 2: Data Layer

### 2.1 Database Schema
- [ ] Review ERD
- [ ] Create migration files
- [ ] Run migration (local)

### 2.2 Entity/Model
- [ ] Create entity classes
- [ ] Define fields and constraints
- [ ] Set up relationships
- [ ] Configure indexes

### 2.3 Repository
- [ ] Define repository interface
- [ ] Implement custom queries
- [ ] Verify query optimization

### 2.4 Data Layer Tests
- [ ] Write repository unit tests
- [ ] Set up test data
- [ ] All tests passing

**Phase 2 Gate**: [ ] Data layer complete, tests pass

---

## Phase 3: Business Logic

### 3.1 Service Interface
- [ ] Define service interface
- [ ] Finalize method signatures
- [ ] Define exception types

### 3.2 Service Implementation
- [ ] Implement service
- [ ] Implement business rules
  - [ ] Rule 1: [description]
  - [ ] Rule 2: [description]
- [ ] Transaction handling
- [ ] Exception handling

### 3.3 Validation
- [ ] Input validation logic
- [ ] Business validation logic
- [ ] Error messages defined

### 3.4 Business Logic Tests
- [ ] Write service unit tests
- [ ] Normal case tests
- [ ] Exception case tests
- [ ] Coverage target met (80%)

**Phase 3 Gate**: [ ] Business logic complete, tests pass

---

## Phase 4: API Layer

### 4.1 DTOs
- [ ] Create request DTOs
- [ ] Create response DTOs
- [ ] Add validation annotations
- [ ] DTO mapping logic

### 4.2 Controller
- [ ] Create controller
- [ ] Implement endpoints per API spec
- [ ] Verify API spec compliance

### 4.3 Exception Handling
- [ ] Global exception handler
- [ ] Custom exception handling
- [ ] Unified error response format

### 4.4 API Layer Tests
- [ ] Controller integration tests
- [ ] Success response tests
- [ ] Error response tests
- [ ] Auth/permission tests

**Phase 4 Gate**: [ ] API layer complete, tests pass

---

## Phase 5: Integration & Review

### 5.1 Integration Tests
- [ ] E2E test for full flow
- [ ] Concurrency tests (if applicable)

### 5.2 Self Review
- [ ] Code style compliance
- [ ] Remove unnecessary code
- [ ] No hardcoded values
- [ ] No security vulnerabilities (SQL injection, XSS, etc.)
- [ ] N+1 query check
- [ ] Proper logging added

### 5.3 Final Verification
- [ ] All tests passing
- [ ] Coverage target met
- [ ] API spec fully compliant
- [ ] All checklist items complete

**Phase 5 Gate**: [ ] Ready for PR/deployment

---

## Progress Summary

| Phase | Status | Date |
|-------|--------|------|
| Phase 1: Environment Setup | ⬜ Pending | |
| Phase 2: Data Layer | ⬜ Pending | |
| Phase 3: Business Logic | ⬜ Pending | |
| Phase 4: API Layer | ⬜ Pending | |
| Phase 5: Integration & Review | ⬜ Pending | |

Status: ⬜ Pending | 🔄 In Progress | ✅ Complete | ❌ Blocked

---

## Notes

### Decisions
- [decision 1]

### Issues/Risks
- [issue 1]

### Follow-up Tasks
- [ ] [follow-up 1]
