# P-CHOP — sécurité et mise en production

## Contrôles intégrés

- Les tables métier sont protégées par Row Level Security (RLS). Les lectures et écritures sensibles doivent rester limitées au propriétaire, aux participants ou au personnel autorisé.
- La fonction de vérification du personnel est placée dans le schéma `private`, hors des schémas exposés par défaut par l'API Supabase. Son `search_path` est vide et ses objets sont qualifiés explicitement.
- Les demandes ne peuvent viser que des offres publiées. Une conversation doit correspondre à une demande du client pour l'offre et le professionnel concernés.
- Les doublons de demandes et de conversations par offre sont bloqués par des index uniques.
- Les messages envoyés par l'interface sont du texte simple, limité à 2 000 caractères.
- Les photos publiques doivent être des versions filigranées. Les originaux, pièces d'identité et dossiers sont stockés dans des buckets privés.
- Les buckets Storage ont des limites de taille et des types MIME autorisés.
- Les en-têtes HTTP incluent CSP, HSTS, protection contre le framing, MIME sniffing et politique de référent.
- `.env`, `.env.local`, `dist`, `node_modules` et les fichiers locaux sont ignorés par Git. Le dépôt ne doit jamais contenir de clé `service_role`.
- GitHub Actions exécute l'audit npm et la compilation. CodeQL analyse le JavaScript. Dependabot surveille les dépendances npm et GitHub Actions.

## Configuration obligatoire avant production

1. Dans Supabase Auth, activer la confirmation d'adresse e-mail, configurer les URL de redirection autorisées et définir les limites anti-abus adaptées.
2. Activer CAPTCHA/anti-bot sur les formulaires d'inscription et de récupération si disponible dans le projet.
3. Conserver uniquement la clé publishable/anon côté navigateur. Toute clé `service_role` doit rester dans un environnement serveur ou un secret Edge Function.
4. Vérifier les rôles, politiques RLS et accès Storage avec des comptes de test client, professionnel non validé, professionnel validé et staff.
5. Tester le dépôt de fichiers et la génération des filigranes avant d'autoriser la publication de photos.
6. Configurer les domaines de production dans Supabase Auth et vérifier les en-têtes HTTP après déploiement.
7. Configurer les sauvegardes et tester une restauration.
8. Exécuter des tests d'intrusion autorisés et une revue indépendante avant d'y stocker des documents d'identité réels.

## Limites connues

Les contrôles de stockage sont configurés côté Supabase, mais le parcours de téléversement et de génération des filigranes doit encore être développé et testé. Les en-têtes `_headers` sont appliqués par les hébergeurs compatibles Netlify; vérifier leur prise en charge si l'hébergement change. Les contrôles automatiques ne remplacent pas un audit de sécurité externe.
