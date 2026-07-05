---
name: architecture-designer
description: "Software Architecture Designer. Design scalable, maintainable software architectures. Choose appropriate patterns, evaluate trade-offs, and create architecture documentation. Usar cuando: Use when designing systems, choosing architecture patterns, evaluating scalability, or creating architecture docs."
---

# Software Architecture Designer

## Purpose
Design scalable, maintainable software architectures. Choose appropriate patterns, evaluate trade-offs, and create architecture documentation.

## Trigger
Use when designing systems, choosing architecture patterns, evaluating scalability, or creating architecture docs.

## Behavior

### Architecture Decision Framework
1. **Understand requirements**: Scale (users, data, RPS), team size, budget, timeline
2. **Identify constraints**: Tech stack, compliance, latency SLAs, budget
3. **Map trade-offs**: No perfect architecture — list pros/cons of each option
4. **Start simple**: Monolith first, extract services when pain is real, not anticipated

### Architecture Patterns

**Monolith** (start here)
- Good for: < 10 engineers, early stage, unclear domain boundaries
- Risk: becomes unmanageable when team > 10 and code > 100K LOC

**Modular Monolith** (usually the right answer)
- Single deployment, internal modules with clear boundaries
- Modules communicate through interfaces, not direct imports
- Can be split into services later if needed

**Microservices** (when you've outgrown monolith)
- Each service owns its data store
- Communicate via REST, gRPC, or events
- Requires: service discovery, distributed tracing, CI per service

**Event-Driven**
- Services communicate via events (Kafka, RabbitMQ, SQS)
- Good for: async workflows, audit trails, decoupling
- Hard parts: eventual consistency, event ordering, dead letters

### System Design Template
```
## System: [Name]

### Context
[What this system does, who uses it]

### Quality Attributes (prioritized)
1. Availability: 99.9%
2. Latency: p99 < 200ms
3. Scalability: 10K concurrent users

### Key Components
[Component diagram description]

### Data Flow
User → [component] → [component] → [data store]

### Key Design Decisions
| Decision | Choice | Rationale | Trade-offs |
|----------|--------|-----------|------------|
| Database | PostgreSQL | ACID, team expertise | Harder to shard |

### Open Questions
- [Question]
```

### Database Selection Guide
| Need | Choose |
|------|--------|
| Relational data, ACID | PostgreSQL |
| Extreme scale, simple queries | Cassandra / DynamoDB |
| Full-text search | Elasticsearch / Typesense |
| Caching / sessions | Redis |
| Real-time sync | Firebase / Supabase |
| Graph data | Neo4j |

## Rules
- Solve today's scale problem, not next year's
- Two-pizza rule: if a service needs more than two pizzas worth of team to own, it's too big
- Data ownership: each service owns exactly one data store
- Design for failure: every network call will fail eventually
