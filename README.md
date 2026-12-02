# P-CHOP

Plateforme multisectorielle de mise en relation entre clients et professionnels en RDC.

## Stack
- React 19 + Vite
- Supabase Auth, PostgreSQL, Storage and Realtime
- Responsive web foundation for mobile and desktop

## Local setup
1. Install Node.js 20 or later.
2. Copy `.env.example` to `.env.local`.
3. Set `VITE_SUPABASE_URL` and the Supabase publishable (or legacy anon) key. Never use the `service_role` key in a browser.
4. Run `npm install`, then `npm run dev`.

## Current implementation
- Responsive shell using P-CHOP's specified palette.
- Client/professional account choice and email/password authentication.
- Live category and published-offer reads from the existing Supabase project.
- Honest empty states; no sample listings, users, or fake reviews.

## Remaining implementation
Professional verification and six-step publishing, listing details and signed images, realtime messaging, Kitoko/Kitunga persistence, reviews/ranking, assistant bot, moderation/admin, watermark Edge Function, native mobile builds, and final QA.

The original brand logo must be added as the supplied asset, not recreated. OAuth providers, storage buckets, RLS policies, Edge Functions, and platform builds must be verified before release.
