# Plan de tests d'acceptation

**Version :** 1.1, 24 novembre 2026
**Application :** ConjuFun, commit `30a120e`
**Responsable :** Hawa Diabi

## 1. Objectif

Vérifier, avec des personnes extérieures au projet, que ConjuFun permet de réaliser les tâches prévues par les cas d'utilisation, puis recommander ou non sa mise à disposition.

Le plan comporte deux types de tests :

| Type | Qui | But |
|---|---|---|
| **Tests utilisateurs** (scénarios marqués **U**) | 3 testeurs externes | Vérifier qu'une vraie personne réussit la tâche **sans aide** et noter où elle hésite. |
| **Vérifications fonctionnelles** (scénarios marqués **F**) | Hawa | Vérifier les règles et les cas d'erreur qu'un testeur ne rencontrera pas naturellement. |

## 2. Environnement

| Élément | Valeur |
|---|---|
| Appareil | Téléphone Android (modèle et version d'Android à noter pour chaque session) |
| Installation | APK de version release (`flutter build apk --release`), installée sur une app neuve |
| Réseau | Indifférent : l'app fonctionne hors ligne. Un test est fait en mode avion. |
| Hors portée | Synchronisation en ligne (non déployée), fonctions enseignant non développées |

## 3. Déroulement d'une session utilisateur (30 min)

1. Expliquer le but en une phrase et rappeler l'anonymat (2 min).
2. Remettre le téléphone avec l'app **fraîchement installée**.
3. Lire chaque tâche à voix haute **sans montrer comment faire**. Demander au testeur de penser à voix haute.
4. Ne pas aider. Si le testeur est bloqué plus de 2 minutes, noter « échec » puis débloquer.
5. Noter le résultat, le temps approximatif et les hésitations dans la [grille de résultats](grille-resultats.md).
6. Terminer par 3 questions (5 min) :
   - Qu'est-ce qui était le plus facile ? Le plus difficile ?
   - Est-ce que vous l'utiliseriez, ou le recommanderiez ? Pourquoi ?
   - Note de 1 à 5 pour la facilité d'utilisation.

## 4. Scénarios

Format : **Étant donné** (contexte), **Quand** (action), **Alors** (résultat attendu).

### BASE : jouer une partie (fonction principale, sprints 1 et 2)

| ID | Type | Étant donné | Quand | Alors |
|---|---|---|---|---|
| B1 | U | L'app vient d'être installée | Le testeur l'ouvre pour la première fois | L'accueil s'affiche sans erreur. Noter le temps de chargement du premier lancement. |
| B2 | U | L'accueil est affiché | Le testeur lance une partie en **mode fixe** de 10 questions (choix possibles : 10, 15 ou 25) au niveau de son choix | Chaque réponse reçoit une rétroaction immédiate (bonne ou mauvaise, avec la bonne forme). Un résumé s'affiche à la fin : score, taux de réussite. |
| B3 | U | Une partie est en cours | Le testeur répond pendant que le clavier est ouvert | Le champ de réponse et le bouton de validation restent visibles. |
| B4 | U | L'accueil est affiché | Le testeur lance une partie en **mode illimité** et fait une erreur volontaire après quelques bonnes réponses | La partie se termine à la première erreur. Le record s'affiche s'il est battu. |
| B5 | F | Une question à la 1re personne d'un verbe commençant par une voyelle (ex. aimer) | Hawa répond « j'aime » avec une apostrophe typographique (’) puis droite (') | Les deux réponses sont acceptées. |
| B6 | F | Une question quelconque | Hawa répond en majuscules ou avec des espaces en trop | La réponse est acceptée si les lettres sont bonnes. |
| B7 | F | Une partie en mode fixe avec plusieurs erreurs | Hawa répond faux à toutes les questions | Le score ne descend jamais sous 0. |
| B8 | U | Le téléphone est en **mode avion** | Le testeur joue une partie | Tout fonctionne normalement. |

### CU1 : jouer le test de niveau

| ID | Type | Étant donné | Quand | Alors |
|---|---|---|---|---|
| CU1-1 | U | L'accueil est affiché | Le testeur trouve et fait le test de niveau jusqu'au bout | Une barre « Question x / y » montre la progression. À la fin, un niveau recommandé s'affiche avec un bouton « Retour à l'accueil ». |
| CU1-2 | F | Le test est en cours | Hawa appuie sur « Quitter le test » ou le bouton retour | Une confirmation « Quitter le test ? » s'affiche. Si elle confirme, rien n'est enregistré. Si elle choisit « Continuer », le test reprend. |
| CU1-3 | F | Un compte connecté a fait le test | Hawa revient à l'accueil | Le niveau recommandé est conservé dans le profil. |
| CU1-4 | F | Aucun compte connecté (invité) | Hawa termine le test | Le niveau recommandé s'affiche mais n'est enregistré nulle part. **Écart avec le rapport du sprint 3**, qui prévoyait d'enregistrer le test comme partie locale (voir l'état actuel du produit). |

### Comptes utilisateurs (sprint 2)

| ID | Type | Étant donné | Quand | Alors |
|---|---|---|---|---|
| C1 | U | Le testeur a joué au moins une partie en invité | Il crée un compte | Le compte est créé, la session est ouverte, et **les parties jouées en invité apparaissent** dans son historique. |
| C2 | F | Formulaire d'inscription | Hawa entre un mot de passe de moins de 8 caractères, puis un mot de passe sans chiffre | Messages : « au moins 8 caractères », puis « au moins une lettre et un chiffre ». Le compte n'est pas créé. |
| C3 | F | Un compte existe | Hawa s'inscrit avec le même courriel en majuscules | Message « Un compte existe déjà avec ce courriel. » |
| C4 | F | Un compte existe | Hawa se connecte avec un mauvais mot de passe, puis avec un courriel inconnu | Le même message s'affiche dans les deux cas : « Courriel ou mot de passe incorrect. » |
| C5 | F | Un compte existe | Hawa échoue 5 fois de suite à se connecter, puis entre le bon mot de passe | « Trop de tentatives. Réessaie dans une minute. » Après une minute, la connexion fonctionne. |
| C6 | U | Le testeur est connecté | Il se déconnecte puis se reconnecte | Ses scores, badges et statistiques sont toujours là. |

### CU2 : consulter le tableau de bord

| ID | Type | Étant donné | Quand | Alors |
|---|---|---|---|---|
| CU2-1 | U | Le testeur a joué au moins 2 parties | Il ouvre le tableau de bord et explique ce qu'il voit dans les onglets « Badges » et « Statistiques », puis la carte de série de jours sur l'accueil | Les badges obtenus, les statistiques générales et la série de jours sont affichés. **Le testeur comprend chaque indicateur sans explication.** |
| CU2-2 | F | Hawa a joué hier et aujourd'hui avec le même compte | Elle regarde la carte de série de jours sur l'accueil | La série indique 2 jours. (Test sur 2 jours consécutifs.) |
| CU2-3 | U | Les paramètres sont ouverts | Le testeur active le mode sombre | Tous les écrans visités restent lisibles. |

### CU3 : consulter ses statistiques

| ID | Type | Étant donné | Quand | Alors |
|---|---|---|---|---|
| CU3-1 | U | Le testeur a fait des erreurs dans ses parties | On lui demande : « Trouvez le temps de verbe où vous êtes le plus faible » | Il trouve l'écran des statistiques et identifie son temps le plus faible. |
| CU3-2 | F | Un compte connecté et un invité ont chacun joué | Hawa compare les statistiques des deux | Les statistiques ne sont pas mélangées. |

### CU4 : créer un exercice (mode créateur)

| ID | Type | Étant donné | Quand | Alors |
|---|---|---|---|---|
| CU4-1 | U | On lui demande : « Créez un exercice avec 5 verbes et 2 temps de votre choix, puis jouez-le » | Le testeur utilise le mode créateur | L'ensemble est enregistré, apparaît dans la liste et peut être joué avec seulement les verbes et temps choisis. |
| CU4-2 | F | Un ensemble existe | Hawa le modifie, puis le supprime | Les changements sont visibles. À la suppression, une confirmation « Supprimer cet ensemble ? » s'affiche, puis l'ensemble disparaît de la liste. |

### CU5 et CU6 : exporter et importer un exercice

| ID | Type | Étant donné | Quand | Alors |
|---|---|---|---|---|
| CU6-1 | U | Le testeur a créé un ensemble (CU4-1) | Il l'exporte pour le partager | Le bouton « Exporter » affiche un code de partage commençant par `CFSET1\|`, que le bouton « Copier » met dans le presse-papiers. |
| CU5-1 | U | Un code de partage valide (fourni par Hawa ou produit en CU6-1) | Le testeur l'importe | Message « Ensemble « [nom] » importé avec succès. » L'ensemble apparaît avec les mêmes verbes et temps. |
| CU5-2 | F | La fenêtre d'import est ouverte | Hawa colle un texte au hasard | Message « Code invalide. Vérifie qu'il est complet (il commence par CFSET1\|). » Aucun ensemble n'est créé. |

### CU7 : exporter ses statistiques

| ID | Type | Étant donné | Quand | Alors |
|---|---|---|---|---|
| CU7-1 | U | Le testeur a joué quelques parties | On lui demande : « Produisez un rapport de vos résultats que vous pourriez envoyer à quelqu'un » | Un PDF est créé et s'ouvre sur le téléphone. Il contient un résumé global et les statistiques par niveau et par temps. |

## 5. Gravité des anomalies

| Gravité | Définition | Exemple |
|---|---|---|
| **Bloquante** | Empêche de terminer une tâche principale, aucune solution de contournement | L'app plante au lancement d'une partie |
| **Majeure** | Fonction incorrecte ou très difficile à trouver, mais contournable | Le PDF ne s'ouvre pas, mais il est créé |
| **Mineure** | Gêne l'utilisation sans empêcher la tâche | Texte coupé, libellé peu clair |
| **Cosmétique** | Apparence seulement | Couleur peu contrastée en mode sombre |

## 6. Critères de décision

| Recommandation | Conditions |
|---|---|
| **Prête à déployer** | Aucune anomalie bloquante ni majeure. Au moins 80 % des scénarios U réussis sans aide. |
| **Prête avec réserves** | Aucune anomalie bloquante. Au plus 2 majeures, avec contournement documenté. |
| **Non prête** | Au moins une anomalie bloquante, ou plus de 2 majeures. |

## 7. Répartition

| Testeur | Scénarios |
|---|---|
| Chaque testeur externe (U) | B1, B2, B3, B4, B8, CU1-1, C1, C6, CU2-1, CU2-3, CU3-1, CU4-1, CU6-1, CU5-1, CU7-1 |
| Hawa (F) | B5, B6, B7, CU1-2, CU1-3, CU1-4, C2, C3, C4, C5, CU2-2, CU3-2, CU4-2, CU5-2 |