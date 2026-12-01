# Modélisation des processus (BPMN)

**Date :** 28 novembre 2026
**Sources :** processus décrits par P1 et P2 en entrevue (voir `01-besoins/`)
**Fichiers :** `processus-actuel.bpmn` et `processus-cible.bpmn` (BPMN 2.0), avec un aperçu SVG de chacun

Pour ouvrir ou modifier un fichier `.bpmn` : [demo.bpmn.io](https://demo.bpmn.io) (dans le navigateur, sans installation) ou Camunda Modeler (gratuit).

## 1. Processus actuel : devoir de conjugaison sans ConjuFun

![Processus actuel](processus-actuel.svg)

**Couloirs :** Enseignant, Élève, Famille.

| # | Étape | Acteur | Source |
|---|---|---|---|
| 1 | Expliquer la règle au tableau | Enseignant | P2 |
| 2 | Donner les exercices en devoir | Enseignant | P1, P2 |
| 3 | Faire les exercices dans le cahier | Élève | P1, P2, P3 |
| 4 | Si l'élève est bloqué : chercher et expliquer la règle, puis l'élève reprend | Famille | P1 |
| 5 | Vérifier le devoir (15 à 30 min) | Famille | P1 |
| 6 | Remettre le devoir | Élève | P1 |
| 7 | Corriger les copies (30 à 45 min par groupe) | Enseignant | P2 |
| 8 | Corriger collectivement en classe | Enseignant | P2, P3 |
| 9 | Prendre connaissance de ses erreurs | Élève | P2, P3 |
| 10 | Repérer à la main les erreurs récurrentes | Enseignant | P2 |
| 11 | Transmettre les résultats (bulletin, rencontres) | Enseignant | P2 |

**Problèmes repérés** (annotés sur le schéma, analysés à l'étape lean) :
- **Dépendance :** l'élève ne peut pas avancer seul quand il bloque (P1).
- **Double vérification :** la famille vérifie, puis l'enseignant corrige le même devoir.
- **Attente :** l'élève apprend ses erreurs plusieurs jours après l'exercice (P1, P2, P3).
- **Traitement manuel :** l'enseignant repère les tendances copie par copie (P2).

## 2. Processus cible : pratique avec ConjuFun

![Processus cible](processus-cible.svg)

**Couloirs :** Élève, ConjuFun (système), Famille ou enseignant.

Les tâches en pointillés jaunes sont **à développer** : elles correspondent aux besoins de la synthèse (B1, B2, B8). Les autres existent déjà dans l'application.

| # | Étape | Acteur | État |
|---|---|---|---|
| 1 | Lancer une partie courte | Élève | Existe (10 questions minimum ; 5 recommandé, besoin B4) |
| 2 | Générer une question selon le niveau | ConjuFun | Existe |
| 3 | Répondre | Élève | Existe |
| 4 | Valider la réponse | ConjuFun | Existe |
| 5 | Si la réponse est fausse : afficher la forme attendue et la règle | ConjuFun | Existe (B3) |
| 6 | Réessayer la question | Élève | **À développer** (B8) |
| 7 | Boucle jusqu'à la fin de la partie | ConjuFun | Existe |
| 8 | Enregistrer points, badges et statistiques par verbe | ConjuFun | Partiel : statistiques par temps seulement (**B1 à développer**) |
| 9 | Proposer une révision des erreurs | ConjuFun | **À développer** (B2) |
| 10 | Consulter les progrès | Famille ou enseignant | Partiel : export PDF ; consultation à distance à développer (B7) |

## 3. Ce qui change

| Aspect | Processus actuel | Processus cible |
|---|---|---|
| Moment de la rétroaction | Plusieurs jours après, à la correction | Immédiatement, à chaque réponse |
| Correction | Manuelle, deux fois (famille et enseignant) | Automatique |
| Élève bloqué | Doit attendre l'aide d'un adulte | Voit la forme attendue et la règle, puis réessaie |
| Repérage des erreurs récurrentes | À la main, copie par copie | Calculé automatiquement par temps et par verbe |
| Suivi des progrès | Bulletin, rencontres | Statistiques, PDF, puis consultation à distance |
| Acteurs nécessaires | Enseignant, élève, famille | Élève seul ; famille et enseignant en consultation |
