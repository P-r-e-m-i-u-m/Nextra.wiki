# Performance Guide

> Last updated: 2026-06-15

## Database Optimization

### Indexes
All high-traffic query patterns have composite indexes:
```sql
-- Active user lookups: 800ms -> 43ms
CREATE INDEX idx_users_email_active ON users(email, status)
WHERE deleted_at IS NULL AND status = 'active';

-- Session queries with covering index
CREATE INDEX idx_sessions_user_created ON sessions(user_id, created_at DESC)
INCLUDE (expires_at, ip_address);
```

## Caching

### Hit Ratio Targets
| Endpoint | Target | Current |
|----------|--------|---------|
| Auth tokens | >90% | 94% |
| User profiles | >80% | 84% |
| Session data | >70% | 76% |

### Cache TTLs
| Data Type | TTL |
|-----------|-----|
| JWT tokens | 3600s |
| User profiles | 3600s |
| Session data | 1800s |
| Rate limit windows | 900s |

## Rate Limiting
Sliding window algorithm prevents burst exploitation:
- API: 100 req / 15 min
- Auth: 5 req / 15 min
- Upload: 20 req / hour
