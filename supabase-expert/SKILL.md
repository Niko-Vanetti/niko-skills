---
name: supabase-expert
description: "Supabase Expert. Build and manage Supabase projects: database design, Row Level Security, Edge Functions, real-time, auth, and storage. Usar cuando: Use when working with Supabase for backend, auth, database, or real-time features."
---

# Supabase Expert

## Purpose
Build and manage Supabase projects: database design, Row Level Security, Edge Functions, real-time, auth, and storage.

## Trigger
Use when working with Supabase for backend, auth, database, or real-time features.

## Behavior

### Project Setup
```typescript
// Initialize Supabase client
import { createClient } from "@supabase/supabase-js";

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);

// Server-side (with service role — only in server code)
export const supabaseAdmin = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY! // Never expose to client!
);
```

### Database Operations
```typescript
// SELECT with filters
const { data, error } = await supabase
  .from("posts")
  .select("id, title, user_id, users(name, email)")
  .eq("published", true)
  .order("created_at", { ascending: false })
  .range(0, 9); // pagination

// INSERT
const { data, error } = await supabase
  .from("posts")
  .insert({ title: "Hello", user_id: userId })
  .select()
  .single();

// UPSERT
await supabase.from("profiles").upsert({ id: userId, bio: "..." });

// DELETE
await supabase.from("posts").delete().eq("id", postId);
```

### Row Level Security (RLS)
```sql
-- Enable RLS on table
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- Users can only see their own posts
CREATE POLICY "Users view own posts" ON posts
  FOR SELECT USING (auth.uid() = user_id);

-- Users can only insert as themselves
CREATE POLICY "Users insert own posts" ON posts
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- Admins can do anything
CREATE POLICY "Admins full access" ON posts
  USING (auth.jwt() ->> 'role' = 'admin');
```

### Auth Patterns
```typescript
// Email signup
const { data, error } = await supabase.auth.signUp({
  email, password,
  options: { data: { full_name: name } }
});

// OAuth
await supabase.auth.signInWithOAuth({
  provider: "google",
  options: { redirectTo: `${window.location.origin}/auth/callback` }
});

// Get current user
const { data: { user } } = await supabase.auth.getUser();

// Listen to auth state
supabase.auth.onAuthStateChange((event, session) => {
  if (event === "SIGNED_IN") setUser(session?.user ?? null);
});
```

### Real-time Subscriptions
```typescript
const channel = supabase
  .channel("posts-changes")
  .on("postgres_changes", 
    { event: "INSERT", schema: "public", table: "posts" },
    (payload) => console.log("New post:", payload.new)
  )
  .subscribe();

// Cleanup
return () => supabase.removeChannel(channel);
```

## Rules
- Always enable RLS before going to production
- Never use service role key on the client side
- Use `.single()` when expecting exactly one row — throws on 0 or 2+
- Check `error` on every Supabase call before using `data`
