# Classement Belote Contrée

Outils web simples, en noir et blanc (style Excel), pour saisir les scores et générer automatiquement le classement de tournois de belote contrée.

Les deux fichiers fonctionnent directement dans un navigateur web, sans installation ni connexion internet.

## Contenu du projet

### 1. `TOURNOI_COINCHE.html` — Format Tournois / Manches
Tableau conçu pour un tournoi structuré en 3 tournois de 3 manches :
- **Date** en haut à gauche
- **12 lignes** pour inscrire les prénoms des joueurs
- **3 Tournois** (Tournoi 1, Tournoi 2, Tournoi 3), chacun divisé en **3 manches** (M1, M2, M3)
- **Total** et **Classement** calculés automatiquement en temps réel (du plus grand au plus petit, même si certaines manches ou tournois restent vides)

### 2. `CLASSEMENT_COINCHE.html` — Format 27 Parties
Tableau conçu pour un suivi partie par partie :
- **Date** en haut à gauche
- **12 lignes** pour inscrire les prénoms des joueurs
- **27 colonnes** de parties (`P1` à `P27`)
- **Total** et **Classement** calculés automatiquement en temps réel (fonctionne même si les 27 parties ne sont pas toutes remplies)
- **Colonne Prénom figée** à gauche lors du défilement horizontal
- **Impression optimisée** : mise en page automatique en format **A4 Paysage** pour que les 30 colonnes tiennent sur une seule feuille

## Utilisation

1. Téléchargez les fichiers `.html` (ou clonez ce dépôt).
2. Ouvrez simplement `belote_tournoi_1.html` ou `belote_tournoi_2.html` dans votre navigateur (Chrome, Firefox, Safari, Edge).
3. Saisissez la date, les prénoms des joueurs et les scores au fur et à mesure des parties : les totaux et le classement se mettent à jour instantanément.
4. Pour imprimer le tableau, utilisez la fonction d'impression du navigateur (`Ctrl + P` ou `Cmd + P`) — pour le tableau des 27 parties, tout s'ajuste automatiquement sur une seule page en paysage.

## Technologies utilisées

- HTML5
- CSS3 (avec styles dédiés `@media print` pour l'impression)
- JavaScript (calculs en temps réel, sans dépendance externe)
