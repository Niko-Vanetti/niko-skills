---
name: state-management
description: "State Management Expert. Design and implement state management solutions for React/frontend apps: local state, context, Zustand, Redux, TanStack Query. Usar cuando: Use when designing state architecture, choosing a state library, or debugging state-related issues."
---

# State Management Expert

## Purpose
Design and implement state management solutions for React/frontend apps: local state, context, Zustand, Redux, TanStack Query.

## Trigger
Use when designing state architecture, choosing a state library, or debugging state-related issues.

## Behavior

### State Decision Tree
```
Is it server data (from API)? 
  → TanStack Query (React Query) — handles caching, loading, errors

Is it global UI state (theme, sidebar, modals)?
  → Zustand — simple, minimal boilerplate

Is it complex state with many transitions?
  → Redux Toolkit — powerful, predictable

Is it local component state?
  → useState / useReducer — keep it local

Is it derived from other state?
  → useMemo — compute it, don't store it
```

### TanStack Query (Server State)
```typescript
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

// Fetch data
function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading, error } = useQuery({
    queryKey: ["user", userId],
    queryFn: () => fetchUser(userId),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });

  if (isLoading) return <Skeleton />;
  if (error) return <ErrorMessage error={error} />;
  return <div>{user.name}</div>;
}

// Mutate data
function UpdateUserForm({ userId }: { userId: string }) {
  const queryClient = useQueryClient();
  const mutation = useMutation({
    mutationFn: (data: UpdateUserInput) => updateUser(userId, data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["user", userId] });
    },
  });

  return <form onSubmit={(e) => mutation.mutate(formData)}>...</form>;
}
```

### Zustand (Global UI State)
```typescript
import { create } from "zustand";
import { persist } from "zustand/middleware";

interface AppState {
  theme: "light" | "dark";
  sidebarOpen: boolean;
  setTheme: (theme: "light" | "dark") => void;
  toggleSidebar: () => void;
}

export const useAppStore = create<AppState>()(
  persist(
    (set) => ({
      theme: "light",
      sidebarOpen: true,
      setTheme: (theme) => set({ theme }),
      toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
    }),
    { name: "app-storage" } // persists to localStorage
  )
);

// Usage in component
const { theme, setTheme } = useAppStore();
```

### useReducer (Complex Local State)
```typescript
type State = { count: number; status: "idle" | "loading" | "error" };
type Action = { type: "INCREMENT" } | { type: "DECREMENT" } | { type: "RESET" };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "INCREMENT": return { ...state, count: state.count + 1 };
    case "DECREMENT": return { ...state, count: state.count - 1 };
    case "RESET": return { count: 0, status: "idle" };
    default: return state;
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0, status: "idle" });
```

## Rules
- Co-locate state as close to where it's used as possible
- Server state and UI state are different — use different solutions
- Don't store derived data — compute it from source of truth
- Normalize data: store IDs in arrays, objects in maps by ID
