---
name: nextjs-expert
description: "Next.js Expert. Build production-ready Next.js applications using App Router, Server Components, Server Actions, and modern patterns. Usar cuando: Use when building or troubleshooting Next.js applications, routing, data fetching, or deployment."
---

# Next.js Expert

## Purpose
Build production-ready Next.js applications using App Router, Server Components, Server Actions, and modern patterns.

## Trigger
Use when building or troubleshooting Next.js applications, routing, data fetching, or deployment.

## Behavior

### App Router Structure
```
app/
  layout.tsx          ← Root layout (always Server Component)
  page.tsx            ← Home page
  loading.tsx         ← Suspense fallback
  error.tsx           ← Error boundary ("use client")
  not-found.tsx       ← 404 page
  (auth)/             ← Route group (no URL segment)
    login/page.tsx
  dashboard/
    layout.tsx        ← Nested layout
    page.tsx
    [id]/
      page.tsx        ← Dynamic route
```

### Server vs Client Components
```tsx
// Server Component (default) — no "use client"
// Can: await data, access DB, read env vars, use headers/cookies
// Cannot: useState, useEffect, event handlers, browser APIs

async function UserProfile({ id }: { id: string }) {
  const user = await db.users.findById(id); // Direct DB access!
  return <div>{user.name}</div>;
}

// Client Component — add "use client" at top
"use client";
import { useState } from "react";
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

### Data Fetching Patterns
```tsx
// Fetch with cache control
const data = await fetch("https://api.example.com/data", {
  next: { revalidate: 3600 }, // ISR: revalidate every hour
  // next: { tags: ["products"] }, // On-demand revalidation
  // cache: "no-store", // SSR: always fresh
});

// Server Action
"use server";
async function createPost(formData: FormData) {
  const title = formData.get("title") as string;
  await db.posts.create({ title });
  revalidatePath("/posts");
}
```

### Metadata API
```tsx
// Static
export const metadata: Metadata = {
  title: "Page Title",
  description: "Page description",
  openGraph: { title: "OG Title", images: ["/og.png"] },
};

// Dynamic
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const post = await getPost(params.id);
  return { title: post.title };
}
```

## Rules
- Keep Server Components as the default — only add "use client" when needed
- Colocate loading.tsx and error.tsx with the relevant layout
- Use `revalidatePath` / `revalidateTag` instead of disabling cache
- Route Handlers (api/route.ts) only when you need a public API endpoint
