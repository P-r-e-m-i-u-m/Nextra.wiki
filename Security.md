# Security Policy

> Last updated: 2026-12-20

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.3.x | Yes |
| 1.2.x | Security fixes only |
| < 1.2 | No |

## Reporting a Vulnerability
Please do not open public issues for security vulnerabilities.
Email security reports to the maintainer directly.

## Security Measures

### Authentication
- JWT tokens with 1h expiry
- Redis token cache with invalidation on logout
- Bcrypt password hashing (rounds: 12)
- Auth rate limiting: 5 attempts per 15 minutes

### Input Validation
- All user inputs sanitized via sanitize.js
- Email normalization and format validation
- XSS pattern stripping on string fields
- SQL injection prevention via parameterized queries

### Headers
- HSTS with 1 year max-age
- Content Security Policy enforced
- X-Frame-Options: DENY
- X-Content-Type-Options: nosniff
- X-Powered-By header removed

### CORS
- Origin whitelist enforced in all environments
- Credentials only allowed from whitelisted origins
- Preflight cache: 24 hours
