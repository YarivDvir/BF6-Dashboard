# GameTools Dashboard

Product and engineering docs for a Battlefield (BF2042 first) player stats dashboard powered by the GameTools API.

## Docs
- PRD: [docs/planning/PRDWebApp.md](./docs/planning/PRDWebApp.md)
- Extended MVP spec (source of truth): [docs/planning/mvp_extended.md](./docs/planning/mvp_extended.md)
- Design structure PRD: [docs/planning/prd_design_structure.md](./docs/planning/prd_design_structure.md)
- Engineering checklist: [docs/engineering_checklist.md](./docs/engineering_checklist.md)
- API samples: [docs/api_samples](./docs/api_samples)
- Test plan: [docs/test_plan.md](./docs/test_plan.md)

## Quickstart (when code is added)
1. Copy `docs/env.example` to `.env` and adjust values
2. Start backend (Express proxy) and frontend (React) per project instructions
3. Verify health check `GET /api/health` returns `{ status: "ok" }`

## Environment Variables
See [docs/env.example](./docs/env.example). Key vars:
- `API_BASE` – Base URL to GameTools API
- `REDIS_URL` – Redis connection string
- `CACHE_TTL_*` – Per-endpoint TTLs (seconds)
- `PORT`, `NODE_ENV`

## Workflow
- After each stable milestone, push to GitHub and create a tag (e.g., `v0.1-mvp-structure`) to allow easy rollback.

## Notes
- Percent/time formatting, caching and error UX are defined in `docs/planning/mvp_extended.md` and mirrored in the engineering checklist.


