CALENDRIER — PWA
VERSION 6.0

Cette version reprend les fonctionnalités de la v5 et actualise l’identification
de version ainsi que le cache du service worker.

NUMÉROTATION ET REPÈRE FLOTTANT
- Le calendrier comporte 42 semaines numérotées de S1 à S42.
- Le repère flottant affiche le numéro de la semaine précédente (N-1).
- Le nombre de jours correspond à la semaine actuelle et commence à 0 :
  lundi = + 0 j, mardi = + 1 j, mercredi = + 2 j, jeudi = + 3 j,
  vendredi = + 4 j, samedi = + 5 j, dimanche = + 6 j.
- Exemple : pendant la semaine S12, le mercredi, le repère affiche
  « S11 + 2 j ». Au tout début du calendrier, il affiche « S0 + 0 j ».
- Le repère est actualisé à l’ouverture, au retour dans l’application et
  périodiquement ; il est masqué en dehors des 42 semaines.

FONCTIONNALITÉS CONSERVÉES
- Calendrier de 42 semaines à partir de la date de départ choisie.
- Ouverture positionnée sur la semaine précédente lorsque c’est possible.
- Mise en évidence discrète du jour et de la semaine en cours.
- Création d’événements avec heure facultative et informations complémentaires.
- Repère J+280 créé automatiquement, modifiable (date et texte).
- Export et restauration d’une sauvegarde JSON.
- Données conservées localement sur l’appareil.
- Affichage adapté au mobile et installation comme PWA.

FICHIERS
- index.html : structure de l’application et version 6.0.
- styles.css : présentation.
- app.js : calendrier et interactions.
- manifest.webmanifest : configuration de l’installation PWA.
- sw.js : fonctionnement hors connexion et cache calendrier-cache-v6.
- icons/ : icônes de l’application.

MISE À JOUR SUR GITHUB PAGES
1. Décompressez l’archive.
2. Remplacez les anciens fichiers du dépôt par le contenu du dossier Calendrier.
   Le fichier index.html doit se trouver à la racine publiée du dépôt.
3. Vérifiez que sw.js contient « calendrier-cache-v6 ».
4. Attendez la fin du déploiement GitHub Pages.
5. Fermez complètement l’application installée, puis rouvrez-la avec une
   connexion Internet pour que le nouveau service worker récupère les fichiers.

IMPORTANT — DONNÉES
Les données du calendrier sont enregistrées localement dans le navigateur.
La mise à jour des fichiers ne modifie pas le format des données et ne doit pas
les supprimer. Par précaution, exportez une sauvegarde JSON avant la mise à jour.
