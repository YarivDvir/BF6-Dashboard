# GameTools Dashboard – Extended MVP Specification

## 1. חזון המוצר
מערכת Dashboard אינטראקטיבית להצגת נתוני שחקנים במשחקי Battlefield.
מיקוד הממשק: BF6. בשלב ה-MVP נשתמש בנתוני BF5 דרך GameTools API עד לעדכון ה-API של BF6,
ולאחר יציאת המשחק נבצע התאמות אינטגרציה ל-BF6.
הכלי מיועד לשחקנים שרוצים לעקוב אחרי הביצועים שלהם,
לנתח מגמות לאורך זמן, ולבחון סטטיסטיקות מפורטות של נשקים, מפות ומצבים — הכל דרך הדפדפן, ללא צורך לפתוח את המשחק.

---

## 2. הגדרת MVP
### פיצ’רים בגרסה ראשונה:
- חיפוש שחקן לפי שם.
- הצגת כרטיס שחקן (Avatar, פלטפורמה, שם).
- כרטיסי KPI עיקריים:
  - K/D Ratio
  - Win Percentage
  - Kills Per Minute (KPM)
  - Score Per Minute (SPM)
  - Accuracy %
  - Time Played
  - Headshot Percentage
- גרף מגמות (קו) ל־K/D לאורך זמן (7, 14, 30 יום).
- טבלאות מפורטות עם חיפוש/מיון:
  - נשקים: Kills, KPM, Accuracy, Headshots, Time Equipped
  - מפות: Win%, Matches, Time Played
  - מצבים: Wins/Losses, Win%, Objectives, Time Played
- סינון לפי תאריכים.
- עדכון נתונים ידני (כפתור Refresh).

---

## 3. חוזה API

הערת תאימות גרסה (מ זמני):
- היעד הוא BF6, אך בשלב ה-MVP נצרוך את ה-API של BF5.
- כל הדוגמאות המופיעות בהמשך עם נתיב `bf2042` יש לקרוא כמשתנה `{game}`. בפועל נשתמש ב-`/bf5/...` בשלב זה,
  ונחליף ל-`/bf6/...` כשיהיה זמין.

### 3.1 Endpoints בשימוש:
1. **GET `/ {game} /player`** (MVP: `/bf5/player`)
   - פרמטרים: `name` (string)
   - מחזיר: מערך `results[]` עם `personaId`, `nucleusId`, `name`
   - שימוש: קבלת מזהים להמשך קריאות

2. **GET `/ {game} /feslid`** (MVP: `/bf5/feslid`)
   - פרמטרים: `personaId` / `nucleusId`
   - מחזיר: `platform`, `avatar`, `name`
   - שימוש: הצגת פרטי פרופיל

3. **GET `/ {game} /stats`** (MVP: `/bf5/stats`)
   - פרמטרים: `personaId`, אופציונלי: `format_values=true|false` (ברירת מחדל: `true`)
   - מחזיר: Aggregates + Weapons + Maps + Modes
   - שימוש: טעינת KPIs, טבלאות נשקים/מפות/מצבים
   - הבהרות שדה: `headshots` מחזיר אחוז (Headshot%), לא ספירה

4. **GET `/ {game} /statsarray`** (MVP: `/bf5/statsarray`)
   - פרמטרים: `personaId`
   - מחזיר: נתונים לאורך זמן (K/D, Win%, Accuracy, KPM, Headshot%)
   - שימוש: גרפי מגמות
   - הבהרות שדה: `headshots[]` מחזיר היסטוריית Headshot% במספרים בתחום 0–100

### 3.2 Rate limits & Errors
- מדיניות: לא ידוע רשמית — נדרש קאשינג בצד שרת להפחתת קריאות
- שגיאות צפויות: 404 (שחקן לא נמצא), 500 (שגיאת שרת), 429 (יותר מדי קריאות)
- אבטחה: API ציבורי, אין מפתח

### 3.3 פורמטי נתונים
- אחוזים:
  - ב־`/stats`: כאשר `format_values=true` (ברירת מחדל) הערכים חוזרים כמחרוזות, למשל: "7.87%". כאשר `format_values=false` הערכים חוזרים כמספרים, למשל: `7.87`.
  - ב־`/statsarray`: הערכים תמיד חוזרים כמספרים בתחום 0–100.
- זמן:
  - ב־`/stats`: שדות זמן עשויים לחזור כטקסט מוכן (לדוגמה: "74 days, 9:29:16") — אין צורך להמיר להצגה.
  - אם קיים שדה שניות (למשל `secondsPlayed`): להמיר ל־`dd:hh:mm` כאשר הערך מעל 24 שעות.

---

## 4. מיפוי נתונים ל־UI

