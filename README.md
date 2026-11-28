# CUBE, IIT Madras — Website

The website of the **Centre for Urbanization, Buildings & Environment (CUBE)**, a Centre of Excellence of the Government of Tamil Nadu in collaboration with IIT Madras. It is built with Next.js. It contains the public site and a content management (admin) panel in one application.

| | |
|---|---|
| Official site | [cubeiitm.org](https://cubeiitm.org) |
| Preview of this redesign | [cube-websitefreemanfork.vercel.app](https://cube-websitefreemanfork.vercel.app) |
| Upstream repository | [farook786-tech/cube-website-](https://github.com/farook786-tech/cube-website-) |
| Change history | [changelog.md](changelog.md) |

## About this repository

This repository is a fork of the upstream project. The two cover separate areas of work:

- **This fork** covers visual design, layout and motion.
- **Upstream** covers content, the CMS, the admin panel, security and hosting. Upstream changes are merged into this fork.

The content follows the official site at cubeiitm.org. The redesign does not add text, figures or photographs that do not appear there. All photographs come from official CUBE sources.

## Technology

| Area | Used |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 3 |
| Motion | Framer Motion, GSAP |
| Images | `next/image` with Sharp (WebP output) |
| Content storage | Local JSON file, Supabase (PostgreSQL and Storage), or a read-only published snapshot |
| Admin authentication | JWT session cookie (`jose`), bcrypt password hashes |

## Site structure

| Section | Routes |
|---|---|
| Home | `/` |
| About | `/about`, `/about/vision-mission`, `/about/objectives`, `/about/core-values`, `/about/chairman-message`, `/about/ceo-message`, `/about/board-members`, `/about/advisory-panel`, `/about/team`, `/about/clients` |
| Verticals | `/verticals`, `/verticals/building-construction`, `/verticals/urban-planning-transportation`, `/verticals/environment-sustainability`, `/verticals/smart-cities` |
| Projects | `/projects`, `/projects/[slug]` |
| CEL (laboratory) | `/cel` |
| Media | `/media`, `/media/news`, `/media/events`, `/media/gallery` |
| Life at CUBE | `/life-at-cube` |
| Careers | `/careers` |
| Tenders | `/tenders` |
| Contact | `/contact` |
| Admin | `/admin` (not available on the read-only deployment) |

## Getting started

Requirements: Node.js 20 or newer, and npm.

```bash
git clone https://github.com/dougbug589/cube-website-.git
cd cube-website-
npm ci
cp .env.example .env.local   # then fill in the values (see below)
npm run dev                  # http://localhost:4000
```

### Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Development server on port 4000 |
| `npm run build` | Production build. Runs `scripts/header-facts.mjs` first to generate `src/data/header-facts.json` |
| `npm run start` | Serve the production build on port 4000 |
| `npm run lint` | ESLint (Next.js configuration) |

## Configuration

Settings are read from `.env.local`. [`.env.example`](.env.example) lists every variable with comments. Never commit real secrets.

| Variable | Required | Purpose |
|---|---|---|
| `ADMIN_JWT_SECRET` | Yes (with admin) | Signs admin sessions. Use a unique random value per environment |
| `DEFAULT_ADMIN_EMAIL`, `DEFAULT_ADMIN_PASSWORD` | First run | Creates the first super admin when the data store is created |
| `NEXT_PUBLIC_SITE_URL` | Yes | Public base URL, used for metadata and the sitemap |
| `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Supabase mode | Enables the Supabase backend. The service-role key is server-only |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase mode | Public Supabase key |
| `SUPABASE_UPLOADS_BUCKET`, `SUPABASE_RESUMES_BUCKET` | Optional | Storage bucket names (defaults `cms-uploads`, `resumes`) |
| `CMS_BACKEND` | Optional | Forces a backend: `file`, `supabase` or `published` |
| `ADMIN_COOKIE_SECURE` | Optional | Forces the Secure flag on the admin cookie, even over plain HTTP |
| `PUBLISH_TO_GITHUB` | Optional | Publishes public content to GitHub after each admin save (preview setup only) |
| `NEXT_DIST_DIR` | Optional | Build output folder, so a production build can sit beside the dev server's `.next` |

### Content backends

The backend is chosen in [`src/lib/db/backend.ts`](src/lib/db/backend.ts):

| Backend | When it is used | Behaviour |
|---|---|---|
| `file` | Default for local development | Content is stored in `data-store/` (git-ignored; contains user records) |
| `supabase` | Supabase URL and service-role key are set | Content is stored in the `cms_store` table and uploads in Supabase Storage. Required for serverless hosting with the admin panel |
| `published` | On Vercel without Supabase, or when forced | Read-only. Content comes from `src/content/published-store.json`. The admin panel is disabled |

To set up Supabase, run the SQL files in [`supabase/migrations`](supabase/migrations) in order. Then copy existing local content with `node scripts/migrate-to-supabase.mjs`.

## Project layout

```
src/
  app/            Routes (public pages, /admin, /api)
  components/     UI components, grouped by section (home, about, media, …)
  content/        published-store.json — the published content snapshot
  data/           Fallback content used when the CMS has no entry
  lib/            Content access, authentication, uploads, rate limiting
  types/          Shared TypeScript types
public/           Images, logos and documents
scripts/          Build-time and migration scripts
supabase/         Database migrations
deploy/           Server deployment (nginx, PM2, backups)
```

## Deployment

- **CUBE server (website and admin together):** follow [`deploy/DEPLOYMENT.md`](deploy/DEPLOYMENT.md). It covers Node.js, PM2, nginx, TLS and backups.
- **Vercel (read-only preview):** pushes to `main` deploy automatically. Without Supabase settings, the site runs in `published` mode from `src/content/published-store.json`.

## Contributing

- Every commit records what it changed in [changelog.md](changelog.md), under its date, its line of work (Redesign or Upstream) and its group (Added, Changed, Fixed, Removed or Security).
- Run `npm run lint` and `npm run build` before pushing.
- Content must match the official site. Use only photographs from official CUBE sources.

## Ownership

The text, photographs, logos and documents on this site belong to CUBE, IIT Madras. The repository has no licence file, so no open-source licence applies to them.
