# Test Plan (MVP)

## E2E (Playwright)
- Flow: Search → KPI display → Weapons screen
  1. Enter player name, select from multi-result list (platform badge visible)
  2. Assert URL contains `?pid=` after selection
  3. Assert KPI cards render: K/D, Win%, KPM, SPM, Accuracy, Time Played, Headshot%
  4. Click Weapons tab; table loads with default sort by `kills` desc
  5. Percent columns display with two decimals + `%`

## Integration
- Proxy returns proper codes for 404/429/500 and error body is mapped to UX strings
- Caching obeys TTLs per endpoint; React Query `staleTime` aligned
- Data validation passes with Zod; invalid payloads surface controlled errors

## Unit
- Percent/time formatting helpers
- Mapping transforms (if any) from API to UI models
- Date-range utilities for daily series up to 30 days with gaps

## Non-functional
- Health check `GET /api/health` → `{ status: "ok" }`
- Basic a11y checks: focus order after search, keyboard navigation for table sorting
