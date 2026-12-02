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

## Fonctions présentes
- Interface responsive et palette de marque.
- Choix Client / Professionnel et authentification e-mail.
- Rubriques et offres publiées chargées depuis Supabase.
- Recherche par mots-clés et lieu saisi librement.
- Favoris Kitoko et formulaire de soumission d'offre en attente de modération.
- États vides honnêtes, sans données de démonstration inventées.

## À terminer et vérifier avant production
Vérification professionnelle, dépôt de pièces, photos/stockage/filigrane, sous-catégories, messagerie Realtime, demandes, Kitunga, avis, classement, notifications, administration, assistant photo, applications Android/iOS et tests complets.

Le logo original fourni doit être intégré tel quel. Les parcours d'authentification et les permissions RLS doivent être testés sur les comptes réels avant mise en production.
