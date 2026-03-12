# Todo CRUD Test Cases

> **Feature ID**: FUNC-001
> **Coverage Target**: 80%

---

## Unit Tests

### TC-U001: [Normal] Create todo with all fields

#### Given
- Valid title: "Buy groceries"
- Description: "Milk, eggs, bread"
- Priority: HIGH
- DueDate: tomorrow

#### When
```
todoService.create(title, description, priority, dueDate)
```

#### Then
- Todo created with status = PENDING
- Generated ID returned
- createdAt = now

---

### TC-U002: [Normal] Create todo with required fields only

#### Given
- Valid title: "Read a book"
- No optional fields

#### When
```
todoService.create(title)
```

#### Then
- Todo created with priority = MEDIUM (default)
- description = null, dueDate = null

---

### TC-U003: [Exception] Create todo with blank title

#### Given
- Title: "" (empty string)

#### When
```
todoService.create(title)
```

#### Then
- ValidationException thrown
- Error code: TODO-V001

---

### TC-U004: [Exception] Create todo with duplicate title

#### Given
- Existing todo with title "Buy groceries"
- New todo with same title "Buy groceries"

#### When
```
todoService.create("Buy groceries")
```

#### Then
- DuplicateException thrown
- Error code: TODO-D001

---

### TC-U005: [Exception] Update completed todo

#### Given
- Todo with status = COMPLETED

#### When
```
todoService.update(todoId, {title: "New title"})
```

#### Then
- BusinessException thrown
- Error code: TODO-A001

---

### TC-U006: [Normal] Complete todo

#### Given
- Todo with status = PENDING

#### When
```
todoService.complete(todoId)
```

#### Then
- Todo status changed to COMPLETED
- updatedAt updated

---

### TC-U007: [Normal] Reopen completed todo

#### Given
- Todo with status = COMPLETED

#### When
```
todoService.reopen(todoId)
```

#### Then
- Todo status changed to PENDING
- updatedAt updated

---

## Integration Tests

### TC-I001: POST /api/v1/todos - Create success

#### Given
- Valid request body

#### When
```http
POST /api/v1/todos
Content-Type: application/json

{
  "title": "Buy groceries",
  "priority": "HIGH"
}
```

#### Then
- Status: 201 Created
- Body: success=true, data.status="PENDING"

---

### TC-I002: GET /api/v1/todos - List with pagination

#### Given
- 25 todos exist

#### When
```http
GET /api/v1/todos?page=2&size=10
```

#### Then
- Status: 200
- 10 items returned
- meta.totalCount = 25, meta.totalPages = 3

---

### TC-I003: DELETE /api/v1/todos/{id} - Not found

#### Given
- Non-existent todoId

#### When
```http
DELETE /api/v1/todos/non-existent-id
```

#### Then
- Status: 404
- Error code: TODO-N001

---

## State Transition Tests

| Current | Event | Next | Test ID |
|---------|-------|------|---------|
| PENDING | complete | COMPLETED | TC-S001 |
| COMPLETED | reopen | PENDING | TC-S002 |
| PENDING | delete | (deleted) | TC-S003 |
| COMPLETED | delete | (deleted) | TC-S004 |

---

## Test Checklist

- [ ] TC-U001: Create with all fields
- [ ] TC-U002: Create with required only
- [ ] TC-U003: Blank title validation
- [ ] TC-U004: Duplicate title
- [ ] TC-U005: Update completed todo
- [ ] TC-U006: Complete todo
- [ ] TC-U007: Reopen todo
- [ ] TC-I001: API create success
- [ ] TC-I002: API list pagination
- [ ] TC-I003: API delete not found
- [ ] TC-S001 ~ TC-S004: State transitions
