<div align="center">

# Chiron.ai

**Helping maths teachers spot learning gaps before students fall behind.**

An AI maths tutor and class insight dashboard where students ask questions privately, earn XP for genuine reasoning, take an end-of-session quiz, and share their progress hexagon and recent questions with their teacher.

<p>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Supabase-Auth%20%26%20RLS-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Material%20Web-3-65558F?style=flat-square&logo=materialdesign&logoColor=white" alt="Material Web 3" />
  <img src="https://img.shields.io/badge/OpenAI-Responses%20API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI Responses API" />
</p>

<img src="docs/media/study-session.png" alt="Chiron.ai student study session with KaTeX maths rendering and live XP awards" width="100%" />

</div>

## Why we built Chiron.ai

Plenty of students sit quietly through a maths lesson when they stop following a derivation, worried about slowing the class down or looking foolish in front of their peers. By the time a homework sheet or mock exam reveals the gap, the class has already moved on to topics that depend on it.

Chiron.ai gives students a private place to ask the questions they held back in class, while giving teachers a clear picture of where each student is stuck. A student chats through a maths problem with an AI tutor that guides with hints before handing over a full solution, earns XP across six maths areas based on the quality of their thinking, and finishes with a short quiz on what they covered. When the session ends, Chiron.ai updates a running summary of strengths and areas to work on and sends the student's progress hexagon, feedback, and recent questions to the teacher's dashboard.

We built Chiron.ai for the Reply Track at Great Uni Hack in Manchester.

## From quiet confusion to clear class insight

### 1. Guided maths sessions that reward real thinking

Students open the Study tab and ask any mathematics question, or pick one of the starter prompts. The tutor replies in short Markdown messages with inline and display KaTeX maths, prompting the student to try a step first before giving a full worked answer.

Behind each turn, a separate scorer grades the student's message on two axes: depth (`recall`, `clarify`, `apply`, `conceptual`) and quality (`none`, `basic`, `good`, `excellent`). Vague messages like "I don't get it" earn nothing, whereas a specific question or a correct worked step earns XP distributed across six Mathematics stats: Algebra, Calculus, Geometry, Discrete, Probability & Stats, and Linear Algebra. Each stat climbs a five-tier rank ladder (`Novice`, `Apprentice`, `Adept`, `Expert`, `Master`), displayed inline as XP badges and plotted on the student's Overview hexagon.

### 2. End-of-session quizzes with real stakes

When a student clicks **End & take quiz**, Chiron.ai generates a 3-question multiple-choice quiz tailored to the exact topics discussed in that chat, avoiding word-for-word repeats of earlier examples.

Passing requires at least 2 correct answers out of 3 and awards +5 XP per correct answer to the tested stat. Failing deducts 50% of the XP earned during that session (rounded up per stat), so students have to verify their understanding rather than collecting XP by asking surface-level questions.

### 3. Teacher class view and running feedback

After the quiz is submitted, Chiron.ai rewrites a short running note about the student using their previous feedback, the session transcript, and the quiz score, then publishes an updated stats snapshot to Supabase.

<img src="docs/media/teacher-students.png" alt="Chiron.ai teacher Students page showing class progress hexagons, running AI feedback, and expandable stats and recent activity" width="100%" />

On the **Students** page, teachers see every student side by side with their 6-axis Mathematics hexagon, plain-English feedback split into "Doing well" and "To work on", and an expandable **Stats and recent activity** section containing the full stat table alongside the student's recent questions and quiz outcomes.

## Under the hood

<img src="docs/media/architecture.png" alt="Chiron.ai system architecture diagram showing browser UI, Next.js 16 server routes and actions, OpenAI Responses API, Supabase Postgres with RLS, and local session storage" width="100%" />

1. **Two-model streaming pipeline with strict JSON schemas** (`features/chatbot/chatRoute.ts`, `features/chatbot/tutor.ts`, `features/chatbot/scorer.ts`, `features/chatbot/openai.ts`). `POST /api/chat` streams newline-delimited JSON (`delta`, `scoring`, `award`) over a `ReadableStream`. The tutor streams tokens from `gpt-6.1-sol`, then `gpt-6-luna` evaluates the student's message using OpenAI Structured Outputs (`strict: true` JSON Schema). If the scorer call fails, `recordQuestion()` automatically falls back to a dependency-free regex keyword and depth classifier in `features/logic/stats/classifier.ts` that matches longer multi-word phrases first so `"linear algebra"` is not double-counted as `"algebra"`.

2. **Pure, anti-grinding XP engine with optimistic concurrency** (`features/logic/stats/engine.ts`, `features/logic/stats/config.ts`, `features/logic/stats/store.ts`). All stat calculations live in pure functions with no I/O: base XP (`10`) scaled by depth (`0.6` to `1.6`) and quality (`0` to `1.0`), capped at `50 XP` per stat per UTC day, with a SHA-1 duplicate check across the last 50 questions. Writes to `public.student_stats` store both the canonical `jsonb` profile and a rendered Markdown stats file, using a `version` column for optimistic concurrency control (retrying up to 25 times on conflict).

3. **Non-blocking teacher snapshots via Next.js `after()`** (`features/chatbot/actions.ts`, `features/chatbot/feedback.ts`, `features/logic/stats/markdown.ts`, `features/logic/studentFiles.ts`). Submitting a quiz immediately marks answers, applies XP gains or deductions, and returns the session summary to the student. Updating the running feedback note and uploading the Markdown snapshot to `public.student_files` runs in the background inside `after()`, keeping the quiz submission responsive even if an LLM call is slow.

