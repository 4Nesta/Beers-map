# BeersMap

Ma collection personnelle de bières. Tout est stocké dans le navigateur (IndexedDB), rien n'est envoyé à un serveur.
Ce dépôt ne contient que le code de l'appli, jamais tes données.

**Ne mets jamais ta sauvegarde JSON ou ton CSV dans ce dépôt public.**

## Contenu
- `index.html` : l'appli complète
- `manifest.webmanifest` et `icons/` : installation sur l'écran d'accueil, favicon
- `vendor/world-merc.js` : carte du monde de secours hors ligne (à ajouter, voir `vendor/LISEZMOI.txt`)

## Carte
Fond OpenStreetMap (tuiles chargées à la demande, non conservées). Sans réseau, retour à la carte du monde simplifiée.
Données de carte © les contributeurs d'OpenStreetMap, licence ODbL : https://www.openstreetmap.org/copyright
