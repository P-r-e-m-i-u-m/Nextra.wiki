# Architecture

> Last updated: 2026-08-13

## System Design

### Tech Stack
| Layer | Technology | Purpose |
|-------|-----------|---------|
| Runtime | Node.js 18+ | JavaScript runtime |
| Framework | Express 4.x | HTTP server |
| Cache | Redis 7.x | Token cache, rate limiting, job queues |
| Database | PostgreSQL 15 | Primary data store |
| Testing | Jest 29 | Unit and integration tests |
| Logging | Custom JSON logger | Structured log output |

### Directory Structure
```
src/
  config/       — CORS, DB, Redis configuration
  middleware/   — Auth, rate limiter, security headers
  queue/        — Async job processor with DLQ
  routes/       — Express route handlers
  services/     — Logger, connection manager
  utils/        — Fetch retry, pagination, sanitization
  db/
    migrations/ — SQL migration files
    queries/    — Optimized query functions
```

### Caching Strategy
- JWT tokens cached in Redis with 1h TTL
- User profiles cached with 1h TTL, invalidated on update
- Two-level cache: in-process LRU + Redis for hot data
- Cache hit ratio target: >80%

### Rate Limiting
- Sliding window algorithm using Redis sorted sets
- API endpoints: 100 req/15min per IP
- Auth endpoints: 5 req/15min per IP
- Upload endpoints: 20 req/hour per IP

### Job Queue
- Priority queue using Redis sorted sets (ZADD scores)
- Exponential backoff retry: 3 attempts max
- Dead letter queue for permanently failed jobs
- Configurable concurrency and poll interval