| KPI / רכיב UI      | מקור API                 | שדה                | חישוב / הערות |
|--------------------|--------------------------|--------------------|---------------|
| K/D Ratio          | `/stats` (aggregates)    | `killDeath`        | ישירות מה־API |
| Win %              | `/stats` (aggregates)    | `winPercent`       | אחוז           |
| KPM                | `/stats` (aggregates)    | `killsPerMinute`   | ישירות         |
| SPM                | `/stats` (aggregates)    | `scorePerMinute`   | ישירות         |
| Accuracy %         | `/stats` (aggregates)    | `accuracy`         | אחוז           |
| Time Played        | `/stats` (aggregates)    | `timePlayed`       | טקסט מוכן מה־API; אם `secondsPlayed` קיים → המרה ל־`dd:hh:mm` |
| Headshot %         | `/stats` (aggregates)    | `headshots`        | אחוז; ב־`/statsarray`: `headshots[]` |
| Weapon Table       | `/stats.weapons`         | מגוון              | עם מיון/סינון |
| Map Table          | `/stats.maps`            | מגוון              | עם מיון/סינון |
| Mode Table         | `/stats.gamemodes`       | מגוון              | עם מיון/סינון |
| KD Trend Graph     | `/statsarray`            | `killDeath`        | נקודות זמן    |
| Win% Trend Graph   | `/statsarray`            | `winPercent`       | נקודות זמן    |
| Accuracy Trend     | `/statsarray`            | `accuracy`         | נקודות זמן    |
| KPM Trend          | `/statsarray`            | `killsPerMinute`   | נקודות זמן    |

---

## 5. UX / מצבי מערכת

- **Loading state**: Skeleton loaders לכל כרטיס KPI/טבלה/גרף
- **Error state**: הודעת שגיאה + אפשרות לנסות שוב
  - מיפוי מוצע:
    - 404: "שחקן לא נמצא" + כפתור "נסה שוב"
    - 429: "יותר מדי בקשות, נסה שוב בעוד מספר דקות" + כפתור "נסה שוב"
    - 500: "שגיאה בשרת, נסה שוב" + כפתור "נסה שוב"
- **No-data state**: הצגת placeholder (“אין נתונים זמינים”)
- **Refresh policy**: ריענון ידני בלבד ב-MVP
- **Date filter**: ברירת מחדל 30 יום אחרונים, Timezone UTC
- **URL query params**: שמירת חיפוש, תאריכים, וסינון ב-URL לשיתוף

- **התנהגות חיפוש שחקן וריבוי תוצאות**:
  - הצגת כל ההתאמות כולל פלטפורמה (Badge)
  - בחירת `personaId` על ידי המשתמש
  - שמירת `personaId` ב־URL כ־`?pid=` לצורך שיתוף וריענון

- **כללי טבלאות**:
  - מיון ברירת מחדל: טבלת נשקים לפי `kills` (יורד)
  - פג’ינציה אם מעל 200 שורות, או שימוש בוירטואליזציה
  - פורמט אחוזים עקבי: שתי ספרות אחרי הנקודה וסימן `%` בסוף
  - יישור מספרים לימין, יישור טקסט לשמאל/ימין לפי RTL

- **גרפים (`/statsarray`)**:
  - דגימה יומית
  - טווח מקסימלי: 30 יום
  - נתונים חסרים מוצגים כ"חור" (ללא אינטרפולציה)

---

## 6. החלטות טכנולוגיות

**Frontend:**
- React + TypeScript
- TailwindCSS (Dark Mode)
- React Query ל-fetching וקאשינג (החזרת קאש מיידי וריענון ברקע, SWR)
- Recharts לגרפים
- React Router לניווט

**Backend:**
- Node.js + Express
- Proxy ל-API GameTools (מניעת CORS והסתרת מזהים)
- קאשינג Redis לזמן קצר (5-15 דקות)

- ולידציה: שימוש ב־Zod/TypeScript runtime validation לאימות תגובות API

---

## 7. Backend Proxy & Cache
- Route לדוגמה: `/api/player/:name`
- מימוש קאשינג ב-Redis/Mem לנתונים סטטיים זמניים
- טיפול בשגיאות והחזרת קוד מתאים

- TTL מומלץ לפי Endpoint:
  - `/player`: 15 דקות
  - `/feslid`: שעה
  - `/stats`: 5–10 דקות
  - `/statsarray`: 15–30 דקות

- משתני סביבה (דוגמאות):
  - `API_BASE`
  - `REDIS_URL`
  - `CACHE_TTL_PLAYER`, `CACHE_TTL_FESLID`, `CACHE_TTL_STATS`, `CACHE_TTL_STATSARRAY`

- Health Check:
  - נתיב: `/api/health` מחזיר `{ status: "ok" }`

---

## 8. DB (שלב שני)
- players: id, personaId, platform, avatar
- snapshots: playerId, timestamp, KPIs
- weapons_stats / maps_stats / modes_stats: נתוני טבלאות להיסטוריה
- מנגנון cron לאיסוף יומי

---

## 9. בדיקות & CI/CD
- בדיקות יחידה: חישובי מדדים, פורמטים
- בדיקות אינטגרציה: קריאות API Mocked
- CI/CD: Build, Lint, Test בכל push
- ניהול סודות ב-.env
- פריסה: Vercel ל-Frontend, Render/Fly.io ל-Backend

- בדיקות E2E (Playwright): זרימת חיפוש → תצוגת KPIs → מעבר למסך Weapons

---

## 10. נגישות ו-RTL
- תמיכה ב-RTL (עברית) עם Tailwind
- ניגודיות גבוהה לדארק-מוד
- ניווט מקלדת מלא

---

## 11. אנליטיקות ומעקב
- Sentry לשגיאות
- Google Analytics לאירועים (חיפוש, טעינת מסכים)

---

## 12. Roadmap קצר
**שלב ראשון**: MVP כמתואר
**שלב שני**: Leaderboards, Compare Players, Heatmaps, Polling, DB snapshots
