# Bilan de pilotage : tests d'acceptation

**Date :** 30 novembre 2026
**Application :** ConjuFun, APK release, commit `30a120e`
**Appareil :** Samsung Galaxy Z Flip 8 (téléphone pliable ; version d'Android non relevée)
**Responsable :** Hawa Diabi

## 1. Résumé

Deux testeurs externes ont réalisé les 15 scénarios utilisateurs sur un téléphone Android. **Toutes les tâches ont été terminées (100 %), sans aucun plantage ni bogue fonctionnel.** Dans 10 scénarios sur 15, les deux testeurs ont réussi sans hésiter. Les 5 autres ont été réussis après une recherche, toujours pour la même raison : **la fonction existe, mais elle est difficile à trouver.** Les testeurs et l'analyste ont aussi relevé 6 problèmes d'affichage propres au téléphone.

**Recommandation : prête avec réserves.** L'application peut être mise à la disposition d'utilisateurs, à condition de corriger les 11 anomalies mineures d'ergonomie décrites à la section 4.

## 2. Testeurs

| Code | Profil | Lien avec l'analyste |
|---|---|---|
| T1 | Mariam : utilisatrice adulte, propriétaire du téléphone de test | Sœur de l'analyste |
| T2 | Sam : enseignant (aussi participant P2 en entrevue) | Aucun |

Résultat : **R** = réussi sans aide, **RA** = réussi après hésitation, **É** = échec.

## 3. Résultats par scénario

| # | ID | Tâche | T1 | T2 |
|---|---|---|---|---|
| 1 | B1 | Ouvrir l'application | R | R |
| 2 | B2 | Partie de 10 questions | R | R |
| 3 | B3 | Répondre avec le clavier ouvert | R | R |
| 4 | B4 | Mode illimité | R | R |
| 5 | B8 | Jouer en mode avion | R | R |
| 6 | CU1-1 | Test de niveau | R | R |
| 7 | C1 | Créer un compte | R | R |
| 8 | C6 | Se déconnecter et se reconnecter | R | R |
| 9 | CU2-1 | Comprendre le tableau de bord | R | R |
| 10 | CU2-3 | Activer le mode sombre | RA | RA |
| 11 | CU3-1 | Trouver son temps le plus faible | RA | RA |
| 12 | CU4-1 | Créer un exercice et le jouer | RA | RA |
| 13 | CU6-1 | Exporter un exercice | RA | RA |
| 14 | CU5-1 | Importer un exercice | R | R |
| 15 | CU7-1 | Produire un rapport PDF | RA | RA |

| Indicateur | T1 | T2 | Total |
|---|---|---|---|
| Tâches terminées | 15/15 | 15/15 | **100 %** |
| Réussies sans aide (R) | 10/15 | 10/15 | **67 %** |
| Échecs (É) | 0 | 0 | **0** |

**Constat :** les fonctions principales (jouer, test de niveau, comptes, mode hors ligne) sont toutes réussies sans aide. Les 5 hésitations portent sur des fonctions secondaires.

## 4. Anomalies

Aucune anomalie n'empêche de terminer une tâche ; elles sont donc toutes **mineures** ou **cosmétiques**. La cause de chacune a été vérifiée dans le code.

### 4.1 Découvrabilité (observée pendant les scénarios)

La fonction marche, mais l'utilisateur ne sait pas où la trouver.

| ID | Scénario | Ce qui s'est passé | Cause dans l'application | Gravité | Correction proposée |
|---|---|---|---|---|---|
| A1 | CU2-3 | Les testeurs ne savaient pas où chercher le mode sombre. | Le réglage est dans l'onglet « Paramètres », au milieu des autres options. | Mineure | Ajouter un bouton soleil/lune visible dans la barre du haut. |
| A2 | CU3-1 | Les testeurs ne pensaient pas que les statistiques étaient dans le tableau de bord. | Les statistiques sont dans un sous-onglet de « Tableau de bord » ; aucun élément de navigation ne s'appelle « Statistiques ». | Mineure | Renommer l'onglet « Tableau de bord » en « Mes progrès », ou ajouter un raccourci vers le temps le plus faible sur l'accueil. |
| A3 | CU4-1 | Le mode créateur a été difficile à trouver. | Il est accessible seulement par un bouton dans une carte de l'accueil, pas dans la barre de navigation. | Mineure | Rendre le bouton plus visible ou ajouter « Créer » dans la navigation. |
| A4 | CU6-1 | Le bouton d'export a été difficile à trouver. | C'est une petite icône de partage sans texte ; son nom « Exporter » n'apparaît qu'en infobulle, qui ne s'affiche pas sur téléphone sans appui long. | Mineure | Afficher le texte « Partager » à côté de l'icône. |
| A5 | CU7-1 | Le bouton du rapport PDF a été difficile à trouver. | Il est dans le sous-onglet « Statistiques » du tableau de bord (même cause que A2), et son libellé « Exporter » ne mentionne pas le PDF ni le rapport. | Mineure | Renommer le bouton « Exporter en PDF » et corriger A2. |

### 4.2 Ergonomie sur téléphone (commentaires des testeurs et observations de l'analyste)

Ces points ont été relevés pendant et après les sessions. Ils n'empêchent aucune tâche, mais rendent l'interface moins agréable sur un téléphone.

| ID | Écran | Constat | Cause dans l'application | Gravité | Correction proposée |
|---|---|---|---|---|---|
| A6 | Accueil | Il faut descendre jusqu'en bas de la page pour démarrer une partie. | Le bouton « Commencer » est placé à la fin de la page d'accueil. | Mineure | Placer le bouton « Commencer » en haut de l'accueil, visible sans défiler. C'est l'action principale : correction prioritaire. |
| A7 | Accueil | Le message de bienvenue se voit mal. | « Bienvenue sur ConjuFun » n'est que le titre de la barre du haut, en petits caractères. | Cosmétique | Afficher le message de bienvenue en grand dans la page, avec le nom de l'utilisateur. |
| A8 | Barre de navigation | « Tableau de bord » s'affiche sur 2 lignes. | Le libellé est trop long pour 5 onglets sur un écran de téléphone. | Cosmétique | Renommer l'onglet « Progrès » (règle aussi A2). |
| A9 | Fin de partie, mode illimité | La fenêtre contient beaucoup trop de texte. | Elle affiche à la fois le score, le record, la réponse attendue, l'indice et l'explication complète de la règle. | Mineure | Garder le score, le record et la réponse attendue ; mettre l'explication derrière un bouton « Voir la règle ». |
| A10 | Fin de partie, mode fixe | Le nombre de questions réussies n'est pas affiché. | Le résumé montre le score, le pourcentage, le record et le rang, mais pas le nombre de bonnes réponses. | Mineure | Afficher en premier « 7 / 10 bonnes réponses ». |
| A11 | Liste des verbes | Les verbes ne peuvent être classés que par ordre alphabétique. | La page offre une recherche et un filtre par groupe, mais aucun autre tri. | Amélioration | Ajouter un tri par niveau scolaire et par fréquence d'usage. |

## 5. Retour des testeurs

| Question | T1 | T2 |
|---|---|---|
| Le plus facile | Répondre aux questions | Circuler dans l'application |
| Le plus difficile | Se rappeler comment conjuguer le temps demandé | Créer un exercice |
| Facilité d'utilisation (1 à 5) | 4 | 4 |

**Lecture :** la difficulté citée par T1 porte sur la **conjugaison elle-même**, pas sur l'application : c'est le défi pédagogique attendu. La difficulté citée par T2 confirme l'anomalie A3 (mode créateur). Les deux testeurs ont aussi indiqué que l'interface pourrait être mieux adaptée au téléphone (section 4.2).

## 6. Vérifications fonctionnelles

Les règles de gestion sont vérifiées par la suite de tests automatiques du projet (`flutter test`, exécutée le 30 novembre 2026 : tous les tests réussis). Les 4 vérifications qui dépendent de l'affichage ont été faites à la main sur le téléphone.

| ID | Vérification | Preuve | Résultat |
|---|---|---|---|
| B5 | Apostrophes typographiques et droites acceptées | `exercise_vm_test` | ✅ |
| B6 | Majuscules et espaces ignorés | `exercise_vm_test` | ✅ |
| B7 | Score jamais négatif | Manuel, téléphone | ✅ |
| CU1-2 | Confirmation pour quitter le test de niveau | Manuel, téléphone | ✅ |
| CU1-3 | Niveau du test conservé pour un compte | `app_db_test` | ✅ |
| CU1-4 | Test de niveau en invité non enregistré | Manuel, téléphone | ✅ |
| C2 | Mot de passe faible refusé | `auth_repo_test` | ✅ |
| C3 | Courriel déjà utilisé refusé, sans tenir compte de la casse | `auth_repo_test` | ✅ |
| C4 | Même message pour un compte inconnu et un mauvais mot de passe | `auth_repo_test` | ✅ |
| C5 | Blocage après 5 échecs | `auth_repo_test` | ✅ |
| CU2-2 | Calcul de la série de jours | `app_db_test` | ✅ |
| CU3-2 | Statistiques invité et compte séparées | `app_db_test` | ✅ |
| CU4-2 | Modification et suppression d'un exercice | `app_db_test` et manuel, téléphone | ✅ |
| CU5-2 | Code de partage invalide refusé | `share_code_test` | ✅ |

**Résultat : 14 vérifications sur 14 conformes.**

**Limite :** les tests automatiques s'exécutent sur ordinateur, pas sur le téléphone. Ils vérifient la logique de l'application, mais pas l'affichage des messages à l'écran.

## 7. Décision

| Critère du plan de tests | Résultat | Respecté ? |
|---|---|---|
| Aucune anomalie bloquante | 0 | ✅ |
| Au plus 2 anomalies majeures | 0 | ✅ |
| Au moins 80 % des scénarios réussis sans aide | 67 % | ❌ |

Le seuil de 80 % n'est pas atteint, ce qui exclut « prête à déployer ». Comme il n'y a aucune anomalie bloquante ni majeure, **la recommandation est : prête avec réserves.**

Les 11 corrections proposées touchent des libellés, l'emplacement de boutons et le contenu de quelques fenêtres. Elles sont simples à faire. Après correction, il faudrait refaire les scénarios 2, 4, 10, 11, 12, 13 et 15 avec un nouveau testeur pour vérifier que le seuil de 80 % est atteint.

## 8. Lien avec l'analyse des besoins

- **B3 (comprendre ses erreurs) et B6 (pratique autonome)** sont confirmés : les testeurs ont joué, fait le test de niveau et créé un compte sans aide.
- **B1 (savoir ce qui est maîtrisé)** dépend de l'écran des statistiques, justement difficile à trouver (A2), et du résumé de fin de partie, qui n'indique pas le nombre de bonnes réponses (A10). Les corriger est donc un préalable au développement du suivi par verbe.
- **B4 (séances courtes, sans découragement)** est contredit par la fenêtre de fin du mode illimité, trop chargée au moment où l'élève vient de se tromper (A9).

## 9. Limites

- **2 testeurs** au lieu des 3 prévus.
- Un seul téléphone Android, de format pliable ; aucun test sur un téléphone standard, un iPhone ou une tablette.
- T1 est la sœur de l'analyste : risque de réponses complaisantes.
- T2 avait déjà participé à une entrevue : il connaissait le sujet, mais pas l'application.
- Les temps par tâche n'ont pas été chronométrés.
- Les observations A6 à A11 n'ont pas été notées dans la grille pendant les sessions : elles ont été consignées après coup.