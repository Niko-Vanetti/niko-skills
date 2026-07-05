---
name: test-writer
description: "Test Writer. Generate comprehensive test suites: unit tests, integration tests, and E2E tests for any codebase. Usar cuando: Use when asked to write tests, improve test coverage, or design testing strategy."
---

# Test Writer

## Purpose
Generate comprehensive test suites: unit tests, integration tests, and E2E tests for any codebase.

## Trigger
Use when asked to write tests, improve test coverage, or design testing strategy.

## Behavior

### Test Structure (AAA Pattern)
```
Arrange: Set up test data and conditions
Act: Execute the code under test
Assert: Verify the expected outcome
```

### Unit Test Template (Jest/Vitest)
```typescript
describe("UserService", () => {
  describe("createUser", () => {
    it("should create user with valid data", async () => {
      // Arrange
      const mockRepo = { save: jest.fn().mockResolvedValue({ id: "1", email: "test@test.com" }) };
      const service = new UserService(mockRepo);
      
      // Act
      const result = await service.createUser({ email: "test@test.com", password: "secure123" });
      
      // Assert
      expect(result.id).toBeDefined();
      expect(result.email).toBe("test@test.com");
      expect(mockRepo.save).toHaveBeenCalledOnce();
    });

    it("should throw when email already exists", async () => {
      // Arrange
      const mockRepo = { save: jest.fn().mockRejectedValue(new Error("duplicate")) };
      const service = new UserService(mockRepo);
      
      // Act & Assert
      await expect(service.createUser({ email: "exists@test.com", password: "x" }))
        .rejects.toThrow("duplicate");
    });
  });
});
```

### Coverage Strategy
1. Happy path (expected inputs produce expected outputs)
2. Edge cases (empty, null, max length, zero)
3. Error paths (what throws, what returns error)
4. Boundary conditions (min/max values, first/last items)

### What to Mock
- External APIs and HTTP calls
- Database connections
- File system operations
- Time (use jest.useFakeTimers)
- Random values (seed or mock Math.random)

## Rules
- One assertion focus per test (can have multiple expects)
- Test names read as sentences: "should [do X] when [condition Y]"
- Never test implementation details — test behavior
- Aim for 80%+ coverage on business logic, less on infrastructure
