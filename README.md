# Vexifer

**Master the national flags of all 195 sovereign countries through continent-based lessons, active recall, and local-first progress tracking.**

![Next.js 15](https://img.shields.io/badge/Next.js-15.5-000000?logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19.3-149eca?logo=react&logoColor=white)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5.9-3178c6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth_%26_Postgres-3fcf8e?logo=supabase&logoColor=white)
![Flags](https://img.shields.io/badge/Flags-195_Bundled_SVGs-a6a77a)
![Tests](https://img.shields.io/badge/Vitest-62%2F62_passing-16a34a?logo=vitest&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-64748b)

![Vexifer System Architecture](docs/assets/architecture.svg)

> **Diagram Color Key (used across every diagram in this README):**
> **Blue** = Interface · **Green** = Backend / Edge · **Purple** = Logic · **Orange** = Data / Storage · **Grey** = External Services · **Dashed border** = Planned (not yet implemented)

---

## Table of Contents

- [What and Why](#what-and-why)
- [Design Philosophy](#design-philosophy)
- [Features](#features)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
  - [Main Learning Workflow](#main-learning-workflow)
  - [Request Sequence: Typed Recall & Cloud Sync](#request-sequence-typed-recall--cloud-sync)
  - [Data Model & Storage](#data-model--storage)
  - [Curriculum & Continent Breakdown](#curriculum--continent-breakdown)
  - [Answer Normalization, Mastery Score & Flag Wall](#answer-normalization-mastery-score--flag-wall)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Environment Variables](#setup--environment-variables)
- [Running & Testing](#running--testing)
- [Usage Examples](#usage-examples)
- [Roadmap](#roadmap)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

---

## What and Why

Learning all 195 national flags in a single flat quiz overwhelms short-term memory, while gamified trivia apps reward guesswork over lasting recall. **Vexifer** is a calm, editorial study workspace built for focused solo learning:

- **Clear scope:** 193 UN Member States plus 2 UN Observer States — **Palestine (`PS`)** and **Vatican City / Holy See (`VA`)** — for exactly **195 sovereign countries**.
- **Chunked by geography:** Countries are assigned deterministically to one primary continent and split into sequential lessons of **5, 10 (default), or 15 flags**.
- **Active recall built in:** Every lesson pairs a guided **Study** walkthrough with three practice modes: **Multiple Choice**, **Typed Recall** (with alias and diacritic normalization), and **Flashcards** (self-rated).
- **Works offline for study:** All 195 country records and vector flag SVGs are bundled locally. Guest learners can use the full study and practice flow without an account or external flag API.
- **Optional cloud sync:** Connecting a Supabase project enables email/password authentication, Row Level Security (RLS) Postgres storage, and guided migration from browser `localStorage`.

---

## Design Philosophy

1. **Exposure, recall, and mastery are different:** Viewing a flag marks it *introduced*; recalling it under test updates recall stats and mastery score. The product principle documented in `Spec.md` is *"Seeing a flag is exposure. Answering correctly is recall. Remembering it across separate days is mastery."* (Cross-day mastery gating is still planned — see [Features](#features).)
2. **Identity-based progress:** Progress is always keyed by **ISO 3166-1 alpha-2 country code** (e.g., `JP`, `NP`, `GQ`), never by array index or lesson position. Switching your pace from 10 to 5 or 15 flags re-chunks lessons without losing introduced flags.
3. **Zero runtime external flag APIs:** Every SVG lives in `public/flags/*.svg` and every record lives in `data/countries.json`. The external dataset (`mledoze/countries`) is only fetched by offline build/audit scripts.
4. **Authentic flag proportions:** `FlagImage` uses `object-fit: contain` so non-standard aspect ratios — such as **Nepal** (`NP`, double pennant), **Switzerland** (`CH`, 1:1), **Vatican City** (`VA`, 1:1), and **Qatar** (`QA`, 11:28) — render without cropping or stretching.
5. **Restrained editorial UI:** Three centralized dark palettes live in `src/lib/theme.ts` (`editorial-warm` default, `nordic-frost`, and `monastic-terracotta`), paired with `prefers-reduced-motion` support on the animated landing wall.

---

## Features

| Feature | Status | Details (verified in codebase) |
| :--- | :---: | :--- |
| **195 bundled countries & SVGs** | Working | `data/countries.json` + `public/flags/*.svg`; zero runtime flag API calls. |
| **7-continent curriculum & rules** | Working | Deterministic transcontinental mapping; Antarctica honestly excluded (0 states). |
| **Configurable lesson pace (5 / 10 / 15)** | Working | Onboarding modal + dashboard "Change" pace setting; re-chunks lessons cleanly. |
| **Animated landing flag wall** | Working | `MovingFlagWall`: 9 alternating CSS columns, 50% seamless loop, `prefers-reduced-motion`. |
| **Study mode** | Working | Fisher-Yates shuffle, keyboard `←`/`→`/`Enter` navigation, reload preservation via `sessionStorage`. |
| **Practice: Multiple Choice** | Working | 4 distinct options (1 target + 3 distractors) drawn from all 195 countries. |
| **Practice: Typed Recall** | Working | Strips diacritics/punctuation, accepts official names & curated `APPROVED_ALIASES`. |
| **Practice: Flashcards** | Working | Reveal answer + self-rating (`again`, `hard`, `good`, `easy`). |
| **Flag Explorer** | Working | Search by name, official name, capital, ISO alpha-2 or alpha-3; filter by continent tab. |
| **Dynamic Next Lesson recommendation** | Working | `getNextLessonRecommendation()` resumes unfinished sessions or advances sequentially. |
| **Local-first persistence (schema v1)** | Working | Validated `localStorage` storage for progress and preferences; SSR memory fallback. |
| **Supabase Auth (optional)** | Working | Login, signup (with `display_name`), forgot/reset password, PKCE callback, open-redirect sanitizer. |
| **Cloud persistence & migration prompt** | Partial | Syncs `profiles` (`lesson_size`, `onboarding_completed`) and `flag_progress` (`introduced`, `mastery`, `recall_attempts`, `correct_attempts`) with RLS. `completedBatches`, `lastSession`, and exact per-attempt mode/rating history stay local-only (cloud reloads reconstruct history entries as `mode: 'multiple-choice'`). |
| **Centralized theme palettes** | Partial | 3 palettes defined in `src/lib/theme.ts` and injected via `:root` variables; switched in code (`ACTIVE_THEME_NAME`), no UI toggle yet. |
| **Controlled fallback for missing assets** | Partial | `FlagImage` shows a local ISO fallback card on missing/broken SVG; invalid `countries.json` throws at module load. |
| **Automated unit test suite** | Working | 62/62 Vitest tests passing across 6 suites (`auth`, `cloud-persistence`, `countries`, `flag`, `learning-workflow`, `theme`). |
| **Adaptive spaced repetition scheduler** | Planned | Placeholder notice on `/learn` labeled "Phase 3 Review Scheduler". |
| **3-stage mastery (Learning / Familiar / Mastered)** | Planned | Currently computes a 0–100 `calculateMasteryScore` from volume × accuracy without multi-day spacing rules. |
| **Confusing-flag comparisons & visual tags** | Planned | `data/visual-features.json` contains 195 empty stub entries (`[]` / `null`). |
| **Progress JSON export & restore backup** | Planned | Listed in `Spec.md` and `CHECKLIST.md`; not yet implemented in `src/`. |

---

## Architecture

Vexifer is structured as a **Next.js 15 App Router** application with clean separation between UI routes, edge auth middleware, pure TypeScript domain logic, static local data, and optional Supabase persistence (see the [hero architecture diagram](#vexifer) above).

- **Interface (`src/app/`, `src/components/`):** Landing page (`/`), learning dashboard (`/learn`), continent lesson lists (`/learn/continents/[continent]`), study and practice runners (`/learn/study/...`, `/learn/practice/...`), flag explorer (`/learn/explorer`), and authentication pages (`/login`, `/signup`, `/forgot-password`, `/reset-password`).
- **Backend / Edge (`src/middleware.ts`, `src/app/auth/callback/route.ts`):** Refreshes Supabase cookie sessions on non-static requests, redirects signed-in users away from guest auth forms, guards `/reset-password`, and exchanges PKCE/verification codes via `sanitizeRedirectUrl()`.
- **Logic (`src/lib/`):** Pure TypeScript modules for country validation (`countries.ts`), lesson chunking (`batches.ts`), answer evaluation (`answers.ts`), session shuffling (`session.ts`), preferences (`preferences.ts`), local progress & recommendation (`progress.ts`), cloud merge & repository (`progress/merge.ts`, `progress/repository.ts`), and theme tokens (`theme.ts`).
- **Data (`data/`, `public/flags/`, browser storage):** Static JSON registry, 195 local SVGs, `localStorage` v1 progress/preferences, and `sessionStorage` active study order.
- **External Services (`supabase/`, `scripts/`):** Supabase Auth + PostgreSQL (runtime, optional) and `mledoze/countries` JSON on GitHub (offline build/audit scripts only).

---

## How It Works

### Main Learning Workflow

```mermaid
flowchart TD
    Landing["Landing Page (/)<br/>MovingFlagWall (9 cols)"]:::ui
    Dashboard["Dashboard (/learn)<br/>Pace · Analytics · Next Lesson"]:::ui
    AuthCheck{"Signed in &<br/>Supabase ready?"}:::logic
    MigrateCheck{"Unmigrated local<br/>progress?"}:::logic
    Migrate["Merge Prompt<br/>mergeLocalAndCloudProgress()"]:::logic
    Study["Study Mode<br/>Shuffle · Keyboard · sessionStorage"]:::ui
    Practice{"Choose Practice<br/>Mode"}:::ui
    MCQ["Multiple Choice<br/>4 distinct options"]:::ui
    Typed["Typed Recall<br/>Normalize & APPROVED_ALIASES"]:::ui
    Card["Flashcard<br/>Again / Hard / Good / Easy"]:::ui
    Repo["LearningRepository<br/>savePracticeAttempt()"]:::logic
    Local["localStorage v1<br/>(updated first)"]:::data
    Cloud["Supabase Postgres<br/>flag_progress upsert (RLS)"]:::ext
    SRS["SRS Review Scheduler<br/>Multi-day intervals (Phase 3)"]:::planned

    Landing --> Dashboard
    Dashboard --> AuthCheck
    AuthCheck -->|Yes| MigrateCheck
    AuthCheck -->|No / Guest| Study
    MigrateCheck -->|Yes| Migrate --> Study
    MigrateCheck -->|No| Study
    Study --> Practice
    Practice --> MCQ --> Repo
    Practice --> Typed --> Repo
    Practice --> Card --> Repo
    Repo --> Local
    Repo -.->|if signed in| Cloud
    Local -.-> SRS
    Cloud -.-> SRS

    classDef ui fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef logic fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-width:2px
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef ext fill:#e2e8f0,stroke:#64748b,color:#1e293b,stroke-width:2px
    classDef planned fill:#ffffff,stroke:#9333ea,color:#581c87,stroke-width:2px,stroke-dasharray:5 5
```

### Request Sequence: Typed Recall & Cloud Sync

This sequence mirrors `src/app/learn/practice/[continent]/[batchIndex]/page.tsx`, `src/lib/answers.ts`, `src/lib/progress/repository.ts`, and `supabase/migrations/20261023_init_schema.sql`.

```mermaid
sequenceDiagram
    autonumber
    actor Learner
    participant UI as Practice Page (/learn/practice/...)
    participant Answers as answers.ts (evaluateTypedAnswer)
    participant Repo as LearningRepository (repository.ts)
    participant LS as localStorage (v1 schema)
    participant SB as Supabase Auth & Postgres (RLS)

    rect rgb(219, 234, 254)
        Note over Learner,UI: Phase 1 — Interface Submission
        Learner->>UI: Types "Côte d'Ivoire" and submits
        UI->>Answers: evaluateTypedAnswer(input, targetCountry)
    end

    rect rgb(243, 232, 255)
        Note over Answers,Repo: Phase 2 — Normalization & Local Write
        Answers-->>UI: isCorrect=true, normalized="cote d ivoire"
        UI->>UI: Show feedback banner & update score
        UI->>Repo: savePracticeAttempt(CI, typed, true)
        Repo->>LS: recordPracticeAttempt() appends attempt
    end

    rect rgb(226, 232, 240)
        Note over Repo,SB: Phase 3 — Optional Cloud Sync
        Repo->>SB: auth.getUser()
        alt Authenticated user
            SB-->>Repo: user (id)
            Repo->>SB: SELECT flag_progress by user_id & code
            SB-->>Repo: existing row (or null)
            Repo->>Repo: calculateMasteryScore(attempts+1, correct+1)
            Repo->>SB: UPSERT flag_progress (RLS auth.uid() = user_id)
            SB-->>Repo: OK
        else Guest or unconfigured
            SB-->>Repo: null (skip cloud write, keep local)
        end
    end
```

### Data Model & Storage

```mermaid
flowchart LR
    subgraph StaticData ["Bundled Assets (Data)"]
        Countries["data/countries.json (195)<br/>id · code · isoAlpha3 · name<br/>officialName · region · capital<br/>flagAssetPath (/flags/*.svg)"]:::data
        VisualStub["data/visual-features.json (Stub)<br/>195 empty records:<br/>visualFeatures · similarCountryIds<br/>difficulty: null"]:::planned
    end

    subgraph LocalStore ["Browser Storage (Data)"]
        StudySess["StudySessionState (sessionStorage)<br/>world_flags_study_session_*<br/>shuffledCountryCodes · currentIndex"]:::data
        UserProg["UserProgress (localStorage v1)<br/>world_flags_learner_progress_v1<br/>introducedCountryCodes · completedBatches<br/>practiceHistory · lastSession"]:::data
        Prefs["LearningPreferences (localStorage)<br/>world_flags_learning_preferences_v1<br/>lessonSize (5/10/15) · onboardingCompleted"]:::data
    end

    subgraph CloudDB ["Supabase PostgreSQL (External · RLS)"]
        FlagProg["public.flag_progress<br/>PK: (user_id, country_code)<br/>introduced · mastery (0..100)<br/>recall_attempts · correct_attempts"]:::ext
        Profiles["public.profiles<br/>PK/FK: id → auth.users.id<br/>display_name · lesson_size (5/10/15)<br/>onboarding_completed"]:::ext
        AuthUsers["auth.users<br/>PK: id (UUID)<br/>email · raw_user_meta_data"]:::ext
    end

    Countries -.->|"ISO alpha-2"| StudySess
    Countries -.->|"ISO alpha-2"| UserProg
    UserProg <-->|"merge progress"| FlagProg
    Prefs <-->|"sync profile prefs"| Profiles
    AuthUsers -->|"handle_new_user() trigger"| Profiles
    AuthUsers -->|"1:N cascade"| FlagProg

    style StaticData fill:#fff7ed,stroke:#fdba74,color:#7c2d12,stroke-width:1.5px
    style LocalStore fill:#fff7ed,stroke:#fdba74,color:#7c2d12,stroke-width:1.5px
    style CloudDB fill:#f1f5f9,stroke:#94a3b8,color:#1e293b,stroke-width:1.5px
    classDef ext fill:#e2e8f0,stroke:#64748b,color:#1e293b,stroke-width:2px
    classDef data fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef planned fill:#ffffff,stroke:#ea580c,color:#7c2d12,stroke-width:2px,stroke-dasharray:5 5
```

### Curriculum & Continent Breakdown

Each country is mapped to exactly one primary continent in `src/lib/countries.ts` (`resolvePrimaryContinent`):

| Continent | Sovereign States | Rule / Transcontinental Notes | Lessons @ 5 | Lessons @ 10 (default) | Lessons @ 15 |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **Africa** | 54 | `region === 'Africa'` (includes Egypt `EG`) | 11 | 6 | 4 |
| **Asia** | 47 | `region === 'Asia'` (includes `TR`, `AM`, `AZ`, `GE`, `CY`, `PS`) | 10 | 5 | 4 |
| **Europe** | 45 | `region === 'Europe'` (includes Russia `RU`, Vatican City `VA`) | 9 | 5 | 3 |
| **North America** | 23 | `region === 'Americas' && subregion !== 'South America'` | 5 | 3 | 2 |
| **South America** | 12 | `region === 'Americas' && subregion === 'South America'` | 3 | 2 | 1 |
| **Oceania** | 14 | `region === 'Oceania'` | 3 | 2 | 1 |
| **Antarctica** | 0 | Antarctic Treaty territory; excluded from lessons | 0 | 0 | 0 |
| **Total** | **195** | **193 UN Members + 2 Observers (`PS`, `VA`)** | **41** | **23** | **15** |

### Answer Normalization, Mastery Score & Flag Wall

- **Typed answer normalization (`src/lib/answers.ts`):** Trims whitespace, lowercases, decomposes Unicode accents (`NFD` + strip `\u0300-\u036f`), replaces punctuation/dashes/typographic apostrophes with spaces, and collapses spaces. Matches against `name`, `officialName`, or `APPROVED_ALIASES` (26 curated alias entries including `US`, `GB`, `AE`, `CD`, `CG`, `VA`, `KR`, `KP`, `RU`, `TL`, `MM`, `NL`, `SZ`, `CV`, `CZ`, `TR`, `CI`, etc.).
- **Cloud mastery score (`src/lib/progress/merge.ts`):** For a country with `attempts` total recall attempts and `correct` correct answers:
  $$\text{mastery} = \min\!\left(100,\; \max\!\left(0,\; \operatorname{round}\!\left(\frac{\text{correct}}{\text{attempts}} \times \min\!\left(1,\; \frac{\text{attempts}}{5}\right) \times 100\right)\right)\right)$$
  One correct answer yields `20` (not `100`), preventing instant mastery on low attempt volume.
- **Moving Flag Wall (`src/components/MovingFlagWall.tsx`):** Distributes all 195 countries across 9 alternating vertical columns (`up`/`down`, durations `34s–46s`, staggered negative delays, opacities `0.52–0.70`). Each column duplicates its flag sequence twice and animates `translateY` by `50%` for a seamless CSS loop with zero JavaScript per-frame cost. `prefers-reduced-motion: reduce` halts animation cleanly.

---

## Tech Stack

| Layer | Technology | Version (`package.json`) | Purpose |
| :--- | :--- | :--- | :--- |
| **Framework** | Next.js (App Router) | `^15.5.27` | Routing, SSR, Edge middleware, API route handlers |
| **UI Library** | React / React DOM | `^19.3.0` | Client & Server Components |
| **Language** | TypeScript | `^5.9.3` | Strict typing (`strict: true`) |
| **Styling** | CSS Modules + CSS Variables | Native | Centralized palettes in `src/lib/theme.ts` |
| **Auth & Cloud DB** | `@supabase/ssr` & `@supabase/supabase-js` | `^0.12.7` / `^2.117.3` | Cookie-based SSR auth & Postgres RLS persistence |
| **Flag Source Package** | `flag-icons` | `^7.5.0` | Installed dependency; bundled SVGs live in `public/flags/` |
| **Testing** | Vitest | `^5.0.3` | Unit tests for domain logic, auth utils, merge, theme |
| **Scripts** | Node.js ESM (`.mjs`) | Runtime | Dataset build, scope audit, validation, visual contact sheet |

---

## Project Structure

```text
world-flags/
├── .env.example                           # Supabase environment variable template
├── .gitignore                             # Ignores node_modules, .env*, .next, *.tsbuildinfo
├── next.config.mjs                        # Next.js config (reactStrictMode: true)
├── package.json                           # Dependencies, scripts, ISC license field
├── tsconfig.json                          # Strict TypeScript config with @/* path alias
├── flag-audit.html                        # Generated offline visual audit contact sheet
├── CHECKLIST.md                           # Earlier MVP feature checklist
├── Spec.md                                # Original MVP product specification
├── track.md                               # Chronological development log (historical)
├── workflow.md                            # Architecture & flag wall notes (historical)
├── docs/
│   └── assets/
│       └── architecture.svg               # Hero layered system architecture SVG
├── data/
│   ├── country-scope.json                 # Canonical list of 195 ISO alpha-2 codes
│   ├── countries.json                     # Bundled metadata for all 195 countries
│   └── visual-features.json               # Planned stub (195 empty feature records)
├── public/
│   ├── brand/vexifer-mark.svg             # Standalone Vexifer brand vector mark
│   └── flags/                             # 195 bundled sovereign flag SVGs (ad.svg .. zw.svg)
├── scripts/
│   ├── build-dataset.mjs                  # Rebuilds data/countries.json from mledoze/countries
│   ├── audit-scope.mjs                    # Audits scope against UN members + VA & PS
│   ├── validate-dataset.mjs               # Offline integrity check (10 assertions)
│   └── create-contact-sheet.mjs           # Generates flag-audit.html for manual review
├── supabase/
│   └── migrations/
│       └── 20261023_init_schema.sql       # profiles & flag_progress tables, RLS, trigger
├── tests/
│   ├── auth.test.ts                       # Supabase config, redirect sanitizer, form rules (11)
│   ├── cloud-persistence.test.ts          # Profile defaults, mastery score, merge logic (9)
│   ├── countries.test.ts                  # Registry count, continents, observers (7)
│   ├── flag.test.ts                       # Local SVG paths & special aspect ratios (2)
│   ├── learning-workflow.test.ts          # Batches, pace, aliases, progress, next lesson (29)
│   └── theme.test.ts                      # Palette completeness & CSS var generation (4)
└── src/
    ├── middleware.ts                      # Next.js middleware entry (excludes static/flags)
    ├── types/country.ts                   # Continent, RawCountry, Country, ContinentSummary
    ├── app/
    │   ├── layout.tsx                     # Root layout, metadata, theme CSS injection, Header
    │   ├── globals.css                    # Base reset, editorial tokens, reduced-motion rule
    │   ├── page.tsx                       # Landing page with MovingFlagWall & CTA
    │   ├── icon.svg / apple-icon.png      # App icons
    │   ├── opengraph-image.png            # Social share preview image
    │   ├── twitter-image.png              # Twitter card preview image
    │   ├── auth/callback/route.ts         # GET PKCE / confirmation code exchange handler
    │   ├── login/page.tsx                 # Email/password sign-in page
    │   ├── signup/page.tsx                # Account registration with display_name
    │   ├── forgot-password/page.tsx       # Recovery email request (enumeration-safe)
    │   ├── reset-password/page.tsx        # Password update (requires recovery session/code)
    │   └── learn/
    │       ├── page.tsx                   # Dashboard: Next Lesson, analytics, continents, tools
    │       ├── explorer/page.tsx          # Searchable 195-flag reference library
    │       ├── continents/[continent]/page.tsx                 # Lessons for one continent
    │       ├── study/[continent]/[batchIndex]/page.tsx         # Study mode (1-based lesson #)
    │       └── practice/[continent]/[batchIndex]/page.tsx      # Practice modes (1-based lesson #)
    ├── components/
    │   ├── Header.tsx                     # Responsive nav, mobile drawer, auth status/logout
    │   ├── VexiferLogo.tsx                # Inline SVG brand emblem
    │   ├── MovingFlagWall.tsx             # 9-column asynchronous CSS flag wall
    │   ├── FlagImage.tsx                  # Aspect-ratio-safe SVG renderer with fallback
    │   ├── FlagExplorer.tsx               # Client search & continent tab filter
    │   ├── ContinentCard.tsx              # Reusable continent summary card component
    │   ├── OnboardingModal.tsx            # Pace selector modal (5 / 10 / 15 flags)
    │   └── ProgressMigrationPrompt.tsx    # Local-to-cloud merge confirmation banner
    └── lib/
        ├── countries.ts                   # Singleton validated 195-country registry
        ├── batches.ts                     # Deterministic lesson partitioning (5 / 10 / 15)
        ├── answers.ts                     # Normalization, aliases, 4-option MCQ generator
        ├── preferences.ts                 # LearningPreferences localStorage wrapper
        ├── progress.ts                    # UserProgress v1, stats, next-lesson engine
        ├── session.ts                     # Fisher-Yates shuffle & sessionStorage state
        ├── theme.ts                       # 3 centralized palettes & CSS variable generator
        ├── progress/
        │   ├── types.ts                   # ProfileRecord, FlagProgressRecord, MigrationState
        │   ├── merge.ts                   # Deterministic local+cloud merge & mastery score
        │   └── repository.ts              # LearningRepository (local-first + Supabase sync)
        └── supabase/
            ├── config.ts                  # Env reader & configuration validator
            ├── client.ts                  # Singleton browser client (@supabase/ssr)
            ├── server.ts                  # Async cookie server client (Next.js 15)
            ├── middleware.ts              # Token refresh & route guards
            ├── redirect.ts                # Open-redirect sanitizer (internal paths only)
            └── validation.ts              # Email, password, display name validators
```

---

## Setup & Environment Variables

### 1. Clone and install dependencies

```bash
git clone https://github.com/Shavacchenna03/World-flags-memorization.git
cd World-flags-memorization
npm install
```

### 2. Optional: Configure Supabase for accounts & cloud sync

Vexifer works in **Guest Mode** (`localStorage` only) without any environment variables. To enable sign-in, password recovery, and cloud persistence:

1. Copy `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```
2. Fill in your Supabase project credentials from **Project Settings → API**:

| Variable | Required for Auth? | Description |
| :--- | :---: | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Your Supabase project URL (`https://<project-id>.supabase.co`). |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Yes* | Your Supabase anon / publishable public key. |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Alias* | Optional fallback read by `src/lib/supabase/config.ts` if `PUBLISHABLE_KEY` is unset. |

\*At least one of `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` or `NEXT_PUBLIC_SUPABASE_ANON_KEY` is required alongside `NEXT_PUBLIC_SUPABASE_URL`.

3. Apply the database migration in your Supabase SQL Editor (or via the Supabase CLI):
   - File: [`supabase/migrations/20261023_init_schema.sql`](supabase/migrations/20261023_init_schema.sql)
   - Creates `public.profiles`, `public.flag_progress`, Row Level Security policies scoped to `auth.uid()`, indexes, and the `on_auth_user_created` trigger (`handle_new_user()`).
4. In Supabase **Authentication → URL Configuration**, allow your redirect URL (e.g., `http://localhost:3000/auth/callback` for local development).

---

## Running & Testing

```bash
# Start local development server (default: http://localhost:3000)
npm run dev

# Build production bundle and start server
npm run build
npm run start

# Run unit tests once (Vitest)
npm test

# Run tests in watch mode
npm run test:watch

# Validate bundled dataset & all 195 local SVG files (offline)
npm run validate:dataset

# Audit country scope against mledoze/countries on GitHub (requires internet)
npm run audit:scope

# Type-check with TypeScript
npx tsc --noEmit
```

> **Windows PowerShell tip:** If `npm` or `npx` fails with an `AuthorizationManager` script-policy error, invoke `npm.cmd` / `npx.cmd` or run tools directly via `node` (e.g., `node node_modules/vitest/vitest.mjs run` and `node scripts/validate-dataset.mjs`).

---

## Usage Examples

### Generate an offline visual flag audit sheet

```bash
node scripts/create-contact-sheet.mjs
# Writes flag-audit.html in the project root — open it in any browser to inspect all 195 SVGs
```

### Rebuild `data/countries.json` from the reference dataset

```bash
node scripts/build-dataset.mjs
# Fetches mledoze/countries, verifies all 195 codes and local SVGs, then writes data/countries.json
```

### Using the domain logic modules directly

```ts
import { getCountryByCode } from '@/lib/countries';
import { getBatchByNumber, getTotalLessonsCount } from '@/lib/batches';
import { evaluateTypedAnswer } from '@/lib/answers';

getTotalLessonsCount(10); // 23 sequential lessons across 6 inhabited continents

const lesson1 = getBatchByNumber('Africa', 1, 10);
// 10 countries starting alphabetically with Algeria (DZ)

const turkey = getCountryByCode('TR')!;
evaluateTypedAnswer('  Turkey ', turkey);
// { isCorrect: true, normalizedInput: 'turkey', expectedAnswer: 'Türkiye' }
```

### Switching the active theme palette

In `src/lib/theme.ts`, change `ACTIVE_THEME_NAME`:

```ts
export const ACTIVE_THEME_NAME: keyof typeof THEME_PALETTES = 'editorial-warm';
// Available: 'editorial-warm' | 'nordic-frost' | 'monastic-terracotta'
```

---

## Roadmap

Based on `Spec.md`, `CHECKLIST.md`, and notices in the current UI:

- **Phase 3 — Adaptive Spaced Repetition Scheduler:** Track per-country review due dates, intervals, and recall strength across sessions (referenced on `/learn` as *"Phase 3 Review Scheduler"*).
- **Three-Stage Mastery System:** Gate *Learning → Familiar → Mastered* behind repeated independent recall across separate days rather than a single-session score.
- **Confusing-Flag Training:** Populate `data/visual-features.json` with verified visual attributes and side-by-side comparison pairs.
- **Backup & Restore:** Export and validate/import browser progress JSON files so guest learners are protected from cleared site data.
- **Full Cloud Parity:** Sync `completedBatches`, `lastSession`, and exact practice mode/self-rating history to Supabase.
- **Theme Switcher UI & Standalone `LICENSE` File:** Expose the 3 existing palettes in the UI and add a root `LICENSE` file matching `package.json`.

---

## Known Limitations

- **No active spaced repetition yet:** All batches remain open for self-directed practice; due-review queues are not scheduled yet.
- **Partial cloud history reconstruction:** When loading from Supabase (`src/lib/progress/repository.ts`), `getUserProgress()` synthesizes practice history entries as `mode: 'multiple-choice'` because per-attempt mode and flashcard self-ratings are not stored in `public.flag_progress`. `completedBatches` and `lastSession` also remain in `localStorage`.
- **Single-attempt mastery score:** Cloud mastery uses `accuracy * min(1, attempts / 5) * 100` without multi-day spacing checks.
- **No JSON export/import:** Guest progress lives in browser `localStorage` and can be lost if site data is cleared.
- **Empty visual features dataset:** All 195 entries in `data/visual-features.json` currently have empty arrays and `difficulty: null`.
- **External font stylesheet in CSS:** `src/app/globals.css` includes an `@import` for Google Fonts (`Newsreader`); offline environments fall back to local serif fonts (`Charter`, `Sitka Text`, `Georgia`).
- **Minor stale docs/comments:** `track.md`, `workflow.md`, `Spec.md`, and `CHECKLIST.md` reflect earlier milestones (e.g., describing a 3x triplicated flag wall animation instead of the current 2x `50%` loop, and pre-cloud state), and a comment in `tests/learning-workflow.test.ts` lists Asia 48 / Oceania 13 while the actual dataset and `tests/countries.test.ts` have Asia 47 / Oceania 14 (totals are identical: 41 / 23 / 15).
- **No theme toggle UI:** Palettes must currently be switched in `src/lib/theme.ts`.

---

## Contributing

1. Fork or branch from `main`.
2. Keep country scope and asset rules intact (`195` sovereign states, local SVGs only, ISO alpha-2 keys for learning state).
3. Before opening a pull request, run:
   - `npm test` (or `node node_modules/vitest/vitest.mjs run`)
   - `npm run validate:dataset` (or `node scripts/validate-dataset.mjs`)
   - `npx tsc --noEmit` (or `node node_modules/typescript/bin/tsc --noEmit`)
4. Do not commit `.env.local` or Supabase secrets. Keep schema changes as new SQL files under `supabase/migrations/`.

---

## License

`package.json` declares `"license": "ISC"`. There is currently no standalone `LICENSE` file in the repository root.
