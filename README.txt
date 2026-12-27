CALENDRIER — PWA
VERSION 6.2

Cette version reprend toutes les fonctionnalités de la v6 et ajoute une seconde ligne
au repère flottant. L’identification de version et le cache du service worker sont actualisés.

NUMÉROTATION ET REPÈRE FLOTTANT
- Le calendrier comporte 42 semaines numérotées de S1 à S42.
- Première ligne (SA) : conserve le calcul existant, avec le numéro de la semaine
  précédente (N-1) et le jour courant de 0 à 6.
- Deuxième ligne (SG) : même principe, mais le compteur commence à « 1 SG + 0 J »
  exactement 20 jours après la date de départ choisie dans le calendrier. La ligne est affichée sous la forme « 1 SG + 0 J », sans préfixe S.
- Exemple : pendant la semaine S12, le mercredi, la première ligne affiche
  « 11 SA + 2 J ».
- Vingt jours après la date de départ, la deuxième ligne affiche
  « 1 SG + 0 J ».
- Les deux lignes sont actualisées à l’ouverture, au retour dans l’application
  et périodiquement ; le repère reste masqué en dehors des 42 semaines.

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
- index.html : structure de l’application et version 6.2.
- styles.css : présentation.
- app.js : calendrier et interactions.
- manifest.webmanifest : configuration de l’installation PWA.
- sw.js : fonctionnement hors connexion et cache calendrier-cache-v6-2.
- icons/ : icônes de l’application.

MISE À JOUR SUR GITHUB PAGES
1. Décompressez l’archive.
2. Remplacez les anciens fichiers du dépôt par le contenu du dossier Calendrier.
   Le fichier index.html doit se trouver à la racine publiée du dépôt.
3. Vérifiez que sw.js contient « calendrier-cache-v6-2 ».
4. Attendez la fin du déploiement GitHub Pages.
5. Fermez complètement l’application installée, puis rouvrez-la avec une
   connexion Internet pour que le nouveau service worker récupère les fichiers.

IMPORTANT — DONNÉES
Les données du calendrier sont enregistrées localement dans le navigateur.
La mise à jour des fichiers ne modifie pas le format des données et ne doit pas
les supprimer. Par précaution, exportez une sauvegarde JSON avant la mise à jour.
