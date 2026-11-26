# SOMME & ALBUMS V2

Jeu web d'enchères rap français, design violet/noir, adapté mobile.

## Fichiers
- `index.html` : jeu et interface
- `manifest.json` : installation PWA
- `sw.js` : cache hors ligne des fichiers de l'application
- `icon.svg` : icône
- `assets/cover-placeholder.svg` : pochette de remplacement

## Installation sur GitHub Pages
1. Décompresse cette archive.
2. Dans ton dépôt GitHub existant, remplace les fichiers de la version précédente par ceux de cette V2.
3. Garde exactement les noms `manifest.json`, `sw.js`, `icon.svg` et le dossier `assets`.
4. Valide les changements sur la branche utilisée par GitHub Pages.
5. Attends la fin du déploiement puis recharge le site.

Tu n'as pas besoin de supprimer le dépôt ni de reconfigurer GitHub Pages. Le site conserve son adresse actuelle.

## Règles V2
- 2 à 6 joueurs, 20 € fictifs au départ.
- Maximum 3 albums par joueur.
- Un joueur à 0 € reste dans l'ordre des tours et peut passer ; il ne peut pas enchérir avec un budget nul.
- Bouton « Album précédent » pour rejouer l'album précédent et restaurer budgets/collections.
- Transfert gratuit accessible depuis la liste des collections pendant une partie, avec respect du maximum de 3 albums.
- Choix humain du vainqueur.
- Profils locaux, statistiques, historique, import/export JSON.

## Catalogue et images
Le catalogue de départ est une sélection et non une base exhaustive. La recherche et les pochettes utilisent l'API publique iTunes Search quand une connexion est disponible. Les résultats peuvent être incomplets ou mal classés : vérifie l'album et l'artiste avant ajout. Les pochettes distantes ne sont pas incluses dans le ZIP ; elles sont récupérées en ligne. Le ZIP contient l'icône du jeu et une pochette SVG de remplacement.

## Sauvegarde
Les données sont stockées dans le `localStorage` du navigateur. Elles ne se synchronisent pas entre appareils. Utilise l'export/import pour transférer une sauvegarde.

## Limites connues
- Pas de comptes en ligne ni de synchronisation cloud.
- La recherche musicale et les pochettes en ligne nécessitent Internet.
- La bibliothèque doit être enrichie régulièrement ; l'exhaustivité de tous les albums rap français n'est pas garantie.
- Le service worker met en cache l'application, pas l'ensemble du catalogue musical distant.
