---
title: "Après le bilan : quatre jours d'ajouts"
date: 2026-12-16
description: "Ce que j'ai ajouté à Famille du 13 au 16 décembre, après le billet final : sécurité, anglais, thème clair, téléphone, et cinq fonctionnalités pour les parents. Avec les problèmes réels, et un rythme de travail que je n'ai pas tenu."
draft: false
---

Le [bilan final](../2026-12-12-bilan-final/) devait clore le projet. Mais il restait quelques jours avant la fin du cours, et j'ai continué. Du 13 au 16 décembre, 25 demandes de fusion sont passées en production, de la #77 à la #121. Ce billet dit ce qu'elles ajoutent, ce qui a mal tourné, et ce que je n'ai pas encore vérifié.

## Ce qui a changé

**Sécurité, d'abord.** J'ai demandé à l'assistant de tester tout ce qui pouvait l'être, puis de me faire des recommandations. Deux corrections en sont sorties :
- seul l'en-tête HSTS était envoyé. Un autre site pouvait afficher l'app dans un cadre. Les en-têtes de sécurité sont maintenant envoyés sur toutes les pages (#81) ;
- `npm audit` signalait des failles dans Next.js 16.4.2. La mise à jour vers 16.4.6 reste dans la même version mineure, pour prendre le moins de risque possible (#83).

**Deux pages de plus.** Les notes, une liste de rappels partagée, et les contacts utiles de la famille (#77, #78).

**Le compte.** On peut maintenant changer son nom, sa couleur, son courriel et son mot de passe dans Mon compte (#79, #86).

**Thème clair et anglais.** Deux boutons : sombre ou clair, français ou anglais (#88, #90). La traduction a fini par toucher tout : les messages renvoyés par la base, le mode démo, les courriels de l'app, qui partent dans la langue de l'expéditeur (#92), et les six modèles de courriels de Supabase, écrits dans les deux langues (#94, #96).

**Le téléphone.** C'est là que l'app sert vraiment, au moment d'un échange de garde. Elle a maintenant une barre d'onglets en bas, un calendrier en liste, des fenêtres qui montent du bas et le bon clavier pour chaque champ (#98, #100). Toutes les pages ont aussi un nouveau style, refait en quatre demandes de fusion, une par groupe de pages (#102 à #110). Enfin, l'app s'installe sur l'écran d'accueil et garde la garde du jour visible sans réseau (#111).

**Cinq fonctionnalités pour les parents :**
- **l'abonnement au calendrier** : une adresse privée à ajouter dans Google Agenda ou Apple Calendar (#104) ;
- **les échanges de garde avec accord** : un parent demande, l'autre accepte ou refuse, et l'exception n'arrive dans le calendrier qu'une fois acceptée (#113) ;
- **les rappels par courriel**, la veille d'un changement de garde ou d'un rendez-vous (#115) ;
- **le règlement des dépenses** : le parent remboursé confirme l'argent reçu, et le solde baisse (#117) ;
- **plusieurs enfants**, un onglet par fiche (#119), et **le sac pour l'échange**, une liste à cocher de ce qui suit l'enfant d'une maison à l'autre (#121).

Cinq migrations (0009 à 0013) et 109 tests de plus : il y en a maintenant 455, dont 173 sur la base de données.

## Les problèmes réels

Rien de spectaculaire, mais tous sont arrivés :
- **Une maintenance de Supabase.** Le job `migrations` de la CI a échoué sur la #102 : il ne pouvait pas joindre la base. Je n'ai pas fusionné tant que ce n'était pas réglé, parce que le déploiement passe par la même connexion. Une fois la maintenance finie, le job relancé est passé.
- **Un conflit de fusion.** La #102 et la #104 ajoutaient chacune des traductions à la fin du même fichier, `lib/i18n/en.ts`. Le conflit était simple : on garde les deux blocs. La CI l'a confirmé ensuite.
- **Une ligne perdue dans une fonction de la base.** Pour les échanges de garde, il fallait réécrire la fonction qui retire un parent de la famille. La nouvelle version avait oublié une ligne ajoutée par une migration précédente : celle qui retire la demande de suppression de la famille du parent qui part. Un test existant a échoué, et c'est comme ça qu'on l'a vu. C'est exactement pour ça que les tests de la base existent ([ADR 0004](https://github.com/MrCatYes/famille/blob/main/docs/adr/0004-tester-la-base-avec-pglite.md)).
- **Un bouton qui ne réagissait pas.** Dans la fiche de l'enfant, pendant l'ajout d'un nouvel enfant, cliquer sur l'onglet de l'enfant déjà affiché laissait le formulaire ouvert. Je l'ai vu en essayant la démo sur téléphone, et c'est corrigé avant la fusion.

## Ce que je n'ai pas encore vérifié

- **Les rappels sont actifs, mais aucun n'est encore parti.** *Mise à jour du 16 décembre au soir :* j'ai ajouté le secret `CRON_SECRET` dans Vercel. Le bouton « Redeploy » de Vercel a refusé de reconstruire l'app, parce que c'est la CI de GitHub qui la construit et lui envoie une version déjà prête. Il a fallu relancer l'étape de déploiement de la CI, qui relit les variables de Vercel. La route répond maintenant 401 à un appel sans le secret, au lieu de 503. Je n'ai pas encore reçu de vrai rappel : le premier envoi dira si tout fonctionne de bout en bout.
- **Les fonctionnalités récentes n'ont été essayées qu'en démo.** Les échanges, le règlement, plusieurs enfants et le sac demandent deux vrais comptes. Les règles sont testées dans la base, mais je n'ai pas encore fait le parcours complet en production.

## Le rythme

Je dois être honnête là-dessus. Au jalon 3, j'avais adopté une story par séance, et l'assistant s'arrêtait avant chaque push et chaque fusion. Ces quatre jours ne ressemblent pas à ça : 48 commits et 25 fusions, dont 11 dans la seule journée du 15 décembre. Le 16, j'ai même levé la pause avant chaque fusion pour tout enchaîner jusqu'à la fin du cours.

Chaque commit correspond quand même à une étape terminée et testée, chaque fonctionnalité a son issue, sa branche et sa demande de fusion, et rien n'a été fusionné sans une CI verte. Mais l'historique le montre bien : plusieurs commits ont la même minute, parce qu'ils ont été validés ensemble à la fin d'une fonctionnalité. C'est le défaut que la correction du jalon 1 m'avait reproché, en moins grave. Avec l'IA, la tentation de tout faire d'un coup ne disparaît pas. Elle revient dès qu'on a peu de temps.

*Mise à jour du 16 décembre au soir : une dernière demande de fusion a suivi ce billet. La [#123](https://github.com/MrCatYes/famille/pull/123) ajoute un bandeau en dégradé coloré en haut de chaque page, comme la carte « Garde aujourd'hui » de l'accueil, et teinte les cartes de la couleur de leur section.*
