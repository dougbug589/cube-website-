<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/branding/cube-logo-darkbg.png">
  <img src="public/images/branding/cube-clean-transparent.png" alt="CUBE, IIT Madras" width="380">
</picture>

### Centre for Urbanization, Buildings & Environment

Website and admin panel of CUBE, a Centre of Excellence of the Government of Tamil Nadu in collaboration with IIT Madras.

[**Official site**](https://cubeiitm.org) · [**Preview**](https://cube-websitefreemanfork.vercel.app) · [**Changelog**](changelog.md) · [**Upstream**](https://github.com/farook786-tech/cube-website-)

![Next.js](https://img.shields.io/badge/Next.js_15-000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?logo=tailwindcss&logoColor=38BDF8)
![Supabase](https://img.shields.io/badge/Supabase-1C1C1C?logo=supabase&logoColor=3ECF8E)

</div>

---

## Overview

This fork carries the **redesign**: visual design, layout and motion. **Upstream** owns content, the CMS, admin, security and hosting, and its changes are merged in here.

Content mirrors [cubeiitm.org](https://cubeiitm.org). Nothing is added that the official site does not show, and every photograph comes from an official CUBE source.

## Quick start

Requires **Node.js 20+**.

```bash
git clone https://github.com/dougbug589/cube-website-.git && cd cube-website-
npm ci
cp .env.example .env.local    # fill in the values
npm run dev                   # → http://localhost:4000
```

| Command | Does |
|---|---|
| `npm run dev` | Development server on port 4000 |
| `npm run build` | Production build (first generates `src/data/header-facts.json`) |
| `npm run start` | Serves the production build |
| `npm run lint` | ESLint |

## Content backends

Selected automatically in [`src/lib/db/backend.ts`](src/lib/db/backend.ts), or forced with `CMS_BACKEND`.

| Backend | Used when | Storage | Admin |
|---|---|---|---|
| `file` | Local development (default) | `data-store/` (git-ignored) | ✓ |
| `supabase` | Supabase URL + service-role key set | `cms_store` table + Storage buckets | ✓ |
| `published` | Vercel without Supabase | `src/content/published-store.json` | — read-only |

Supabase setup: run [`supabase/migrations`](supabase/migrations) in order, then `node scripts/migrate-to-supabase.mjs`.

<details>
<summary><b>Environment variables</b></summary>

<br>

Full list with comments in [`.env.example`](.env.example). Never commit real secrets.

| Variable | Purpose |
|---|---|
| `ADMIN_JWT_SECRET` | **Required.** Signs admin sessions; unique per environment |
| `NEXT_PUBLIC_SITE_URL` | **Required.** Public base URL (metadata, sitemap) |
| `DEFAULT_ADMIN_EMAIL` / `_PASSWORD` | First super admin, created with the data store |
| `NEXT_PUBLIC_SUPABASE_URL` / `_ANON_KEY` | Supabase project |
| `SUPABASE_SERVICE_ROLE_KEY` | Enables Supabase mode. Server only |
| `SUPABASE_UPLOADS_BUCKET` / `_RESUMES_BUCKET` | Bucket names (`cms-uploads`, `resumes`) |
| `CMS_BACKEND` | Force `file`, `supabase` or `published` |
| `ADMIN_COOKIE_SECURE` | Force the Secure flag on the admin cookie |
| `PUBLISH_TO_GITHUB` | Publish content to GitHub after admin saves (preview setup) |
| `NEXT_DIST_DIR` | Alternative build folder, e.g. `.next-prod` |

</details>

<details>
<summary><b>Pages</b></summary>

<br>

| Section | Routes |
|---|---|
| Home | `/` |
| About | `/about` · `vision-mission` · `objectives` · `core-values` · `chairman-message` · `ceo-message` · `board-members` · `advisory-panel` · `team` · `clients` |
| Verticals | `/verticals` · `building-construction` · `urban-planning-transportation` · `environment-sustainability` · `smart-cities` |
| Projects | `/projects` · `/projects/[slug]` |
| Laboratory | `/cel` |
| Media | `/media` · `news` · `events` · `gallery` |
| People | `/life-at-cube` · `/careers` |
| Business | `/tenders` · `/contact` |
| Admin | `/admin` (not on the read-only deployment) |

</details>

<details>
<summary><b>Project layout</b></summary>

<br>

```
src/app          routes: public pages, /admin, /api
src/components   UI, grouped by section
src/content      published-store.json (published content snapshot)
src/data         fallback content
src/lib          content access, auth, uploads, rate limiting
public           images, logos, tender documents
scripts          build and migration scripts
supabase         database migrations
deploy           server setup: nginx, PM2, backups
```

</details>

## Deployment

| Target | How |
|---|---|
| **CUBE server** (site + admin) | Follow [`deploy/DEPLOYMENT.md`](deploy/DEPLOYMENT.md): Node.js, PM2, nginx, TLS, backups |
| **Vercel** (read-only preview) | Every push to `main` deploys automatically in `published` mode |

## Contributing

1. Record every commit in [`changelog.md`](changelog.md), under its date, line of work and group.
2. Run `npm run lint` and `npm run build` before pushing.
3. Keep content identical to the official site; use official photographs only.

---

<sub>Text, photographs, logos and documents belong to CUBE, IIT Madras. The repository has no licence file, so no open-source licence applies to them.</sub>
