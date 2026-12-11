# Contact Intelligent

Contact Intelligent devient le module de mémoire relationnelle du socle central **Mon Univers**.

## Socle unique

- Authentification et comptes : Supabase central de Mon Univers.
- Contacts : `public.central_contacts`.
- Historique des échanges : `public.central_contact_interactions`.
- Documents : `public.central_documents`, reliés aux contacts par `public.central_contact_documents`.
- Fichiers et stockage : `public.storage_file_index` et stockage privé central de Mon Univers.
- Catégories dynamiques et informations extraites : `public.document_categories` et `public.document_facts`.
- Provenance et rapprochement des fiches : `public.central_contact_sources`.

La page de référence est désormais [Contact Intelligent dans Mon Univers](https://mon-univers.rodolphetorrestirado.com/contacts.html). Il n'y a pas de deuxième base ni de deuxième compte à créer.

## Transfert de l'ancien répertoire local

L'ancienne version de ce site peut encore contenir des fiches, échanges, photos et documents dans le stockage local du navigateur. Ces données ne peuvent pas être lues automatiquement depuis le domaine Mon Univers, car les navigateurs isolent le stockage entre domaines.

1. Ouvrir cette ancienne interface et choisir **Transférer mes données vers Mon Univers**.
2. Le fichier JSON de sauvegarde est téléchargé et la page centrale s'ouvre.
3. Dans Contact Intelligent sur Mon Univers, choisir **Importer l'ancien répertoire Contact Intelligent** et sélectionner le fichier JSON.
4. L'import rapproche les fiches par identifiant source, e-mail ou téléphone, puis transfère les échanges et pièces jointes vers le stockage central.
5. Les données locales originales ne sont pas supprimées par l'import.

Ne supprimez pas les données du navigateur ni le fichier exporté avant d'avoir vérifié le résultat dans Mon Univers.

## Publication

Le dépôt reste publié par Cloudflare Pages depuis GitHub. Aucun déploiement Vercel ou Netlify n'est utilisé.

## Intégrations automatiques

La base centrale et les relations documentaires sont préparées. Les connecteurs de chaque application, l'analyse automatique de tous les formats de documents, l'OCR, la synchronisation bidirectionnelle complète et le nettoyage automatique des doublons doivent encore être activés et testés avant d'être considérés comme opérationnels. Les fichiers identiques ne doivent être supprimés qu'après vérification de leur empreinte, de l'exemplaire conservé et de leurs références.
