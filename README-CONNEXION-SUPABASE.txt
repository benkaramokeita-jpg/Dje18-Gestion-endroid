DJE18 GESTION — VERSION SUPABASE AVEC APPORTS DU PROPRIÉTAIRE

CE QUI A ÉTÉ PRÉPARÉ
- Connexion/inscription par e-mail et mot de passe via Supabase Auth.
- Données du télécentre stockées dans une ligne privée par utilisateur.
- Rubrique « Apports du propriétaire » : date, montant, motif, historique et total.
- Les apports sont ajoutés à la caisse, sans être considérés comme des ventes ou du chiffre d’affaires.
- Synchronisation cloud après chaque enregistrement et écoute des changements en temps réel.
- Conservation d'une copie locale IndexedDB pour permettre de retrouver les données sur l'appareil.
- La clé intégrée au navigateur est une clé publiable (sb_publishable_), jamais une clé secrète.

ÉTAPE OBLIGATOIRE AVANT UTILISATION
1. Ouvrir https://supabase.com/dashboard et choisir le projet « Projet de télécentre ».
2. Ouvrir SQL Editor, puis New query.
3. Ouvrir le fichier SQL/1-creer-table-et-securite.sql, copier tout son contenu dans l'éditeur SQL.
4. Cliquer Run. Le script crée la table privée et les règles de sécurité (RLS).
5. Héberger ensuite le contenu de ce dossier sur un hébergement HTTPS (par exemple Cloudflare Pages).
6. Ouvrir l'application publiée, saisir une adresse e-mail et un mot de passe d'au moins 8 caractères, puis choisir « Créer le compte administrateur ».
7. Si Supabase demande une confirmation par e-mail, ouvrir le message reçu et confirmer avant de se connecter.
8. Sur l'autre appareil, ouvrir exactement la même adresse de l'application et se connecter avec le même e-mail et le même mot de passe.

IMPORTANT
- Ne jamais mettre une clé sb_secret_ ou service_role dans les fichiers de l'application.
- Ne jamais envoyer le mot de passe Supabase à quelqu'un.
- La clé sb_publishable_ intégrée au code est prévue pour être publique; la protection des données repose sur l'authentification et les politiques RLS du script SQL.
- La copie locale reste sur chaque navigateur. La première connexion depuis un appareil sans données récupère les données cloud; le premier appareil qui initialise le compte envoie ses données locales si le cloud est vide.
- En cas de travail hors connexion, les modifications sont conservées localement et une tentative de synchronisation est faite au retour d'Internet.
- Pour éviter d'écraser des modifications simultanées, éviter de modifier les mêmes données sur les deux appareils exactement au même moment. Cette première version utilise le principe de dernière sauvegarde reçue.
- Garder régulièrement une sauvegarde JSON depuis Rapports.
