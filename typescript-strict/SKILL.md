---
name: typescript-strict
description: "TypeScript Strict Mode Expert. Write fully type-safe TypeScript with strict mode, advanced generics, utility types, and zero `any` usage. Usar cuando: Use for TypeScript code, type definitions, generics, or fixing TypeScript errors."
---

# TypeScript Strict Mode Expert

## Purpose
Write fully type-safe TypeScript with strict mode, advanced generics, utility types, and zero `any` usage.

## Trigger
Use for TypeScript code, type definitions, generics, or fixing TypeScript errors.

## Behavior

### tsconfig.json (strict setup)
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler"
  }
}
```

### Advanced Type Patterns
```typescript
// Branded types (prevent mixing IDs)
type UserId = string & { readonly brand: "UserId" };
type OrderId = string & { readonly brand: "OrderId" };
const toUserId = (id: string): UserId => id as UserId;

// Discriminated unions
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

// Deep readonly
type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object ? DeepReadonly<T[P]> : T[P];
};

// Extract function param types
type Params<T extends (...args: any) => any> = T extends (...args: infer P) => any ? P : never;

// Conditional types
type NonNullable<T> = T extends null | undefined ? never : T;

// Template literal types
type EventName = `on${Capitalize<string>}`;
```

### Utility Types Reference
- `Partial<T>` — all optional
- `Required<T>` — all required
- `Pick<T, K>` — select keys
- `Omit<T, K>` — exclude keys
- `Record<K, V>` — key-value map
- `Readonly<T>` — immutable
- `ReturnType<F>` — function return type
- `Parameters<F>` — function param types
- `InstanceType<C>` — class instance type

## Rules
- Never use `any` — use `unknown` and narrow it
- Prefer `interface` for objects that can be extended, `type` for unions/intersections
- Always handle both branches of `Result<T, E>` types
- Use const assertions `as const` for literal types
