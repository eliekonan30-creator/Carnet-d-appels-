# Carnet d’appels

Une petite application web installable pour noter vos appels, retrouver les échanges et suivre les rappels. Elle fonctionne hors ligne et conserve les données localement dans le navigateur de l’appareil.

## Utiliser l’application

Ouvrez [Carnet d’appels](https://eliekonan30-creator.github.io/Carnet-d-appels-/) après activation de GitHub Pages dans les paramètres du dépôt. Sur téléphone, ouvrez le site avec Chrome (Android) ou Safari (iPhone), puis choisissez **Installer l’application** ou **Sur l’écran d’accueil**.

## Déploiement GitHub Pages

Dans **Settings → Pages**, sélectionnez **Deploy from a branch**, la branche `main` et le dossier `/ (root)`. Enregistrez, puis attendez la publication. Le site doit être servi en HTTPS pour l’installation et le fonctionnement hors ligne.

## Confidentialité et sauvegardes

Les fiches sont stockées dans le stockage local du navigateur ; elles ne sont pas envoyées sur Internet. Elles ne sont pas partagées entre appareils, navigateurs ou adresses différentes. Utilisez **Exporter** pour télécharger une sauvegarde JSON et **Importer** pour la restaurer. Effacer les données du navigateur efface aussi le carnet.

## Fichiers

- `index.html` : application
- `manifest.webmanifest` : configuration de l’application installable
- `sw.js` : cache hors ligne
- `icon.svg` : icône

## Développement

Aucune dépendance ni compilation n’est nécessaire. Servez le dossier avec un serveur HTTP local ou publiez-le sur un hébergeur statique. Les service workers ne fonctionnent pas depuis `file://`.
