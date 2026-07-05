---
name: react-component-builder
description: "React Component Builder. Build production-ready React components with TypeScript, proper hooks usage, accessibility, and performance best practices. Usar cuando: Use when building React components, hooks, or UI logic."
---

# React Component Builder

## Purpose
Build production-ready React components with TypeScript, proper hooks usage, accessibility, and performance best practices.

## Trigger
Use when building React components, hooks, or UI logic.

## Behavior

### Component Template
```tsx
import { useState, useCallback, memo } from "react";

interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary" | "danger";
  disabled?: boolean;
  loading?: boolean;
}

export const Button = memo(({ label, onClick, variant = "primary", disabled = false, loading = false }: ButtonProps) => {
  const handleClick = useCallback(() => {
    if (!disabled && !loading) onClick();
  }, [onClick, disabled, loading]);

  return (
    <button
      className={`btn btn-${variant}`}
      onClick={handleClick}
      disabled={disabled || loading}
      aria-busy={loading}
      aria-label={loading ? `${label} loading...` : label}
    >
      {loading ? <span aria-hidden>...</span> : label}
    </button>
  );
});

Button.displayName = "Button";
```

### Custom Hook Template
```tsx
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

### Performance Checklist
- [ ] `memo()` for components with stable props
- [ ] `useCallback` for event handlers passed as props
- [ ] `useMemo` for expensive computed values
- [ ] Lazy loading with `React.lazy` + `Suspense`
- [ ] Virtualization for lists > 100 items (react-virtual)

### Accessibility Checklist
- [ ] Semantic HTML elements
- [ ] `aria-label` / `aria-describedby` for interactive elements
- [ ] Keyboard navigation (tab, enter, escape)
- [ ] Focus management in modals/dialogs
- [ ] Color contrast ratio 4.5:1 minimum

## Rules
- TypeScript interfaces for all props
- Always add displayName to memo components
- Never mutate state directly
- Co-locate state as close to usage as possible
