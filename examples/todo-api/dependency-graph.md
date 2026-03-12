# Todo API - Dependency Graph

## FUNCs

```
FUNC-001: Todo CRUD            (dependencies: none)
FUNC-002: Todo Filtering/Sort  (dependencies: FUNC-001)
```

## Implementation Order (Topological Sort)

```
Round 1: FUNC-001 (Todo CRUD)
Round 2: FUNC-002 (Filtering/Sort)
```

## Notes

- This is a simple example with only 2 FUNCs
- FUNC-001 must be completed before FUNC-002 (filtering requires existing CRUD)
- For larger projects, expect 5-15 FUNCs with multiple parallel rounds
