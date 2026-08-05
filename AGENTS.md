# AGENTS.md

## Cursor Cloud specific instructions

### What this app is
`dajana-ai-admin` is a single Next.js 16 (App Router, Turbopack) admin panel written in TypeScript. The UI is in Serbian. There is no separate backend service in this repo — the app talks directly to a **Supabase** project (hosted Postgres + PostgREST + Storage) via `@supabase/supabase-js`. The consumer mobile app referenced in `POKRETANJE-ADMINA.md` is NOT in this repo.

### Standard commands (deps are already installed by the startup `npm install`)
- Dev server: `npm run dev` → http://localhost:3000 (see `README.md` / `POKRETANJE-ADMINA.md`)
- Lint: `npm run lint` — note: the checked-in code has pre-existing lint failures (several `@typescript-eslint/no-explicit-any` errors + `no-img-element` warnings). A non-zero exit here is expected and is NOT caused by the environment.
- Build: `npm run build`
- Prod: `npm start`

### The app cannot do anything useful without a Supabase backend
`.env.local` (gitignored) must define these before login or any dashboard page will work:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `ADMIN_SESSION_SECRET` (must be **≥ 32 chars**, otherwise `src/lib/auth.ts` throws)

Optional integrations: `OPENAI_API_KEY` (`/api/chat`), `VIDEO_API_KEY` (TheNewBlack video), `R2_*` (Cloudflare R2 image upload; upload falls back to Supabase Storage bucket `outfit-images`).

Two ways to get a backend:
1. **Hosted Supabase** — put the real project URL + keys into `.env.local` (add them as secrets).
2. **Local Supabase** — requires the Supabase CLI + Docker. `supabase start` prints the local API URL and the anon/service_role keys to use in `.env.local`.

### Non-obvious gotchas (learned during setup)
- Admin login checks the **`admin_users`** table (custom auth, not Supabase Auth). Seed a row with a bcrypt hash: `node scripts/generate-admin-hash.js <password>` prints the ready-to-run `INSERT`. Without an active `admin_users` row, login always returns "Pogrešan email ili lozinka".
- The admin/dashboard queries use the **service role** key (bypasses RLS). If you create the schema tables manually (e.g. a fresh local Supabase), the `anon` / `authenticated` / `service_role` roles will NOT have privileges on them and every query fails with `permission denied for table ...` (Postgres error 42501). Fix by granting: `grant all on all tables in schema public to anon, authenticated, service_role;` (plus sequences), then `notify pgrst, 'reload schema';`.
- The DB schema is not stored as migrations in the repo; it is only implied by `src/types/database.ts`. Tables the UI reads/writes: `admin_users`, `profiles`, `outfits`, `generations`, `push_tokens`, `user_notifications`.
- The "new outfit" form accepts a **plain image URL** in the image field, so creating an outfit end-to-end does NOT require Storage/R2 to be configured.
- All `/dashboard` and non-`/api/auth` `/api` routes are gated by the `admin_session` cookie in `src/middleware.ts`; mutating API calls also enforce a same-origin (CSRF) check, so include matching `Origin`/`Host` headers when testing writes with curl.
