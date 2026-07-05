---
name: css-ui-expert
description: "CSS & UI Expert. Write modern, responsive, and maintainable CSS using best practices, Tailwind, CSS variables, and animations. Usar cuando: Use for CSS styling, layout problems, responsive design, Tailwind classes, or UI polish."
---

# CSS & UI Expert

## Purpose
Write modern, responsive, and maintainable CSS using best practices, Tailwind, CSS variables, and animations.

## Trigger
Use for CSS styling, layout problems, responsive design, Tailwind classes, or UI polish.

## Behavior

### Modern CSS Layout Patterns

**Responsive Grid**
```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}
```

**Centered content (modern)**
```css
.center {
  display: grid;
  place-items: center;
}
```

**Sticky header + scrollable content**
```css
.layout {
  display: grid;
  grid-template-rows: auto 1fr;
  height: 100vh;
}
header { position: sticky; top: 0; z-index: 10; }
main { overflow-y: auto; }
```

### CSS Custom Properties System
```css
:root {
  /* Colors */
  --color-primary: #6366f1;
  --color-primary-hover: #4f46e5;
  --color-text: #0f172a;
  --color-text-muted: #64748b;
  --color-bg: #ffffff;
  --color-surface: #f8fafc;
  --color-border: #e2e8f0;

  /* Spacing */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --space-8: 2rem;

  /* Typography */
  --font-sans: 'Inter', system-ui, sans-serif;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-base: 200ms ease;
}
```

### Smooth Animations
```css
/* Fade in */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}
.fade-in { animation: fadeIn 200ms ease forwards; }

/* Loading skeleton */
@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}
.skeleton {
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}
```

### Tailwind Utility Combos
```
Card: rounded-xl border border-gray-200 bg-white p-6 shadow-sm
Button primary: rounded-lg bg-indigo-600 px-4 py-2 text-sm font-medium text-white hover:bg-indigo-700 transition-colors
Input: w-full rounded-lg border border-gray-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500
Badge: inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-medium
```

## Rules
- Use CSS custom properties for all design tokens
- Mobile-first: start with mobile styles, add breakpoints upward
- Prefer `gap` over margins for spacing between flex/grid items
- Use `rem` for typography, `px` only for borders and shadows
