# DevBoard

[![CI](https://github.com/FrejSmith/devboard/actions/workflows/ci.yml/badge.svg)](https://github.com/FrejSmith/devboard/actions/workflows/ci.yml)

DevBoard est une petite application de gestion de tâches : on peut créer des tâches, les cocher et les supprimer. Elle sert de fil rouge au module Déploiement / DevOps : l'objectif n'est pas de la développer, mais de l'**industrialiser** (tests automatiques, contrôle de la qualité, intégration continue, livraison sous forme d'image Docker).

## Architecture

```
Navigateur ──► front (nginx :8080) ──┬──► fichiers statiques Vue (dist/)
                                     └──► /api/*  ──► api (Node/Express :3000) ──► data/tasks.json
```

- **front** : application Vue 3 compilée avec Vite, servie par nginx. nginx relaie aussi les appels `/api/` vers l'API.
- **api** : API REST Node.js/Express. Les tâches sont stockées dans un fichier JSON.
- **Docker Compose** : lance les deux services ensemble, avec un volume pour conserver les données.

## Structure du dépôt

| Chemin | Contenu |
|---|---|
| `api/` | API REST Express, stockage dans un fichier JSON, tests Vitest + Supertest, `Dockerfile` |
| `front/` | Front Vue 3 / Vite, tests unitaires Vitest, tests de bout en bout Cypress, configuration nginx, `Dockerfile` |
| `docker-compose.yml` | Stack complète : front, API et volume de données |
| `.github/workflows/ci.yml` | Pipeline d'intégration continue (GitHub Actions) |
| `REPONSES-J1.md` | Réponses aux questions du TP du jour 1 |

## Prérequis

- Docker Desktop (pour lancer la stack complète)
- Node.js 22 ou plus (pour travailler en local et lancer les outils de qualité)
- Git

## Lancer la stack avec Docker

```bash
docker compose up --build
```

Puis ouvrir http://localhost:8080.

Le service `front` attend que l'API soit en bonne santé (`healthy`) avant de démarrer. Pour vérifier l'état des services :

```bash
docker compose ps
```

Pour afficher un numéro de version dans le pied de page :

```bash
APP_VERSION=1.0.0 docker compose up -d
```

### Arrêter la stack

| Commande | Effet |
|---|---|
| `docker compose down` | Arrête et supprime les conteneurs ; **les tâches sont conservées** (volume `devboard-data`) |
| `docker compose down -v` | Supprime aussi le volume : **les tâches sont perdues** |

## Travailler en local sans Docker

```bash
# Terminal 1
cd api && npm install && npm run dev

# Terminal 2
cd front && npm install && npm run dev
```

Le front est alors disponible sur http://localhost:5173 ; Vite relaie `/api` vers le port 3000.

## API

| Méthode | Route | Rôle |
|---|---|---|
| GET | `/api/health` | État de l'application et version déployée |
| GET | `/api/tasks` | Liste des tâches |
| POST | `/api/tasks` | Créer une tâche (`{ "title": "..." }`, titre obligatoire, 120 caractères maximum) |
| PATCH | `/api/tasks/:id` | Modifier une tâche (`{ "done": true }`) |
| DELETE | `/api/tasks/:id` | Supprimer une tâche |

### Variables d'environnement

| Variable | Rôle | Valeur par défaut |
|---|---|---|
| `APP_VERSION` | Version affichée par l'application | `dev` |
| `PORT` | Port d'écoute de l'API | `3000` |
| `DATA_FILE` | Fichier JSON de stockage des tâches | `/app/data/tasks.json` dans l'image Docker |

## Qualité et tests

Commandes à lancer dans `api/` ou `front/` :

| Commande | Rôle |
|---|---|
| `npm ci` | Installe les dépendances exactes du `package-lock.json` |
| `npm run lint` | Analyse statique du code (ESLint) |
| `npm test` | Tests (Vitest) |
| `npm run test:coverage` | Tests avec rapport de couverture |
| `npm run build` (front) | Compile le front dans `dist/` |
| `npm run cy:run` (front, stack lancée) | Tests de bout en bout (Cypress) |

Les tests de l'API sont des tests d'intégration (requêtes HTTP avec Supertest) ; ceux du front sont des tests unitaires de composants.

## Intégration continue

Le workflow `.github/workflows/ci.yml` se déclenche à chaque push sur `main` et à chaque pull request. Deux jobs s'exécutent en parallèle sur une machine Ubuntu neuve :

- **API - lint et tests** : `npm ci`, `npm run lint`, `npm test` dans `api/`.
- **Front - lint, tests et build** : `npm ci`, `npm run lint`, `npm test`, `npm run build` dans `front/`.

Si une étape échoue, le job s'arrête et la pull request affiche un check rouge : on lit le log de l'étape en échec, on corrige, puis on pousse sur la même branche.

## Contribuer

On ne commite jamais directement sur `main`. Chaque changement suit le même flux :

1. Créer une branche : `git switch -c nom-de-la-branche`
2. Commiter et pousser : `git push -u origin nom-de-la-branche`
3. Ouvrir une pull request vers `main` et attendre que les checks soient verts
4. Relire les changements, fusionner, puis supprimer la branche
Projet réalisé dans le cadre de la formation CDA.
