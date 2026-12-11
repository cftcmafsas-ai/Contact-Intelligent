# Contact Intelligent

Contact Intelligent est une application web autonome publiée sur Cloudflare Pages.

- Adresse directe : https://contact-intelligent.pages.dev/
- Interface : servie directement par ce dépôt, sans redirection vers une page de connexion.
- Données : socle Supabase et stockage privé centralisés dans Mon Univers.
- Accès aux données privées : session centrale Mon Univers lorsqu'elle est disponible ; aucune authentification séparée Contact Intelligent.

L'ouverture directe affiche l'application. Sans session centrale, les données privées restent protégées et les actions qui les modifient sont désactivées. Depuis Mon Univers, l'application utilise la session centrale et retrouve ses fonctions connectées.
