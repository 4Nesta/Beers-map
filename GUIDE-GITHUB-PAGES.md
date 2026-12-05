# Publier BeersMap avec GitHub Pages

## Avant de commencer : sauvegarde
Tes données sont liées à l'adresse du site. Sur la nouvelle adresse, la collection sera vide.
1. Sur l'ancienne adresse, ouvre Réglages et exporte la sauvegarde JSON (les 3 parties si besoin).
2. Garde ces fichiers sur ton ordinateur. Ne les mets pas dans le dépôt.

## Création du dépôt
1. Crée un compte sur github.com, puis clique sur New repository.
2. Nom : `beersmap` (il fera partie de l'adresse). Visibilité : Public. Ne coche rien d'autre.
3. Clique sur « uploading an existing file », glisse le CONTENU du dossier (index.html, manifest.webmanifest, README.md, dossiers icons et vendor), puis Commit changes.
4. Ajoute avant, si possible, `vendor/world-merc.js` (voir vendor/LISEZMOI.txt).

## Activer le site
1. Dans le dépôt : Settings > Pages.
2. Source : Deploy from a branch. Branche : main, dossier : / (root). Save.
3. Après une à deux minutes, l'adresse apparaît : https://TON-PSEUDO.github.io/beersmap/

## Restaurer ta collection
1. Ouvre l'adresse, puis Réglages > Restaurer.
2. Choisis la partie 1 en premier (elle remplace), puis les parties 2 et 3 (elles s'ajoutent).
3. Dans Réglages, touche « Protéger » pour demander le stockage durable.

## Installer sur l'écran d'accueil
- iPhone : Safari, bouton Partager, « Sur l'écran d'accueil ». L'icône BeersMap s'affiche.
- Android : Chrome, menu, « Installer l'application ».

## Mettre à jour plus tard
Dans le dépôt, ouvre index.html, clique sur le crayon ou « Upload files » pour remplacer le fichier, puis Commit. Les données ne changent pas.
