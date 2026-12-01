# Synthèse des besoins

**Date :** 28 novembre 2026
**Sources :** 3 entrevues de 20 minutes (P1, P2, P3), semaine du 24 novembre 2026

## 1. Participants

| Code | Profil | Contexte |
|---|---|---|
| P1 | Parent (aidante aux devoirs) | Sœur aînée qui aide un enfant de 4e année |
| P2 | Enseignant | Diplômé en enseignement primaire, stages en 6e année |
| P3 | Élève | 9 ans, 4e année (avec l'accord du parent) |

## 2. Hypothèses

| Hypothèse | P1 | P2 | P3 | Verdict |
|---|---|---|---|---|
| H1 Pratique répétitive et peu motivante | ✅ | ✅ | ✅ | **Confirmée** |
| H2 Correction longue | ✅ 15 à 30 min | ✅ 30 à 45 min | n/a | **Confirmée** |
| H3 Rétroaction immédiate utile | ✅ | ✅ | ✅ | **Confirmée** |
| H4 Éléments de jeu motivants | ✅ | ✅ | ✅ | **Confirmée, avec une limite** : les longues séances et les erreurs répétées font abandonner |
| H5 Hors ligne important | ❌ | ❌ | ❌ | **Infirmée** : Internet et tablette disponibles partout |
| H6 Suivre progrès et erreurs | ✅ | ✅ | ✅ | **Confirmée et précisée** : par temps **et par verbe** |
| H7 Rapport exportable utile | 🟡 | ✅ | n/a | **Nuancée** : utile pour l'enseignant ; la famille préfère consulter les progrès |
| H8 Niveaux adéquats | ✅ | 🟡 | ✅ | **Nuancée** : 2e cycle conforme ; 3e cycle incomplet selon P2 |

## 3. Besoins et couverture par ConjuFun

| # | Besoin | Cité par | Couverture actuelle |
|---|---|---|---|
| B1 | Savoir quels verbes et quels temps sont maîtrisés | P1, P2, P3 | 🟡 Partielle : statistiques **par temps** et temps le plus faible ; rien par verbe |
| B2 | Exercices proposés automatiquement sur ce qui n'est pas maîtrisé | P1, P2, P3 | ❌ Absente (prévue au rapport du sprint 3, jamais développée) |
| B3 | Comprendre pourquoi la réponse est fausse | P1, P3 | ✅ Couverte : forme attendue, distinction pronom ou forme, rappel de la règle (à confirmer en test) |
| B4 | Séances courtes, sans découragement après quelques erreurs | P1, P2, P3 | 🟡 Partielle : mode fixe à 10 questions minimum ; mode illimité arrêté à la première erreur |
| B5 | Éléments de jeu : points, niveaux, record | P1, P2, P3 | ✅ Couverte : points, rangs, badges, record, série de jours |
| B6 | Pratique autonome, sans aide d'un adulte pour démarrer | P1 | ✅ À confirmer en test (scénarios B2 et CU1-1) |
| B7 | Suivi consultable par la famille ou l'enseignant | P1, P2 | 🟡 Partielle : export PDF seulement ; pas de consultation à distance (synchronisation non déployée) |
| B8 | Pouvoir réessayer après une erreur | P3 | ❌ Absente |
| B9 | Conditionnel présent et plus-que-parfait au 3e cycle | P2 | ❌ Absents du niveau cycle 3 (à vérifier dans la Progression des apprentissages du ministère) |
| B10 | Conjugaison en contexte, dans des phrases | P2 | ❌ Absente (verbe et pronom seulement) |
| B11 | Aide au choix de l'auxiliaire au passé composé | P2 | ❌ Absente |
| B12 | Défis entre amis | P3 | ❌ Absente (prévue au rapport du sprint 3) |

## 4. Constats

1. **Le besoin le plus partagé n'est pas couvert.** Les trois participants demandent que l'application repère les erreurs et fasse pratiquer ce qui n'est pas maîtrisé (B1, B2). Le rapport du sprint 3 l'annonçait, mais la fonction n'a jamais été développée.
2. **Le hors ligne n'est pas un argument pour ces utilisateurs.** L'équipe le présentait comme un point fort. Les trois participants ont Internet. En revanche, le suivi par la famille et l'enseignant (B7) demande un serveur : la synchronisation en ligne gagne donc en priorité.
3. **La gamification fonctionne, mais la durée et l'échec découragent.** Les éléments de jeu sont appréciés de tous. Le mode illimité, qui s'arrête à la première erreur, et le minimum de 10 questions vont à l'encontre du besoin de séances courtes (B4).
4. **Le contenu pédagogique est à valider.** Le 2e cycle correspond à ce que décrivent P1 et P3. Le 3e cycle semble incomplet (B9), et les verbes rares relevés dans l'état actuel du produit restent à vérifier.

## 5. Recommandations pour le carnet de produit

| Priorité | Récit utilisateur | Critère d'acceptation | Besoins |
|---|---|---|---|
| 1 | En tant qu'élève, je veux voir les verbes que je rate le plus, pour savoir quoi pratiquer. | Étant donné 3 erreurs ou plus sur un verbe, quand j'ouvre mes statistiques, alors ce verbe apparaît dans « Verbes à pratiquer ». | B1 |
| 1 | En tant qu'élève, je veux une partie de révision sur mes erreurs, pour progresser là où j'en ai besoin. | Étant donné une liste de verbes à pratiquer, quand je lance « Réviser mes erreurs », alors les questions portent seulement sur ces verbes et temps. | B2 |
| 2 | En tant qu'élève, je veux des parties de 5 questions et quelques chances en mode illimité, pour ne pas me décourager. | Le mode fixe propose 5 questions ; le mode illimité accorde 3 vies. | B4 |
| 2 | En tant qu'élève, je veux réessayer une question ratée, pour trouver la bonne réponse moi-même. | Après une erreur, un bouton « Réessayer » repose la même question une fois, sans points. | B8 |
| 3 | En tant qu'enseignant, je veux que le niveau 3e cycle contienne les temps du programme. | Les temps du cycle 3 correspondent à la Progression des apprentissages. | B9 |
| 3 | En tant que parent, je veux consulter les progrès de mon enfant à distance. | Demande le déploiement du serveur de synchronisation. | B7 |

## 6. Limites

- **3 entrevues seulement**, dont **2 avec des membres de la famille de l'analyste** (P1, P3) : risque de réponses complaisantes.
- **Enseignant peu expérimenté** (stages seulement) : le point de vue d'un titulaire reste à obtenir.
- **Aucun adulte en francisation** n'a été interviewé : ce profil cible n'est pas représenté.
- **Notes non verbatim** : rédigées par l'analyste après les entrevues.
- Les participants ont décrit leurs pratiques **sans voir ConjuFun** : leur réaction à l'application sera mesurée lors des tests d'acceptation.