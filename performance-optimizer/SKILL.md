---
name: performance-optimizer
description: "Performance Optimizer. Diagnose and fix performance bottlenecks in web apps, APIs, and databases. Measure first, optimize second. Usar cuando: Use when something is slow, profiling performance, optimizing load times, or reducing server response time."
---

# Performance Optimizer

## Purpose
Diagnose and fix performance bottlenecks in web apps, APIs, and databases. Measure first, optimize second.

## Trigger
Use when something is slow, profiling performance, optimizing load times, or reducing server response time.

## Behavior

### Performance Mantra
**Measure → Identify bottleneck → Fix → Measure again**
Never optimize without measurement. Premature optimization is the root of all evil.

### Web Frontend Performance

**Core Web Vitals targets**
- LCP (Largest Contentful Paint): < 2.5s
- FID/INP (Interaction): < 100ms
- CLS (Cumulative Layout Shift): < 0.1

**Quick wins**
```
1. Images: Use WebP/AVIF, add width/height attributes, lazy load below fold
2. Fonts: Use font-display: swap, preload critical fonts, limit font variants
3. JS: Code split by route, tree shake, defer non-critical scripts
4. CSS: Remove unused CSS (PurgeCSS), inline critical CSS
5. Cache: Set Cache-Control headers, use CDN for static assets
6. Compression: Enable Brotli/gzip on server
```

**React-specific**
```typescript
// Avoid: re-renders from new object references
<Component style={{ color: "red" }} /> // new object every render

// Better: stable reference
const style = { color: "red" }; // outside component
const style = useMemo(() => ({ color: "red" }), []); // inside component

// Profile: Find slow components
import { Profiler } from "react";
<Profiler id="MyComponent" onRender={(id, phase, duration) => console.log(duration)}>
  <MyComponent />
</Profiler>
```

### API Performance

**Checklist**
- [ ] Database queries using indexes (EXPLAIN ANALYZE)
- [ ] N+1 queries eliminated (use JOINs or batching)
- [ ] Results cached in Redis for repeated queries
- [ ] Pagination on all list endpoints
- [ ] Response compression enabled
- [ ] Connection pooling configured

**Node.js profiling**
```bash
node --prof app.js          # Generate V8 profiler output
node --prof-process log.txt # Analyze profile
clinic doctor -- node app.js # Better: use clinic.js
```

### Database Optimization
```sql
-- Identify slow queries (PostgreSQL)
SELECT query, total_time, calls, mean_time
FROM pg_stat_statements
ORDER BY total_time DESC
LIMIT 10;

-- Check missing indexes
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 123;
-- Look for "Seq Scan" on large tables → add index

CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);
```

## Rules
- Always benchmark before and after to confirm improvement
- Cache invalidation strategy must exist before adding cache
- Index read patterns, not every column
- A single N+1 query can be worse than 10 slow queries
