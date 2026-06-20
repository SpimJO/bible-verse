# BibleVerse — System Architecture

> **Project:** Daily Bible verse sharing app (Word of God + Thoughts + Prayer)  
> **Stack:** `bibleverse-frontend` (React/Vite) + `bibleverse-backend` (Express/Prisma)  
> **Theme:** Amethyst Haze (Tailwind v4 + shadcn/ui)  
> **Principle:** Backend generates & stores content. Frontend fetches & displays only.

---

## 1. Product Vision

A **Verse of the Day** experience inspired by classic devotional sites. Each calendar day shows one devotional with three core sections:

| Section | Purpose | Typography |
|---------|---------|------------|
| **Word of God** | Primary scripture verse + reference | `font-serif` (Lora) |
| **Thoughts on Today's Verse** | Reflection / commentary on the verse | `font-serif` for body |
| **My Prayer** | Personal prayer inspired by the verse | `font-serif` for body |

Content **changes daily** and is **generated once on the backend**, then served to all users from cache/DB.

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           FRONTEND (Fetch Only)                          │
│  bibleverse-frontend                                                     │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────────────────────────┐   │
│  │  Pages   │  │ TanStack     │  │  Components                      │   │
│  │  Home    │──│ Query hooks  │──│  Header, VerseCard, Devotional,  │   │
│  │  Archive │  │ devotional.* │  │  Sidebar, ShareBar               │   │
│  └──────────┘  └──────────────┘  └─────────────────────────────────┘   │
│         │              │                                                 │
│         └────── xior HTTP client (api-key header) ──────────────────────┤
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼ REST JSON
┌─────────────────────────────────────────────────────────────────────────┐
│                           BACKEND (Generate + Serve)                     │
│  bibleverse-backend                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  Routes      │──│ Controllers  │──│  Services    │──│  Prisma DB │ │
│  │  /devotionals│  │ devotional   │  │  generation  │  │  MySQL     │ │
│  └──────────────┘  └──────────────┘  │  bible-api   │  └────────────┘ │
│                                       │  ai-content  │  ┌────────────┐ │
│  ┌──────────────┐                    └──────────────┘  │  Redis     │ │
│  │  Cron Job    │── triggers daily generation ──────────│  (cache)   │ │
│  │  (node-cron) │                                       └────────────┘ │
│  └──────────────┘                                                       │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼ (optional)
                          ┌──────────────────┐
                          │  External APIs   │
                          │  Bible text API  │
                          │  LLM (OpenAI etc)│
                          └──────────────────┘
