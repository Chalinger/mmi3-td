# TP : Synchroniser le catalogue avec TMDB et alerter les utilisateurs

- **Durée :** 2 séances de 3h30 (7 heures)
- **Intelligence artificielle :** autorisée, pour **comprendre** autant que pour coder
- **Paquets imposés :** [`@adonisjs/queue`](https://www.npmjs.com/package/@adonisjs/queue), [`@adonisjs/mail`](https://www.npmjs.com/package/@adonisjs/mail)
- **Rendu :** votre fork GitHub du projet, poussé **à la fin de chaque séance**, avec un `README.md` **rédigé par vous** qui explique votre démarche

> ⚠️ **Tout projet non rendu à la fin d'une séance vaudra une absence pour cette séance.**

> 📖 **Lisez l'intégralité de ce sujet avant de commencer**, jusqu'aux sections _Indices_, _Ressources_ et _Rendu_. Ce qui est attendu dans le `README.md` se prépare dès l'étape 0.

## Objectifs

À la fin de ce TP, vous saurez :

- installer et configurer une file de traitement (`@adonisjs/queue`) ;
- écrire des jobs qui tournent en arrière-plan, avec des nouvelles tentatives en cas d'échec ;
- planifier une tâche récurrente ;
- écrire une commande `ace` avec des arguments et des options ;
- importer des données d'une API externe sans créer de doublons ;
- envoyer des emails sans ralentir les requêtes HTTP (`@adonisjs/mail`) ;
- configurer un agent IA pour un projet : fichier d'instructions (`AGENTS.md`) et skills.

L'IA est autorisée, mais elle ne remplace pas la compréhension : vous devez pouvoir expliquer **chaque fichier** de votre dépôt si on vous le demande.

## Travailler avec un agent IA

L'IA peut écrire le code. L'important, c'est **ce que vous en avez compris**. Servez-vous-en pour comprendre, pas seulement pour produire : demandez-lui un plan avant le code, l'explication de chaque fichier, les liens vers la documentation officielle.

La façon dont vous **configurez** votre agent fait partie du TP, au même titre que le code.

### Le fichier d'instructions : `AGENTS.md` (obligatoire)

Un agent (Claude Code, Copilot, Cursor, Codex…) ne connaît rien de votre projet en début de conversation. Le **fichier d'instructions** est un fichier Markdown à la racine du dépôt que l'agent lit automatiquement à chaque session. Il lui donne le contexte qu'il faudrait sinon répéter à chaque demande.

Selon l'outil, il s'appelle `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` ou `.cursor/rules/`. Écrivez-le **une seule fois** dans `AGENTS.md`.

Ce qu'on y met :

- **le projet** : la stack (AdonisJS, Lucid, SQLite, Inertia…) et l'organisation des dossiers ;
- **les commandes** : lancer le serveur, le worker, les migrations, le typecheck, les tests ;
- **les contraintes du TP** : `@adonisjs/queue` obligatoire, ni `cron` système ni `node-cron`, les files `tmdb` et `mails`, le fuseau `Europe/Paris`… ;
- **les conventions** : nommage, emplacement des services et des jobs, langue des commentaires, messages de commit ;
- **les interdits** : ne jamais lire ni commiter `.env`, ne pas modifier les migrations déjà jouées…

Ce n'est pas un document figé. Quand l'agent se trompe deux fois de la même façon (il propose `node-cron`, il oublie le fuseau horaire), ajoutez une règle. L'historique Git de `AGENTS.md` doit montrer ces ajouts.

Critères de réussite :

- `AGENTS.md` est créé dès la **séance 1** et commité ;
- il est **court et spécifique au projet** : pas de généralités (« écris du code propre »), que des informations que l'agent ne peut pas deviner ;
- il évolue au fil du TP, avec des commits dédiés ;
- vous savez expliquer **chaque règle** : pourquoi elle est là, et quel problème elle a évité.

### Les skills (facultatif, mais à justifier)

Une **skill** est un ensemble d'instructions pour **une tâche précise et répétée**, que l'agent ne charge que lorsqu'il en a besoin. Concrètement, c'est un dossier (par exemple `.claude/skills/<nom>/`) qui contient un `SKILL.md`. Ce fichier commence par un nom et une **description** : c'est elle qui permet à l'agent de décider quand utiliser la skill. Le dossier peut aussi contenir des exemples ou des scripts.

La différence avec `AGENTS.md` :

| `AGENTS.md`                                     | Skill                                                  |
| ----------------------------------------------- | ------------------------------------------------------ |
| Lu **à chaque session**, en entier.             | Chargée **seulement** quand la tâche le demande.       |
| Contexte général : projet, contraintes, règles. | Procédure détaillée pour une tâche : « comment faire ». |
| Doit rester court.                              | Peut être longue, avec des exemples et des scripts.    |

Exemples de skills possibles dans ce TP : créer un job `@adonisjs/queue` selon vos conventions (file, tentatives, logs), créer une commande `ace` avec ses codes de sortie, tester une alerte en modifiant une date de sortie puis en la remettant.

Vous n'êtes **pas obligé** de créer une skill. Dans les deux cas, le README doit l'expliquer :

- **si vous en avez créé** : la tâche qu'elle couvre, pourquoi une skill plutôt qu'une règle dans `AGENTS.md`, sa description, et un exemple où l'agent l'a utilisée (lien vers la conversation dans `docs/ia/`) ;
- **si vous n'en avez pas créé** : pourquoi vous n'en avez pas eu besoin, et quelle tâche du TP aurait pu en devenir une. Avec quelle description ?

Les commandes personnalisées et fichiers de prompts (`.claude/commands/`, `.github/prompts/`…) suivent la même règle : commités et expliqués.

### Les conversations

Exportez les conversations importantes avec l'IA dans `docs/ia/` : un fichier Markdown par conversation, ou un lien de partage par conversation dans `docs/ia/README.md`. Gardez de préférence celles où vous avez refusé ou corrigé une proposition : ce sont elles qui montrent votre compréhension.

### Sécurité

Ne commitez jamais de secret : clés, jetons, fichiers de réglages locaux comme `.claude/settings.local.json`. Vérifiez votre `.gitignore`.

## Étape 0 : Forker le projet

**À faire dès le début de la séance 1.**

1. Sur GitHub, **forkez** le projet de départ : <https://github.com/batosai/mmi3-td> (bouton **Fork**). Gardez le nom proposé et laissez le fork **public**.
2. Clonez **votre fork** (et non le dépôt d'origine) sur votre poste.
3. Copiez `.env.example` vers `.env`, renseignez vos clés TMDB, installez les dépendances, lancez les migrations et le seeder.
4. **Envoyez-moi immédiatement l'URL de votre fork.**
5. Créez un premier `AGENTS.md` (voir _Travailler avec un agent IA_) et commitez-le.

✅ **Vérification** : votre fork indique « forked from batosai/mmi3-td », affiche l'historique du projet de départ, et `npm run dev` affiche le catalogue de films.

> Ne poussez **jamais** votre fichier `.env` : il contient vos clés TMDB.

## Le besoin

Le catalogue est importé une seule fois par le seeder. Ensuite il vieillit : les notes, la popularité et les dates de sortie changent chez TMDB, et les films qui sortent bientôt n'y sont pas.

1. **Synchronisation nocturne** : chaque nuit, tous les films du catalogue sont mis à jour depuis TMDB.
2. **Commande manuelle** : on peut relancer la mise à jour d'un film (ou de tous) depuis le terminal.
3. **Prochaines sorties** : chaque nuit, les films qui sortent bientôt en France sont ajoutés au catalogue.
4. **Accueil** : une nouvelle section présente les prochaines sorties.
5. **Alerte de sortie** : un utilisateur connecté peut suivre un film qui n'est pas encore sorti. Il reçoit un email le jour de sa sortie. L'envoi ne doit **jamais** ralentir la requête HTTP.

### Contrainte technique : `@adonisjs/queue`

Tout le travail en arrière-plan passe par **`@adonisjs/queue`**, avec la base de données (SQLite) comme stockage des jobs :

- les mises à jour, l'import et les alertes de sortie sont des **jobs** de `@adonisjs/queue`, exécutés par son **worker** ;
- les tâches récurrentes (nuit et matin) utilisent la **planification** de `@adonisjs/queue`.

Sont donc refusés : un `cron` système, `node-cron` ou un autre planificateur, un `setInterval`, ou un traitement lancé pendant une requête HTTP.

## Organisation des séances

> Les durées ci-dessous sont **indicatives** : elles servent de repère pour avancer, pas de découpage imposé. Seuls le **push à la fin de chaque séance** et le temps de **questions-réponses** de la séance 2 sont fixes.

### Séance 1 (3h30) : synchroniser le catalogue, étapes 0 à 7

- **15 min :** fork du projet, installation, envoi de l'URL (étape 0).
- **2h15 :** file, synchronisation, planification et commande `movies:sync` (étapes 1 à 5).
- **45 min :** prochaines sorties et section d'accueil (étapes 6 et 7).
- **15 min :** mise à jour du `README.md` et **push final**.

**Rendu :** votre fork, à jour à la fin de la séance.

### Séance 2 (3h30) : alerter les utilisateurs, étapes 8 à 10

- **2h45 :** suivi d'un film, alertes du jour J et commande `notify:movie-releases` (étapes 8 à 10). Si la séance 1 n'est pas terminée, finissez-la d'abord.
- **15 min :** finalisation du `README.md` et **push final**.
- **30 min :** questions-réponses avec le groupe sur vos README et votre code.

**Rendu :** votre fork, à jour à la fin de la séance.

---

> **Séance 1** : étapes 1 à 7.

## Étape 1 : Installer la file

Installez `@adonisjs/queue` avec sa commande `ace` de configuration, et choisissez le driver **database**.

Critères de réussite :

- les tables de la file existent en base après les migrations ;
- le **worker** démarre sans erreur ;
- les jobs liés à TMDB sont rangés dans une file dédiée, nommée `tmdb`.

À comprendre et à savoir expliquer :

- Quels **process** tournent quand l'application fonctionne ? Qui enregistre une planification, qui l'exécute ?
- Pourquoi utiliser une file plutôt qu'une boucle dans une commande lancée par un `cron` système ?

## Étape 2 : Mettre à jour un film depuis TMDB

Écrivez un **service** qui met à jour un film de la base à partir de son détail TMDB (endpoint _Movie details_).

Critères de réussite :

- toutes les colonnes issues de TMDB sont mises à jour (titre, synopsis, images, date de sortie, note, votes, popularité…) ;
- le service **n'écrit en base que si quelque chose a changé** ;
- il renvoie la liste des colonnes modifiées, avec l'ancienne et la nouvelle valeur ;
- la conversion « film TMDB → attributs du modèle » n'est écrite **qu'une seule fois** dans le projet : le seeder et la synchronisation l'utilisent tous les deux.

## Étape 3 : Les jobs de synchronisation

Écrivez deux jobs :

| Job                   | Rôle                                                                    |
| --------------------- | ----------------------------------------------------------------------- |
| Mise à jour d'un film | Met à jour **un seul** film à partir de son identifiant local.          |
| Mise à jour complète  | Met en file un job « mise à jour d'un film » **par film** du catalogue. |

Critères de réussite :

- si TMDB échoue sur un film (réseau, erreur 5xx, limite de débit), **seul ce film** est retenté, avec un délai qui augmente à chaque tentative ;
- si le film n'existe plus chez TMDB (404), le job **ne réessaie pas** : il écrit un avertissement dans les logs ;
- si le film a été supprimé de la base entre la mise en file et l'exécution, le job se termine sans erreur ;
- un échec définitif est écrit dans les logs.

À savoir expliquer : pourquoi un job par film plutôt qu'un seul job qui boucle sur tout le catalogue ?

## Étape 4 : Planifier la synchronisation

La mise à jour complète doit se lancer **chaque nuit à 3h, heure de Paris**, grâce à la planification de `@adonisjs/queue`.

Critères de réussite :

- la planification est définie dans le code et versionnée avec lui ;
- redémarrer le serveur ne la **duplique pas** ;
- vous avez vérifié qu'elle se déclenche bien, **sans attendre 3h du matin**.

## Étape 5 : La commande `movies:sync`

Créez une commande `ace` :

| Utilisation                       | Effet                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------ |
| `node ace movies:sync 42`         | Met à jour le film 42 **tout de suite** et affiche un tableau des changements. |
| `node ace movies:sync 42 --queue` | Met le job en file : c'est le worker qui le traite.                            |
| `node ace movies:sync --all`      | Lance la mise à jour complète maintenant.                                      |

Critères de réussite :

- un film déjà à jour affiche un message explicite plutôt qu'un tableau vide ;
- un identifiant inconnu, un film absent de TMDB ou un appel sans argument ni `--all` affichent une erreur claire et la commande se termine avec un **code de sortie non nul** ;
- les synopsis trop longs sont tronqués dans le tableau.

## Étape 6 : Importer les prochaines sorties

Le seeder n'importe que les films populaires : il n'y a presque aucun film à venir en base. Ajoutez un import des **prochaines sorties en salle en France** (endpoint _Upcoming_ de TMDB, avec le paramètre de région).

Critères de réussite :

- l'import lit plusieurs pages, sans dépasser une limite raisonnable ;
- seuls les films qui sortent **aujourd'hui ou plus tard** sont gardés ;
- lancer l'import deux fois de suite **ne crée aucun doublon** : un film déjà connu est mis à jour ;
- l'import est planifié **chaque nuit, avant** la synchronisation de 3h ;
- une commande `node ace movies:upcoming` le lance à la main (option `--queue` pour le confier au worker) et affiche le nombre de films **ajoutés** et **mis à jour** ;
- le seeder importe aussi les prochaines sorties, avec le même code.

✅ **Vérification** : comptez les films dont la date de sortie est dans le futur, avant et après l'import.

## Étape 7 : La section « Prochainement au cinéma »

Ajoutez un rail sur la page d'accueil.

Critères de réussite :

- il affiche 6 films à venir, **du plus proche au plus lointain** ;
- chaque vignette affiche la **date de sortie en toutes lettres** (« Sortie le 9 décembre 2026 ») à la place de l'année et de la note, qui ne veut rien dire avant la sortie ;
- le lien « Tout voir » n'apparaît pas sur ce rail (le catalogue complet n'est pas trié par date de sortie) ;
- les autres rails gardent leur affichage actuel ;
- la bannière « À l'affiche » ne met **jamais** en avant un film qui n'est pas encore sorti ;
- si aucun film n'est à venir, la section n'apparaît pas.

---

> **Séance 2** : étapes 8 à 10.

## Étape 8 : Suivre un film à venir

Installez `@adonisjs/mail` avec sa commande `ace` de configuration (transport SMTP).

Créez ce qu'il faut pour qu'un utilisateur puisse **suivre** un film :

- une table qui relie un utilisateur à un film suivi, et qui retient **si l'alerte a déjà été envoyée** ;
- deux routes : suivre un film, ne plus le suivre ;
- sur la fiche d'un film, un bouton « M'avertir à la sortie » ou « Ne plus suivre », selon le cas.

Critères de réussite :

- seul un utilisateur **connecté** peut suivre un film ;
- le bouton n'apparaît que pour un film **à venir** ;
- le serveur **refuse** de suivre un film déjà sorti, même si la requête est envoyée sans passer par le bouton ;
- un utilisateur ne peut pas suivre deux fois le même film, et c'est la **base de données** qui le garantit ;
- si un utilisateur ou un film est supprimé, ses suivis disparaissent avec lui ;
- la règle « le film n'est pas encore sorti » est écrite **à un seul endroit** et sert au contrôleur comme à l'affichage ;
- quand l'utilisateur suit un film, il reçoit un email de confirmation, **sans que la réponse HTTP attende l'envoi** : une panne du serveur SMTP ne doit pas faire échouer la requête.

## Étape 9 : Envoyer les alertes le jour de la sortie

Chaque matin à **8h, heure de Paris**, les utilisateurs dont le film sort aujourd'hui reçoivent un email.

Critères de réussite :

- l'envoi est déclenché par la **planification** de `@adonisjs/queue`, pas par une requête HTTP ;
- il passe **après** la synchronisation de 3h, pour s'appuyer sur des dates de sortie à jour ;
- les jobs d'email sont rangés dans une file dédiée, nommée `mails` ;
- un job planifié met en file **un job par email** ; un email en échec est retenté sans renvoyer les autres ;
- un utilisateur ne reçoit **jamais deux fois** la même alerte, même si l'envoi est lancé plusieurs fois dans la journée ;
- un email en échec définitif n'est **pas** marqué comme envoyé ;
- si un passage a été manqué (worker arrêté), les alertes en retard partent au passage suivant.

À savoir expliquer : pourquoi la contrainte « ne jamais ralentir la requête HTTP » est-elle respectée **par construction** pour l'alerte du jour J ?

## Étape 10 : La commande `notify:movie-releases`

| Utilisation                                | Effet                                                         |
| ------------------------------------------ | ------------------------------------------------------------- |
| `node ace notify:movie-releases`           | Lance l'envoi des alertes du jour maintenant, via la file.    |
| `node ace notify:movie-releases --dry-run` | Liste les alertes à envoyer (film → email) sans rien envoyer. |

Critères de réussite :

- sans option, la commande passe par **le même job** que la planification : mêmes tentatives, même protection contre les doublons ;
- lancer la commande deux fois de suite n'envoie pas deux fois les emails ;
- s'il n'y a rien à envoyer, la commande l'indique clairement.

✅ **Vérification** : faites suivre un même film à deux utilisateurs, passez sa date de sortie à aujourd'hui en base, lancez la commande deux fois avec le worker démarré. Vous devez recevoir **deux** emails, pas quatre.

---

## Indices

Pas de code, mais quelques pistes pour ne pas rester bloqué :

- **Trois process** : en local, il faut le serveur HTTP **et** le worker, dans deux terminaux. Vérifiez que le worker écoute bien les files `tmdb` et `mails`, pas seulement la file par défaut.
- **SQLite et plusieurs process** : le serveur, le worker et vos commandes écrivent dans le même fichier. Si vous voyez `database is locked`, renseignez-vous sur le mode **WAL** de SQLite.
- **Schéma généré** : après les migrations, Lucid régénère `database/schema.ts`. Les tables de la file n'ont rien à y faire : cherchez comment les exclure.
- **Tester une planification** : elle est stockée en base avec sa prochaine échéance. Il existe aussi des commandes `ace` pour inspecter la file (`node ace list`), ou un tableau de bord web : [Adonis Queue Dashboard](https://github.com/batosai/adonis-queue-dashboard).
- **Inspecter la base** : pour vérifier vos imports, vos suivis ou les tables de la file, ouvrez le fichier SQLite avec un client graphique comme **TablePlus** ou **DBDelve**. C'est aussi le plus simple pour modifier une date de sortie le temps d'un test.
- **Savoir ce qui a changé** : un modèle Lucid sait quels attributs ont été modifiés depuis sa lecture en base.
- **Dates** : `release_date` est une chaîne `AAAA-MM-JJ` côté TMDB et une `DateTime` Luxon côté modèle. Attention au fuseau horaire quand vous calculez « aujourd'hui » et quand vous formatez la date côté navigateur.
- **Emails en local avec MailDev** : n'utilisez pas votre vraie boîte mail. **MailDev** est un serveur SMTP de test : il capture tous les emails envoyés par l'application, sans jamais les délivrer, et les affiche dans une interface web. Lancez-le avec `npx maildev` : le serveur SMTP écoute sur le port **1025** et l'interface est sur <http://localhost:1080>. Configurez `@adonisjs/mail` en conséquence dans votre `.env`.
- **Envoyer sans attendre** : `@adonisjs/mail` sait envoyer un email immédiatement ou le mettre de côté pour plus tard. Regardez la différence entre les deux, et ce qui se passe si le serveur redémarre entre-temps.
- **Éviter les doublons** : `@adonisjs/queue` sait refuser un job identique déjà en file. Cherchez comment, et sur quel type de mise en file cela fonctionne.
- **Tester une alerte** : inutile d'attendre la sortie d'un film. Modifiez sa date de sortie en base, et remettez-la ensuite.
- **Erreurs TypeScript existantes** : `npm run typecheck` peut signaler des erreurs dans `providers/api_provider.ts` et `reviews_controller.ts`. Elles existaient avant le TP. Les corriger est un bonus.

## Ressources

- **AdonisJS :** <https://docs.adonisjs.com/>
- **`@adonisjs/queue` :** <https://www.npmjs.com/package/@adonisjs/queue>
- **Adonis Queue Dashboard** (outil d'aide, facultatif) : interface web pour visualiser les jobs et les planifications de la file : <https://github.com/batosai/adonis-queue-dashboard>
- **Lucid ORM :** <https://lucid.adonisjs.com/docs/introduction>
- **Luxon :** <https://moment.github.io/luxon/>
- **TMDB, détail d'un film :** <https://developer.themoviedb.org/reference/movie-details>
- **TMDB, prochaines sorties :** <https://developer.themoviedb.org/reference/movie-upcoming-list>
- **`@adonisjs/mail` :** <https://www.npmjs.com/package/@adonisjs/mail>
- **MailDev :** <https://github.com/maildev/maildev>

## Rendu

À la fin de **chaque** séance, **votre fork doit contenir tout votre travail**. Ce qui n'est pas poussé n'existe pas.

- Committez régulièrement, avec des messages explicites, et poussez au fil de l'eau, pas seulement à la dernière minute.
- Vérifiez que votre fork est **public** et que votre dernier commit y apparaît.
- Vérifiez que `AGENTS.md`, `docs/ia/` et, si vous en avez créé, vos skills et commandes sont bien poussés.

### Le `README.md` : l'explication de votre compréhension

Le `README.md` n'est pas une notice d'installation : c'est **votre explication** de ce que vous avez construit et compris. Il est rédigé **par vous, pas par l'IA**, avec vos mots, même maladroits. Un texte simple que vous comprenez vaut mieux qu'un texte parfait que vous ne savez pas expliquer.

**Écrivez-le au fil des séances** : complétez-le à la fin de chaque étape, et commitez-le avec le code de l'étape. Un README écrit d'un bloc dans le dernier commit ne montre pas de démarche.

Il contient :

1. **Lancer le projet** : les commandes pour démarrer l'application, le worker, MailDev, et pour utiliser `movies:sync`, `movies:upcoming` et `notify:movie-releases`.
2. **Ma démarche, étape par étape**. Pour chaque étape :
   - ce que j'ai compris du besoin ;
   - comment je l'ai résolu : les fichiers créés ou modifiés, et le rôle de chacun ;
   - ce que l'IA m'a proposé, ce que j'ai gardé, refusé ou corrigé, et pourquoi ;
   - comment j'ai vérifié que ça marche : la commande lancée et ce que j'ai observé.
3. **Mon agent IA** :
   - le rôle de mon `AGENTS.md` et les règles que j'y ai ajoutées en cours de route, avec le problème qui les a provoquées ;
   - mes skills : ce qu'elles font et pourquoi ce sont des skills ; ou, si je n'en ai pas créé, pourquoi, et laquelle j'aurais pu créer.
4. **Mes réponses aux questions « À savoir expliquer »** des étapes 1, 3 et 9.
5. **Un schéma, fait par moi**, du parcours d'une alerte de sortie : du clic sur « M'avertir à la sortie » jusqu'à l'email reçu, en passant par les process, les files et les jobs. Un schéma en texte dans le README ou la photo d'un schéma dessiné à la main, au choix.
6. **Ce qui m'a posé problème** : une erreur rencontrée, comment je l'ai comprise et corrigée.
7. **Ce que je n'ai pas compris ou pas terminé**, honnêtement. Ce n'est pas pénalisant : c'est ce qui permet de reprendre ces points avec vous.

### Contrôle de la compréhension

Les éléments suivants sont regardés ensemble :

- l'**historique Git** du `README.md` : il doit avancer avec le code, étape après étape ;
- la **cohérence** entre le README, le code et les conversations exportées dans `docs/ia/` : un choix expliqué dans le README doit se retrouver dans le code, et ses discussions dans les conversations ;
- un **temps de questions-réponses** en fin de séance 2 : je peux interroger n'importe qui sur n'importe quel passage de son README ou n'importe quel fichier de son dépôt.

> ⚠️ **Tout projet non rendu à la fin d'une séance vaudra une absence pour cette séance.**
