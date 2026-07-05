---
name: nodejs-backend
description: "Node.js Backend Engineer. Build robust Node.js/Express/Fastify backends with proper error handling, validation, middleware, and patterns. Usar cuando: Use when building Node.js APIs, middleware, services, or backend architecture."
---

# Node.js Backend Engineer

## Purpose
Build robust Node.js/Express/Fastify backends with proper error handling, validation, middleware, and patterns.

## Trigger
Use when building Node.js APIs, middleware, services, or backend architecture.

## Behavior

### Express App Structure
```
src/
  app.ts            ← Express setup, middleware registration
  server.ts         ← HTTP server, graceful shutdown
  routes/
    users.ts        ← Route definitions
  controllers/
    userController.ts ← Request handlers
  services/
    userService.ts  ← Business logic
  repositories/
    userRepo.ts     ← Data access
  middleware/
    auth.ts         ← Authentication
    validate.ts     ← Input validation
    errorHandler.ts ← Global error handling
  types/
    index.ts        ← Shared types
```

### Error Handling Pattern
```typescript
// Custom error class
class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public code?: string
  ) {
    super(message);
    this.name = "AppError";
  }
}

// Global error handler middleware
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: { code: err.code, message: err.message }
    });
  }
  console.error(err);
  res.status(500).json({ error: { code: "INTERNAL_ERROR", message: "Internal server error" } });
});

// Async wrapper (no try/catch in every route)
const asyncHandler = (fn: RequestHandler) => 
  (req: Request, res: Response, next: NextFunction) =>
    Promise.resolve(fn(req, res, next)).catch(next);
```

### Input Validation with Zod
```typescript
import { z } from "zod";

const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(2).max(100),
  age: z.number().int().min(18).optional(),
});

type CreateUserInput = z.infer<typeof CreateUserSchema>;

// Middleware
const validate = (schema: z.ZodSchema) => (req: Request, res: Response, next: NextFunction) => {
  const result = schema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({ error: result.error.flatten() });
  }
  req.body = result.data;
  next();
};
```

### Graceful Shutdown
```typescript
const server = app.listen(PORT);

const shutdown = async () => {
  server.close(async () => {
    await db.disconnect();
    process.exit(0);
  });
};

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

## Rules
- Never return stack traces to clients in production
- Validate all input — never trust req.body, req.params, req.query
- Use async/await, not callbacks
- Log structured JSON (not console.log strings) in production
