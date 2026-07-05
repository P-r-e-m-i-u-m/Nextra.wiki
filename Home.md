# daily-activity

> Production-grade Node.js service with Redis caching, job queues and circuit breakers.

## Overview
This project is an actively maintained backend service built with Node.js, Redis and PostgreSQL.
It follows production best practices including structured logging, rate limiting, health monitoring and comprehensive test coverage.

**Last updated:** 2026-07-05

## Architecture
```
Client
  └── Express API
        ├── Auth Middleware (JWT + Redis cache)
        ├── Rate Limiter (Sliding window)
        ├── Request ID Tracing
        └── Routes
              ├── /health — DB + Redis status
              ├── /ready  — K8s readiness probe
              └── /live   — K8s liveness probe
```

## Quick Start
```bash
git clone https://github.com/P-r-e-m-i-u-m/daily-activity
cd daily-activity
npm install
cp .env.example .env
npm run dev
```

## Pages
- [API Reference](API-Reference)
- [Architecture](Architecture)
- [Contributing](Contributing)
- [Changelog](Changelog)
