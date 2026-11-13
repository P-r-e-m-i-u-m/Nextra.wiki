# Contributing

> Last updated: 2026-11-13

## Getting Started

### Prerequisites
- Node.js >= 18.0.0
- Redis >= 7.0
- PostgreSQL >= 15
- npm >= 9.0

### Setup
```bash
git clone https://github.com/P-r-e-m-i-u-m/daily-activity
cd daily-activity
npm install
cp .env.example .env
# Edit .env with your local config
npm run dev
```

## Development Workflow

### Branch Naming
```
feat/short-description     — New features
fix/short-description      — Bug fixes
chore/short-description    — Maintenance tasks
perf/short-description     — Performance improvements
```

### Commit Convention
We follow Conventional Commits:
```
feat: add cursor-based pagination
fix: resolve memory leak in queue processor
chore: update dependencies
perf: add composite index on users table
test: add unit tests for auth middleware
```

### Pull Request Checklist
- [ ] Tests added for new functionality
- [ ] All existing tests pass
- [ ] No breaking changes without version bump
- [ ] Changelog updated
- [ ] Linting passes

### Running Tests
```bash
npm test                  # Run all tests
npm run test:watch        # Watch mode
npm test -- --coverage   # With coverage report
```
