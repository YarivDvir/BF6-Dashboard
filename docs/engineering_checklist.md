# Engineering Checklist

Authoritative details come from `mvp_extended.md`.

## Data & Formatting
- Percentages:
  - `/stats`: `format_values=true` → strings like "7.87%"; `false` → numeric like 7.87
  - `/statsarray`: numeric 0–100
- Time:
  - `/stats`: text like "74 days, 9:29:16"
  - If `secondsPlayed` exists and >24h → convert to `dd:hh:mm`
- Headshot% sources:
  - `/stats`: `headshots` is percentage
  - `/statsarray`: `headshots[]` is historical percentage (0–100)

## Player Search
- Show all matches with platform badge
- User selects `personaId`
- Persist in URL as `?pid=`

## Tables
- Default sort: weapons by `kills` desc
- Pagination if >200 rows, or virtualization
- Percent format: two decimals + `%`
- Right-align numbers; respect RTL

## Charts (`/statsarray`)
- Daily sampling
- Max range: 30 days
- Missing points: show gaps (no interpolation)

## Caching & React Query
- Suggested TTLs:
  - `/player`: 15m
  - `/feslid`: 60m
  - `/stats`: 5–10m
  - `/statsarray`: 15–30m
- React Query: SWR behavior (serve cache immediately), align `staleTime` with TTL

## Validation & Errors
- Runtime validation: Zod/TypeScript
- Error mapping:
  - 404: Player not found
  - 429: Too many requests
  - 500: Server error
- Always show retry CTA

## Backend
- Express proxy for GameTools
- Redis cache; envs: `API_BASE`, `REDIS_URL`, `CACHE_TTL_*`
- Health check: `GET /api/health` → `{ status: "ok" }`


