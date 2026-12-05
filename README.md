# Auto École Diarra et Frères — Application de gestion

Application web complète de gestion d'auto-école (Bamako, Mali), en un seul fichier `index.html`.
Aucune installation ni dépendance : il suffit d'ouvrir le fichier dans un navigateur.

## Lancer l'application

- Double-cliquez sur `index.html` (ou ouvrez-le avec Chrome, Firefox, Edge…).
- Optionnel, pour un serveur local : `python3 -m http.server 8000` puis ouvrez http://localhost:8000

## Fonctionnalités

- **Tableau de bord** : élèves inscrits, leçons planifiées, recettes du mois, taux de réussite aux examens, véhicules disponibles, graphique des recettes sur 6 mois, répartition par catégorie (A/B/C).
- **Élèves** : inscription, catégories A/B/C, statut (en attente, en formation, admis, abandon), progression, total payé, recherche et filtres.
- **Moniteurs** : spécialité (code/conduite), véhicule attitré, statut actif/inactif.
- **Véhicules** : flotte avec immatriculation, marque/modèle, catégorie, kilométrage, statut (disponible, en maintenance, hors service).
- **Leçons & planning** : planning visuel sur 7 jours, planification (élève, moniteur, véhicule, date, heure, durée), bouton « terminer » qui met à jour automatiquement la progression de l'élève.
- **Paiements** : encaissements en FCFA avec modes locaux (Espèces, Orange Money, Moov Money, virement, chèque), statistiques du mois.
- **Examens** : code et conduite, résultats, taux de réussite (un élève admis passe automatiquement au statut « Admis »).
- **Sauvegarde** : export/import JSON, réinitialisation.
- **Impression** : listes propres avec en-tête de l'auto-école (élèves, moniteurs, véhicules, planning, paiements, examens) et reçus de paiement officiels (bouton 🧾 sur chaque paiement).
- **Animations & fluidité** : transitions douces entre les pages, effets au survol, focus visibles, respect de `prefers-reduced-motion`.
- **Responsive** : adapté au mobile, à la tablette et au grand écran — menu latéral escamotable avec bouton ☰, tableaux transformés en cartes lisibles sur petit écran, planning défilant horizontalement.

## Données

Les données sont enregistrées dans le navigateur (localStorage) — elles persistent d'une session à l'autre sur le même appareil. Un jeu de données de démonstration est chargé au premier lancement et peut être réinitialisé depuis l'onglet « Sauvegarde ».

⚠️ Les données restent locales à l'appareil et au navigateur utilisé. Pour un usage multi-postes ou multi-utilisateurs, une version avec serveur et base de données serait nécessaire.
