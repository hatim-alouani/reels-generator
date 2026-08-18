# AIdric — AI Content Generator

Internal platform for **Digital Assurance / AIdric™**, a French health
insurance brokerage. AIdric automates social content production: n8n
workflows generate on-brand posts (and, going forward, their images)
grounded in a per-project knowledge base, and this Next.js app is where
the team configures that automation, reviews what it produces, and
manages who can do what.

## Tech stack

- **Next.js 16 (App Router)** + TypeScript + Tailwind CSS
- **Supabase** — Postgres (with `pgvector` for embeddings), Auth, Storage
- **n8n** — the two workflows in this repo (`ai-agent.json`,
  `embeddings.json`) do the actual AI work; the app configures and
  reviews it, and triggers ingestion via webhooks
- Deployed on Vercel

## Core concepts

- **Project** — a tenant/workspace. Everything else (campaigns, pipelines,
  posts, knowledge base) belongs to one project. Users are members of
  one or more projects via `project_members`, with per-project
  permission flags (`is_admin`, `can_generate`, `can_validate`,
  `can_view`, `can_create_pipelines`, `can_manage_knowledge_base`).
- **Campaign → Intent** — organizational units a pipeline belongs to.
  Managed on the `/campaigns` page.
- **Pipeline** ("Engine" in the sidebar) — a configured content
  automation unit: knowledge base, posting schedule, and the n8n
  workflow that generates its posts.
- **Content Queue** — where generated posts are reviewed: check the
  reliability score and citations, view/edit the image prompt,
  regenerate the image, and approve or reject.
- **Knowledge Base / Chunks** — source documents are ingested (PDF
  upload → `embeddings.json` workflow) and chunked into `kb_chunks`
  with embeddings; posts are grounded against these chunks and every
  claim traces back to a chunk (`post_grounding`, `post_segments`).
- **Generation Audit** — full trace of what happened on each generation
  run.

## The two n8n workflows

- **`ai-agent.json`** ("new ai agent") — the main content pipeline.
  Schedule-triggered: finds pipelines due to post today, retrieves
  relevant KB chunks, generates the post (AI agent, strictly grounded
  in retrieved chunks), generates the image prompt (AI agent), then
  generates and stores the image and inserts everything into
  `posts` / `post_segments` / `post_assets`.
- **`embeddings.json`** — knowledge base ingestion. Webhook-triggered
  from the app's KB upload flow: downloads the file, extracts text,
  chunks it deterministically, generates embeddings, runs an AI agent
  pass over the chunks, and inserts them into `kb_chunks`.

Keep both files in sync with whatever is actually live in n8n — they're
the source of truth for what the workflows do, referenced throughout
the codebase (e.g. when wiring new features into the generation
pipeline).

**Known gap:** the image-generation step has no working API key right
now, so both the scheduled pipeline and the Content Queue's "Regenerate
Image" action fall back to a placeholder test image
(`N8N_REGENERATE_IMAGE_WEBHOOK` unset ⇒ test image; set it once a real
image webhook exists).

## Database

`database.sql` is a full dump of the live Postgres schema — tables,
constraints, RLS policies, functions, and triggers — regenerated
directly from Supabase (not hand-maintained). Treat it as reference
documentation, not a script to replay top-to-bottom: extensions,
sequences, and functions are listed before the tables that depend on
them, but a handful of table-level defaults (sequences, RLS helper
functions) need to exist before their referencing table is created if
you're rebuilding from scratch.

## Environment variables

Required (`.env.local`, not committed):

- `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` — Supabase project
- `NEXT_PUBLIC_APP_NAME` — display name used in the UI

n8n webhooks (server-only, used by specific features):

- `N8N_UPLOAD_PDF_WEBHOOK` — knowledge base file upload → `embeddings.json`
- `N8N_REGENERATE_IMAGE_WEBHOOK` — optional; Content Queue image regeneration.
  Falls back to a placeholder test image when unset (see "Known gap" above).
- `N8N_GENERATE_POSTS_WEBHOOK`, `N8N_PIPELINE_WEBHOOK_URL` — reserved for
  future use; not currently called anywhere in `src/`.

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Sign-in is via
Supabase Auth; there's no public sign-up — a super admin creates users
from Settings → User Management.

```bash
npm run build   # production build
npm run lint    # eslint
```

## Repo layout

- `src/app` — routes (App Router), grouped under `(protected)` for
  authenticated pages, plus `api/` route handlers and `actions/` server
  actions
- `src/components` — UI, organized by feature area (matches the routes)
- `src/lib` — data access and business logic, one function per file,
  re-exported through each folder's `index.ts`
- `ai-agent.json`, `embeddings.json` — the two n8n workflows
- `database.sql` — full live schema dump
# reels-generator
