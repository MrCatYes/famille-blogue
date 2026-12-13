---
title: "Bilan final : l'IA, le logiciel libre et ce que j'ai appris"
date: 2026-12-12
description: "Comment mon usage de Claude Code a changé du jalon 1 au jalon 4, les logiciels libres sur lesquels repose Famille et les services qui ne le sont pas, et ce que je retiens de la session."
draft: false
---

Famille est en ligne depuis le 6 décembre, sur [famille-ebon.vercel.app](https://famille-ebon.vercel.app). Le [billet précédent](../2026-12-10-bilan-des-problemes/) faisait le tour des problèmes. Celui-ci clôt le projet sur trois sujets : comment j'ai travaillé avec l'IA, sur quels logiciels libres repose l'application, et ce que j'en retiens.

## L'IA, jalon par jalon

J'ai travaillé avec Claude Code pendant toute la session. C'est un assistant qui lit et modifie les fichiers du projet, lance des commandes et, au jalon 3, a même piloté le débogueur de VS Code. Mon usage a beaucoup changé d'un jalon à l'autre, surtout à cause des corrections.

**Jalon 1 : tout d'un coup.** Je lui ai donné le plan de l'application et je l'ai laissé construire les fondations en une soirée. Le résultat compilait et les tests passaient, mais le dépôt montrait un seul commit de plus de 2500 lignes et 13 issues créées en 19 secondes. Je l'ai raconté dans [le billet sur l'IA au jalon 1](../2026-11-03-ia-jalon-1/) : quand l'outil peut tout générer en une fois, on le fait, et c'est justement le cheminement que le cours évalue qui disparaît.

**Jalon 2 : découpé, mais après coup.** J'ai demandé des étapes plus petites, mais les blocs étaient encore écrits d'un coup, puis découpés en commits : le schéma en six commits en cinq minutes. La correction l'a vu. Elle m'a aussi rappelé, pour la deuxième fois, que je ne publiais pas mes transcriptions. J'avais décidé de les garder pour moi, et ça m'a coûté des points deux fois.

**Jalon 3 : une story par séance.** J'ai changé de rythme : une issue, une branche, plusieurs commits au fil du travail, une demande de fusion, et une seule story par séance. L'assistant s'arrête avant chaque commit et chaque push pour que je voie le diff et que je dise oui. Les transcriptions sont publiées depuis ce jalon.

**Jalon 4 : la production.** Le déploiement a montré une autre limite : l'assistant ne peut pas tout faire, et il ne doit pas tout faire. Les secrets (mot de passe de la base, clé de service de Supabase, mot de passe d'application Gmail), c'est moi qui les saisis dans Vercel, Supabase ou `gh secret set`, jamais dans la conversation. En production, je crée et je supprime moi-même les comptes. Pendant ce temps, l'assistant lit les journaux et inspecte le site en ligne, puis me dit quoi vérifier.

## Ce que l'IA a bien fait, et ce qu'elle a mal fait

Je préfère des exemples précis à une impression générale. Tous viennent des transcriptions ou de l'historique.

**Ce qu'elle a bien fait :**
- **Trouver ce que je ne cherchais pas.** Le trou de `join_family()`, la règle RLS qui protège les lignes mais pas les colonnes et le bogue du fuseau horaire sont sortis de l'écriture des ADR, du schéma ou d'une relecture du code. Je ne les avais pas vus.
- **Vérifier au lieu de croire.** Après le premier déploiement réussi, l'assistant a inspecté le code envoyé au navigateur. Il y a trouvé l'adresse de la base du prototype : la variable de Vercel n'avait pas changé, même si le déploiement était « vert » ([transcription 5](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-5-premier-deploiement-2026-12-06-md)).
- **Proposer de mesurer plutôt que de deviner.** Quand l'envoi des invitations échouait sans trace, il a proposé d'écrire l'erreur dans les journaux, sans le mot de passe. Puis il m'a fait tester le mot de passe sur mon poste. On a ainsi su en deux étapes que le problème venait de la valeur enregistrée dans Vercel ([transcription 6](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-6-erreur-courriel-invisible-2026-12-07-md)).

**Ce qu'elle a mal fait :**
- **Des phrases plausibles et fausses.** Dans le billet du jalon 2, une phrase disait que « le même tableau » décrit deux horaires de garde différents. C'était bien écrit et faux. Je ne l'ai vu que parce que je connais ces horaires par cœur ([transcription 2](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-2-relecture-billet-2026-11-05-md)).
- **Promettre plus que l'outil ne fait.** Un message de commit affirmait que la répétition à blanc des migrations détecterait une migration refusée par la base. C'est faux : `--dry-run` n'exécute pas le SQL. L'assistant l'a trouvé lui-même, et l'a corrigé dans l'ADR 0006 sans réécrire l'historique.
- **Une commande qui ignore l'échec.** Avant la demande de fusion #70, la commande qu'il utilisait enchaînait les tests puis le `git push`, sans vérifier le résultat. Un test en échec est parti quand même. Il me l'a signalé tout de suite, et la commande s'arrête maintenant si les tests échouent.

## Les règles que j'ai fixées

Au fil des jalons, j'ai donné à l'assistant des règles qui ne sont pas négociables. Elles ne viennent pas de lui :
- **Les secrets ne passent jamais par la conversation.** Il me dit où les mettre, et c'est moi qui les tape.
- **Rien n'est fusionné sans mon « oui » et une CI verte.** Rien n'est publié sur le blogue ou dans le gist sans ma relecture.
- **On ne réécrit pas l'historique.** On fusionne, on ne fait pas de rebase. Une erreur dans un commit se corrige dans le commit suivant, qui la signale.
- **On ne raconte que des problèmes réels.** Pour les billets, il aurait été facile d'inventer un bogue ou un conflit git bien propre. Chaque problème raconté dans ce blogue est arrivé, et la transcription ou le commit le montre.
- **On ne touche pas à la base du prototype.** Après le premier déploiement raté sur ce projet, la règle est écrite.

Ces règles sont devenues la partie la plus utile de mon travail avec l'outil. Il produit vite, mais c'est moi qui décide de ce qui part.

## Le logiciel libre dans Famille

Presque tout le code dont dépend Famille est libre. Voici les licences, relevées dans les paquets installés :

| Rôle | Logiciel | Licence |
|---|---|---|
| Interface et serveur | Next.js 16, React 19 | MIT |
| Base de données | PostgreSQL, par Supabase | PostgreSQL ; Supabase est sous Apache 2.0 |
| Client Supabase | `@supabase/supabase-js`, `@supabase/ssr` | MIT |
| Dates | date-fns | MIT |
| Icônes | lucide-react | ISC |
| Envoi des courriels | nodemailer | MIT-0 |
| Tests de la base | PGlite | Apache 2.0 |
| Tests | Vitest | MIT |
| Langage, style | TypeScript (Apache 2.0), Tailwind CSS (MIT), ESLint (MIT) | |
| Ce blogue | Hugo | Apache 2.0 |

Trois choix montrent ce que le libre m'a apporté concrètement :
- **PGlite** ([ADR 0004](https://github.com/MrCatYes/famille/blob/main/docs/adr/0004-tester-la-base-avec-pglite.md)). Un vrai PostgreSQL qui tourne dans Node m'a permis de tester les règles RLS à chaque push, sans Docker sur mon poste Windows. C'est la meilleure décision technique du projet : la plupart des trous de sécurité ont été attrapés par ces tests.
- **Supabase plutôt que Firebase** ([ADR 0001](https://github.com/MrCatYes/famille/blob/main/docs/adr/0001-postgresql-supabase-et-rls.md)). La base est un PostgreSQL standard, et les migrations du dépôt la reconstruisent de zéro. L'ADR dit aussi la limite : l'authentification et le stockage dépendent de Supabase, et changer de fournisseur demanderait de les réécrire.
- **nodemailer et SMTP plutôt que Resend.** Resend est un service fermé qui exige un domaine vérifié pour écrire à d'autres adresses que la mienne. Je n'avais pas de domaine et je ne voulais pas payer pour un projet scolaire. SMTP est un standard ouvert, et nodemailer parle à n'importe quel serveur. Aujourd'hui c'est Gmail, mais changer de serveur ne demande que deux variables.

**Ce qui n'est pas libre.** Plusieurs pièces essentielles sont des services fermés : Vercel héberge l'application, GitHub héberge le code et la CI, Gmail envoie les courriels, et Claude Code, l'outil avec lequel j'ai écrit l'essentiel du projet, est un produit commercial. Le code de Famille, lui, est dans un dépôt privé, sans licence. Le blogue, lui, est public.

## Ce que j'ai appris

**Relire, c'est le vrai travail.** L'assistant écrit plus vite que je ne lis. Au jalon 1, j'ai validé du code parce qu'il compilait. Depuis, je sais qu'un texte ou un code plausible n'est pas un texte ou un code vérifié. Les erreurs les plus coûteuses étaient celles qui avaient l'air justes.

**L'historique fait partie du livrable.** Je pensais que seul le résultat comptait. Les corrections des jalons 1 et 2 m'ont montré le contraire : un dépôt raconte comment le projet a été pensé, et ce récit ne se fabrique pas après coup. Il faut travailler par petites étapes et les enregistrer au moment où elles sont faites.

**Montrer plutôt que raconter.** J'ai refusé de publier mes transcriptions au début, parce qu'elles montraient des hésitations et des erreurs. C'est précisément ce qui les rend utiles : elles prouvent qui a décidé quoi. Elles sont maintenant six, publiées.

**Le vrai environnement ne pardonne rien.** Le mode démo et la base en mémoire ont caché le fuseau horaire, la mauvaise base, le proxy, la variable de Vercel et le courriel qui ne part pas. J'aurais dû créer le vrai projet Supabase et envoyer un vrai courriel beaucoup plus tôt.

**Un message honnête vaut mieux qu'un message rassurant.** « Invitation envoyée » sans envoi, et une erreur avalée par un `catch`, m'ont coûté plus de temps que les erreurs elles-mêmes.

**Les décisions restent les miennes.** Les règles de la famille recomposée, les demi-journées de garde, le refus de payer pour l'envoi des courriels et le choix de raconter seulement des problèmes réels viennent de moi et de notre vie de famille. L'IA a accéléré tout le reste. C'est sans doute la principale chose que je retiens : l'outil est très bon pour exécuter et pour vérifier, à condition que quelqu'un sache ce qu'il veut et relise ce qui part.

## Les transcriptions

Les six transcriptions sont dans [un gist](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541). Les actions de l'outil y sont résumées en une ligne, sans leurs résultats.

1. [Les ADR et les invitations](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-1-adr-invitations-garde-2026-11-03-md), le 3 novembre (jalon 2) : les décisions viennent de moi, l'assistant les met en forme.
2. [La relecture du billet du jalon 2](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-2-relecture-billet-2026-11-05-md), le 5 novembre : une phrase fausse et bien écrite.
3. [Le bogue du fuseau horaire, au débogueur](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-3-debogueur-aujourdhui-2026-12-05-md), le 5 décembre (jalon 3).
4. [Le début du jalon 3 et le stash](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-4-debut-jalon-3-stash-2026-11-20-md), le 20 novembre.
5. [Le premier déploiement](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-5-premier-deploiement-2026-12-06-md), le 6 décembre (jalon 4) : trois échecs, puis la production.
6. [L'erreur d'envoi invisible](https://gist.github.com/MrCatYes/7711b7a81a8d05a057ea7d64a7210541#file-6-erreur-courriel-invisible-2026-12-07-md), le 7 décembre : EAUTH 535 et la valeur fausse dans Vercel.
