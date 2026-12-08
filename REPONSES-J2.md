# Réponses - TP Jour 2 : Intégration continue et tests automatisés

## Partie 1 - Ajouter le job front

### Q1. Dans l'onglet Actions, comment les jobs api et front sont-ils disposés sur le graphe de l'exécution ? Pourquoi ?

Les jobs `api` et `front` sont côte à côte, l'un au-dessus de l'autre, sans flèche entre eux. Ils s'exécutent donc en parallèle. C'est parce qu'aucun des deux n'a de `needs` : ils sont indépendants, chacun tourne sur sa propre machine virtuelle. Le pipeline dure ainsi le temps du plus long des deux, et non la somme des deux.

## Partie 2 - Mesurer la couverture de code

### Q2. Relevez la couverture globale des lignes et celle des branches. Pourquoi celle des branches est-elle nettement plus basse ?

Mesures obtenues avec `npm run test:coverage` : **94,33 %** des lignes (Lines) et **69,56 %** des branches (Branch). Par fichier : `app.js` 95,83 % de lignes et 76,92 % de branches, `store.js` 93,1 % de lignes et 60 % de branches.

La couverture des branches est plus basse car elle compte chaque chemin possible d'un `if`, d'un opérateur ternaire, de `??` ou d'une valeur par défaut, et pas seulement le fait qu'une ligne ait été exécutée. Une ligne peut être exécutée alors que l'un de ses deux cas n'est jamais pris. Ici, les cas d'erreur sont peu testés : titre trop long, suppression d'une tâche inconnue, erreur de lecture autre que « fichier absent ».

### Q3. Dans le rapport HTML, trouvez la ligne rouge de app.js. Quel cas n'est jamais testé ? Quel test faudrait-il écrire ?

