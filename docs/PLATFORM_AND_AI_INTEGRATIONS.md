# P-CHOP — plateformes et assistants IA

## Cibles de livraison

P-CHOP doit être conçu autour d'une seule application web responsive, avec les mêmes parcours et les mêmes données sur :

- **iPhone / iPad** : Safari et installation sur l'écran d'accueil (PWA).
- **Android** : Chrome et installation PWA.
- **PC / Mac** : navigateurs modernes, affichage responsive et installation possible lorsque le navigateur le permet.

Le cahier des charges privilégie une page conçue pour le téléphone. Sur grand écran, le contenu reste dans une colonne centrale d'environ 480 px avec une navigation latérale. Il ne faut pas maintenir une deuxième application web indépendante.

### iOS

- Ouvrir le site dans Safari.
- Utiliser « Partager » puis « Sur l'écran d'accueil » pour installer P-CHOP.
- Prévoir une icône PNG Apple haute résolution (180 × 180) dès que le logo original haute résolution est disponible. Le SVG extrait de la maquette ne remplace pas cette ressource finale.
- Tester l'authentification, le retour OAuth, les notifications et le comportement hors ligne sur un vrai iPhone/iPad.
- Une application native publiée sur l'App Store est une étape distincte ; la PWA ne doit pas être présentée comme une application App Store.

### PC

- Le même site doit fonctionner dans Chrome, Edge, Firefox et Safari récents.
- Conserver les mêmes comptes, offres, messages et favoris via Supabase.
- Adapter la navigation à l'écran large sans créer des données séparées.

## Assistants IA : ChatGPT/OpenAI et Claude/Anthropic

Prévoir un point d'accès serveur unique, par exemple une Supabase Edge Function nommée `ai-assistant`, afin que P-CHOP puisse sélectionner un fournisseur autorisé :

- **OpenAI** : modèle choisi côté serveur via l'API OpenAI.
- **Anthropic Claude** : modèle choisi côté serveur via l'API Anthropic.

L'application envoie une demande au serveur ; le serveur vérifie la session Supabase, les permissions et les limites d'utilisation, puis appelle le fournisseur configuré. La réponse revient à l'interface P-CHOP.

### Limites importantes

- Le ChatGPT de cette conversation ne devient pas automatiquement un connecteur intégré au site. Pour intégrer un assistant OpenAI dans P-CHOP, il faut créer un accès API OpenAI distinct.
- Claude nécessite séparément un compte et un accès API Anthropic.
- Les API OpenAI et Anthropic peuvent être payantes selon l'utilisation et les conditions des comptes.
- Les clés API doivent rester dans les secrets de Supabase Edge Functions : jamais dans React, le navigateur, GitHub, ni une variable `VITE_...`.
- Ne jamais envoyer à un fournisseur des données personnelles ou privées d'un utilisateur sans base légale, information claire et contrôle approprié.

### Variables serveur à configurer ultérieurement

À ajouter uniquement dans les secrets Supabase, jamais dans le dépôt :

- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`

La fonction serveur devra aussi imposer : authentification, validation des entrées, quotas, journalisation minimale, protection contre les abus, et sélection du fournisseur autorisé. Aucun appel IA réel n'est activé tant que les clés et les règles de confidentialité ne sont pas configurées.

## État de cette étape

Le manifeste PWA et le service worker de base sont ajoutés. Ils mettent en cache l'enveloppe statique uniquement ; les routes Supabase et les données privées ne sont pas mises en cache. Les intégrations OpenAI et Claude sont documentées comme architecture à réaliser, pas comme connexions déjà actives.