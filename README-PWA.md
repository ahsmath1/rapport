# Rapport Scolaire — PWA

## Ouvrir l’application

Pour une consultation rapide, ouvrez `index.html`. L’export PDF passe par la fenêtre d’impression du navigateur.

Pour activer l’installation et le mode hors connexion, servez le dossier `outputs` sur une adresse locale ou HTTPS. L’ouverture directe en `file://` ne permet pas au navigateur d’activer le service worker.

## Déploiement

Publiez ensemble `index.html`, `manifest.webmanifest`, `sw.js` et `icon.svg` sur un hébergement statique HTTPS. Une fois la page ouverte, utilisez la commande « Installer l’application » du navigateur si elle est proposée. Après le premier chargement, l’application peut être relancée hors connexion.

## Données

Le brouillon est conservé dans le stockage local du navigateur, sur l’appareil utilisé. Il ne se synchronise pas entre appareils. Effacer les données du navigateur supprime le brouillon.