```

### Responsibility Split

| Layer | Does | Does NOT |
|-------|------|----------|
| **Frontend** | Fetch, cache (TanStack Query), render UI, share links, SEO meta | Generate verses, call LLM, write devotional content |
| **Backend** | Generate daily content, persist, cache, expose read APIs, admin triggers | Render HTML, manage client routing |

---

## 3. Page Layout (UI Wireframe)

Reference: Verse of the Day layout (centered, clean, devotional feel).

```
┌────────────────────────────────────────────────────────────────────────┐
│  [Logo]  Verse of the Day                          [Search - Phase 2]  │
│          for Sunday, June 21st, 2026    [ Previous Devotionals ]       │
├────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    VERSE CARD (border-primary/20)                 │  │
│  │                                                                   │  │
│  │     "He who dwells in the shelter of the Most High will rest     │  │
│  │      in the shadow of the Almighty."                             │  │
│  │                                          — Psalm 91:1            │  │
│  │                                                                   │  │
│  │  Subscribe: [icons]              [Share] [Tweet]               │  │
│  └──────────────────────────────────────────────────────────────────┘  │
├───────────────────────────────┬────────────────────────────────────────┤
│  MAIN COLUMN (2/3)            │  SIDEBAR (1/3)                         │
│                               │                                        │
│  ┌─ Audio Player ─────────┐  │  Subscribe                             │
│  │ (Phase 2 - TTS/audio)   │  │  ─ Email                               │
│  └─────────────────────────┘  │  ─ Facebook / IG / X                   │
│                               │  ─ RSS                                 │
│  Thoughts on Today's Verse... │                                        │
│  [commentary paragraphs]      │                                        │
│                               │                                        │
│  ┌─ Supporting Scripture ──┐  │                                        │
│  │ Isaiah 57:15 quote      │  │                                        │
│  └─────────────────────────┘  │                                        │
│                               │                                        │
│  My Prayer                    │                                        │
│  [prayer text]                │                                        │
└───────────────────────────────┴────────────────────────────────────────┘
```

### Frontend Component Tree

```
src/
├── app/(root)/
│   ├── Home.tsx                 # Today's devotional (default route)
│   └── Archive.tsx              # Previous devotionals list (Phase 1b)
├── app/(root)/devotional/
│   └── [date].tsx               # Devotional by YYYY-MM-DD
├── components/app/
│   ├── layout/
│   │   ├── SiteHeader.tsx
│   │   ├── SiteFooter.tsx
│   │   └── PageContainer.tsx
│   ├── devotional/
│   │   ├── VerseCard.tsx        # Word of God
│   │   ├── ThoughtsSection.tsx  # Thoughts on Today's Verse
│   │   ├── PrayerSection.tsx    # My Prayer
│   │   ├── SupportingVerse.tsx  # Optional callout box
│   │   ├── DevotionalSkeleton.tsx
│   │   └── ShareBar.tsx
│   └── sidebar/
│       └── SubscribeSidebar.tsx
├── db/api/devotional.api.ts
├── db/queries/useDevotional.ts
├── types/app/devotional.type.ts
└── validators/devotional.validator.ts
```

---

## 4. Data Model (Prisma)

```prisma
model DailyDevotional {
  id                    String   @id @default(cuid())
  date                  DateTime @unique @db.Date   // calendar day (UTC or configured TZ)
  verse_text            String   @db.Text
  verse_reference       String   // e.g. "Psalm 91:1"
  verse_translation     String   @default("NIV")
  thoughts              String   @db.Text
  prayer                String   @db.Text
  supporting_verse_text String?  @db.Text
  supporting_reference  String?  // e.g. "Isaiah 57:15"
  slug                  String   @unique // e.g. "2026-06-21"
  status                DevotionalStatus @default(DRAFT)
  generated_at          DateTime @default(now())
  published_at          DateTime?
  created_at            DateTime @default(now())
  updated_at            DateTime @updatedAt

  @@index([date])
  @@index([status])
  @@map("daily_devotionals")
}

enum DevotionalStatus {
  DRAFT
  PUBLISHED
  FAILED
}

model GenerationLog {
  id            String   @id @default(cuid())
  target_date   DateTime @db.Date
  status        String   // success | failed | skipped
  error_message String?  @db.Text
  duration_ms   Int?
  created_at    DateTime @default(now())

  @@index([target_date])
  @@map("generation_logs")
}
```

### TypeScript Contract (shared shape for API responses)

```typescript
interface DailyDevotional {
  id: string;
  date: string;              // ISO date "2026-06-21"
  slug: string;
  wordOfGod: {
    text: string;
    reference: string;
    translation: string;
  };
  thoughts: string;          // markdown or plain text
  prayer: string;
  supportingScripture?: {
    text: string;
    reference: string;
  };
  publishedAt: string | null;
}
```

---

## 5. API Design

Base path: `GET/POST /api/v1` (matches existing boilerplate).

### Public (read-only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/devotionals/today` | Today's published devotional. 404 if not yet generated. |
| `GET` | `/devotionals/:slug` | By slug `YYYY-MM-DD`. |
| `GET` | `/devotionals` | Paginated archive. Query: `?page=1&limit=30&month=2026-06` |

**Response envelope** (existing `Api` base class):

```json
{
  "message": "Today's Devotional",
  "statusCode": 200,
  "timestamp": "2026-06-21T00:00:00.000Z",
  "data": {
    "devotional": { /* DailyDevotional */ }
  }
}
```

### Internal / Admin (protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/devotionals/generate` | Generate for `?date=2026-06-21`. Cron + admin only. |
| `POST` | `/devotionals/:slug/publish` | Move DRAFT → PUBLISHED. |
| `GET` | `/devotionals/generation/status` | Last generation log entries. |

**Security stack** (follow boilerplate):
- Public reads: `apiKeyMiddleware` only
- Admin writes: `apiKeyMiddleware` + `authMiddleware` + role check (future)

---

## 6. Content Generation Pipeline (Backend)

