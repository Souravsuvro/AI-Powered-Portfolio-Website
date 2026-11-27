# Work to do — AI-Powered Portfolio Website

Updated 27 November 2026. Owner is Sourav unless noted. Pair with [PLANNING.md](./PLANNING.md).

## Now

- [x] Copy current Brain Games from `my-personal-blog` (`src/pages/BrainGames.tsx`).
- [x] Copy current template catalog from `my-personal-blog` (`src/pages/TemplateDesigns.tsx`).
- [x] Contact form calls `createInquiry` before EmailJS (`src/components/Contact.tsx`).
- [x] Planning and this work list committed.
- [ ] **You:** Supabase → New project → SQL Editor → run `backend/sql/001_schema.sql`. If `vector` fails, remove that extension line and run again.
- [ ] **You:** Vercel → `ai-powered-portfolio-website` → Environment Variables:
  - `VITE_SUPABASE_URL`
  - `VITE_SUPABASE_ANON_KEY`
  - `VITE_EMAILJS_SERVICE_ID`
  - `VITE_EMAILJS_TEMPLATE_ID`
  - `VITE_EMAILJS_PUBLIC_KEY`
  - `SUPABASE_SERVICE_ROLE_KEY` only if a server route is added later (not `VITE_`)
- [ ] Redeploy and submit the contact form. Expect `inquiries.meta.site = ai-powered-portfolio`.

## Next

- [ ] Point a real domain, or keep this as the staging twin of the blog. Do not steal `my-personal-blog-ivory.vercel.app`.
- [ ] `npm run build` (`tsc -b && vite build`) clean on CI.
- [ ] Bring blog SEO files that are still ahead (`sitemap` generator, longer blog bodies) only if this site becomes the canonical domain.
- [ ] Add an insert policy for `activity` only if the activity feed must be durable. Do not open `SELECT` to `anon`.

## Later

- [ ] Agent desk UI that calls `src/lib/ai-backend-hook.ts` (types and storage already exist; there is no page).
- [ ] Rate-limit table is unused. Wire it before any server AI route spends a key.

## Not doing

- Public read of leads
- Inventing a Supabase project without account access
- Merging this repo over the live blog without an explicit cutover
