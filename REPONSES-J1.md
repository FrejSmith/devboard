# Réponses — TP Jour 1 : Déploiement et DevOps

## Partie 1 — Créer votre dépôt

### Q1. Quels sont les trois dossiers ou fichiers principaux du projet, et le rôle de chacun ?

- **`api/`** : l'API REST Node.js/Express. Elle expose les routes `/api/health`, `/api/tasks` (GET, POST) et `/api/tasks/:id` (PATCH, DELETE), et stocke les tâches dans un fichier JSON. Elle contient aussi son `Dockerfile` et ses tests (Vitest + Supertest).
- **`front/`** : le front-end en Vue 3 / Vite. Il contient les tests unitaires (Vitest), les tests de bout en bout (Cypress), le `Dockerfile` et la configuration nginx (`nginx.conf`).
- **`docker-compose.yml`** : l'orchestration de la stack complète. Il décrit les services `api` et `front`, le volume de données, le healthcheck et les variables d'environnement, et permet de tout lancer avec `docker compose up --build`.

### Q2. Lisez front/nginx.conf. Quand le navigateur demande /api/tasks, à qui nginx transmet-il la requête ? Et pour / ?

- **`/api/tasks`** correspond au bloc `location /api/` : nginx agit en reverse proxy (`proxy_pass http://api:3000`) et transmet la requête au **service `api`** (le conteneur Node/Express, port 3000). `api` est le nom du service dans `docker-compose.yml`, résolu par le réseau Docker.
- **`/`** correspond au bloc `location /` : nginx ne transmet rien. Il sert lui-même les **fichiers statiques du front compilé** (dossier `/usr/share/nginx/html`), avec `try_files … /index.html` : toute URL inconnue renvoie `index.html` (application monopage).

## Partie 2 — Lancer et explorer la stack

### Q3. Que signifie l'état healthy affiché pour le service api ? Quelle ligne de docker-compose.yml le produit ?

L'état **healthy** signifie que Docker a exécuté avec succès la commande de contrôle de santé du conteneur : l'application est démarrée **et** répond correctement, ce qui est plus fort que « le conteneur tourne ».

Il est produit par le bloc `healthcheck` du service `api`, et en particulier par la ligne :

```yaml
test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/api/health"]
```

Elle interroge la route `/api/health` toutes les 10 secondes (`interval: 10s`), avec un délai maximal de 3 secondes (`timeout: 3s`) et 3 échecs tolérés (`retries: 3`). Tant que le test n'a pas réussi, l'état est `starting` ; après trop d'échecs, il passe à `unhealthy`.

### Q4. Pourquoi le service front attend-il que l'API soit healthy avant de démarrer ?

Le service `front` déclare `depends_on: api: condition: service_healthy`. Sans cela, Docker lancerait le front dès que le conteneur de l'API est créé, même si l'application n'est pas encore prête. Or nginx doit relayer `/api/` vers `api:3000` : si l'API n'est pas prête, il renverrait des erreurs 502 aux premières requêtes, voire échouerait au démarrage s'il ne parvient pas à résoudre l'hôte `api`. Attendre l'état healthy garantit que le front ne démarre que lorsque ce dont il dépend fonctionne.

### Q5. Les tâches survivent à docker compose down mais pas à docker compose down -v. Pourquoi ?

L'API écrit ses tâches dans le fichier `/app/data/tasks.json`, et `docker-compose.yml` monte dessus un **volume nommé** : `devboard-data:/app/data`. Ce volume existe indépendamment des conteneurs.

- `docker compose down` supprime les conteneurs et le réseau, mais **conserve les volumes** : le fichier JSON est toujours là au redémarrage.
- `docker compose down -v` supprime aussi les **volumes** déclarés : le fichier JSON disparaît, donc les tâches aussi.

### Q6. Le fichier front/Dockerfile contient deux instructions FROM. À quoi sert la première étape, et que contient l'image finale ?

C'est un **build multi-étapes (multi-stage)**.

- **Première étape** (`FROM node:26-alpine AS build`) : elle sert à **compiler** le front. Elle installe les dépendances (`npm ci`, avec `CYPRESS_INSTALL_BINARY=0` pour éviter de télécharger le navigateur Cypress, inutile ici) puis lance `npm run build`, qui produit les fichiers statiques dans `dist/`.
- **Image finale** (`FROM nginx:stable-alpine`) : elle contient uniquement **nginx, la configuration `nginx.conf` et les fichiers statiques compilés** copiés depuis la première étape (`COPY --from=build /app/dist /usr/share/nginx/html`). Elle ne contient ni Node.js, ni `node_modules`, ni le code source.

Résultat : une image plus légère, plus rapide à télécharger et avec une surface d'attaque plus réduite.

### Q7. À l'étape 5, la version a changé sans toucher au code. Quel est l'intérêt de passer la configuration par des variables d'environnement ?

Dans `docker-compose.yml`, `APP_VERSION: ${APP_VERSION:-dev}` lit la variable de l'environnement et utilise `dev` par défaut. Passer la configuration par variables d'environnement permet de :

- **séparer la configuration du code** : on change un comportement (ici la version affichée) sans modifier ni reconstruire l'application ;
- utiliser **la même image** dans tous les environnements (dev, recette, production) en ne changeant que les variables ;
- éviter d'écrire en dur dans le dépôt des valeurs propres à un environnement, notamment les **secrets** (mots de passe, clés) ;
- rendre le changement rapide, traçable et facile à annuler.

