---
name: testing-blog
description: Run and test the Next.js + Prisma single-author blog locally end-to-end. Use when verifying blog UI/API changes (public blog, admin dashboard, create/publish posts, auth).
---

# Testing the blog app

Next.js 16 (App Router) + TypeScript + Tailwind v4 + Prisma + PostgreSQL. Single author; only `/admin` can write posts.

## Local setup

1. Start Postgres (Docker):
   ```bash
   docker run -d --name blogpg -e POSTGRES_PASSWORD=devpass -e POSTGRES_DB=blog -p 5432:5432 postgres:16
   ```
2. Create `.env` from `.env.example`. Key vars (local dev values are fine):
   - `DATABASE_URL=postgresql://postgres:devpass@localhost:5432/blog?schema=public`
   - `ADMIN_PASSWORD=devadmin123` (used to log in at `/login`)
   - `AUTH_SECRET=<any long random string>`
   - Resend (`RESEND_API_KEY`/`EMAIL_FROM`) optional — without it, new-post emails are logged to the server console, so the app still works end-to-end.
3. Install + migrate + seed:
   ```bash
   npm ci
   npm run db:deploy        # applies migrations (migrate deploy auto-loads .env)
   set -a && . ./.env && set +a && npm run db:seed   # seed does NOT auto-load .env; export DATABASE_URL first
   ```
4. Run: `npm run dev` (after exporting .env: `set -a && . ./.env && set +a && npm run dev`). App at http://localhost:3000.

## Gotchas
- `npm run db:seed` runs `node prisma/seed.mjs` which does NOT read `.env`. Export `DATABASE_URL` into the shell first or it fails with "Environment variable not found: DATABASE_URL".
- `npm run build` runs `prisma generate && next build` and needs `DATABASE_URL`.

## Quality checks
- Lint: `npm run lint`
- Typecheck: `npx tsc --noEmit`

## Primary end-to-end test (create & publish)
1. Public: visit `/`, confirm seeded post cards render; click one → `/posts/<slug>` shows full body.
2. Auth gate: `/login`, wrong password → stays on page with red "Incorrect password."
3. Admin: `/login` with `ADMIN_PASSWORD` → `/admin` dashboard (stats: Posts / Published / Subscribers).
4. Click "+ New post" → `/admin/new`. Fill Title, type body in the Tiptap editor, scroll down, click "Publish".
5. Verify: dashboard Posts/Published counts increment and post shows "Published"; the post renders publicly at `/posts/<slug>` (slug auto-derived from title).

The create→publish→public-visibility chain is the strongest signal that the full stack (server actions + Prisma + rendering) works.

## Devin Secrets Needed
- None for local testing (local dev values above are sufficient). Resend API key only needed to test real email delivery.