4. **Role-based access with Next.js 16 proxy and Supabase RLS** (`src/proxy.ts`, `features/logic/auth/proxy.ts`, `features/logic/migrations/`). Every request passes through the Next.js 16 proxy to refresh Supabase auth cookies and redirect unauthenticated users to `/login`. Roles (`student` or `teacher`) are stored in `public.profiles` with Row Level Security preventing users from modifying their own role. Students can read only their own `student_stats` row, teachers can read every student's stats and `student_files`, and all XP writes go through the server-only `SUPABASE_SERVICE_ROLE_KEY`. Quiz answer indices are stripped in `toClientSession()` (`features/chatbot/sessions.ts`) before session state is sent to the browser.

## Quick start

### Prerequisites

- Node.js 20.9 or newer (includes npm)
- A [Supabase](https://supabase.com/) project (free tier works)
- An [OpenAI API key](https://platform.openai.com/api-keys)

### 1. Clone and install

```bash
git clone https://github.com/Dan-Banfield/Chiron.ai.git
cd Chiron.ai
npm install
```

### 2. Configure environment variables

Copy the template and fill in your Supabase and OpenAI keys:

```bash
cp .env.example .env
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase project URL (browser-safe) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Supabase anon or publishable key (browser-safe) |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Server-only secret key used to write `student_stats` and upload `student_files` |
| `OPENAI_API_KEY` | Yes | Server-only OpenAI key for the tutor, scorer, quiz generator, and feedback writer |
| `OPENAI_TUTOR_MODEL` | No | Overrides the default tutor model (`gpt-6.1-sol`) |
| `OPENAI_SCORER_MODEL` | No | Overrides the default structured-output model (`gpt-6-luna`) |

This project reads `.env` (git-ignored). Never prefix `SUPABASE_SERVICE_ROLE_KEY` or `OPENAI_API_KEY` with `NEXT_PUBLIC_`.

### 3. Run database migrations

In the Supabase dashboard, open **SQL Editor** and run the three migration files in [`features/logic/migrations/`](features/logic/migrations/) in filename order:

1. [`20261107000000_create_profiles.sql`](features/logic/migrations/20261107000000_create_profiles.sql) creates `user_role`, `profiles`, RLS policies, and the sign-up trigger.
2. [`20261107180000_create_student_files.sql`](features/logic/migrations/20261107180000_create_student_files.sql) creates `student_files` for teacher snapshots.
3. [`20261107190000_create_student_stats.sql`](features/logic/migrations/20261107190000_create_student_stats.sql) creates `student_stats` with JSONB, Markdown, and optimistic version locking.

For local development, disable **Confirm email** under Supabase **Authentication > Sign In / Providers > Email** to avoid hitting the free tier's hourly email limit.

### 4. Start the app

```bash
npm run dev
```

Open `http://localhost:3000`, sign up as a **Student** to run a study session and quiz, then sign up as a **Teacher** to view class hexagons, feedback, and recent questions under **Students**.

## Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js 16 dev server on `http://localhost:3000` |
| `npm run build` | Build for production and run TypeScript type checks |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Hosting notes

When deploying to Vercel or another Node.js host, set the four required environment variables above and update Supabase **Authentication > URL Configuration > Site URL** to your production domain. Note that active study session transcripts are currently stored on the local filesystem under `data/sessions/` (`features/chatbot/sessions.ts`), so ephemeral serverless environments will need persistent storage or a Supabase table if you want mid-session chats to survive cold starts.

## Repository layout

Feature code and its technical documentation sit together under `features/`, while `src/` holds one-line Next.js App Router re-exports.

```text
├── docs/media/              # README screenshots and architecture diagram
├── features/
│   ├── chatbot/             # Streaming tutor, scorer, quiz generator, feedback writer, chat UI
│   ├── leaderboard/         # Design notes for planned leaderboard views
│   ├── logic/
│   │   ├── auth/            # Auth actions, proxy route guard, roles, getCurrentUser()
│   │   ├── migrations/      # Supabase SQL schema and RLS policies
│   │   ├── stats/           # Pure XP/rank engine, keyword fallback, Supabase store, /api/stats handlers
│   │   └── supabase/        # Server, browser, and admin Supabase clients
│   ├── teacher/             # Teacher Students page (hexagons, feedback, activity details)
│   └── ux/                  # Material 3 theme tokens, Material Web setup, nav rail, Overview, KaTeX Markdown
└── src/
    ├── proxy.ts             # Next.js 16 route proxy entry point
    └── app/                 # App Router pages and API routes (/api/chat, /api/stats/*)
```

Detailed per-module docs live in [`features/logic/logic.md`](features/logic/logic.md), [`features/logic/backend.md`](features/logic/backend.md), [`features/chatbot/chatbot.md`](features/chatbot/chatbot.md), [`features/teacher/teacher.md`](features/teacher/teacher.md), and [`features/ux/ux.md`](features/ux/ux.md).

## Credits

Built at Great Uni Hack (Manchester) by [Dan Banfield](https://github.com/Dan-Banfield), [Wesley Sutrisna](https://github.com/wesleysutrisna), and [RandomGeeb](https://github.com/RandomGeeb).