This is the **core backend responsibility**. Frontend never participates in generation.

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Cron 00:05  │────▶│ DevotionalService │────▶│ Check DB: exists│
│ (daily TZ)  │     │ .generateForDate()│     │ for target date?  │
└─────────────┘     └──────────────────┘     └────────┬────────┘
                                                       │
                       ┌───────────────────────────────┘
                       ▼
              ┌─────────────────┐
              │ 1. Pick verse   │  Rotation algorithm OR curated list
              │    (Bible API)  │  Avoid repeats within N days
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │ 2. LLM generate │  Prompt: thoughts + prayer + optional
              │    commentary   │  supporting scripture based on verse
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │ 3. Validate     │  Zod schema, length limits, no empty
              │    & sanitize   │  fields, reference format check
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │ 4. Save DB      │  status: PUBLISHED (or DRAFT for review)
              │    + Redis cache│  TTL until end of calendar day
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │ 5. Log result   │  GenerationLog success/fail
              └─────────────────┘
```

### Generation Service Structure

```
src/
├── services/
│   ├── devotional/
│   │   ├── devotional.service.ts       # orchestrator
│   │   ├── verse-picker.service.ts     # rotation / Bible API
│   │   ├── content-generator.service.ts # LLM prompts
│   │   └── devotional.mapper.ts        # DB → API DTO
│   └── cron/
│       └── daily-devotional.cron.ts
├── network/
│   ├── controllers/devotional.controller.ts
│   └── routes/devotional.route.ts
```

### Verse Selection Strategy (Phase 1)

1. **Curated seed list** — JSON file of 365+ verse references in `src/data/verses.json`
2. **Day-of-year index** — `dayOfYear % verses.length` for deterministic daily rotation
3. **Fetch text** — Bible API (e.g. API.Bible, ESV API) using `verse_reference`
4. **Phase 2** — AI-assisted verse selection with theme awareness

### LLM Prompt Outline

```
System: You are a Christian devotional writer. Write biblically sound,
encouraging, non-denominational reflections. Never invent scripture quotes.

User:
Verse: {verse_text} — {verse_reference}

Generate JSON:
{
  "thoughts": "2-3 paragraphs of reflection...",
  "prayer": "1 paragraph first-person prayer...",
  "supportingScripture": { "text": "...", "reference": "..." }
}
```

---

## 7. Caching Strategy

| Key | TTL | When |
|-----|-----|------|
| `devotional:today` | Until midnight (TZ) | After generation or first fetch |
| `devotional:slug:{date}` | 24h+ | Immutable once published |
| `devotional:archive:page:{n}` | 1h | List endpoint |

**Cache-aside pattern:**
1. Check Redis → hit → return
2. Miss → Prisma → set Redis → return

On generation success: invalidate `devotional:today` and archive list keys.

---

## 8. Frontend Data Flow

```
Home.tsx
  └── useTodayDevotional()          // TanStack Query
        └── devotionalApi.getToday()
              └── GET /api/v1/devotionals/today

Query config:
  staleTime: 5 * 60 * 1000          // 5 min (content is daily)
  refetchOnWindowFocus: true        // catch midnight rollover
  retry: 2
```

**Frontend rules:**
- No business logic for verse selection
- No localStorage of devotional content as source of truth
- Format dates with `Intl.DateTimeFormat` (e.g. "Sunday, June 21st, 2026")
- Use `font-serif` for scripture and devotional body; `font-sans` for UI chrome

---

## 9. Theme — Amethyst Haze

Apply the provided OKLCH theme to `bibleverse-frontend/src/index.css`.

| Token | Usage |
|-------|-------|
| `--primary` | Header title, links, verse card border accent |
| `--secondary` | Audio player box, section backgrounds |
| `--accent` | Share buttons, hover states |
| `--muted` | Date subtitle, supporting scripture box |
| `--card` | Verse card background |
| `font-serif` (Lora) | Scripture, thoughts, prayer |
| `font-sans` (Geist) | Navigation, sidebar, buttons |

**Dark mode:** Full `.dark` variant provided — add theme toggle in header (Phase 1b).

---

## 10. Routes (Frontend)

| Path | Page | Auth |
|------|------|------|
| `/` | Today's devotional | Public |
| `/devotional/:date` | Devotional by date | Public |
| `/archive` | Previous devotionals grid/list | Public |
| `/auth/login` | Admin login | Existing |
| `/dashboard` | Admin: trigger generation, preview drafts | Protected |

---

## 11. Environment Variables

### Backend (`.env`)

```env
# Existing
PORT=5000
DATABASE_URL=mysql://...
REDIS_URL=redis://localhost:6379

