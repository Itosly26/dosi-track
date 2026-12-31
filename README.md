# DOSI TRACK

Application de suivi des concentrés et mélanges finis.

## Fonctionnalités
- Administrateur : ajouter les fiches, saisir le dosage, ajouter une photo et des notes, supprimer une fiche.
- Testeur : consulter les fiches et choisir Pas assez, Parfait ou Trop dosé.
- Une appréciation par utilisateur et par fiche, modifiable ensuite.
- Synchronisation des données entre téléphones via Supabase.

## Configuration nécessaire
1. Créer un projet sur Supabase.
2. Ouvrir SQL Editor et exécuter le contenu de supabase.sql.
3. Dans Project Settings > API, copier l'URL du projet et la clé anon/public.
4. Dans index.html, remplacer les deux valeurs REM P LACER indiquées (sans espaces : REMplacer exactement les chaînes REMPLACER_PAR_URL_SUPABASE et REMPLACER_PAR_CLE_PUBLIQUE_SUPABASE).
5. Dans Authentication > Users, créer les deux comptes (toi et ton ami) avec leurs e-mails et mots de passe.
6. Promouvoir ton compte administrateur dans SQL Editor en remplaçant TON_EMAIL :
   update public.profiles set role='admin' where id=(select id from auth.users where email='TON_EMAIL');
   Ton ami reste avec le rôle tester.
7. Dans GitHub > Settings > Pages, choisir Deploy from a branch, branche main, dossier /(root), puis Save.

## Sécurité
Ne jamais mettre la clé service_role ni un mot de passe dans le dépôt. La clé anon/public est prévue pour le navigateur ; les règles RLS du script SQL protègent les données. Le dépôt contient le code, pas les essais.
