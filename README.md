# P-CHOP

Plateforme multisectorielle de mise en relation entre clients et professionnels en RDC.

## Stack
- React 19 + Vite 6
- Supabase Auth, PostgreSQL, Row Level Security et Storage
- Progressive Web App responsive, pensée mobile-first pour Android, iOS et PC

## Configuration locale
1. Installer Node.js 20 ou plus récent.
2. Copier `.env.example` vers `.env.local`.
3. Renseigner `VITE_SUPABASE_URL` et la clé publishable (ou anon historique).
4. Ne jamais placer une clé `service_role` dans le navigateur ou dans Git.
5. Exécuter `npm install`, puis `npm run dev`.

## Fonctions actuellement présentes dans l'interface
- Rubriques, recherche et offres publiées depuis Supabase.
- Inscription et connexion par e-mail, confirmation d'adresse selon la configuration Supabase, connexion Google.
- Séparation de l'accès client et professionnel.
- Contrôle de validation du compte professionnel avant publication.
- Soumission d'offres en attente de modération.
- Favoris Kitoko et panier Kitunga.
- Demandes clients et demandes reçues par les professionnels, conversations et messages texte.
- Notifications personnelles automatiques pour les nouvelles demandes et les nouveaux messages.
- Avis limités aux utilisateurs ayant déjà échangé avec le professionnel.
- Espace de modération pour les comptes professionnels et les offres (personnel autorisé uniquement).
- États vides explicites, sans annonces ou avis fictifs.

## Sécurité intégrée
- RLS sur les tables métier et contrôle d'accès des participants.
- Demandes limitées aux offres publiées; conversations liées à une demande existante.
- Index uniques anti-doublons et messages texte limités à 2 000 caractères.
- Fonction staff déplacée dans le schéma privé, non exposé par défaut à l'API.
- Buckets publics/privés séparés et limites de taille/MIME.
- Les images originales ne sont plus chargées dans les cartes publiques; seules les versions filigranées sont prévues.
- En-têtes CSP, HSTS, anti-framing, anti-MIME-sniffing et politique de référent sur les hébergements compatibles Netlify.
- Git ignore les secrets locaux et les artefacts de build.
- GitHub Actions: compilation, audit npm et CodeQL; Dependabot surveille les dépendances.

Consulter [docs/SECURITY.md](docs/SECURITY.md) pour la liste de vérification avant production.

## À finaliser avant ouverture au public
- Parcours complet de téléversement, traitement et filigrane des photos.
- Vérification professionnelle, dépôt de pièces et outils d'administration.
- Avis, classement, notifications, assistant photo et fonctions de modération.
- Tests fonctionnels avec comptes client/pro/staff, tests mobiles et revue de sécurité indépendante.
- Publication native Android/iOS si une PWA ne suffit pas.

Les en-têtes `public/_headers` nécessitent un hébergeur compatible. Les permissions Supabase et les parcours doivent être testés avec de vrais comptes avant la mise en production.
