# GameTools Dashboard – Product Requirements Document (PRD)

## 1. Product Vision
Interactive dashboard for Battlefield player stats. UI targets BF6.
For the MVP phase we will use the GameTools API for BF5 as the data source until the BF6 API is available,
then migrate the integration to BF6.
The tool is aimed at players who want to track their performance,
analyze trends over time, and explore detailed statistics of weapons, maps, and modes — all via a web browser, without opening the game.

---

## 2. MVP Scope
### Features in Initial Release:
- Search for a player by name.
- Display player card (Avatar, platform, name).
- Main KPI cards:
  - K/D Ratio
  - Win Percentage
  - Kills Per Minute (KPM)
  - Score Per Minute (SPM)
  - Accuracy %
  - Time Played
  - Headshot Percentage
- Trend line chart for K/D over time (7, 14, 30 days).
- Detailed sortable/filterable tables:
  - Weapons: Kills, KPM, Accuracy, Headshots, Time Equipped
  - Maps: Win%, Matches, Time Played
  - Modes: Wins/Losses, Win%, Objectives, Time Played
- Date range filter.
- Manual data refresh button.

---

## 3. API Contract

Version compatibility note (temporary):
- Paths shown below use `{game}`. For MVP we will call `/bf5/...` and later switch to `/bf6/...` when available.

### 3.1 Endpoints Used:
1. **GET `/{game}/player`** (MVP: `/bf5/player`)
   - Params: `name` (string)
   - Returns: `results[]` with `personaId`, `nucleusId`, `name`
   - Purpose: Retrieve IDs for subsequent calls

2. **GET `/{game}/feslid`** (MVP: `/bf5/feslid`)
   - Params: `personaId` / `nucleusId`
   - Returns: `platform`, `avatar`, `name`
   - Purpose: Display profile details

3. **GET `/{game}/stats`** (MVP: `/bf5/stats`)
   - Params: `personaId`, optional: `format_values=true|false` (default: `true`)
   - Returns: Aggregates + Weapons + Maps + Modes
   - Field Note: `headshots` returns percentage (Headshot%), not count

4. **GET `/{game}/statsarray`** (MVP: `/bf5/statsarray`)
   - Params: `personaId`
   - Returns: Time-series data for K/D, Win%, Accuracy, KPM, Headshot%
   - Field Note: `headshots[]` returns historical Headshot% as numbers (0–100)

### 3.2 Rate Limits & Errors
- Policy: Unspecified — caching required server-side to reduce calls
- Expected Errors: 404 (player not found), 500 (server error), 429 (too many requests)
- Security: Public API, no key

### 3.3 Data Formats
- Percentages:
  - `/stats`: with `format_values=true` returns strings like `"7.87%"`; with `false` returns numeric like `7.87`
  - `/statsarray`: always returns numeric in range 0–100
- Time:
  - `/stats`: may return formatted text like `"74 days, 9:29:16"` — no conversion needed
  - If `secondsPlayed` exists: convert to `dd:hh:mm` when >24 hours

---

## 4. Data-to-UI Mapping

| KPI / UI Component | API Source               | Field              | Calculation / Notes |
|--------------------|--------------------------|--------------------|---------------------|
| K/D Ratio          | `/stats` (aggregates)    | `killDeath`        | Direct from API     |
| Win %              | `/stats` (aggregates)    | `winPercent`       | Percent             |
| KPM                | `/stats` (aggregates)    | `killsPerMinute`   | Direct              |
| SPM                | `/stats` (aggregates)    | `scorePerMinute`   | Direct              |
| Accuracy %         | `/stats` (aggregates)    | `accuracy`         | Percent             |
| Time Played        | `/stats` (aggregates)    | `timePlayed`       | Text from API or converted from seconds |
| Headshot %         | `/stats` (aggregates)    | `headshots`        | Percent; `/statsarray`: `headshots[]` |
| Weapon Table       | `/stats.weapons`         | Various            | Sort/filter enabled |
| Map Table          | `/stats.maps`            | Various            | Sort/filter enabled |
| Mode Table         | `/stats.gamemodes`       | Various            | Sort/filter enabled |
| KD Trend Graph     | `/statsarray`            | `killDeath`        | Time points         |
| Win% Trend Graph   | `/statsarray`            | `winPercent`       | Time points         |
| Accuracy Trend     | `/statsarray`            | `accuracy`         | Time points         |
| KPM Trend          | `/statsarray`            | `killsPerMinute`   | Time points         |

---

## 5. UX / System States

- **Loading state**: Skeleton loaders for KPI cards/tables/charts
- **Error state**: Error message + retry button
  - Suggested mapping:
    - 404: "Player not found" + retry
    - 429: "Too many requests, try again later" + retry
    - 500: "Server error, try again" + retry
- **No-data state**: Placeholder (“No data available”)
- **Refresh policy**: Manual refresh only in MVP
- **Date filter**: Default 30 days, UTC timezone
- **URL query params**: Save search, date, and filter in URL for sharing

- **Player search with multiple results**:
  - Show all matches with platform badge
  - User selects `personaId`
  - Save `personaId` in URL as `?pid=` for sharing/refresh

- **Table guidelines**:
  - Default sort: weapons by `kills` desc
  - Pagination if >200 rows, or virtualization
  - Percent format: two decimal places + `%`
  - Right-align numbers, adjust for RTL

- **Charts (`/statsarray`)**:
  - Daily sampling
  - Max range: 30 days
  - Missing data: show gap (no interpolation)

---

## 6. Tech Decisions

**Frontend:**
- React + TypeScript
- TailwindCSS (Dark Mode)
- React Query for fetching/caching (SWR behavior)
- Recharts for charts
- React Router for navigation

**Backend:**
- Node.js + Express
- Proxy to GameTools API (CORS prevention, hide IDs)
- Redis caching (5–15 min TTL)

- Validation: Zod/TypeScript runtime validation

---

## 7. Backend Proxy & Cache
- Example route: `/api/player/:name`
- Redis/Mem caching for short-lived static data
- Handle errors and return proper codes

- Recommended TTL per endpoint:
  - `/player`: 15 min
  - `/feslid`: 60 min
  - `/stats`: 5–10 min
  - `/statsarray`: 15–30 min

- Env variables:
  - `API_BASE`
  - `REDIS_URL`
  - `CACHE_TTL_PLAYER`, `CACHE_TTL_FESLID`, `CACHE_TTL_STATS`, `CACHE_TTL_STATSARRAY`

- Health Check:
  - Path: `/api/health` returns `{ status: "ok" }`

---

## 8. DB (Phase 2)
- players: id, personaId, platform, avatar
- snapshots: playerId, timestamp, KPIs
- weapons_stats / maps_stats / modes_stats: historical table data
- cron job for daily collection

---

## 9. Testing & CI/CD
- Unit tests: KPI calculations, formatting
- Integration tests: API calls mocked
- CI/CD: Build, Lint, Test on push
- Secrets in `.env`
- Deployment: Vercel for frontend, Render/Fly.io for backend

- E2E tests (Playwright): Search → KPI display → Weapons screen

---

## 10. Accessibility & RTL
- RTL support (Hebrew) with Tailwind
- High contrast for dark mode
- Full keyboard navigation

---

## 11. Analytics & Monitoring
- Sentry for error tracking
- Google Analytics for events (search, screen loads)

---

## 12. Roadmap
**Phase 1**: MVP as described  
**Phase 2**: Leaderboards, Compare Players, Heatmaps, Polling, DB snapshots
