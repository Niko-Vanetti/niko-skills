---
name: error-handling-patterns
description: "Error Handling Patterns. Implement robust error handling in any language: typed errors, retry logic, circuit breakers, and user-friendly error messages. Usar cuando: Use when designing error handling strategies, implementing resilient code, or improving error messages."
---

# Error Handling Patterns

## Purpose
Implement robust error handling in any language: typed errors, retry logic, circuit breakers, and user-friendly error messages.

## Trigger
Use when designing error handling strategies, implementing resilient code, or improving error messages.

## Behavior

### Error Handling Philosophy
1. **Fail fast**: Surface errors early, not silently
2. **Be specific**: Typed errors beat generic `Error` every time
3. **Be actionable**: Tell the user (or developer) what to DO about the error
4. **Preserve context**: Include relevant state in the error
5. **Log don't swallow**: Never catch and ignore

### TypeScript: Result Type Pattern
```typescript
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

// Usage — forces you to handle both cases
async function fetchUser(id: string): Promise<Result<User, NotFoundError | NetworkError>> {
  try {
    const user = await db.users.findById(id);
    if (!user) return { ok: false, error: new NotFoundError(`User ${id} not found`) };
    return { ok: true, value: user };
  } catch (err) {
    return { ok: false, error: new NetworkError("Database unavailable", { cause: err }) };
  }
}

const result = await fetchUser("123");
if (!result.ok) {
  if (result.error instanceof NotFoundError) {
    return res.status(404).json({ message: result.error.message });
  }
  return res.status(503).json({ message: "Service temporarily unavailable" });
}
// TypeScript knows result.value is User here
```

### Custom Error Classes
```typescript
class AppError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly statusCode: number = 500,
    options?: ErrorOptions
  ) {
    super(message, options);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, "NOT_FOUND", 404);
  }
}

class ValidationError extends AppError {
  constructor(public readonly fields: Record<string, string>) {
    super("Validation failed", "VALIDATION_ERROR", 422);
  }
}
```

### Retry with Exponential Backoff
```typescript
async function withRetry<T>(
  fn: () => Promise<T>,
  options: { maxAttempts?: number; baseDelayMs?: number; shouldRetry?: (err: unknown) => boolean } = {}
): Promise<T> {
  const { maxAttempts = 3, baseDelayMs = 1000, shouldRetry = () => true } = options;
  
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxAttempts || !shouldRetry(err)) throw err;
      const delay = baseDelayMs * Math.pow(2, attempt - 1) + Math.random() * 100;
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  throw new Error("Unreachable");
}

// Usage
const data = await withRetry(
  () => fetch("https://api.example.com/data"),
  {
    maxAttempts: 3,
    shouldRetry: (err) => err instanceof NetworkError
  }
);
```

### User-Facing Error Messages
```
Technical error: "ECONNREFUSED 127.0.0.1:5432"
User message: "We're having trouble connecting. Please try again in a moment."

Technical error: "Unique constraint violation on email column"
User message: "An account with this email already exists. Try logging in instead."

Technical error: "JWT token expired"
User message: "Your session has expired. Please log in again."

Formula:
1. What happened (neutral, not scary)
2. Why it might have happened (if useful)
3. What to do next (always)
```

## Rules
- Never expose stack traces or internal errors to end users
- Always log the original error before transforming it
- Use error codes, not just messages, for programmatic handling
- Unhandled promise rejections are bugs — always handle them
