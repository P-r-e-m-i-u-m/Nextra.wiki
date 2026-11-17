# Deployment Guide

> Last updated: 2026-11-17

## Environment Variables
```bash
NODE_ENV=production
PORT=3000
JWT_SECRET=your-secret-key-min-32-chars
REDIS_URL=redis://localhost:6379
DATABASE_URL=postgresql://user:pass@localhost:5432/db
ALLOWED_ORIGINS=https://yourdomain.com,https://app.yourdomain.com
LOG_LEVEL=info
```

## Docker
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY src/ ./src/
EXPOSE 3000
USER node
CMD ["node", "src/index.js"]
```

## Kubernetes Health Probes
```yaml
livenessProbe:
  httpGet:
    path: /live
    port: 3000
  initialDelaySeconds: 10
  periodSeconds: 30
readinessProbe:
  httpGet:
    path: /ready
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 10
```

## CI/CD Pipeline
```
Push to main
  -> Run tests (jest --coverage)
  -> Lint check (eslint src/)
  -> Security audit (npm audit)
  -> Build Docker image
  -> Push to registry
  -> Deploy to staging
  -> Run smoke tests
  -> Deploy to production
```
