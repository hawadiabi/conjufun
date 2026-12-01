# Résumé : analyse d'affaires de ConjuFun

## Contexte et démarche

ConjuFun, application Flutter de pratique de la conjugaison (projet d'équipe INM5151, UQAM), a été conçue sans consulter d'utilisateurs. Pour vérifier qu'elle répond à de vrais besoins, l'analyse a comporté : une fiche de cadrage avec 8 hypothèses ; 3 entrevues (un parent aidant, un enseignant, une élève de 4e année) ; la modélisation BPMN du processus actuel et du processus cible ; une analyse lean (TIMWOODS) ; 29 scénarios d'acceptation, testés par 2 utilisateurs sur Android, et 14 vérifications fonctionnelles (24 au 30 novembre 2026).

## Constats principaux

1. **Le besoin le plus partagé n'est pas couvert.** Les 3 participants veulent savoir quels verbes sont maîtrisés et pratiquer leurs erreurs ; ConjuFun ne suit que les temps.
2. **Le hors ligne n'est pas un argument.** Les 3 ont Internet ; le suivi à distance demande plutôt un serveur.
3. **La rétroaction immédiate supprime le principal gaspillage.** Sans l'application, l'élève découvre ses erreurs des jours plus tard, et le devoir est vérifié deux fois (famille, puis enseignant).
4. **L'application est fiable, mais certaines fonctions sont difficiles à trouver.** 15 tâches sur 15 terminées, aucun bogue, note de 4 sur 5, mais 67 % réussies sans hésiter. 11 points d'ergonomie mobile relevés (boutons mal placés ou mal nommés, fenêtres chargées).

## Recommandation : prête avec réserves

Aucune anomalie bloquante ni majeure ; le seuil de 80 % de réussite sans aide n'est pas atteint.

| Priorité | Action | Effort |
|---|---|---|
| 1 | Corriger les 11 points d'ergonomie mobile (bouton « Commencer » en haut, libellés, fins de partie), puis retester | Faible |
| 2 | Suivi par verbe et révision ciblée des erreurs | Moyen |
| 3 | Parties de 5 questions et bouton « Réessayer » | Faible |
| 4 | Valider le 3e cycle avec la Progression des apprentissages | Faible |
| 5 | Déployer le serveur de synchronisation (suivi à distance) | Élevé |

## Critères de la fiche de cadrage

| Critère | Résultat |
|---|---|
| 3 entrevues, dont un enseignant | ✅ Atteint |
| Verdict sur chaque hypothèse | ✅ 5 confirmées, 2 nuancées, 1 infirmée |
| Citations anonymes à l'appui | 🟡 Notes rédigées après coup, sans citations exactes |
| 3 testeurs externes | ❌ 2 testeurs |

**Limites :** petit échantillon, souvent proche de l'analyste ; aucun adulte en francisation ; un seul téléphone ; temps estimés.
