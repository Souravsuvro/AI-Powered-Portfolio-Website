# Planning — AI-Powered Portfolio Website

Updated 27 November 2026. Checklist: [WORK-TO-DO.md](./WORK-TO-DO.md). Backend steps: [backend/docs/BACKEND_SETUP.md](../backend/docs/BACKEND_SETUP.md).

## What this site is

A second, backend-ready cut of the personal portfolio. The public blog at https://my-personal-blog-ivory.vercel.app stays the canonical live site until this project has its own production domain.

- Repository: https://github.com/Souravsuvro/AI-Powered-Portfolio-Website (`main`)
- Stack: React 18, TypeScript, Vite, Tailwind, React Router, EmailJS, Supabase REST dual-write
- Intended Vercel project: `ai-powered-portfolio-website`

## Relationship to the blog

`my-personal-blog` is ahead on product UI. This repo is ahead on the backend contract (`src/lib/storage.ts`, `backend/sql/001_schema.sql`). They should not drift.

On 27 November 2026 the November Brain Games page and the fuller template catalog were copied from the blog onto this `main` branch. Contact on both sites now calls `createInquiry`.

## Decisions

1. **localStorage first.** Missing Supabase keys must never break the contact form.
2. **One Supabase project for both sites.** `meta.site` is `ai-powered-portfolio` here and `my-personal-blog` on the blog.
3. **Anon key is insert-only.** `001_schema.sql` lets `anon` insert inquiries, chat messages, and agent runs. It does not grant public read. Listing rows from the browser falls back to localStorage, which is intentional.
4. **Service role stays server-side.** `SUPABASE_SERVICE_ROLE_KEY` is never prefixed with `VITE_`.
5. **No auth** until there is a private console worth protecting.

## What shipped on 27 November 2026

- Brain Games synced from the blog (haptics, Web Audio, share).
- Template catalog synced from the blog (filters, copy, larger set).
- Contact form writes an inquiry before EmailJS runs.
- These planning documents.

## Milestones

| Milestone | Outcome | Status |
|-----------|---------|--------|
| M1 UI parity | Games and templates match the blog | Done this session |
| M2 Hosting | Vercel project building `main` | In progress with this push |
| M3 Supabase | Schema applied, URL + anon key on Vercel, test row visible | Blocked — Supabase is not connected here |
| M4 Inbox | EmailJS keys on this Vercel project, same behaviour as the blog | Not started |

## Risks

- This repository had **no Vercel project** before this session (unlike the blog). The first deployment URL is the preview until a custom domain is attached.
- `create extension vector` in the schema can fail on a fresh Supabase project if the extension is unavailable. The tables do not use vectors yet. If SQL fails, comment out that one line and rerun.
- RLS is on for `activity`, `notes`, and `rate_limits` without insert policies. Those writes no-op for the anon key. Only `inquiries` is required for the contact form.

## Out of scope

- A public admin dashboard
- Copying the blog’s Unsplash integration
- Claiming the ivory.vercel.app domain away from `my-personal-blog`