La ligne rouge est la ligne 42 de `api/src/app.js` : `return res.status(404).json({ error: 'Tâche introuvable.' });` dans la route `DELETE /api/tasks/:id`. Le tableau de couverture la signale aussi : pour `app.js`, la colonne des lignes non couvertes indique 42. Le cas jamais testé est la suppression d'une tâche qui n'existe pas. (Dans `store.js`, la ligne 58, `return false` de `remove`, est le même cas côté stockage ; la ligne 15 est l'erreur de lecture autre que « fichier absent ».) Il faudrait ajouter dans `api/tests/tasks.test.js` un test comme :

```js
it('renvoie 404 en supprimant une tâche inconnue', async () => {
  const res = await request(app).delete('/api/tasks/inconnue');
  expect(res.status).toBe(404);
});
```

### Q4. Quel message avez-vous obtenu avec le seuil à 75 ? Quel code de sortie ? Que se passera-t-il dans le pipeline si la couverture passe sous un seuil ?

Avec `branches: 75`, la couverture des branches (69,56 %) est sous le seuil et Vitest affiche un message du type `ERROR: Coverage for branches (69.56%) does not meet global threshold (75%)`. Le code de sortie est 1 : `echo $?` affiche `1`, alors qu'il affiche `0` quand les seuils sont respectés.

Dans le pipeline, l'étape « Tests et couverture » échoue avec ce même code 1. Le job `api` passe au rouge, le job `e2e` est ignoré car il en dépend, et la pull request ne peut plus être fusionnée une fois la règle de protection de `main` en place.

### Q5. Pourquoi l'étape de publication porte-t-elle if: always() ? À quoi sert retention-days: 7 ?

Sans condition, une étape est ignorée dès qu'une étape précédente a échoué. Or c'est justement quand les tests ou la couverture échouent qu'on a besoin du rapport pour comprendre. `if: always()` force donc la publication dans tous les cas. `retention-days: 7` limite la durée de conservation de l'artefact à 7 jours : les rapports sont supprimés ensuite, ce qui évite d'occuper de l'espace de stockage pour rien.

## Partie 3 - Les tests de bout en bout dans le pipeline

### Q6. Décrivez en une phrase ce que vérifie chacun des deux scénarios. Pourquoi le titre de la tâche créée contient-il Date.now() ?

Premier scénario : la page s'affiche avec le titre « DevBoard » et la version de l'API est bien récupérée (elle ne reste pas à « ? »), ce qui prouve que nginx relaie bien les appels vers l'API. Second scénario : on crée une tâche, on la coche (elle prend la classe `done`), puis on la supprime et on vérifie qu'elle a disparu, soit tout le parcours du navigateur jusqu'au fichier JSON.

Le titre contient `Date.now()` pour être unique à chaque exécution : le test retrouve ainsi sa propre tâche avec `cy.contains`, même si d'autres tâches existent déjà ou si une exécution précédente en a laissé une.

### Q7. Pourquoi le job e2e dépend-il des jobs api et front ? Que se passerait-il, en temps et en minutes de calcul, sans ce needs ?

Le job `e2e` est le plus long et le plus coûteux : il construit les images Docker, démarre la stack et lance un navigateur, soit 2 à 3 minutes. Avec `needs: [api, front]`, il ne démarre que si le lint et les tests rapides sont verts, ce qui évite de gaspiller du temps sur un code déjà cassé.

Sans `needs`, les trois jobs partiraient en même temps : le pipeline paraîtrait plus rapide quand tout va bien, mais à chaque erreur de lint ou de test unitaire, `e2e` consommerait 2 à 3 minutes de calcul pour rien, et son échec ajouterait du bruit en cachant la vraie cause.

### Q8. Lors de l'échec, quelles étapes du job e2e se sont exécutées après « Tests Cypress » ? Expliquez pourquoi chacune s'est exécutée ou non.

Après l'échec de « Tests Cypress », les trois étapes suivantes se sont exécutées :
- « Logs des conteneurs » : elle porte `if: failure()`, vrai car une étape précédente du job a échoué ;
- « Publier les captures Cypress » : même condition `if: failure()`, elle envoie la capture prise par Cypress au moment de l'échec ;
- « Arrêter la stack » : elle porte `if: always()`, elle s'exécute dans tous les cas, pour nettoyer.

Sans condition `if`, ces étapes auraient été ignorées, car par défaut une étape n'est lancée que si toutes les précédentes ont réussi.

## Partie 4 - Protéger main

### Q9. Pourquoi règle-t-on le nombre d'approbations requises à 0, alors qu'en entreprise on en exige au moins une ?

Sur GitHub, l'auteur d'une pull request ne peut pas l'approuver lui-même. Si on exigeait une approbation sur un projet où l'on travaille seul, aucune pull request ne pourrait jamais être fusionnée. On met donc 0, et la protection est assurée par la pull request obligatoire et par les trois checks qui doivent être verts. En entreprise, l'approbation d'un collègue ajoute une relecture humaine, que la CI ne remplace pas.

### Q10. Après avoir créé la règle, vous renommez le job « API - lint et tests » en « API ». Que devient votre prochaine pull request ? Comment corriger ?

La règle exige un check nommé « API - lint et tests », or le pipeline ne l'envoie plus : il envoie « API ». La pull request reste donc bloquée avec le message « Expected - Waiting for status to be reported », et ne peut jamais être fusionnée, même si tout est vert.

Pour corriger : soit on remet l'ancien nom au job, soit on modifie le ruleset (Settings, Rules, Rulesets) pour retirer l'ancien check et ajouter « API ». Ce nouveau check doit avoir tourné au moins une fois pour être proposé dans la liste.

## Partie 5 - Prédire, provoquer, réparer

Pour chaque panne : la prédiction, puis le constat après lecture du log du pipeline.

### Panne 2 - Dans api/src/app.js, remplacer res.status(201) par res.status(200)

Prédiction : le job « API - lint et tests » est rouge à l'étape « Tests et couverture ». Le test « crée une tâche » échoue avec un message du type `AssertionError: expected 200 to be 201`. Le lint passe. Le job front reste vert. Le job « Tests de bout en bout (Cypress) » est ignoré car il dépend de `api`.

Constat : conforme à la prédiction. Le job « API - lint et tests » est rouge à l'étape « Tests et couverture » (6 tests passés, 1 échoué). La première erreur est `AssertionError: expected 200 to be 201`, dans le test « API des tâches > crée une tâche ». Le job front est vert et le job « Tests de bout en bout (Cypress) » n'a pas démarré, car il dépend de `api`. Le bouton « Merge pull request » est resté bloqué.

### Panne 3 - Dans api/tests/tasks.test.js, supprimer les tests « refuse une tâche sans titre » et « renvoie 404 pour une tâche inconnue »

Prédiction : aucun test n'échoue, mais le job « API - lint et tests » est rouge à l'étape « Tests et couverture », car la couverture des branches passe sous le seuil de 60 %. Le message attendu est du type `ERROR: Coverage for branches (...%) does not meet global threshold (60%)`. Le job `e2e` est ignoré.

Constat : conforme à la prédiction. Les 5 tests restants passent (0 échec), mais le job « API - lint et tests » est rouge à l'étape « Tests et couverture » avec `ERROR: Coverage for branches (56.52%) does not meet global threshold (60%)`, puis `Process completed with exit code 1`. Les lignes 25 et 34 de `app.js` ne sont plus couvertes : ce sont les cas « titre manquant » et « tâche inconnue » dont j'avais supprimé les tests. Le job `e2e` n'a pas démarré.

### Panne 4 - Dans ci.yml, décaler une ligne run: de deux espaces vers la gauche

Prédiction : aucun job ne démarre. Le workflow est invalide : GitHub affiche « Invalid workflow file » avec le numéro de la ligne en erreur et un message sur la syntaxe YAML (`You have an error in your yaml syntax`). Le check n'apparaît pas comme un job rouge, c'est l'exécution entière qui échoue avant de commencer.

Constat : conforme à la prédiction. Aucun job n'a démarré (ni `api`, ni `front`, ni `e2e`). Dans la pull request, les trois checks requis sont restés « Expected — Waiting for status to be reported » et le bouton « Merge pull request » est resté grisé : la fusion est impossible tant que ces checks ne sont pas rapportés. L'éditeur signale la ligne en erreur avec `All mapping items must start at the same column` : `run:` n'est plus aligné avec `name:`, donc le YAML est invalide.

### Panne 5 - Ajouter "dayjs": "^1.11.0" dans les dependencies de api/package.json, sans lancer npm install

Prédiction : le job « API - lint et tests » est rouge à l'étape « Installer les dépendances ». `npm ci` refuse de continuer car `package.json` et `package-lock.json` ne sont pas synchronisés, avec un message du type `npm ci can only install packages when your package.json and package-lock.json are in sync` et `Missing: dayjs@1.11.x from lock file`. Le lint et les tests ne sont pas lancés, le job `e2e` est ignoré, le job front reste vert.

Constat : conforme à la prédiction. Le job « API - lint et tests » est rouge à l'étape « Installer les dépendances », avant le lint et les tests. La première erreur est `npm error code EUSAGE`, puis `npm ci can only install packages when your package.json and package-lock.json ... are in sync` et `Missing: dayjs@1.11.23 from lock file`. J'avais ajouté `dayjs` dans `package.json` sans `npm install`, donc le fichier de verrouillage ne le contenait pas. Le job `e2e` n'a pas démarré.

### Panne 7 - Dans front/nginx.conf, remplacer api:3000 par api:3001

Prédiction : les jobs `api` et `front` sont verts, car leurs tests n'utilisent pas nginx. Le job « Tests de bout en bout (Cypress) » est rouge à l'étape « Tests Cypress » : la version de l'API reste à « ? » et la création d'une tâche échoue, car nginx relaie vers un mauvais port. L'étape « Logs des conteneurs » doit montrer une erreur nginx du type `connect() failed (111: Connection refused) while connecting to upstream` avec le port 3001.

Constat : conforme à la prédiction. Les jobs `api` et `front` sont verts. Le job « Tests de bout en bout (Cypress) » est rouge à l'étape « Tests Cypress » : 0 test réussi, 2 échoués. Cypress affiche `Timed out retrying after 4000ms` (version de l'API) et `Expected to find content: 'Tâche E2E ...' within the selector: '[data-cy="task"]' but never did`. Ces messages ne parlent ni de nginx ni de port. La cause apparaît dans l'étape « Logs des conteneurs » : `connect() failed (111: Connection refused) while connecting to upstream ... upstream: "http://172.18.0.2:3001/api/tasks"`, avec des réponses 502 sur `GET /api/tasks` et `POST /api/tasks`, alors que l'API écoute bien sur le port 3000.

