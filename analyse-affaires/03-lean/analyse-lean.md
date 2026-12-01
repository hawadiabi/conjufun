# Analyse lean du processus actuel

**Date :** 28 novembre 2026
**Sources :** [processus actuel](../02-processus/processus.md) et entrevues P1, P2, P3
**Méthode :** repérage des 8 gaspillages du lean (TIMWOODS) dans le processus actuel, puis comparaison avec le processus cible

## 1. Valeur pour l'élève

Dans ce processus, la **valeur** est simple : l'élève doit savoir conjuguer correctement un verbe, et **savoir s'il s'est trompé assez tôt pour corriger sa compréhension**. Tout ce qui retarde ou n'améliore pas cette rétroaction est un gaspillage.

## 2. Gaspillages repérés

| # | Type de gaspillage | Où dans le processus | Constat | Source | Avec ConjuFun | État |
|---|---|---|---|---|---|---|
| G1 | **Attente** | Entre l'exercice et « Prendre connaissance de ses erreurs » | L'élève apprend ses erreurs plusieurs jours après l'exercice, souvent lors de la correction collective. Il oublie vite la correction s'il ne repratique pas. | P1, P2, P3 | Rétroaction après chaque réponse, en quelques secondes | ✅ Existe |
| G2 | **Attente** | Boucle « Bloqué ? » | L'élève bloqué arrête et attend qu'un adulte soit disponible. | P1 | Forme attendue et rappel de la règle affichés tout de suite ; possibilité de réessayer | 🟡 Explication existante, réessai à développer (B8) |
| G3 | **Mouvement** (recherche d'information) | « Chercher et expliquer la règle » | L'aidante doit parfois chercher la règle elle-même avant de l'expliquer. | P1 | Règle affichée dans l'application | ✅ Existe |
| G4 | **Surtraitement** (double vérification) | « Vérifier le devoir » puis « Corriger les copies » | Le même exercice est vérifié deux fois : par la famille (15 à 30 min par devoir), puis par l'enseignant (30 à 45 min par groupe). | P1, P2 | Correction automatique des exercices de pratique | ✅ Existe |
| G5 | **Surtraitement** (traitement manuel) | « Repérer à la main les erreurs récurrentes » | L'enseignant découvre les tendances en relisant les copies une par une. | P2 | Statistiques calculées automatiquement : par temps aujourd'hui, par verbe ensuite | 🟡 Par temps existe, par verbe à développer (B1) |
| G6 | **Surproduction** | « Donner les exercices » | Tous les élèves font les mêmes séries d'exercices, même ceux qui maîtrisent déjà ; les séries répétitives démotivent. | P2, P3 | Test de niveau et niveaux existants ; exercices sur les erreurs de l'élève | 🟡 Niveaux existants, révision ciblée à développer (B2) |
| G7 | **Défauts** | Après « Prendre connaissance de ses erreurs » | Les mêmes erreurs reviennent (terminaisons, confusion des personnes, auxiliaire) parce qu'elles ne sont pas repratiquées. | P1, P2, P3 | Révision proposée sur les erreurs fréquentes | ❌ À développer (B2) |
| G8 | **Transport** (de l'information) | « Transmettre les résultats » | Les progrès arrivent aux parents par le bulletin ou les rencontres, donc rarement et tard. | P2 | Export PDF aujourd'hui ; consultation à distance ensuite | 🟡 PDF existe, consultation à distance à développer (B7) |
| G9 | **Talents non utilisés** | Ensemble des corrections | Le temps de correction des exercices de pratique n'est pas consacré aux élèves qui ont besoin d'aide. | P2 | Le temps libéré peut aller à l'accompagnement | Conséquence de G4 et G5 |

Sur les 8 types de gaspillages du lean, 7 ont été observés ; l'inventaire ne l'a pas été. L'attente et le surtraitement apparaissent chacun deux fois.

## 3. Temps avant et après (estimation)

| Activité | Avant | Après (exercices de pratique faits dans ConjuFun) |
|---|---|---|
| Vérification par la famille | 15 à 30 min par devoir | 0 min |
| Correction par l'enseignant | 30 à 45 min par groupe d'exercices | 0 min ; consultation des statistiques à la place |
| Délai avant de connaître son erreur | Plusieurs jours | Quelques secondes |
| Repérage des erreurs récurrentes | Relecture de toutes les copies | Lecture des statistiques (par temps aujourd'hui, par verbe ensuite) |

**Précautions :**
- Ces temps viennent de **deux entrevues seulement**. Ce sont des estimations, pas des mesures.
- ConjuFun remplace les **exercices de pratique**, pas les évaluations, les dictées ni l'enseignement de la règle. L'enseignant continue de corriger ses évaluations.
- Le délai exact entre la remise du devoir et la correction n'a pas été mesuré.

## 4. Priorités d'amélioration

Les gaspillages encore présents dans le processus cible donnent les priorités du carnet de produit. Elles rejoignent celles de la [synthèse des besoins](../01-besoins/synthese-besoins.md).

| Priorité | Gaspillage restant | Amélioration | Besoin |
|---|---|---|---|
| 1 | G7 Défauts, G6 Surproduction | Révision ciblée sur les erreurs de l'élève | B2 |
| 1 | G5 Surtraitement | Statistiques par verbe | B1 |
| 2 | G2 Attente | Bouton « Réessayer » après une erreur | B8 |
| 3 | G8 Transport | Consultation des progrès à distance (serveur de synchronisation) | B7 |

## 5. Indicateurs proposés

Pour mesurer l'effet des améliorations une fois l'application utilisée :

| Indicateur | Mesure | Gaspillage visé |
|---|---|---|
| Délai de rétroaction | Temps entre la réponse et l'affichage de la correction | G1 |
| Taux de réussite au second essai | Part des questions réussies après un « Réessayer » | G2 |
| Erreurs répétées | Nombre de verbes ratés 3 fois ou plus, d'une semaine à l'autre | G7 |
| Régularité | Série de jours et nombre de parties par semaine | G6 |
| Temps de correction évité | Nombre de questions corrigées automatiquement × temps moyen de correction manuelle | G4 |