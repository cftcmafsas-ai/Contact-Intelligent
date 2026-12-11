# Contact Intelligent

**Contact Intelligent est désormais le module relationnel du socle unique Mon Univers.**

## Source de vérité unique

L'interface active se trouve dans Mon Univers :
https://mon-univers.rodolphetorrestirado.com/contacts.html

Elle utilise le compte central Mon Univers et le projet Supabase existant. Aucun deuxième projet Supabase, compte utilisateur ou stockage autonome n'est créé pour Contact Intelligent.

Les données centrales sont partagées selon les droits de l'utilisateur :
- contacts : `public.central_contacts` ;
- identifiants de rapprochement entre applications : `public.central_contact_sources` ;
- appels, messages, rendez-vous et autres échanges : `public.central_contact_interactions` ;
- documents associés : `public.central_contact_documents` et `public.central_documents` ;
- fichiers et pièces jointes : index et stockage privé central Mon Univers ;
- catégories et faits extraits : `public.document_categories` et `public.document_facts`.

## Anciennes données locales

L'ancienne version stockait les données dans `localStorage` du navigateur. La page d'accueil de ce dépôt est désormais un portail de migration : elle lit l'ancien répertoire local et permet de télécharger une sauvegarde JSON, sans effacer les données du navigateur.

1. Ouvrir ce site dans le navigateur qui contient les anciennes fiches.
2. Télécharger l'export.
3. Ouvrir Contact Intelligent depuis Mon Univers.
4. Utiliser **Importer l'ancien répertoire Contact Intelligent** et sélectionner le JSON.
5. Vérifier les contacts, événements, photos et documents importés avant de considérer la migration terminée.

L'ancienne interface complète est conservée dans `legacy.html` à titre d'archive de récupération. Elle n'est plus l'interface active et ne doit pas servir à créer de nouvelles données.

## Limites actuelles

Le schéma central et le transfert des anciennes données sont préparés. Le raccordement automatique de toutes les applications, la synchronisation bidirectionnelle complète, l'analyse/OCR de tous les formats documentaires et la suppression automatique des doublons ne sont pas encore opérationnels. Les fichiers identiques ne doivent être supprimés qu'après vérification de leur empreinte, de l'exemplaire conservé et de leurs références.

## Publication

Le dépôt reste relié à Cloudflare Pages via GitHub. Aucun déploiement Vercel ou Netlify n'est utilisé.
