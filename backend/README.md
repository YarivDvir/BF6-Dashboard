# Backend

Express proxy to GameTools API with Redis caching.

- Health check: `GET /api/health` → `{ status: "ok" }`
- Env: `API_BASE`, `REDIS_URL`, `CACHE_TTL_*`, `PORT`, `NODE_ENV` (see `../docs/env.example`)
- TTLs per endpoint and error mapping: see `../docs/planning/mvp_extended.md`

## Dev (to be implemented)
- Install deps
- `npm run dev`
- Connect to Redis (optional in dev)
