# Eya & Gio Finance Tracker

Responsive installable web-app starter using React + Supabase Auth, Postgres, RLS and Realtime.

## Configure
1. Copy `.env.example` to `.env`.
2. Set `VITE_SUPABASE_ANON_KEY` to the project's **publishable** key (`sb_publishable_...`). Never use a secret/service-role key in the browser.
3. Run `npm install`, then `npm run dev`.
4. Deploy the built `dist/` folder to a static host (Netlify, Vercel, Cloudflare Pages, etc.) and set the same environment variables in the host.
5. In Supabase Auth URL Configuration, set the deployed URL as Site URL and add it to Redirect URLs.

## Database
The Supabase project must have the migration `create_shared_finance_tracker_schema` applied. It creates `households`, `household_members`, `finance_records`, RLS policies, RPCs `create_household` and `join_household`, and enables Realtime for `finance_records`.

## First use
1. Each person creates their own account from the sign-in screen.
2. One account creates the shared household.
3. Copy the invite code from Settings and share it privately with the other person.
4. The other account signs up/signs in and joins with that code.
5. Use Overview > Load December ledger starter data to add the prepared ledger entries. Review tentative dates and estimated amounts.

This is a PWA starter; install prompt / offline caching and native app-store packaging are not included yet. Do not store bank credentials, card numbers, or account passwords in finance records.