# New
DEVOTIONAL_TIMEZONE=Asia/Manila
BIBLE_API_KEY=
BIBLE_API_BASE_URL=https://api.scripture.api.bible/v1
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
CRON_DEVOTIONAL_SCHEDULE=5 0 * * *    # 00:05 daily
DEVOTIONAL_AUTO_PUBLISH=true
```

### Frontend (`.env`)

```env
VITE_BACKEND_BASE_URL=http://localhost:5000
VITE_API_KEY=...
VITE_BRAND_NAME=Verse of the Day
```

---

## 12. Implementation Phases

### Phase 1 — MVP (Core Loop)
- [ ] Prisma schema + migration
- [ ] Devotional service + generation (curated verses + LLM)
- [ ] Cron job for daily generation
- [ ] Public API: `today`, `by slug`, `list`
- [ ] Frontend: theme, Home page, VerseCard, Thoughts, Prayer
- [ ] TanStack Query integration
- [ ] Loading skeletons + error states

### Phase 1b — Archive & Polish
- [ ] Archive page with pagination
- [ ] `/devotional/:date` route
- [ ] Share bar (Web Share API + Twitter intent)
- [ ] Dark mode toggle
- [ ] SEO: react-helmet / meta tags per day

### Phase 2 — Enhancements
- [ ] Audio player (TTS generation on backend)
- [ ] Email subscribe (backend + provider)
- [ ] Admin dashboard: preview, manual generate, edit
- [ ] Search devotionals
- [ ] RSS feed (`/api/v1/devotionals/rss`)

### Phase 3 — Scale
- [ ] CDN cache headers on public endpoints
- [ ] Multiple Bible translations
- [ ] i18n (Tagalog / English)

---

## 13. File Checklist (New Files)

### Backend
```
prisma/schema.prisma                          # extend models
src/data/verses.json                          # curated verse list
src/services/devotional/devotional.service.ts
src/services/devotional/verse-picker.service.ts
src/services/devotional/content-generator.service.ts
src/services/devotional/devotional.mapper.ts
src/services/cron/daily-devotional.cron.ts
src/network/controllers/devotional.controller.ts
src/network/routes/devotional.route.ts
src/validators/devotional.validator.ts
src/types/devotional.d.ts
```

### Frontend
```
src/index.css                                 # Amethyst Haze theme
src/validators/devotional.validator.ts
src/types/app/devotional.type.ts
src/db/api/devotional.api.ts
src/db/queries/useDevotional.ts
src/components/app/layout/SiteHeader.tsx
src/components/app/devotional/VerseCard.tsx
src/components/app/devotional/ThoughtsSection.tsx
src/components/app/devotional/PrayerSection.tsx
src/components/app/devotional/SupportingVerse.tsx
src/components/app/devotional/DevotionalSkeleton.tsx
src/components/app/sidebar/SubscribeSidebar.tsx
src/app/(root)/Home.tsx                       # rebuild
src/app/(root)/Archive.tsx
src/routes/routers/devotional.routes.ts
```

---

## 14. Error & Edge Cases

| Scenario | Backend behavior | Frontend behavior |
|----------|------------------|-------------------|
| No devotional for today yet | 404 + `{ retryAfter }` | Show "Today's verse is being prepared" |
| Generation failed | `status: FAILED` in log | Friendly error + link to yesterday |
| Duplicate generation | Skip if PUBLISHED exists | N/A |
| Midnight rollover | Cron pre-generates; cache expires | Refetch on focus |
| Invalid date slug | 404 | Redirect to archive |

---

## 15. Testing Strategy

| Layer | What to test |
|-------|--------------|
| Backend unit | Verse picker rotation, mapper, Zod validation |
| Backend integration | API endpoints, generation pipeline (mock LLM) |
| Frontend unit | Component render with mock data |
| E2E (Phase 2) | Home loads today's verse, archive pagination |

---

## 16. Related Documents

- [AI Developer Role](./AI_DEVELOPER_ROLE.md) — drag this into Cursor/AI for implementation context
- `bibleverse-frontend/.cursor/code.md` — frontend conventions
- `bibleverse-backend/.github/copilot-instructions.md` — backend conventions

---

*Last updated: June 21, 2026*