## Partie 3 — Lint et tests en local

### Q8. Quelle différence entre npm ci et npm install ? Pourquoi npm ci convient-il mieux à un pipeline ?

- **`npm install`** : installe les dépendances à partir de `package.json`. Il peut résoudre de nouvelles versions et **modifier `package-lock.json`**, et il réutilise le `node_modules` existant.
- **`npm ci`** : installe **exactement** les versions figées dans `package-lock.json`, **supprime d'abord `node_modules`** et **échoue** si `package.json` et le lockfile ne sont pas cohérents. Il ne modifie jamais le lockfile.

Dans un pipeline, `npm ci` convient mieux car il est **reproductible et déterministe** (mêmes versions à chaque exécution, donc même résultat que chez le développeur), plus rapide sur une machine neuve, et il détecte immédiatement un lockfile désynchronisé.

### Q9. Quels codes de sortie avez-vous obtenus à l'étape 3 ? Comment un outil de CI s'en sert-il ?

- Avec la ligne `const inutile = 42;` ajoutée dans `api/src/app.js`, `npm run lint` signale une erreur et le code de sortie affiché par `echo $?` est **1** (valeur différente de 0).
- Après suppression de la ligne, le lint ne trouve plus d'erreur et le code de sortie est **0**.

Un outil de CI s'appuie sur ce code de sortie : **0 = succès**, **toute autre valeur = échec**. Quand une étape renvoie un code non nul, l'outil la marque en échec (rouge), interrompt le job (les étapes suivantes ne s'exécutent pas) et signale le problème sur la pull request. C'est ce mécanisme qui permet de contrôler la qualité automatiquement, sans lire les logs à la main.

### Q10. Les tests de l'API (api/tests/) et ceux du front (front/tests/unit/) ne testent pas la même chose. Pour chacun, dites ce qui est testé et s'il s'agit de tests unitaires ou d'intégration.

- **Tests de l'API (`api/tests/tasks.test.js`)** : avec Vitest et Supertest, ils envoient de vraies requêtes HTTP à l'application Express (`createApp`, avec un fichier de données temporaire) et vérifient les réponses : `GET /api/health`, liste vide au départ, création d'une tâche (code 201), refus d'un titre vide (400), marquage comme faite, suppression, etc. Ils traversent le routage, la logique et le stockage fichier ensemble : ce sont des **tests d'intégration**.
- **Tests du front (`front/tests/unit/TaskItem.test.js`)** : avec Vitest et Vue Test Utils, ils montent le composant `TaskItem` **isolément**, sans serveur ni API, et vérifient son comportement : affichage du titre, tâche barrée quand elle est faite, émission des événements `toggle` et `remove`. Ce sont des **tests unitaires**.

## Partie 4 — Branche, pull request, fusion

### Q11. Citez deux avantages de la pull request par rapport à un push direct sur main, même pour un développeur seul.

1. **Protection de `main`** : la pull request déclenche les vérifications automatiques (lint, tests) **avant** la fusion, donc du code cassé n'arrive pas sur la branche de référence.
2. **Relecture et traçabilité** : on relit ses propres changements dans l'onglet *Files changed* comme le ferait un collègue, on décrit le *quoi* et le *pourquoi*, et on garde un historique clair qui permet de revenir facilement en arrière (revert).

## Partie 5 — Votre premier workflow

### Q12. Pourquoi le workflow commence-t-il par actions/checkout ?

Le job s'exécute sur une **machine virtuelle neuve et vide** (`ubuntu-latest`), qui ne contient pas le code du dépôt. L'action `actions/checkout` **clone le dépôt** (à la bonne version, celle du commit ou de la pull request) sur le runner. Sans elle, les étapes suivantes (`npm ci`, `npm run lint`, `npm test`) n'auraient aucun fichier sur lequel travailler : le `package.json` serait introuvable.

### Q13. Quand le lint a échoué, l'étape « Tests » s'est-elle exécutée ? Pourquoi ?

**Non**, l'étape « Tests » n'a pas été exécutée (elle apparaît comme ignorée, *skipped*). Dans un job GitHub Actions, les étapes s'exécutent **dans l'ordre** et, par défaut, une étape n'est lancée que si les précédentes ont réussi. Le lint a renvoyé un code de sortie non nul : l'étape est en échec et le job s'arrête. C'est le principe du « fail fast » : inutile de lancer des tests plus longs sur un code qui ne respecte déjà pas les règles de qualité. (On pourrait forcer l'exécution avec `if: always()`, mais ce n'est pas le comportement par défaut.)

### Q14. Décrivez, en 4 étapes, votre démarche face à un pipeline rouge.

1. **Repérer** : ouvrir l'onglet *Actions* (ou le check de la pull request), identifier le job et **l'étape en échec**.
2. **Lire le log** de cette étape pour trouver le message d'erreur et la ligne concernée (fichier, règle de lint ou test qui échoue).
3. **Reproduire et corriger en local** : relancer la même commande (`npm run lint`, `npm test`), corriger le problème et vérifier qu'elle passe au vert.
4. **Pousser et vérifier** : commiter et pousser sur la **même branche** ; la pull request se met à jour, puis on contrôle que le check repasse au vert avant de fusionner. S'il reste rouge, on recommence à l'étape 1.
