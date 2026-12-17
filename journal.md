## TP 07

### Étapes 4 et 5 — durée des runs et cache Maven

| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   | 08:58 | 1 min 30 | — |
| 1er run | 08:58 | 19 s | [run, tentative 1](https://github.com/Emmanuel552001/demo-cicd-emmanuel/actions/runs/50005456316/attempts/1) |
| 2e run  | 08:58 | 15 s | [run, tentative 2](https://github.com/Emmanuel552001/demo-cicd-emmanuel/actions/runs/50005456316/attempts/2) |

- 1er run (setup-java) : `maven cache is not found`
- 2e run (setup-java) : `Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f`
- Écart : prévu 1 min 30, réel 19 s puis 15 s. Le 1er run n'avait aucun cache et a dû télécharger les dépendances Maven, puis il a sauvegardé `~/.m2/repository` en fin de job. Le 2e run l'a restauré et a évité ces téléchargements.

### Étape 7 — `maven.compiler.release` à 25

- Prédiction : seule `build (25)` compile encore ; `build (21)` échoue, car javac 21 ne sait pas produire du bytecode pour la release 25.
- Erreur exacte de `build (21)` ([run](https://github.com/Emmanuel552001/demo-cicd-emmanuel/actions/runs/50005647827)) : `[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]`
- Écart : aucun, `build (25)` est restée verte.

### Étape 10 — upload sans fichier, sans `if-no-files-found: error`

- Prédiction : job vert, car la valeur par défaut est `warn` ; un simple avertissement et aucun artifact dans le run.
- Ligne de l'upload ([run](https://github.com/Emmanuel552001/demo-cicd-emmanuel/actions/runs/50005999139)) : `No files were found with the provided path: dossier-inexistant/. No artifacts will be uploaded.`
- Écart : aucun, job vert (avertissement jaune seulement) et 0 artifact dans le run.

## TP 08

### Étape 7 — seuil JaCoCo à 80 % sur `Version`

- Prédiction : le build échoue, car aucun test n'appelle `nextPatch()`.
- Ligne de JaCoCo : `[WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.75, but expected minimum is 0.80`
- Écart : aucun sur le verdict ; le rapport montre aussi la branche « nombre négatif » du constructeur et le `catch` de `parse` non couverts, mais `nextPatch()` (0 %) suffit à repasser le seuil.

### Étape 12 — SpotBugs sur une comparaison de `String` avec `==`

- Ligne SpotBugs ([run rouge, PR #2](https://github.com/Emmanuel552001/demo-cicd-emmanuel/actions/runs/50032003310)) : `[ERROR] Low: Comparison of String objects using == or != in org.sebsy.cicd.App.health(HttpExchange) [org.sebsy.cicd.App] At App.java:[line 38] ES_COMPARING_STRINGS_WITH_EQ`
- Diagnostic : `==` compare les références et non le contenu, donc `HEALTH=down` lu dans l'environnement n'est jamais égal au littéral `"down"`.
