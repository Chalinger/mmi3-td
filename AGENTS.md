# AGENTS.md

Ciné-club : catalogue de films importé depuis TMDB. TP MMI3 : synchroniser le catalogue en arrière-plan et envoyer des alertes de sortie par email. Le sujet complet est dans `tp-synchro-tmdb.md`.

## Stack

- AdonisJS 7 (TypeScript, ESM), Node >= 24
- Lucid ORM + SQLite (`better-sqlite3`), fichier `tmp/db.sqlite3`
- Inertia + React 19 (`inertia/`), Vite
- Client HTTP : `ky` (pas axios)
- Dates : Luxon
- Imposés par le TP : `@adonisjs/queue` (driver **database**), `@adonisjs/mail` (transport SMTP)

## Organisation

- `app/services/` : logique métier (`tmdb_service.ts` = client TMDB)
- `app/jobs/` : jobs `@adonisjs/queue`
- `commands/` : commandes `ace` (`movies:sync`, `movies:upcoming`, `notify:movie-releases`)
- `app/mails/` : classes d'email
- `app/transformers/` : sérialisation des modèles vers Inertia
- `database/schema.ts` : **généré** par les migrations, ne jamais l'éditer à la main
- Imports via les alias `#services/*`, `#models/*`, etc. (voir `package.json`)

## Commandes

```sh
npm run dev                  # serveur HTTP (HMR)
node ace queue:work          # worker : doit écouter les files tmdb et mails
npx maildev                  # SMTP de test : port 1025, interface http://localhost:1080
node ace migration:run
node ace db:seed
npm run typecheck
npm run lint
npm test
```

En local, il faut **le serveur et le worker** en parallèle (deux terminaux), plus MailDev pour les emails.

## Contraintes du TP (non négociables)

- Tout traitement en arrière-plan = un **job `@adonisjs/queue`** exécuté par le worker.
- Tâches récurrentes = **planification de `@adonisjs/queue`**, définie dans le code. Interdits : `cron` système, `node-cron`, autre planificateur, `setInterval`, traitement lancé pendant une requête HTTP.
- Files nommées : `tmdb` (synchro et import TMDB), `mails` (emails).
- Horaires en **`Europe/Paris`** (le `.env` est en `TZ=UTC`) : import des sorties avant 3h, synchro à 3h, alertes à 8h. « Aujourd'hui » se calcule aussi en `Europe/Paris`.
- Un job par film / par email, pas de boucle géante dans un seul job.
- Erreurs TMDB : retry avec délai croissant pour réseau / 5xx / 429 ; **pas de retry sur 404** (log `warn`) ; film supprimé en base → le job se termine sans erreur ; échec définitif → loggé.
- La conversion « film TMDB → attributs du modèle » existe **une seule fois** (partagée par le seeder, la synchro et l'import).
- La règle « film pas encore sorti » existe **une seule fois** (contrôleur + affichage).
- Un email ne doit jamais faire attendre ni échouer une requête HTTP.
- Une alerte n'est jamais envoyée deux fois ; un email en échec définitif n'est pas marqué comme envoyé.
- Unicité utilisateur/film suivi garantie par la **base** (contrainte unique), suppression en cascade.

## Conventions

- Fichiers en `snake_case`, classes en `PascalCase`.
- Commentaires et textes de l'interface en **français**.
- Commits : Conventional Commits en anglais, `type(scope): sujet`, avec une liste à puces dans le corps (voir `git log`).
- Commandes `ace` : erreur claire + **code de sortie non nul** en cas d'échec.

## Interdits

- Ne jamais lire, afficher ni commiter `.env` ni `.claude/settings.local.json`.
- Ne pas modifier une migration déjà jouée : créer une nouvelle migration.
- Ne pas éditer `database/schema.ts` à la main ; les tables de la file doivent en être exclues.
- Ne pas rédiger ni réécrire `README.md` : il est écrit par l'étudiant. Tu peux relire et signaler des incohérences.
- Ne pas corriger les erreurs TypeScript préexistantes (`providers/api_provider.ts`, `reviews_controller.ts`) sans qu'on le demande.

## Façon de travailler

- Proposer un plan avant d'écrire du code ; expliquer chaque fichier créé et donner le lien vers la doc officielle utilisée.
- Vérifier l'API réelle de `@adonisjs/queue` et `@adonisjs/mail` dans `node_modules` ou la doc plutôt que l'inventer.