### Panne 8 - Dans docker-compose.yml, remplacer 127.0.0.1 par localhost dans le healthcheck de l'API

Prédiction : les jobs `api` et `front` sont verts. Le job « Tests de bout en bout (Cypress) » est rouge dès l'étape « Lancer la stack complète » : `docker compose up --wait` échoue avec un message du type `container ... is unhealthy`, car le healthcheck ne réussit pas. Je suppose que `localhost` est résolu en IPv6 alors que l'API n'écoute qu'en IPv4 (`0.0.0.0`). Cypress n'est même pas lancé.

Constat : conforme à la prédiction. Le job « Tests de bout en bout (Cypress) » est rouge à l'étape « Lancer la stack complète », donc avant Cypress. Les images se construisent correctement et le conteneur `api` démarre, puis `docker compose up --wait` échoue avec `Container devboard-api-1 Error dependency api failed to start` et `dependency failed to start: container devboard-api-1 is unhealthy`. Le healthcheck ne réussit pas parce que `localhost` ne joint pas l'API, qui n'écoute qu'en IPv4, alors que `127.0.0.1` fonctionne.

## Questions de synthèse

### Q11. Pour quelles pannes le symptôme apparaissait-il loin de sa cause ? Comment avez-vous remonté jusqu'à elle ?

Pour les pannes 7 et 8. Dans la panne 7, le symptôme est un échec Cypress (version à « ? », tâche non créée), alors que la cause est une ligne de `nginx.conf`. Dans la panne 8, le symptôme est une stack qui ne démarre pas (« unhealthy »), alors que la cause est une ligne du healthcheck dans `docker-compose.yml`. Pour remonter à la cause, je suis parti de l'étape rouge, puis j'ai lu l'étape « Logs des conteneurs » : la ligne nginx `connect() failed (111: Connection refused) ... :3001` désigne `nginx.conf` dans le premier cas, et dans le second le message `container devboard-api-1 is unhealthy` désigne le healthcheck de `docker-compose.yml`. J'ai ensuite comparé avec le fichier que j'avais modifié.

### Q12. La panne 3 ne casse aucun test, et pourtant le pipeline est rouge. Pourquoi est-ce une bonne chose ?

Parce que supprimer des tests affaiblit le filet de sécurité sans rien faire échouer : tous les tests restants passent. Sans seuil de couverture, le pipeline resterait vert et personne ne remarquerait que des cas d'erreur ne sont plus vérifiés. Le seuil détecte cette érosion et oblige à en discuter ou à remettre les tests.
