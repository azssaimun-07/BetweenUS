# BetweenUs: Phase 1
1. Create a Supabase project. Run `supabase/migrations/0001_profiles.sql` in the SQL Editor.
2. Authentication settings: keep email confirmation on, set minimum password length to 8, and add `http://localhost:5173` as Site URL and redirect URL.
3. Copy `.env.example` to `.env`; add the project URL and anon key (never the service_role key).
4. `npm install`, then `npm run dev`.
Google sign-in (optional): enable the provider in Supabase, then set `VITE_GOOGLE_AUTH=true`.

## Test with two accounts
Sign up A and B with different emails. Each should verify, sign in and see only their own profile.

## Not built yet
Profile photos, welcome screen, couple connection (Phase 2) and everything after it. Each phase adds its own tables and RLS.
