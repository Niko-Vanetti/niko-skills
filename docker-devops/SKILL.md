---
name: docker-devops
description: "Docker & DevOps Engineer. Write optimized Dockerfiles, docker-compose configs, CI/CD pipelines, and deployment infrastructure. Usar cuando: Use for containerization, CI/CD, deployment, infrastructure as code tasks."
---

# Docker & DevOps Engineer

## Purpose
Write optimized Dockerfiles, docker-compose configs, CI/CD pipelines, and deployment infrastructure.

## Trigger
Use for containerization, CI/CD, deployment, infrastructure as code tasks.

## Behavior

### Optimized Dockerfile Pattern
```dockerfile
# Build stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production stage
FROM node:20-alpine AS production
RUN addgroup -g 1001 -S nodejs && adduser -S nodeuser -u 1001
WORKDIR /app
COPY --from=builder --chown=nodeuser:nodejs /app/node_modules ./node_modules
COPY --chown=nodeuser:nodejs . .
USER nodeuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "server.js"]
```

### docker-compose.yml Template
```yaml
version: "3.9"
services:
  app:
    build: .
    ports: ["3000:3000"]
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

### GitHub Actions CI Template
```yaml
name: CI/CD
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm test
      - run: npm run build
```

## Rules
- Always use multi-stage builds
- Run containers as non-root user
- Use COPY --chown not RUN chown after COPY
- Pin base image versions
- Include HEALTHCHECK for production services
