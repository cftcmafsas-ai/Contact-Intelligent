# Contact Intelligent

**Contact Intelligent** est le répertoire relationnel central destiné à réunir les fiches de contacts et l'historique des échanges : messages, appels, e-mails, rendez-vous, notes et documents associés.

## Première version

L'interface web initiale est disponible dans `index.html`. Elle propose :
- création, modification, recherche, filtrage et suppression de contacts ;
- catégories personnelles et professionnelles, favoris et coordonnées ;
- historique chronologique des échanges avec type, sens, date et application d'origine ;
- export et import d'une sauvegarde JSON ;
- affichage adapté aux ordinateurs, tablettes et mobiles.

## Publication Cloudflare Pages

Pour cette version HTML/CSS/JavaScript sans compilation :
- Framework preset : **None** ;
- Build command : laisser vide ;
- Build output directory : `.` (racine du dépôt).

Le déploiement est déclenché par les nouveaux commits sur `main` si le projet Cloudflare est relié à cette branche.

## Données et intégrations — à venir

Cette première version conserve les données dans le stockage local du navigateur utilisé. Elles ne sont donc pas encore synchronisées entre appareils et ne sont pas encore reliées à Mon Univers. La prochaine étape sera l'intégration à l'authentification et au stockage central Supabase de Mon Univers, avec des règles d'accès par utilisateur et des liens vers Mon Nuage, Ma Gestion Web, GoPro et les autres applications.

Les échanges sont ajoutés manuellement dans ce prototype. La capture automatique de messages, appels, pièces jointes ou enregistrements dépendra des API disponibles, des autorisations de l'utilisateur et des capacités de chaque application ; elle n'est pas activée dans cette version.
