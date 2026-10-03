# Changelog

> Last updated: 2026-10-03

## [Unreleased]

### Added
- X-Request-ID tracing middleware for distributed logging
- Composite base64 cursor for duplicate-free pagination
- Stdout fallback for logger in read-only container environments

### Fixed
- Race condition in JWT concurrent token validation
- Memory leak in queue processor retry callbacks
- Rate limiter boundary exploitation with sliding window
- CORS wildcard misconfiguration in production
- DB connection pool exhaustion in health check endpoint

## [1.3.1] - 2026-04-01

### Security
- Patched CVE-2022-23529 in jsonwebtoken
- Patched CVE-2024-29041 in express
- Patched CVE-2024-39338 in axios

### Changed
- Replaced moment.js with date-fns (67% bundle reduction)
- Migrated to native fetch API (Node 18+)
- Updated jest to 29.7.0

## [1.3.0] - 2026-03-15

### Added
- Sliding window rate limiter using Redis sorted sets
- Circuit breaker pattern for external API calls
- Production-grade structured logger with file transports
- Comprehensive health check with DB and Redis monitoring

### Fixed
- Memory leak in WebSocket connection manager
- Missing composite indexes causing 800ms query times
